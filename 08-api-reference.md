# API Reference

[Documentation Home](Home.md) &bull; [System Architecture](03-architecture.md) &bull; [Redis Data Architecture](Redis-Data-Architecture.md) &bull; [Operations & Troubleshooting](09-operations-troubleshooting.md)

---

## Overview & Protocols

This reference documents all 31 verified REST API routes implemented in **Chat+** under the Next.js App Router (`src/app/api`). Every endpoint is backed by strict runtime validation via **Zod** and server-side authorization checks.

### Standard Request Headers
- `Content-Type: application/json`: Required for all POST/PUT endpoints accepting JSON payloads.
- `Cookie: next-auth.session-token`: Browser-managed session cookie required for authenticated user endpoints.
- `Authorization: Bearer <CRON_SECRET>`: Required for scheduled maintenance and health endpoints.

### Global HTTP Status Codes
| Code | Meaning | Typical Trigger |
| :---: | :--- | :--- |
| `200` | OK | Successful retrieval or mutation |
| `201` | Created | Resource created successfully (user, group, community) |
| `400` | Bad Request | Malformed JSON body or invalid payload structure |
| `401` | Unauthorized | Missing, invalid, or expired session cookie / bearer token |
| `403` | Forbidden | Authenticated, but lacking permission (non-friend, non-member, non-admin) |
| `404` | Not Found | Target user, group, chat, community, poll, or event does not exist |
| `409` | Conflict | Email already registered, user already a member, group already in a community |
| `422` | Unprocessable Entity | Payload failed strict Zod schema validation rules |
| `429` | Too Many Requests | Sliding-window rate limit exceeded (returns `Retry-After` header) |
| `500` | Internal Server Error | Unhandled server error (stack traces sanitized) |
| `503` | Service Unavailable | External provider down (Redis unreachable, Blob deletion error) |

---

## 1. Authentication & Account

### `POST /api/auth/register`
Creates a new user credentials account.
- **Authentication**: Public (IP rate-limited to 5 requests per 60s).
- **Request Body**:
  ```json
  {
    "name": "Alex Mercer",
    "email": "alex@example.com",
    "password": "SecurePassword123!"
  }
  ```
- **Validation**: Name (2–32 chars), valid email regex, password (8–72 chars).
- **Response (`201 Created`)**:
  ```json
  {
    "success": true,
    "message": "Account registered successfully",
    "user": {
      "id": "nanoid_user_id",
      "name": "Alex Mercer",
      "email": "alex@example.com",
      "image": "data:image/svg+xml;base64,..."
    }
  }
  ```
- **Errors**: `400` (Validation failed), `409` (Email exists), `429` (Rate limited).

### `GET|POST /api/auth/[...nextauth]`
Standard NextAuth.js session and OAuth callback handler.
- **Authentication**: Managed via NextAuth cookies and headers.
- **Providers**: `credentials` (bcrypt work factor 12) and optional `google`.

---

## 2. Users & Profiles

### `GET /api/users/search`
Searches registered users by name, username, or email.
- **Authentication**: Required (NextAuth session).
- **Query Parameters**: `q=string` (minimum 1 char).
- **Response (`200 OK`)**:
  ```json
  [
    {
      "id": "user-2",
      "name": "Sarah Connor",
      "email": "sarah@example.com",
      "image": "https://...",
      "isSelf": false,
      "isFriend": true,
      "isPending": false,
      "hasRequestedMe": false
    }
  ]
  ```

### `POST /api/user/avatar`
Updates the current user's avatar image.
- **Authentication**: Required.
- **Request Body**:
  ```json
  {
    "image": "https://your-store.public.blob.vercel-storage.com/avatar.png"
  }
  ```
