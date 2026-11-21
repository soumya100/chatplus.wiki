# Operations & Troubleshooting

[Documentation Home](Home.md) &bull; [System Architecture](03-architecture.md) &bull; [CI/CD & Staging Operations](CI-CD-and-Deployment.md) &bull; [API Reference](08-api-reference.md)

---

## 1. Production Deployment Checklist

Before releasing Chat+ to staging or production, execute this verification runbook:

```mermaid
flowchart TD
  CheckCode["1. Code & Quality Gates\n(typecheck, lint, test, audit)"] --> CheckEnv["2. Production Secrets\n(Vercel Environment Variables)"]
  CheckEnv --> CheckData["3. Storage Isolation\n(Dedicated Redis & Blob Store)"]
  CheckData --> CheckRealtime["4. Pusher Fabric\n(Matched Key, Secret & Cluster)"]
  CheckRealtime --> CheckCron["5. Automated Maintenance\n(CRON_SECRET & vercel.json)"]
  CheckCron --> ProbeHealth["6. Verification Probe\n(GET /api/health/redis)"]
```

### Pre-Deployment Verification
- [ ] **Node.js Runtime**: Ensure runtime is Node 20 or newer (`>= 20.0.0`).
- [ ] **Cryptographic Secrets**: Generate a dedicated `NEXTAUTH_SECRET` (`openssl rand -base64 32`).
- [ ] **Canonical URL**: Set `NEXTAUTH_URL` to your production domain (e.g., `https://chatplus.example.com`).
- [ ] **OAuth Callbacks**: If Google OAuth is enabled, configure the authorized redirect URI in Google Cloud Console: `https://chatplus.example.com/api/auth/callback/google`.
- [ ] **Upstash Redis**: Provision an isolated production database. Never share credentials with staging or local test environments.
- [ ] **Pusher Channels**: Verify cluster setting (e.g., `ap2`) matches between `PUSHER_APP_CLUSTER` and `NEXT_PUBLIC_PUSHER_APP_CLUSTER`.
- [ ] **Vercel Blob**: Connect a Blob store and set `BLOB_READ_WRITE_TOKEN`.
- [ ] **Scheduled Crons**: Configure `CRON_SECRET` and confirm crons are defined in `vercel.json`.
- [ ] **Automated CI Checks**: All GitHub Actions workflows pass (`yarn typecheck`, `yarn lint`, `yarn test`, `yarn test:security`, `yarn build`, `yarn audit:security`).

---

## 2. Health Monitoring & Observability (`GET /api/health/redis`)

Chat+ includes an authenticated operational readiness probe at `/api/health/redis`. It evaluates datastore responsiveness and monitors background queue backlogs without exposing user data or keys.

### Invoking the Health Probe
```bash
curl -s -X GET https://your-domain.com/api/health/redis \
  -H "Authorization: Bearer $CRON_SECRET"
```

### Healthy Response (`200 OK`)
```json
{
  "status": "ok",
  "redis": "reachable",
  "queues": {
    "expiry": 0,
    "mediaCleanup": 0,
    "mediaOrphans": 14
  },
  "totalPending": 14,
  "checkedAt": 1700000000000
}
```

### Degraded or Unavailable Response (`503 Service Unavailable`)
```json
{
  "status": "unavailable",
  "redis": "unreachable",
  "checkedAt": 1700000000000
}
```

### Key Health Metrics to Monitor
- **`redis: "reachable"`**: Validates that Redis commands (`PING`) succeed within timeout limits.
- **`queues.expiry`**: Count of messages waiting for expiration processing. Sustained growth indicates that `/api/cron/cleanup-expired-messages` is failing or unscheduled.
- **`queues.mediaCleanup`**: Count of deleted message attachments pending cloud purge.
- **`queues.mediaOrphans`**: Abandoned composer uploads waiting for the 7-day grace period to expire.

---

## 3. Diagnostic & Troubleshooting Runbooks

### Runbook A: NextAuth Sign-In & Authentication Failures
* **Symptom**: User receives `"Invalid email or password"` or sign-in loops back to `/login`.
* **Diagnostic Steps**:
  1. Check browser console and server logs. If `NEXTAUTH_SECRET` is missing, NextAuth fails silently or throws a JWT verification exception.
  2. If using Google OAuth, confirm that both `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are configured. If either is missing, the Google provider is omitted.
  3. Verify the redirect URI configured in Google Cloud Console matches `https://<YOUR_DOMAIN>/api/auth/callback/google`.
  4. Ensure client and server clocks are synchronized (NTP drift can cause premature JWT expiration).

### Runbook B: Redis Connection & Timeout Errors
* **Symptom**: API routes return HTTP 500 or `Upstash Redis is not configured`.
* **Diagnostic Steps**:
  1. Verify `UPSTASH_REDIS_REST_URL` begins with `https://` and `UPSTASH_REDIS_REST_TOKEN` contains no extraneous whitespace.
  2. Because the Redis SDK client is initialized lazily via a JavaScript Proxy, syntax errors in credentials will only surface when a database command is first executed.
  3. Check the Upstash Console for active connection limits, daily request quotas, or latency spikes.

