# Messaging, Groups & Moderation

[Documentation Home](Home.md) &bull; [Communities Architecture](Communities-Architecture.md) &bull; [Polls, Events & Announcements](Polls-Events-and-Announcements.md) &bull; [API Reference](08-api-reference.md)

---

## 1. Direct Messaging (1-on-1 Conversations)

Direct messages facilitate real-time communication between two authenticated users with verified mutual friendship.

### Chat ID Conventions & Validation
- **Convention**: Direct conversation IDs combine the two participant user IDs separated by double hyphens: `{userId1}--{userId2}`.
- **Access Rule**: The server decomposes the ID using `chatId.split("--")`. It enforces that:
  1. The array length is exactly 2.
  2. The authenticated requester is one of the participants.
  3. The other participant is in the requester's mutual friend set: `sismember user:{userId}:friends {friendId} === 1`.
- If any check fails, the route immediately returns HTTP 403 Forbidden.

### Friendship Lifecycle

```mermaid
stateDiagram-v2
    [*] --> SearchUser: Search by Email or Name
    SearchUser --> FriendRequestSent: POST /api/friends/add
    FriendRequestSent --> FriendAccepted: POST /api/friends/accept
    FriendRequestSent --> FriendDenied: POST /api/friends/deny
    FriendAccepted --> ActiveChat: Mutual Friendship Established
    FriendDenied --> [*]: Request Removed
    ActiveChat --> [*]: Unfriend (Removes from both friend sets)
```

1. **Send Request (`POST /api/friends/add`)**: Rate-limited to 5 requests per minute. Enforces that caller cannot add themselves, is not already friends, and does not have a duplicate pending request. Adds requester ID to `user:{targetId}:incoming_friend_requests`.
2. **Accept Request (`POST /api/friends/accept`)**: Verifies request exists, persists reciprocal friendship in Redis (`user:{userA}:friends` and `user:{userB}:friends`), deletes incoming request, and broadcasts `new_friend` events to both users via Pusher.
3. **Deny Request (`POST /api/friends/deny`)**: Removes entry from `user:{userId}:incoming_friend_requests` and emits `friend_request_denied`.

---

## 2. Group Chats Architecture

Group conversations scale collaboration to multi-user environments with comprehensive administrative governance and granular privacy controls.

```mermaid
flowchart TD
  subgraph GroupCreation["Group Initialization"]
    CreateReq["POST /api/group/create"] --> Nanoid["Generate 10-char Group ID"]
    Nanoid --> SvgAvatar["Generate Initials SVG Avatar"]
    SvgAvatar --> SetCreator["Set Creator as Admin"]
  end

  subgraph Persistence["Atomic Redis Commitment"]
    SetCreator --> Pipe["Redis Pipeline"]
    Pipe --> Doc["SET group:{groupId}"]
    Pipe --> SetM["SADD group:{groupId}:members"]
    Pipe --> SetU["SADD user:{memberId}:groups"]
  end

  subgraph Broadcast["Real-Time Synchronization"]
    Pipe --> Trigger["Pusher: new_group on private-user:{memberId}:groups"]
  end
```

### Group Chat ID Convention
Group conversations use the identifier format `group--{groupId}`. Route handlers inspect `chatId.startsWith("group--")` and verify caller membership via `sismember group:{groupId}:members {userId}`.

### Group Settings Specification

```typescript
interface GroupSettings {
    onlyAdminsCanEditInfo: boolean       // Only admins can change group name, image, description
    onlyAdminsCanAddMembers: boolean     // Only admins can add new participants
    onlyAdminsCanSendMessages: boolean   // Converts group into read-only announcement mode
    approvalRequired: boolean            // Reserved for invite link approvals
    disappearingMessagesSeconds?: number // Self-destruct timer for messages (seconds)
    onlyAdminsCanPinMessages?: boolean   // Restricts message pinning to admins
    onlyAdminsCanCreatePolls?: boolean   // Restricts poll creation to admins
    onlyAdminsCanCreateEvents?: boolean  // Restricts event creation to admins
    announcementsOnly?: boolean          // Disables chat input for non-admins
    allowMemberInvites?: boolean         // Global toggle for member-initiated invitations
}
```

### Administrative Role Derivation (`src/lib/group.ts`)
The server Derives administrators via `resolveAdminIds(group)`:
```typescript
export function resolveAdminIds(group: { adminIds?: string[] | null; creatorId: string }): string[] {
    return group.adminIds?.length ? group.adminIds : [group.creatorId]
}
```
If a group record does not define an explicit `adminIds` array (such as legacy records), administration automatically falls back to `creatorId`.

---

## 3. Group Administration & Membership Management

