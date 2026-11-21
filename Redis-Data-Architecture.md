# Redis Data Architecture

[Documentation Home](Home.md) &bull; [System Architecture](03-architecture.md) &bull; [Messaging & Groups](05-messaging-and-groups.md) &bull; [API Reference](08-api-reference.md)

---

## 1. Datastore Design & Core Principles

Upstash Redis is the authoritative transactional datastore for Chat+. All user identities, relationship graphs, conversation streams, interactive group activities, and rate-limiting counters reside in Redis.

### Architectural Tenets
1. **Durable Persistence Over Ephemeral Events**: State changes are committed to Redis before being published over Pusher WebSockets.
2. **Server-Side Atomic Execution**: Multi-key transactional invariants are maintained using atomic server-side Lua scripts (`EVAL`).
3. **Pipelining Over Chatty Networks**: Multiple independent read commands are batched via `db.pipeline()` to eliminate REST HTTP round-trip latency.
4. **Deterministic Key Namespaces**: Keys follow strict hierarchical colon-delimited patterns (`domain:entity:identifier`).

---

## 2. Complete Key Registry & Schema Reference

The following table catalogs every Redis key pattern implemented in Chat+:

| Key Pattern | Redis Type | TTL / Retention | Purpose / Contents | Example Key |
| :--- | :--- | :--- | :--- | :--- |
| `user:{userId}` | String (JSON) | Permanent | Full serialized `User` profile (id, name, email, image, password hash) | `user:u_abc123` |
| `user:email:{email}` | String | Permanent | Secondary lookup index mapping normalized email to `userId` | `user:email:alex@example.com` |
| `user:name:{name}` | String | Permanent | Secondary lookup index mapping lowercase username to `userId` | `user:name:alex` |
| `users` | Set | Permanent | Global set of all registered user IDs (powers user directory search) | `users` |
| `user:{userId}:friends` | Set | Permanent | Set of user IDs representing mutual friends | `user:u_abc123:friends` |
| `user:{userId}:incoming_friend_requests` | Set | Permanent | Set of user IDs who have sent pending friend requests to this user | `user:u_abc123:incoming_friend_requests` |
| `user:{userId}:groups` | Set | Permanent | Set of group IDs the user is currently enrolled in | `user:u_abc123:groups` |
| `user:{userId}:communities` | Set | Permanent | Set of community IDs the user is currently a member of | `user:u_abc123:communities` |
| `user:{userId}:community-invites` | Set | Permanent | Set of community IDs the user has pending invitations for | `user:u_abc123:community-invites` |
| `user:{userId}:unread` | Hash | Permanent | Hash mapping `chatId` to integer unread message count | `user:u_abc123:unread` |
| `user:{userId}:group-preferences:{groupId}` | String (JSON) | Permanent | User preferences for a group (notifications, read receipts, hide photo) | `user:u_1:group-preferences:g_1` |
| `group:{groupId}` | String (JSON) | Permanent | Full serialized `Group` record (metadata, settings, admin roster) | `group:g_xyz789` |
| `group:{groupId}:members` | Set | Permanent | Set of user IDs currently enrolled in the group | `group:g_xyz789:members` |
| `group:{groupId}:features` | String (JSON) | Permanent | Interactive features JSON: polls, events, and announcements | `group:g_xyz789:features` |
| `chat:{chatId}:messages` | Sorted Set | Permanent / TTL | Messages ordered by timestamp score. Member is serialized `Message` JSON | `chat:group--g_1:messages` |
| `chat:{chatId}:delivery:outbox` | Sorted Set | Transient | Pending Pusher events retained for retry upon history fetch | `chat:group--g_1:delivery:outbox` |
| `chat:expiring` | Sorted Set | Scored by expiry | Index of disappearing messages to be purged by cleanup cron | `chat:expiring` |
| `chat:expiring:migration-complete` | String | Permanent | Flag indicating one-time legacy expiry backfill has executed | `chat:expiring:migration-complete` |
| `community:{communityId}` | String (JSON) | Permanent | Serialized `Community` record (name, ownerId, adminIds, groupIds) | `community:c_prod99` |
| `community:{communityId}:invites` | Set | Permanent | Set of user IDs who have pending invitations to this community | `community:c_prod99:invites` |
| `message:idempotency:{senderId}:{chatId}:{requestId}` | String (JSON) | 86,400s (24h) | Cache of previously processed message record to prevent duplicate sends | `message:idempotency:u1:c1:r1` |
| `message:idempotency:{senderId}:{chatId}:{requestId}:fingerprint` | String (SHA-256) | 86,400s (24h) | Payload fingerprint detecting conflicting retries with the same requestId | `...:fingerprint` |
| `media:orphans` | Sorted Set | 7 days grace | Completed blob upload URLs waiting to be claimed by a sent message | `media:orphans` |
| `media:cleanup` | Sorted Set | Scored by time | Media URLs from deleted messages queued for asynchronous cloud deletion | `media:cleanup` |
| `ratelimit:{identifier}:{action}` | Sorted Set | 2 * window | Sliding-window timestamps for rate-limited actions | `ratelimit:u_1:message_send` |

