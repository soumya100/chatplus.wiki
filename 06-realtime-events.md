# Real-Time Events & WebSockets

[Documentation Home](Home.md) &bull; [System Architecture](03-architecture.md) &bull; [Messaging & Groups](05-messaging-and-groups.md) &bull; [API Reference](08-api-reference.md)

---

## 1. Real-Time Architecture Overview

Chat+ utilizes **Pusher Channels** as an ultra-low latency WebSocket broadcast infrastructure. While durable application state is managed authoritatively by Upstash Redis, Pusher delivers instantaneous notifications across active client sessions.

```mermaid
flowchart TD
  subgraph Client["Browser Client (Pusher-JS)"]
    Socket["WebSocket Connection"]
    Handler["Event Dispatcher & React State"]
  end

  subgraph NextApp["Next.js Application"]
    AuthRoute["POST /api/pusher/auth"]
    APIRoutes["Mutation Handlers (/api/*)"]
    PusherSDK["Pusher Server SDK (Lazy Proxy)"]
  end

  subgraph PusherInfra["Pusher Channels Infrastructure (Cluster: ap2)"]
    Channels["Private & Presence Channels Engine"]
  end

  Socket <--> Channels
  Socket -->|"Authorize Channel (POST)"| AuthRoute
  AuthRoute --> PusherSDK
  PusherSDK --> Channels
  APIRoutes -->|"Trigger Events"| PusherSDK
  Channels -->|"WebSocket Event Push"| Socket
```

---

## 2. Channel Types & Naming Conventions

Pusher Channels enforces strict character constraints on channel names (colons `:` are disallowed). The utility `toPusherKey` in `src/lib/utils.ts` normalizes Redis identifiers into valid Pusher channel strings by replacing colons with double underscores (`__`):

```typescript
// Example: "private-chat:group--abc123xyz" -> "private-chat__group--abc123xyz"
export function toPusherKey(key: string) {
    return key.replace(/:/g, '__')
}
```

### Channel Hierarchy

| Channel Pattern | Type | Scope | Access Rule |
| :--- | :--- | :--- | :--- |
| `private-user__{userId}__*` | Private | Specific User | Authenticated user ID must match the channel subject ID. |
| `private-chat__{chatId}` | Private | Active Chat | Participant of 1-on-1 DM or verified group member. |
| `presence-chat__{chatId}` | Presence | Active Chat | Participant or group member; discloses online status without leaking avatars. |
| `presence-online-users` | Presence | Global System | Available to all authenticated users for system-wide presence. |

---

## 3. Channel Authorization (`POST /api/pusher/auth`)

Before a client can subscribe to any `private-` or `presence-` channel, the Pusher client automatically dispatches an authentication handshake to `/api/pusher/auth`.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Browser Client
    participant API as /api/pusher/auth
    participant Redis as Upstash Redis
    participant Pusher as Pusher Server SDK

    Client->>API: POST /api/pusher/auth { socket_id, channel_name }
    API->>API: Verify session (NextAuth JWT)
    
    alt Private User Channel (private-user__{userId}__*)
        API->>API: Verify channel userId === session.user.id
    else Group Chat Channel (private-chat__group--{groupId})
        API->>Redis: SISMEMBER group:{groupId}:members session.user.id
        Redis-->>API: Returns 1 (Authorized)
    else 1-on-1 Chat Channel (private-chat__{userA}--{userB})
        API->>API: Verify session.user.id is one of userA or userB
    else Global Presence Channel (presence-online-users)
        API->>API: Authorize all active authenticated sessions
    end

    API->>Pusher: pusherServer.authorizeChannel(socketId, channelName, presenceData)
    Pusher-->>API: Returns HMAC-SHA256 Auth Signature
    API-->>Client: HTTP 200 { auth: "key:signature", channel_data: "..." }
    Client->>Client: Open authenticated WebSocket subscription
