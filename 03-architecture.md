# System Architecture

[Documentation Home](Home.md) &bull; [Redis Data Architecture](Redis-Data-Architecture.md) &bull; [Real-Time Events](06-realtime-events.md) &bull; [API Reference](08-api-reference.md)

---

## Architectural Principles

Chat+ is architectured around five core engineering principles:

1. **Authoritative Persistence Before Event Emission**: Upstash Redis is the durable, authoritative source of truth. Pusher Channels is an ephemeral broadcast mechanism. A WebSocket event is never emitted until the underlying state change has successfully committed to Redis.
2. **Server-Side Atomic State Transactions**: Multi-key invariants (such as message persistence with outbox logging and orphan cleanup, or group member additions across group and community indexes) execute inside atomic Redis Lua scripts (`EVAL`). This eliminates race conditions under concurrent client requests.
3. **Optimistic Client Updates with Deduplication**: The client renders outgoing messages immediately with an optimistic `status: "sending"` state and a unique `clientRequestId`. Reconciliations use stable message IDs and SHA-256 idempotency fingerprints to prevent duplicates.
4. **Resilient Offline Fallback**: When connectivity drops, outgoing messages are transparently staged inside client-side IndexedDB (`chatapp-offline-queue`) and flushed upon reconnection.
5. **Direct-to-Cloud Media Ingestion**: File attachments upload directly from the browser to Vercel Blob via signed tokens. Media bytes never flow through or bottleneck serverless function memory or execution time limits.

---

## High-Level System Architecture

The following diagram illustrates the interaction between client components, Next.js serverless execution layers, Upstash Redis, Pusher Channels, and Vercel Blob storage:

```mermaid
flowchart TD
  subgraph Client["Client Browser (React 18)"]
    UI["Dashboard & Chat Components"]
    OfflineDB[("IndexedDB (chatapp-offline-queue)")]
    PClient["Pusher-JS (WebSocket Client)"]
    VClient["Vercel Blob Client SDK"]
  end

  subgraph NextServer["Next.js Server (Vercel Serverless)"]
    MW["Middleware (JWT Session Guard)"]
    RSC["React Server Components (Layouts/Pages)"]
    API["API Route Handlers (/api/*)"]
    AuthModule["NextAuth.js (JWT & Upstash Adapter)"]
    RateLimit["Sliding Window Limiter (Lua)"]
    LazyProxies["Lazy SDK Proxies (db.ts, pusher.ts)"]
  end

  subgraph Persistence["Authoritative Persistence"]
    Redis[("Upstash Redis (Serverless REST)")]
    BlobStore[("Vercel Blob Storage")]
  end

  subgraph Broadcasting["Real-Time Fabric"]
    PServer["Pusher Channels Server (ap2)"]
  end

  UI --> MW --> RSC
  UI --> API
  UI <--> OfflineDB
  UI --> VClient

  API --> AuthModule
  API --> RateLimit
  API --> LazyProxies

  LazyProxies -->|"POST JSON REST & Lua EVAL"| Redis
  LazyProxies -->|"Trigger Private/Presence Events"| PServer
  VClient -.->|"Direct Upload (30MB Limit)"| BlobStore
  API -.->|"Client Token Exchange & MIME Filter"| BlobStore
  PClient <-->|"Live WebSockets"| PServer
```

---

## End-to-End Message Lifecycle Sequence

The sequence below illustrates the complete lifecycle of a message from composition to delivery, detailing authorization, idempotency, persistence, and real-time outbox mechanics:

```mermaid
sequenceDiagram
  autonumber
  actor Sender as Sender (Browser)
  participant UI as Sender Client UI
  participant IDB as IndexedDB Queue
  participant API as Next.js API (/api/message/send)
  participant Redis as Upstash Redis (Lua EVAL)
  participant Pusher as Pusher Channels
  actor Recipient as Recipient (Browser)

  Sender->>UI: Types text & clicks "Send"
  UI->>UI: Optimistically append message (status: "sending")
  UI->>IDB: Enqueue message record (offline insurance)
  UI->>API: POST /api/message/send (payload + requestId + SHA-256 fingerprint)
  
  activate API
  API->>API: Validate session (NextAuth JWT)
  API->>Redis: Check Sliding Window Rate Limit (10 msgs / 10s)
  API->>Redis: Check Chat Access (hasCurrentChatAccess: friend/group membership)
  
  Note over API,Redis: Execute Atomic Lua: chat-message-idempotency-v1
  API->>Redis: EVAL script [idempotencyKey, chatKey, outboxKey, unreadHash, etc.]
  Redis-->>API: Returns { status: 1 (created), message: savedRecord }
  
  API->>Pusher: Trigger "incoming-message" on private-chat:{chatId}
  API->>Pusher: Trigger "new_message" on private-user:{recipientId}:chats
  API-->>UI: HTTP 200 OK (serialized Message)
  deactivate API

  UI->>IDB: Remove staged message from queue
  UI->>UI: Reconcile optimistic message -> status: "sent"

  Pusher-->>Recipient: WebSockets: "incoming-message" event
  Recipient->>Recipient: Append message to chat feed
  Recipient->>API: POST /api/message/read (mark as seen)
  API->>Redis: HDEL user:{recipientId}:unread chatId
  API->>Pusher: Trigger "messages_seen" on private-chat:{chatId}
  Pusher-->>Sender: WebSockets: Update read receipt checkmark
```