---

## 3. Transactional Server-Side Lua Scripts

Chat+ utilizes server-side Lua scripts executed via `db.eval()`. Redis executes each script atomically in a single thread, guaranteeing that no other command can interleave.

```mermaid
flowchart TD
  Script["Atomic Lua Script (db.eval)"] --> Read["1. Read Current Entity State"]
  Read --> Validate["2. Validate Permissions & Input Invariants"]
  Validate --> Decision{"Checks Passed?"}
  Decision -->|No| Rollback["Abort & Return Error (Zero writes committed)"]
  Decision -->|Yes| Writes["3. Commit Multi-Key Updates (SET, SADD, ZADD, DEL)"]
  Writes --> Response["4. Return Serialized Result"]
```

### Script 1: Message Send & Idempotency (`chat-message-idempotency-v1`)
* **File**: `src/app/api/message/send/route.ts`
* **KEYS**:
  1. `KEYS[1]`: `message:idempotency:{senderId}:{chatId}:{requestId}`
  2. `KEYS[2]`: `message:idempotency:...:fingerprint`
  3. `KEYS[3]`: `chat:{chatId}:messages`
  4. `KEYS[4]`: `chat:expiring`
  5. `KEYS[5]`: `chat:{chatId}:delivery:outbox`
  6. `KEYS[6]`: `media:orphans`
  7. `KEYS[7..N]`: `user:{recipientId}:unread` (per recipient)
* **Contract**:
  - Checks if `requestId` already exists. If existing fingerprint matches, returns existing message idempotently (result `0`). If fingerprint differs, rejects with conflict (result `-1`).
  - Commits message to `chat:{chatId}:messages`.
  - Enqueues into outbox `chat:{chatId}:delivery:outbox`.
  - Removes attached media from `media:orphans`.
  - Increments unread counter for every recipient via `HINCRBY`.
  - Sets 24-hour TTL on idempotency records.

### Script 2: Sliding-Window Rate Limiter (`sliding-window-rate-limit-v1`)
* **File**: `src/lib/ratelimit.ts`
* **KEYS**: `KEYS[1]`: `ratelimit:{identifier}:{action}`
* **ARGV**: `now`, `windowMs`, `limit`, `uniqueMember`
* **Contract**:
  - Prunes timestamps older than `now - windowMs` via `ZREMRANGEBYSCORE`.
  - Inserts current event via `ZADD`.
  - Counts active events via `ZCARD`.
  - Sets TTL to `2 * windowSeconds`.
  - Returns `{ count, isAllowed }`.

### Script 3: Atomic Group Member Addition (`atomicGroupMemberAdd`)
* **File**: `src/lib/group-atomic-commit.ts`
* **KEYS**: `KEYS[1]`: `group:{groupId}`, `KEYS[2]`: `group:{groupId}:members`, `KEYS[3]`: `chat:group--{groupId}:messages`
* **Contract**:
  - Compares raw group document against expected version (optimistic concurrency control).
  - Updates group document, member set, and user group sets.
  - Inserts system join message into message timeline.
  - If group is part of a community, simultaneously updates community document and user community sets.