### Adding Group Members (`POST /api/group/members/add`)
Member addition uses an optimistic compare-and-set Lua transaction (`commitGroupMembershipAtomically` in `src/lib/group-atomic-commit.ts`):

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Group Admin
    participant API as /api/group/members/add
    participant Redis as Redis (atomicGroupMemberAdd Lua)
    participant Pusher as Pusher Server

    Admin->>API: POST { groupId, memberIds: ["user-1", "user-2"] }
    API->>API: Check memberInvitesAllowed policy
    API->>Redis: EVAL atomicGroupMemberAdd [groupKey, membersKey, messagesKey]
    
    alt Compare-and-Set Matches
        Redis-->>API: Result 1 (Committed)
        API->>Pusher: Trigger "group_members_added" on private-chat:group--{groupId}
        API->>Pusher: Trigger "incoming-message" (system join announcement)
        API-->>Admin: HTTP 200 OK
    else Document Concurrent Mutation
        Redis-->>API: Result 0 or 2 (Stale Document)
        API->>API: Retry loop on freshly read group document (up to 4 attempts)
    end
```

#### Multi-Entity Invariants in Member Additions
When a group belongs to a **Community**, the Lua script ensures:
1. The group document is updated with new member IDs.
2. `group:{groupId}:members` set receives added IDs.
3. Each new member's `user:{memberId}:groups` set is indexed.
4. A system message (`"Admin added User 1, User 2"`) is inserted into `chat:group--{groupId}:messages`.
5. The associated community document is updated and `user:{memberId}:communities` sets are enrolled simultaneously!

### Group Settings & Member Moderation (`POST /api/group/[groupId]/manage`)
Admins manage group state via a discriminated union schema:
- `action: "update"`: Modifies name, description, avatar, or `settings`.
- `action: "promote"`: Appends target user to `adminIds`.
- `action: "demote"`: Removes user from `adminIds` (creator cannot be demoted).
- `action: "remove"`: Removes user from `memberIds`, `adminIds`, and deletes group from `user:{targetId}:groups`.
- `action: "leave"`: Removes self from membership. If the last member departs, the group document, member set, messages sorted set, and pin state are deleted completely (`DEL group:{groupId}`, `DEL group:{groupId}:members`, `ZREMRANGEBYRANK chat:group--{groupId}:messages 0 -1`).

---

## 4. Pinned Messages (`POST /api/group/[groupId]/pin`)

Chat+ enables pinning important messages to a persistent header banner above the conversation.

### Pin Lifecycle & Invariants
- **Endpoint**: `POST /api/group/[groupId]/pin` with `{ messageId, pinned: boolean }`.
- **Authorization**: Caller must be a group member. If `settings.onlyAdminsCanPinMessages === true`, caller must be an admin.
- **Constraints**: System messages (`senderId === "system"`) and soft-deleted messages (`isDeleted === true`) cannot be pinned.
- **Atomic Lua Update (`atomicPinUpdate`)**: Scans `chat:group--{groupId}:messages`, decodes matching message, updates `isPinned`, `pinnedAt`, and `pinnedBy`, removes the old sorted set member via `ZREM`, and re-adds the updated member via `ZADD`.
- **Broadcast**: Emits `message_pinned` event over `private-chat:group--{groupId}` containing the updated message record.

---

## 5. Per-User Group Preferences & Privacy (`src/lib/group-preferences.ts`)

Chat+ supports individualized privacy preferences stored at `user:{userId}:group-preferences:{groupId}`:

```typescript
interface GroupPreferences {
    notifications: "all" | "muted"      // Suppresses desktop/sidebar toasts when muted
    showReadReceipts: boolean           // When false, suppresses read receipt broadcasts
    hideProfilePhoto: boolean           // When true, hides profile avatar from member directory
}
```

### Fail-Closed Privacy Policy
In `GET /api/group/[groupId]/members`, member privacy is handled with a fail-closed model:
- If a member's preference record cannot be parsed or is corrupted in Redis, the system assumes they did not consent to display their avatar.
- The route replaces their avatar with an empty string `""` and logs a count-only diagnostic warning without exposing identifiers.

---

## 6. Message Lifecycle Operations

| Operation | Route | Authorization Rule | Behavior |
| :--- | :--- | :--- | :--- |
| **Send** | `POST /api/message/send` | Chat participant or group member | Validates idempotency, atomic persist, outbox logging, unread increments |
| **Edit** | `POST /api/message/edit` | Must be message sender (`senderId`) | Cannot edit system or deleted messages; sets `isEdited: true` |
| **Delete** | `POST /api/message/delete` | Must be message sender (`senderId`) | Soft delete: sets `text = "This message was deleted"`, queues media to `media:cleanup` |
| **React** | `POST /api/message/react` | Chat participant or group member | Toggles emoji reaction in `reactions[emoji]` array atomically via Lua |
| **Read** | `POST /api/message/read` | Chat participant or group member | Removes unread key in Redis hash, conditionally broadcasts `messages_seen` |
| **Typing** | `POST /api/message/typing` | Chat participant or group member | Ephemeral broadcast of `user_typing` via Pusher Channels |

---

## Related Documentation

- **[Communities Architecture](Communities-Architecture.md)**: Organizational containers linking multiple groups.
- **[Polls, Events & Announcements](Polls-Events-and-Announcements.md)**: Interactive group activity specifications.
- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Detailed storage formats and atomic Lua scripts.
- **[API Reference](08-api-reference.md)**: Complete endpoint schemas for messaging and group routes.