---

## Client Architecture & Optimistic State

### 1. Optimistic Message Pipeline
To guarantee perceived zero-latency communication:
1. When the user submits a message, the client generates a unique `clientRequestId` (via `nanoid`), assigns `status: "sending"`, and appends the message immediately to the local React state.
2. The UI scrolls smoothly to the latest entry and presents a visual pending indicator.
3. If the server responds successfully with HTTP 200, the temporary item is reconciled with the authoritative server payload, updating `status: "sent"`.
4. If the network or server rejects the request, the message transitions to `status: "error"`, surfacing an inline retry trigger.

### 2. Client-Side Offline Queue (`chatapp-offline-queue`)
Implemented in `src/lib/offline-message-queue.ts` using the browser's native IndexedDB:
- **Database**: `chatapp-offline-queue` (version `1`).
- **Object Store**: `messages` indexed by `chatId`.
- **Capacity**: Enforces a strict ceiling of `MAX_QUEUED_MESSAGES_PER_CHAT = 200` to prevent client storage exhaustion.
- **Recovery Workflow**: When network connectivity is restored (detected via `window.addEventListener('online')`), the client fetches pending queue records, sorts them chronologically (`createdAt`), and flushes them to `/api/message/send` sequentially.

---

## Server & Runtime Architecture

### 1. Lazy SDK Initialization via Proxies
To ensure Next.js App Router static analysis and build-time route compilation succeed in environments without production credentials, SDK instances in `src/lib/db.ts` and `src/lib/pusher.ts` are wrapped in JavaScript `Proxy` objects:

```typescript
// Example from src/lib/db.ts
export const db = new Proxy({} as Redis, {
    get(_target, property) {
        if (property === "then") return undefined
        const client = getRedis() // Instantiates Upstash Redis only upon first actual invocation
        const value = Reflect.get(client, property, client)
        return typeof value === "function" ? value.bind(client) : value
    },
})
```

### 2. Pipelined Redis Operations (`db.pipeline()`)
To eliminate the classic N+1 REST network round-trip overhead when loading dashboards, friend lists, or group directories, the application uses Upstash Redis pipelines:
- **Dashboard Bootstrapping**: User friends, unread counts, and active group documents are batched into a single HTTP request pipeline, reducing dashboard Time-To-First-Byte (TTFB) by over 70%.
- **Community Group Aggregation**: Fetching all group records within a community uses one pipeline command rather than serial iterations.

### 3. Outbox Pattern for Real-Time Reliability
If Pusher experiences transient network degradation or rate limiting during an API request:
1. The message payload is written to `chat:{chatId}:delivery:outbox` (a Redis sorted set scored by timestamp) within the same atomic Lua script that stores the message.
2. When any participant subsequently loads chat history via `GET /api/message/history`, the endpoint inspects `chat:{chatId}:delivery:outbox`, drains up to 20 pending delivery events, broadcasts them to Pusher, and removes acknowledged deliveries via `ZREM`.
3. This guarantees eventual real-time delivery even during transient WebSocket provider outages.

---

## Frontend Component Hierarchy

The application source code under `src/components/` is organized into clean functional layers:

```
src/
├── app/
│   ├── (auth)/login & signup            ── NextAuth credentials & OAuth pages
│   ├── (dashboard)/dashboard/           ── Main authenticated shell
│   │   ├── chats/[chatId]               ── Active chat conversation container
│   │   ├── communities/                 ── Communities management dashboard
│   │   └── requests/                    ── Incoming friend requests
│   └── api/                             ── 31 REST API route handlers
├── components/
│   ├── Chat/
│   │   ├── index.tsx                    ── Main chat viewport, header & message feed
│   │   ├── ChatInput.tsx                ── Auto-resizing textarea, media recorder, file picker
│   │   ├── Messages.tsx                 ── Virtualized/paginated message stream
│   │   ├── GroupFeaturesPanel.tsx       ── Polls, events, and announcements UI
│   │   ├── GroupSettingsModal.tsx       ── Administrative configuration & permissions
│   │   ├── GroupMembersManager.tsx      ── Member directory, roles, and kick/demote controls
│   │   └── PinnedMessagesBanner.tsx     ── Real-time pinned message header
│   └── dashboardLayout/
│       ├── ChatList.tsx                 ── Real-time conversation list & unread badges
│       └── CreateGroupModal.tsx         ── Multi-member group creation dialog
└── lib/
    ├── auth.ts                          ── NextAuth configuration & bcrypt verification
    ├── chat-access.ts                   ── Centralized authorization boundary check
    ├── group-atomic-commit.ts           ── Atomic Lua membership commit
    └── ratelimit.ts                     ── Sliding-window rate limiter
```

---

## Related Documentation

- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Exhaustive breakdown of keys, TTLs, and atomic Lua scripts.
- **[Real-Time Events & Pusher](06-realtime-events.md)**: WebSockets, presence channels, and channel authorization.
- **[Media & Message Lifecycle](07-media-and-message-lifecycle.md)**: Vercel Blob direct uploads and disappearing message cleanup.
- **[Authentication & Security](04-authentication-security.md)**: Security defenses, bcrypt hashing, and VAPT mitigations.