### Runbook C: Real-Time Event Drops & WebSocket Issues
* **Symptom**: Messages appear only after page refresh; live typing indicators or toasts do not trigger.
* **Diagnostic Steps**:
  1. Inspect browser network traffic for failed requests to `/api/pusher/auth`. If it returns HTTP 403, verify that the session is active and the user belongs to the conversation.
  2. Verify that `NEXT_PUBLIC_PUSHER_APP_KEY` and `NEXT_PUBLIC_PUSHER_APP_CLUSTER` are exposed to the client bundle.
  3. Check the Pusher Dashboard debug console to observe connection states and subscription attempts.
  4. Check the Outbox: If Pusher was temporarily down, messages are safely queued in `chat:{chatId}:delivery:outbox` and will automatically flush on the next history fetch.

### Runbook D: Media Upload Errors
* **Symptom**: File upload fails with `This file format is not allowed` or `Upload rate limited`.
* **Diagnostic Steps**:
  1. Confirm the file format is allowed. Browser-executable document formats (`SVG`, `HTML`, `XHTML`) are explicitly forbidden for security reasons.
  2. Check file size: Attachments must not exceed 30 MiB.
  3. Check user quota: Users are limited to 10 upload token requests per hour (`ratelimit:{userId}:blob_upload`).
  4. Verify that `BLOB_READ_WRITE_TOKEN` is active in Vercel Storage.

### Runbook E: Expired Messages Remaining Visible
* **Symptom**: Self-destructing messages remain visible after their expiration interval has elapsed.
* **Diagnostic Steps**:
  1. Verify that `GET /api/cron/cleanup-expired-messages` is triggered periodically by a cron scheduler with `Authorization: Bearer <CRON_SECRET>`.
  2. Check the endpoint response: If `blobFailures > 0`, the endpoint returns HTTP 503 and retains affected messages in the index to guarantee that attachments are deleted before removing the database entry.
  3. Ensure `chat:expiring` sorted set exists in Redis.

---

## 4. Incident Response & Secret Rotation Procedure

If an application secret is compromised, follow this rotation protocol immediately:

```mermaid
flowchart TD
    Revoke["1. Revoke / Rotate at Provider\n(Upstash, Pusher, Vercel, Google)"] --> UpdateVercel["2. Update Vercel Environment Variables\n(Preview & Production)"]
    UpdateVercel --> Redeploy["3. Trigger Production Redeploy\n(Purge stale serverless lambdas)"]
    Redeploy --> AuditLogs["4. Audit Datastore & Provider Logs\n(Inspect unauthorized commands)"]
    AuditLogs --> Probe["5. Validate Service Health\n(GET /api/health/redis)"]
```

### Detailed Rotation Guidelines
1. **`NEXTAUTH_SECRET` Rotation**:
   - Rotating this secret immediately invalidates all active user sessions. Users will be prompted to re-authenticate on their next request. No database records are corrupted.
2. **`UPSTASH_REDIS_REST_TOKEN` Rotation**:
   - Generate a secondary token in Upstash Console, update `UPSTASH_REDIS_REST_TOKEN` in Vercel, redeploy, and delete the compromised token.
3. **`PUSHER_APP_SECRET` Rotation**:
   - Reset secret in Pusher Dashboard, update Vercel, and redeploy. Active WebSocket connections will re-authenticate against `/api/pusher/auth`.
4. **`BLOB_READ_WRITE_TOKEN` Rotation**:
   - Rotate token in Vercel Storage settings and redeploy.
5. **`CRON_SECRET` Rotation**:
   - Update `CRON_SECRET` in both Vercel and your external scheduler (GitHub Actions or cron monitoring service).

---

## 5. Log Sanitization & Privacy Policy

Chat+ enforces strict logging hygiene to ensure no personal identifiable information (PII) or sensitive tokens leak into server logs:

- **Forbidden in Logs**: Passwords, bcrypt hashes, JWT session cookies, Authorization headers, private message text, and uploaded file contents.
- **Sanitized Member Rosters**: Route handlers (such as `src/app/api/group/[groupId]/members/route.ts`) log degraded counts only (e.g., `Group member directory degraded: 2 profile records unreadable`), never user IDs or names.
- **Safe Error Reporting**: In production, raw database and Redis error instances are captured internally; API responses return generic error codes (`MEMBERS_READ_FAILED`, `Unable to update group feature`).

---

## Related Documentation

- **[System Architecture](03-architecture.md)**: Architectural components and dependencies.
- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Datastore schemas and key structures.
- **[API Reference](08-api-reference.md)**: Endpoint specifications for health and maintenance routes.
- **[CI/CD & Staging Operations](CI-CD-and-Deployment.md)**: Automated testing and staging verification procedures.