### Script 4: Group Features Dual-Commit (`atomicFeatureUpdate`)
* **File**: `src/app/api/group/[groupId]/features/route.ts`
* **KEYS**: `KEYS[1]`: `group:{groupId}:features`, `KEYS[2]`: `chat:group--{groupId}:messages`, `KEYS[3]`: `chat:expiring`
* **Contract**:
  - Executes poll creation, voting, event creation, RSVP, or announcement updates.
  - Bounds collection arrays (polls, events, announcements) to the latest 100 entries.
  - Simultaneously commits an inbox timeline message into `chat:group--{groupId}:messages` so activity appears in the chat stream!

### Script 5: Atomic Community Mutations (`atomicCommunityMutation`)
* **File**: `src/app/api/community/[communityId]/route.ts`
* **KEYS**: Dynamically indexed keys covering community, groups, and member sets.
* **Contract**:
  - Executes compare-and-set updates for community settings, group linking/unlinking, and invitation state machines.
  - Cleans up reciprocal invitation sets on accept/decline.
  - Handles self-healing owner transfer or complete community deletion when the last member departs.

### Script 6: Group Management & Moderation (`atomicGroupMutation`)
* **File**: `src/app/api/group/[groupId]/manage/route.ts`
* **KEYS**: `KEYS[1]`: `group:{id}`, `KEYS[2]`: `group:{id}:members`, `KEYS[3]`: `user:{actorId}:groups`, `KEYS[4]`: `chat:group--{id}:messages`, `KEYS[5]`: `group:{id}:features`
* **Contract**:
  - Updates group settings, promotes/demotes admins, or removes members.
  - If deleting or last member leaves, purges all associated keys and sorted set ranges.

### Script 7: Atomic Pin Update (`atomicPinUpdate`)
* **File**: `src/app/api/group/[groupId]/pin/route.ts`
* **KEYS**: `KEYS[1]`: `chat:group--{groupId}:messages`
* **Contract**:
  - Scans sorted set for matching `messageId`.
  - Validates message is not deleted and not a system message.
  - Toggles `isPinned`, updates timestamp/author, and replaces sorted set entry in-place.

### Script 8: Atomic Message Edit (`atomicEdit`)
* **File**: `src/app/api/message/edit/route.ts`
* **KEYS**: `KEYS[1]`: `chat:{chatId}:messages`
* **Contract**:
  - Verifies caller is original author (`senderId`).
  - Verifies message is not soft-deleted and not a system message.
  - Sets `isEdited = true`, updates text, and replaces sorted set entry in-place.

### Script 9: Atomic Message Soft Delete (`atomicDelete`)
* **File**: `src/app/api/message/delete/route.ts`
* **KEYS**: `KEYS[1]`: `chat:{chatId}:messages`, `KEYS[2]`: `media:cleanup`
* **Contract**:
  - Verifies author identity.
  - Replaces text with `"This message was deleted"`, sets `isDeleted = true`.
  - If attachment exists, adds URL to `media:cleanup` sorted set for cloud purge.

### Script 10: Atomic Reaction Toggle (`atomicReact`)
* **File**: `src/app/api/message/react/route.ts`
* **KEYS**: `KEYS[1]`: `chat:{chatId}:messages`
* **Contract**:
  - Locates message in sorted set.
  - Toggles caller ID in `reactions[emoji]` array (adds if absent, removes if present).
  - Deletes emoji key if user array becomes empty.
  - Replaces sorted set entry in-place.

---

## 4. Query Pipelining (`db.pipeline()`)

To eliminate N+1 latency, the application batches independent commands:

```typescript
// Example: Loading group members and privacy preferences in parallel
const memberIds = group.memberIds || []

const userPipeline = db.pipeline()
memberIds.forEach(id => userPipeline.get(`user:${id}`))

const prefsPipeline = db.pipeline()
memberIds.forEach(id => prefsPipeline.get(groupPreferencesKey(id, groupId)))

// Single concurrent round-trip execution
const [rawUsers, rawPreferences] = await Promise.all([
    userPipeline.exec(),
    prefsPipeline.exec()
])
```

---

## Related Documentation

- **[System Architecture](03-architecture.md)**: System design and request lifecycle.
- **[Authentication & Security](04-authentication-security.md)**: Rate limiting and identity schemas.
- **[Media Storage & Lifecycle](07-media-and-message-lifecycle.md)**: Orphan pruning and disappearing message cleanup.
- **[API Reference](08-api-reference.md)**: Complete endpoint contracts and parameters.
