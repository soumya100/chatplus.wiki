# Polls, Events & Group Activities

[Documentation Home](Home.md) &bull; [Messaging & Groups](05-messaging-and-groups.md) &bull; [Redis Data Architecture](Redis-Data-Architecture.md) &bull; [API Reference](08-api-reference.md)

---

## 1. Overview & Capabilities

Chat+ provides an interactive group activities suite that integrates directly into the group conversation stream. Members can conduct polls, coordinate calendar events with multiple proposed time slots, RSVP with attendance statuses, and broadcast administrative announcements.

```mermaid
flowchart LR
    A["Group Activities Suite"] --> B["Interactive Polls\n(Single & Multi-choice)"]
    A --> C["Events & Scheduling\n(Future Dates, Locations, RSVPs)"]
    A --> D["Time-Slot Voting\n(2-6 Candidate Times)"]
    A --> E["Announcements\n(Pinned Broadcast Messages)"]
    A --> F["Timeline Dual-Commit\n(Automatic Group Chat Entry)"]
```

---

## 2. Interactive Polls

### Poll Data Structure & Validation
Polls are created via `POST /api/group/[groupId]/features` with `action: "createPoll"`:
- **Question**: String between 3 and 240 characters.
- **Options**: Array of 2 to 10 strings (each 1 to 100 characters).
- **Multiple Selection**: Boolean flag (`multiple: boolean`, default `false`).
- **Authorization**: Any group member, unless `group.settings.onlyAdminsCanCreatePolls` is active (in which case only admins can create polls).

### Voting Mechanics (`action: "votePoll"`)
- **Single-Choice Enforcement**: If `poll.multiple === false`, the Lua transaction ensures the user can vote for exactly one option. Any existing vote by that user across other options is stripped.
- **Multi-Choice Voting**: If `poll.multiple === true`, users can select between 1 and 10 options simultaneously.
- **Vote Toggling & Idempotency**: Re-submitting votes completely re-indexes the user's vote roster atomically.
- **Closed Poll Defense**: If `poll.closed === true`, the server rejects further vote submissions with HTTP 400.

---

## 3. Events, Time-Slot Voting & RSVPs

Events facilitate meeting and gathering coordination without leaving the chat window.

### Event Creation & Scheduling
Created with `action: "createEvent"`:
- **Title**: String between 3 and 120 characters.
- **Start Time (`startsAt`)**: Positive integer timestamp. Must be strictly in the future (`startsAt > Date.now()`).
- **Location**: Optional string up to 200 characters.
- **Description**: Optional string up to 1000 characters.
- **Candidate Time Options (`timeOptions`)**: Optional array of 2 to 6 unique future timestamps. When provided, the event features an interactive time poll allowing members to vote on preferred time slots.

### Attendance Tracking (RSVPs)
Members respond to events using `action: "respondEvent"` with one of three states:
- `going`: Confirmed attendance.
- `maybe`: Tentative attendance.
- `not-going`: Declined attendance.

The atomic Lua script removes the user from their previous response category before adding them to the new category, guaranteeing no user appears in multiple RSVP lists simultaneously.

---

## 4. The Timeline Dual-Commit Pattern

When an activity is created, Chat+ ensures it is never decoupled from the main group conversation.

```mermaid
sequenceDiagram
    autonumber
    actor Creator as Member / Admin
    participant API as /api/group/[groupId]/features
    participant Lua as Redis (atomicFeatureUpdate Lua)
    participant Pusher as Pusher Server
    actor Members as Group Members

    Creator->>API: POST { action: "createPoll", question: "Release Friday?", options: ["Yes", "No"] }
    API->>API: Verify membership & admin-only settings
    API->>API: Generate formatted inbox Message object
    
    Note over API,Lua: Atomic Dual-Commit Lua Execution
    API->>Lua: EVAL atomicFeatureUpdate [featuresKey, messagesKey, expiringKey]
    Lua->>Lua: Insert poll into features.polls (capped to 100)
    Lua->>Lua: ZADD chat:group--{groupId}:messages (inbox entry)
    Lua-->>API: Returns { success: true, result, features, message }

    par Real-Time Fan-Out
        API->>Pusher: Trigger "group_feature_updated" on private-chat:group--{groupId}
        API->>Pusher: Trigger "incoming-message" on private-chat:group--{groupId}
    and Unread & Notifications
        API->>Lua: HINCRBY user:{memberId}:unread for all recipients
        API->>Pusher: Trigger "new_message" on private-user:{memberId}:chats (if unmuted)
    end

    Members-->>Members: Chat feed renders activity card & timeline entry in sync!
```

### Formatted Inbox Entry Generation
The server synthesizes an authoritative message representing the activity:
- **Polls**:
  ```
  📊 Poll: Release Friday?
  Options: Yes · No
  ```
- **Events**:
  ```
  📅 Event: Architecture Sync
  When: 11/25/2026, 3:00:00 PM
  Location: Virtual Room 1
  Discussion on Redis Lua scripts
  ```
- The resulting message carries `featureType: "poll" | "event" | "announcement"` and `featureId: payload.id`, allowing the client UI to render interactive widget cards directly inside the scrollable message stream.

---

## 5. Capped Collection Safety (100 Entries)

To protect Redis memory from unbounded growth in active communities:
- The Lua script caps `polls`, `events`, and `announcements` arrays to the latest 100 entries:
  ```lua
  table.insert(features.polls, 1, payload)
  while #features.polls > 100 do table.remove(features.polls) end
  ```
- Older entries are trimmed automatically while remaining preserved in the durable chat message sorted set history.

---

## Related Documentation

- **[Messaging & Groups](05-messaging-and-groups.md)**: Group administrative governance and settings.
- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Redis Lua scripts and data keys.
- **[API Reference](08-api-reference.md)**: Complete schema definitions for all feature actions.
