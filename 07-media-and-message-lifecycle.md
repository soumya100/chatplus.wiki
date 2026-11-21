# Media Storage & Message Lifecycle

[Documentation Home](Home.md) &bull; [System Architecture](03-architecture.md) &bull; [Redis Data Architecture](Redis-Data-Architecture.md) &bull; [API Reference](08-api-reference.md)

---

## 1. Direct-to-Cloud Media Upload Architecture

Chat+ handles file attachments (images, video notes, audio recordings, documents, and archives) through **Vercel Blob** storage. Rather than streaming heavy file binaries through Next.js serverless API routes, the platform uses a client-side direct upload protocol.

```mermaid
sequenceDiagram
    autonumber
    actor User as Client Browser
    participant API as Next.js API (/api/upload)
    participant Blob as Vercel Blob Storage
    participant Redis as Upstash Redis

    User->>API: 1. Request Upload Token (filename, MIME, size)
    API->>API: Verify NextAuth session & rate limit (10 / hr)
    API->>API: Audit MIME allow-list & reject SVG/HTML
    API-->>User: 2. Return signed client upload token

    User->>Blob: 3. Direct upload binary payload (up to 30 MiB)
    Blob-->>User: 4. Upload complete -> Returns public Blob URL

    User->>API: 5. Report upload completion (blob.upload-completed)
    API->>Redis: ZADD media:orphans (timestamp, blobUrl)
    API-->>User: 200 OK
```

### Media Security Constraints (`src/app/api/upload/route.ts`)
- **Strict Size Ceiling**: Enforces a 30 MiB hard maximum (`MAX_UPLOAD_SIZE = 30 * 1024 * 1024`).
- **MIME Whitelist**:
  - **Images**: `image/png`, `image/jpeg`, `image/gif`, `image/webp`.
  - **Audio/Video**: `video/*`, `audio/*`.
  - **Documents**: `application/pdf`, `application/msword`, `application/vnd.openxmlformats-officedocument.wordprocessingml.document`, `text/plain`, `application/zip`, `application/x-zip-compressed`.
- **Scriptable SVG & HTML Rejection**: SVG images can embed malicious JavaScript (`<script>` or `onload` handlers), resulting in stored Cross-Site Scripting (XSS) when rendered inline. The server rejects `image/svg+xml`, `text/html`, and `application/xhtml+xml` unconditionally.
- **Hostname Ownership Check**: Verified using `isOwnedVercelBlobUrl`, confirming the URL belongs exclusively to the trusted `*.public.blob.vercel-storage.com` domain.

---

## 2. Orphan Media Tracking & Lifecycle

When a user selects or records media, the file is uploaded immediately so preview thumbnails appear with zero perceived lag. However, if the user navigates away or abandons the composer without sending the message, the uploaded blob becomes an orphan.

```mermaid
flowchart TD
  Upload["File Uploaded to Vercel Blob"] --> AddOrphan["ZADD media:orphans (score: Date.now())"]
  
  AddOrphan --> Choice{"User Action"}
  Choice -->|"Sends Message"| SendMsg["POST /api/message/send (Atomic Lua)"]
  Choice -->|"Abandons Composer"| Abandon["Abandoned in media:orphans"]

  SendMsg --> DelOrphan["Atomic ZREM media:orphans blobUrl (Claimed!)"]
  
  Abandon --> CronJob["Daily Cron: GET /api/maintenance/media-cleanup"]
  CronJob --> AgeCheck{"Age > 7 Days?"}
  AgeCheck -->|Yes| DeleteBlob["@vercel/blob del(url) & ZREM media:orphans"]
  AgeCheck -->|No| Retain["Retain for Grace Period"]
```

1. **Staging**: Completed uploads are added to `media:orphans`.
2. **Claiming**: When the message is sent (`POST /api/message/send`), the atomic Redis Lua script `chat-message-idempotency-v1` executes `redis.call("ZREM", KEYS[6], ARGV[8])`, removing the media URL from `media:orphans` in the exact transaction that persists the message.
3. **Automated Pruning**: Unclaimed uploads older than 7 days (`ORPHAN_GRACE_MS = 7 * 24 * 60 * 60 * 1000`) are purged by `/api/maintenance/media-cleanup`.