```

### Privacy Controls in Presence Handshakes
For group presence (`presence-chat__group--{groupId}`), the authorization handler intentionally strips the user's profile image (`image: ''`) from the presence payload:
```typescript
const presenceData = isPresence ? {
    user_id: session.user.id,
    user_info: {
        name: session.user.name || '',
        email: session.user.email || '',
        // Do not disclose profile images through presence metadata
        image: presenceGroupId ? '' : session.user.image || '',
    },
} : undefined
```
This guarantees that member privacy preferences (`hideProfilePhoto`) cannot be bypassed through raw WebSocket presence packets.

---

## 4. Comprehensive Event Catalog

The table below catalogs every real-time event dispatched across the Chat+ platform:

| Channel | Event Name | Payload Description | Triggering Endpoint |
| :--- | :--- | :--- | :--- |
| `private-chat:{chatId}` | `incoming-message` | Full `Message` object | `POST /api/message/send`, feature creation |
| `private-chat:{chatId}` | `message_edited` | `{ messageId, text, isEdited: true }` | `POST /api/message/edit` |
| `private-chat:{chatId}` | `message_deleted` | `{ messageId, text: "This message was deleted", isDeleted: true }` | `POST /api/message/delete` |
| `private-chat:{chatId}` | `message_reaction_updated` | `{ messageId, reactions: Record<emoji, userIds[]> }` | `POST /api/message/react` |
| `private-chat:{chatId}` | `message_pinned` | `{ messageId, isPinned, pinnedAt, pinnedBy }` | `POST /api/group/[groupId]/pin` |
| `private-chat:{chatId}` | `messages_seen` | `{ readerId, seenAt }` | `POST /api/message/read` |
| `private-chat:{chatId}` | `user_typing` | `{ userId, isTyping: boolean }` | `POST /api/message/typing` |
| `private-chat:group--{groupId}` | `group_feature_updated` | `{ action, result }` (Poll vote, Event RSVP, etc.) | `POST /api/group/[groupId]/features` |
| `private-chat:group--{groupId}` | `group_members_added` | `{ addedIds: string[], group: Group }` | `POST /api/group/members/add` |
| `private-chat:group--{groupId}` | `group_updated` | Updated `Group` object | `POST /api/group/[groupId]/manage` |
| `private-user:{userId}:chats` | `new_message` | Formatted `Message` with chat title (powers unread badge) | `POST /api/message/send`, feature creation |
| `private-user:{userId}:groups` | `new_group` | New `Group` document | `POST /api/group/create` |
| `private-user:{userId}:friends` | `new_friend` | Reciprocal `User` profile | `POST /api/friends/accept` |
| `private-user:{userId}:incoming_friend_requests` | `incoming_friend_requests` | `{ senderId, senderEmail, senderName, senderImage }` | `POST /api/friends/add` |
| `private-user:{userId}:incoming_friend_requests` | `friend_request_denied` | `{ senderId }` | `POST /api/friends/deny` |

---

## 5. Event Delivery & The Outbox Pattern

To guard against lost messages during transient WebSocket connection failures, Chat+ implements the **Outbox Pattern**:

1. **Transactional Insertion**: In `POST /api/message/send`, the message and an outbox record `{ event: "incoming-message", payload: message }` are added to `chat:{chatId}:delivery:outbox` (a Redis sorted set) inside the same atomic Lua script that stores the message.
2. **Reconciliation on History Fetch**: When a client fetches message history via `GET /api/message/history`:
   ```typescript
   // src/app/api/message/history/route.ts
   const pendingDeliveries = await db.zrange(`chat:${chatId}:delivery:outbox`, 0, 19)
   for (const raw of pendingDeliveries) {
       // Retries pending Pusher broadcasts and acknowledges only successful deliveries
       await pusherServer.trigger(toPusherKey(`private-chat:${chatId}`), delivery.event, delivery.payload)
       await db.zrem(`chat:${chatId}:delivery:outbox`, raw)
   }
   ```
3. This pattern ensures that any temporary outage at Pusher does not result in dropped message broadcasts.

---

## 6. Client Subscription Lifecycle Best Practices

1. **Lazy Subscription**: The client subscribes only to channels associated with active conversations or user notifications.
2. **Idempotent Handlers**: Because network reconnects may re-dispatch events, client event listeners check for existing message IDs in React state before appending.
3. **Clean Teardown**: In `useEffect` hooks, components systematically call `pusherClient.unsubscribe(channelName)` and `unbind()` upon unmounting to prevent memory leaks and duplicate handler invocations.

---

## Related Documentation

- **[System Architecture](03-architecture.md)**: Overall request processing flow and client architecture.
- **[Messaging & Groups](05-messaging-and-groups.md)**: Group messaging, moderation, and pin events.
- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Outbox data structures and atomic persistence.
- **[API Reference](08-api-reference.md)**: Complete API endpoints driving real-time triggers.