- **Validation**: Valid HTTPS URL or `data:image/` URI (maximum 3 MiB).
- **Response (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Avatar updated successfully",
    "image": "https://..."
  }
  ```

### `GET /api/user/group-preferences`
Retrieves the user's privacy and notification preferences for a specific group.
- **Authentication**: Required (Must be a group member).
- **Query Parameters**: `groupId=string`.
- **Response (`200 OK`)**:
  ```json
  {
    "preferences": {
      "notifications": "all",
      "showReadReceipts": true,
      "hideProfilePhoto": false
    }
  }
  ```

### `PUT /api/user/group-preferences`
Updates privacy and notification preferences for a specific group.
- **Authentication**: Required (Must be a group member).
- **Request Body**:
  ```json
  {
    "groupId": "group-123",
    "notifications": "muted",
    "showReadReceipts": false,
    "hideProfilePhoto": true
  }
  ```
- **Response (`200 OK`)**:
  ```json
  {
    "success": true,
    "preferences": {
      "notifications": "muted",
      "showReadReceipts": false,
      "hideProfilePhoto": true,
      "updatedAt": 1700000000000
    }
  }
  ```

---

## 3. Friendships

### `POST /api/friends/add`
Dispatches a friend request to another user by email or username.
- **Authentication**: Required (Rate-limited to 5 requests / 60s).
- **Request Body**: `{"email": "friend@example.com"}`.
- **Response (`200 OK`)**: `"OK"`
- **Errors**: `400` (User not found, self-add, already added, already friends), `429` (Rate limited).

### `POST /api/friends/accept`
Accepts a pending incoming friend request.
- **Authentication**: Required.
- **Request Body**: `{"id": "sender-user-id"}`.
- **Response (`200 OK`)**: `"OK"`
- **Errors**: `400` (No pending request or already friends).

### `POST /api/friends/deny`
Declines an incoming friend request.
- **Authentication**: Required.
- **Request Body**: `{"id": "sender-user-id"}`.
- **Response (`200 OK`)**: `"OK"`

### `GET /api/friends/list`
Lists all mutual friends for the authenticated user.
- **Authentication**: Required.
- **Response (`200 OK`)**: Array of `User` objects `[ { "id", "name", "email", "image" } ]`.

---

## 4. Messaging & Conversations

### `POST /api/message/send`
Transmits a text and/or media message into a 1-on-1 or group conversation.
- **Authentication**: Required (Rate-limited: 10 msgs / 10s).
- **Authorization**: Must be mutual friends (1-on-1) or group member. For group chats with `onlyAdminsCanSendMessages` or `announcementsOnly`, caller must be an admin.
- **Request Body**:
  ```json
  {
    "chatId": "group--xyz123",
    "text": "Hello world",
    "requestId": "unique-client-id-12345",
    "mediaUrl": "https://...public.blob.vercel-storage.com/photo.png",
    "mediaType": "image",
    "fileName": "photo.png",
    "fileSize": 1048576,
    "replyTo": {
      "id": "original-msg-id",
      "senderName": "Sarah",
      "text": "Original message text"
    }
  }
  ```
- **Response (`200 OK`)**: Serialized `Message` object.
- **Errors**: `400` (Empty text and no attachment), `403` (Forbidden), `409` (Idempotency conflict), `429` (Rate limited).

### `GET /api/message/history`
Loads cursor-paginated messages for a conversation and flushes pending outbox events.
- **Authentication**: Required (Chat participant or group member).
- **Query Parameters**:
  - `chatId=string` (Required)
  - `cursor=number` (Optional message timestamp)
  - `limit=number` (Default: 30, Min: 1, Max: 50)
- **Response (`200 OK`)**:
  ```json
  {
    "messages": [ /* Array of Message objects */ ],
    "nextCursor": 1700000000000
  }
  ```

### `POST /api/message/edit`
Edits a previously sent message.
- **Authentication**: Required (Must be original `senderId`).
- **Request Body**:
  ```json
  {
    "chatId": "group--123",
    "messageId": "msg-456",
    "newText": "Updated text content"
  }
  ```
- **Response (`200 OK`)**: Updated `Message` object with `isEdited: true`.
- **Errors**: `400` (Deleted or system message), `403` (Not author), `404` (Message not found).

### `POST /api/message/delete`
Soft-deletes a message and queues cloud media for deletion.
- **Authentication**: Required (Must be original `senderId`).
- **Request Body**:
  ```json
  {
    "chatId": "group--123",
    "messageId": "msg-456"
  }
  ```
- **Response (`200 OK`)**: Soft-deleted `Message` with `text: "This message was deleted"` and `isDeleted: true`.

### `POST /api/message/react`
Toggles an emoji reaction on a message.
- **Authentication**: Required (Chat participant or group member).
- **Request Body**:
  ```json
  {
    "chatId": "group--123",
    "messageId": "msg-456",
    "emoji": "🔥"
  }
  ```
- **Response (`200 OK`)**: `{ "message": { ... }, "reactions": { "🔥": ["user-1"] } }`.

### `POST /api/message/read`
Marks a conversation as read, clearing unread counters.
- **Authentication**: Required (Chat participant or group member).
- **Request Body**: `{"chatId": "group--123"}`.
- **Response (`200 OK`)**: `"OK"` (Broadcasts `messages_seen` if allowed by privacy preferences).

### `POST /api/message/typing`
Publishes an ephemeral typing indicator event.
- **Authentication**: Required (Chat participant or group member).
- **Request Body**: `{"chatId": "group--123", "isTyping": true}`.
- **Response (`200 OK`)**: `"OK"`

### `GET /api/message/search`
Searches within the last 500 messages of a conversation.
- **Authentication**: Required (Rate-limited to 30 searches / 60s).
- **Query Parameters**: `chatId=string`, `query=string`.
- **Response (`200 OK`)**:
  ```json
  {
    "results": [ /* Up to 50 matching Message objects */ ],
    "hasMore": false,
    "scanned": 340
  }
  ```

---

## 5. Groups & Administration

### `POST /api/group/create`
Creates a new group conversation.
- **Authentication**: Required.
- **Request Body**:
  ```json
  {
    "name": "Engineering Team",
    "description": "General architecture discussions",
    "memberIds": ["user-2", "user-3"],
    "image": "https://..."
  }
  ```
- **Response (`201 Created`)**: `{ "success": true, "group": { ... } }`.

### `GET /api/group/list`
Lists all groups the authenticated user belongs to.
- **Authentication**: Required.
- **Response (`200 OK`)**: Array of `Group` objects.

### `POST /api/group/members/add`
Adds new members to an existing group.
- **Authentication**: Required (Must satisfy `memberInvitesAllowed` policy).
- **Request Body**:
  ```json
  {
    "groupId": "group-123",
    "memberIds": ["user-4", "user-5"]
  }
  ```
- **Response (`200 OK`)**: `{ "success": true, "group": { ... }, "addedCount": 2 }`.

### `GET /api/group/[groupId]/members`
Retrieves group members with privacy checks.
- **Authentication**: Required (Must be a group member).
- **Response (`200 OK`)**:
  ```json
  {
    "members": [
      { "id": "user-1", "name": "Alex", "image": "https://..." },
      { "id": "user-2", "name": "Sarah", "image": "" }
    ],
    "creatorId": "user-1",
    "adminIds": ["user-1"],
    "memberCount": 2,
    "degraded": { "unreadablePreferences": 0, "unreadableProfiles": 0 }
  }
  ```

### `POST /api/group/[groupId]/manage`
Executes administrative updates, role promotions, demotions, or departures.
- **Authentication**: Required (Admin required for update/promote/demote/remove).
- **Request Body (Discriminated by `action`)**:
  - `action: "update"`: `{ "name", "description", "image", "settings": { ... } }`
  - `action: "promote"`: `{ "memberId": "user-2" }`
  - `action: "demote"`: `{ "memberId": "user-2" }`
  - `action: "remove"`: `{ "memberId": "user-2" }`
  - `action: "leave"`: `{}`
- **Response (`200 OK`)**: `{ "success": true, "group": { ... } }`.

### `POST /api/group/[groupId]/pin`
Pins or unpins a message in the group timeline banner.
- **Authentication**: Required (Member; admin required if `onlyAdminsCanPinMessages`).
- **Request Body**: `{"messageId": "msg-123", "pinned": true}`.
- **Response (`200 OK`)**: Updated `Message` record with `isPinned: true`.

---

## 6. Interactive Group Features (Polls & Events)

### `GET /api/group/[groupId]/features`
Retrieves all active polls, events, and announcements for a group.
- **Authentication**: Required (Must be a group member).
- **Response (`200 OK`)**:
  ```json
  {
    "features": {
      "polls": [ /* Poll records with annotated myOptionIds */ ],
      "events": [ /* Event records with myOptionIds and myResponse */ ],
      "announcements": [ /* Announcement records */ ]
    }
  }
  ```

### `POST /api/group/[groupId]/features`
Performs interactive poll, event, or announcement actions.
- **Authentication**: Required (Member; admin required if admin-only settings apply).
- **Actions**:
  1. `createPoll`: `{"action": "createPoll", "question": "Release date?", "options": ["Monday", "Wednesday"], "multiple": false}`
  2. `votePoll`: `{"action": "votePoll", "pollId": "poll-1", "optionIds": ["opt-1"]}`
  3. `createEvent`: `{"action": "createEvent", "title": "Design Sync", "startsAt": 1750000000000, "location": "Conf Room A"}`
  4. `voteEvent`: `{"action": "voteEvent", "eventId": "evt-1", "optionIds": ["time-slot-1"]}`
  5. `respondEvent`: `{"action": "respondEvent", "eventId": "evt-1", "response": "going"}` (`going` | `maybe` | `not-going`)
  6. `announce`: `{"action": "announce", "text": "Important update..."}`
- **Response (`200 OK`)**: `{ "success": true, "result": { ... }, "features": { ... }, "message": { ... } }`.

---

## 7. Communities

### `GET /api/community`
Retrieves all communities and pending community invitations for the user.
- **Authentication**: Required.
- **Response (`200 OK`)**: `{ "communities": [ ... ], "invites": [ ... ] }`.

### `POST /api/community`
Creates a new community container.
- **Authentication**: Required (Must administer all selected `groupIds`).
- **Request Body**:
  ```json
  {
    "name": "Design & Product",
    "description": "Product engineering groups",
    "groupIds": ["group-1", "group-2"]
  }
  ```
- **Response (`201 Created`)**: `{ "success": true, "community": { ... } }`.

### `POST /api/community/[communityId]`
Executes community management actions.
- **Authentication**: Required (Community admin required except for invite responses & leave).
- **Actions**:
  - `update`: `{ "action": "update", "name", "description" }`
  - `addGroup`: `{ "action": "addGroup", "groupId": "..." }`
  - `removeGroup`: `{ "action": "removeGroup", "groupId": "..." }`
  - `inviteMember`: `{ "action": "inviteMember", "memberId": "..." }`
  - `addMember`: `{ "action": "addMember", "memberId": "..." }`
  - `acceptInvite`: `{ "action": "acceptInvite" }`
  - `declineInvite`: `{ "action": "declineInvite" }`
  - `removeMember`: `{ "action": "removeMember", "memberId": "..." }`
  - `leave`: `{ "action": "leave" }`
- **Response (`200 OK`)**: `{ "success": true, "community": { ... } }`.

---

## 8. Real-Time & Media Uploads

### `POST /api/pusher/auth`
Authorizes private and presence WebSocket subscriptions.
- **Authentication**: Required (Session cookie).
- **Payload**: Accepts `application/x-www-form-urlencoded` or `application/json` with `socket_id` and `channel_name`.
- **Response (`200 OK`)**: `{ "auth": "key:signature", "channel_data": "..." }`.

### `POST /api/upload`
Issues signed client upload tokens for direct Vercel Blob ingestion.
- **Authentication**: Required (Rate-limited to 10 tokens / hr).
- **Request Body**: Vercel Blob client upload request payload.
- **Response (`200 OK`)**: Signed client token configuration.
- **Errors**: `400` (Forbidden SVG/HTML/XHTML MIME type), `429` (Quota exceeded).

---

## 9. Operations, Maintenance & Health

### `GET /api/cron/cleanup-expired-messages`
Purges self-destructing messages and deletes expired attachments.
- **Authentication**: Required (`Authorization: Bearer <CRON_SECRET>`).
- **Response (`200 OK`)**:
  ```json
  {
    "success": true,
    "inspected": 45,
    "deleted": 12,
    "blobFailures": 0,
    "hasMore": false,
    "batches": 1,
    "ranAt": 1700000000000
  }
  ```

### `GET /api/maintenance/media-cleanup`
Deletes queued media from soft-deleted messages and purges 7-day abandoned uploads.
- **Authentication**: Required (`Authorization: Bearer <CRON_SECRET>`).
- **Response (`200 OK`)**:
  ```json
  {
    "deleted": 8,
    "failed": 0,
    "pendingCleanup": 0,
    "pendingOrphans": 3
  }
  ```

### `GET /api/health/redis`
Readiness and operational health probe exposing bounded queue counts.
- **Authentication**: Required (`Authorization: Bearer <CRON_SECRET>`).
- **Response (`200 OK`)**:
  ```json
  {
    "status": "ok",
    "redis": "reachable",
    "queues": {
      "expiry": 0,
      "mediaCleanup": 0,
      "mediaOrphans": 12
    },
    "totalPending": 12,
    "checkedAt": 1700000000000
  }
  ```