---

## 3. Soft Deletion & Media Deletion Queue

When a user deletes a message via `POST /api/message/delete`:
- The message is soft-deleted to maintain timeline consistency. The text is replaced with `"This message was deleted"`, `isDeleted` is set to `true`, and `mediaUrl` is cleared.
- If the message contained a Vercel Blob attachment, the URL is enqueued into `media:cleanup` (a Redis sorted set scored by timestamp).
- The daily maintenance cron (`/api/maintenance/media-cleanup`) drains `media:cleanup` in batches of 50, deleting the cloud objects via `@vercel/blob del()` and removing acknowledged entries.

---

## 4. Disappearing Messages Lifecycle (`GET /api/cron/cleanup-expired-messages`)

Groups can enforce auto-expiration of messages via the `disappearingMessagesSeconds` setting.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Group Admin
    participant SendAPI as /api/message/send
    participant Redis as Redis (chat:expiring)
    participant Cron as /api/cron/cleanup-expired-messages
    participant Blob as Vercel Blob Storage

    Admin->>SendAPI: Send message in group with disappearing messages
    SendAPI->>SendAPI: Compute expiresAt = now + disappearingSeconds * 1000
    SendAPI->>Redis: ZADD chat:expiring (expiresAt, { chatKey, messageId, raw })
    SendAPI->>Redis: ZADD chat:group--{groupId}:messages (timestamp, message)

    Note over Cron,Redis: Scheduled Cron Execution (Requires CRON_SECRET)
    Cron->>Redis: ZRANGEBYSCORE chat:expiring -inf now (batch of 100)
    loop Each Expired Message
        Cron->>Blob: Delete attached Vercel Blob (if present)
        Cron->>Redis: ZREM chat:{chatId}:messages message
        Cron->>Redis: ZREM chat:expiring indexRecord
    end
    Cron-->>Cron: Returns { inspected, deleted, blobFailures }
```

### Expiry Cleanup Invariants
1. **Bearer Authentication**: Requires `Authorization: Bearer <CRON_SECRET>`. Missing or invalid tokens return HTTP 401.
2. **Bounded Batch Execution**: Processes up to 20 batches of 100 expired records per execution, ensuring serverless execution timeouts are never exceeded even during heavy backlogs.
3. **Reconciliation on Message Mutation**: If a message was edited or received reactions, its serialized representation in Redis changes. The cleanup worker reconciles entries by stable `message.id`. If `expiresAt` is still in the future, it re-indexes the record; if expired, it deletes the current version.
4. **Resilient Blob Error Handling**: If Vercel Blob deletion fails due to an external network error, the message is retained in the index for retry on the next cron execution, and the endpoint returns HTTP 503 to signal an incomplete job.

---

## 5. Maintenance & Cron Configuration

To run cleanup operations automatically in production, configure Vercel Cron or an external scheduler:

```json
// vercel.json
{
  "crons": [
    {
      "path": "/api/cron/cleanup-expired-messages",
      "schedule": "0 * * * *"
    },
    {
      "path": "/api/maintenance/media-cleanup",
      "schedule": "0 3 * * *"
    }
  ]
}
```

> [!IMPORTANT]
> Ensure `CRON_SECRET` is set in your Vercel Environment Variables. When invoking cleanup endpoints manually or via GitHub Actions, supply the bearer token:
> ```bash
> curl -X GET https://your-domain.com/api/cron/cleanup-expired-messages \
>   -H "Authorization: Bearer $CRON_SECRET"
> ```

---

## Related Documentation

- **[System Architecture](03-architecture.md)**: Overall storage and API processing flows.
- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Redis sorted sets for expiring messages and media queues.
- **[Operations & Troubleshooting](09-operations-troubleshooting.md)**: Monitoring queue sizes and diagnosing cleanup failures.
- **[API Reference](08-api-reference.md)**: Full endpoint contracts for upload and cleanup routes.
