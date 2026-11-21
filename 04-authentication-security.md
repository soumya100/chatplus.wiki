# Authentication & Security

[Documentation Home](Home.md) &bull; [System Architecture](03-architecture.md) &bull; [Redis Data Architecture](Redis-Data-Architecture.md) &bull; [API Reference](08-api-reference.md)

---

## Security Philosophy

Chat+ is built with an enterprise defense-in-depth posture. Security controls are implemented directly at the code and database layers, ensuring that serverless APIs remain secure regardless of client behavior.

```mermaid
flowchart TD
    subgraph Ingress["Edge & Transport"]
        HTTPS["TLS / HTTPS Encryption"]
        MW["Next.js Edge Middleware (Route Guard)"]
        RateLimit["Sliding-Window Rate Limiter (Redis Lua)"]
    end

    subgraph AuthLayer["Authentication & Identity"]
        Bcrypt["bcryptjs (Work Factor 12)"]
        DummyHash["Constant-Time Dummy Hash (Anti-Timing)"]
        JWT["JWT Sessions + Live Redis User Validation"]
        OAuth["Optional Google OAuth 2.0"]
    end

    subgraph ACL["Access Control & Authorization"]
        ChatAccess["hasCurrentChatAccess (Friend & Member ACL)"]
        AdminResolution["resolveAdminIds (Admin Roster deriving)"]
        MIMEFilter["Strict MIME Whitelist (Anti-XSS SVG rejection)"]
    end

    subgraph Authoritative["Data Integrity"]
        RedisAtomic["Atomic Lua Transactions (CAS Commits)"]
    end

    HTTPS --> MW --> RateLimit
    RateLimit --> AuthLayer
    AuthLayer --> ACL
    ACL --> RedisAtomic
```

---

## 1. Authentication Architecture (`src/lib/auth.ts`)

Authentication is orchestrated via NextAuth.js (`v4.24.6`) utilizing the JSON Web Token (JWT) strategy paired with the `@next-auth/upstash-redis-adapter`.

### Credentials Authentication & VAPT Mitigations

```mermaid
sequenceDiagram
    autonumber
    actor User as User Browser
    participant API as NextAuth Credentials Provider
    participant Redis as Upstash Redis
    participant Bcrypt as bcryptjs Engine

    User->>API: POST credentials { email, password }
    API->>API: Sanitize & validate email regex, check password length <= 72
    API->>Redis: GET user:email:{normalizedEmail}
    
    alt User Found
        Redis-->>API: Returns userId
        API->>Redis: GET user:{userId}
        Redis-->>API: Returns user JSON
        API->>Bcrypt: bcrypt.compare(password, user.password)
    else User Not Found
        Redis-->>API: Returns null
        API->>Bcrypt: bcrypt.compare(password, DUMMY_BCRYPT_HASH)
    end

    alt Password Matches
        API-->>User: Issue signed JWT Session Cookie
    else Authentication Fails
        API-->>User: HTTP 401: "Invalid email or password"
    end
```

#### A. Timing Attack Mitigation
In standard authentication workflows, database queries that terminate early when an email does not exist execute significantly faster (~1–5ms) than requests that compute a cryptographic bcrypt hash (~100–300ms). Attackers exploit this delta to enumerate valid user accounts.

To neutralize this vector, Chat+ enforces a constant-time dummy hash comparison:
```typescript
// Constant-time dummy hash used to neutralize timing discrepancies
const DUMMY_BCRYPT_HASH = "$2a$12$e80yq7yvN6Z8aC0x6mE7b.z6d5O/81s4Wz7rB5Z3f6T7U2e1q0n8."

if (!userId || !rawUser || !dbUser.password) {
    // Neutralize timing attack: execute dummy hash comparison
    await bcrypt.compare(password, DUMMY_BCRYPT_HASH)
    throw new Error("Invalid email or password")
}
```

#### B. Account Enumeration Prevention
Error messages across the entire authentication lifecycle return generic, sanitized responses (`"Invalid email or password"`), preventing attackers from inferring whether a specific email is registered.

#### C. Bcrypt DoS Protection
The `bcrypt` hashing algorithm processes passwords up to 72 bytes; exceedingly long payloads consume heavy CPU cycles. The login validator strictly enforces `password.length <= 72`, preventing CPU-exhaustion denial-of-service attacks.

#### D. Google OAuth Provider
Google OAuth is dynamically registered only when both `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are configured. If a user whose account was created via Google OAuth attempts credentials sign-in without a local password, the dummy hash is executed before returning a structured guidance error.

---

## 2. Session Management & Re-Validation

Standard JWT tokens remain valid until their cryptographic expiration time, even if the underlying user account is banned or deleted. Chat+ defeats this vulnerability inside the `jwt` callback:

```typescript
// src/lib/auth.ts - Authoritative re-validation on every JWT token refresh
if (!token?.id || typeof token.id !== "string") {
    return { ...token, id: "", exp: 0 }
}

const dbUserResult = (await fetchRedis("get", `user:${token.id}`)) as string | User | null

// If the account was deleted in Redis, immediately expire the session
if (!dbUserResult) {
    return { ...token, id: "", exp: 0 }
}
```

### Open Redirect Defense
The NextAuth `redirect` callback strictly verifies callback targets to prevent external open redirect exploits:
- Relative URLs (`url.startsWith("/") && !url.startsWith("//")`) are permitted.
- Absolute URLs must match the application's trusted origin (`new URL(url).origin === new URL(baseUrl).origin`).
- Any unrecognized external origin falls back safely to `${baseUrl}/dashboard`.

---

## 3. Server-Side Authorization Boundary

Edge Middleware (`src/middleware.ts`) protects dashboard page navigation by redirecting unauthenticated requests. However, **Middleware is never treated as the API security boundary**. Every API handler independently executes server-side session checks and resource authorization.

### Centralized Chat Access Guard (`src/lib/chat-access.ts`)

```typescript
export async function hasCurrentChatAccess(
    db: ChatAccessRedis,
    chatId: string,
    userId: string
): Promise<boolean> {
    if (!userId || !chatId || chatId.length > 256) return false
    
    // Group conversation check
    if (chatId.startsWith("group--")) {
        const groupId = chatId.slice("group--".length)
        return Boolean(groupId) && Number(await db.sismember(`group:${groupId}:members`, userId)) === 1
    }
    
    // 1-on-1 direct message check: participant + mutual friendship
    const ids = chatId.split("--")
    if (ids.length !== 2 || !ids[0] || !ids[1] || !ids.includes(userId)) return false
    const friendId = ids[0] === userId ? ids[1] : ids[0]
    return Number(await db.sismember(`user:${userId}:friends`, friendId)) === 1
}
```

### Administrative Role Resolution (`src/lib/group.ts`)
Group administrative rights are resolved through `resolveAdminIds(group)`:
```typescript
export function resolveAdminIds(group: { adminIds?: string[] | null; creatorId: string }): string[] {
    return group.adminIds?.length ? group.adminIds : [group.creatorId]
}
```
This guarantees that even legacy groups without an explicit `adminIds` roster cannot have their administrative privileges bypassed or orphaned.

---

## 4. Sliding-Window Rate Limiting (`src/lib/ratelimit.ts`)

Chat+ implements an atomic sliding-window rate limiter powered by a single Redis Lua script (`sliding-window-rate-limit-v1`). Unlike leaky-bucket or fixed-window limiters, the sliding window prevents burst attacks at window boundaries.

```mermaid
flowchart LR
    Req["Incoming Request"] --> Script["Redis Lua: sliding-window-rate-limit-v1"]
    Script --> Trim["ZREMRANGEBYSCORE: Remove events older than now - windowMs"]
    Trim --> Add["ZADD: Insert current timestamp with unique nanoid"]
    Add --> Count["ZCARD: Count remaining entries"]
    Count --> Expire["EXPIRE: Set TTL to 2 * windowSeconds"]
    Expire --> Decision{"Count <= Limit?"}
    Decision -->|Yes| Allow["HTTP 200: Allowed"]
    Decision -->|No| Block["HTTP 429: Too Many Requests (Retry-After)"]
```

### Rate Limiting Policies

| Endpoint | Identifier | Limit | Window | Purpose |
| :--- | :--- | :---: | :---: | :--- |
| `POST /api/auth/register` | Client IP address | 5 | 60 sec | Prevents mass account creation & brute force registration |
| `POST /api/message/send` | Authenticated `userId` | 10 | 10 sec | Prevents chat flooding and spam attacks |
| `POST /api/friends/add` | Authenticated `userId` | 5 | 60 sec | Prevents mass unsolicited friend requests |
| `GET /api/message/search` | Authenticated `userId` | 30 | 60 sec | Prevents Redis computational exhaustion from search queries |
| `POST /api/upload` | Authenticated `userId` | 10 | 3600 sec | Throttles Vercel Blob client upload token generation |

---

## 5. Media & File Upload Security (`src/app/api/upload/route.ts`)

File uploads bypass serverless memory bottlenecks by uploading directly from the client to Vercel Blob storage. Security is enforced through pre-upload token authorization and MIME verification:

1. **Session Enforcement**: `onBeforeGenerateToken` requires an active NextAuth session.
2. **Quota Throttling**: Limited to 10 token generations per hour per user.
3. **Strict Size Restriction**: Hard ceiling of 30 MiB (`MAX_UPLOAD_SIZE = 30 * 1024 * 1024`).
4. **Strict MIME Whitelist & SVG Rejection**:
   SVG files can carry executable `<script>` tags, causing stored Cross-Site Scripting (XSS) when rendered inline. The server rejects SVG, HTML, and XHTML documents unconditionally:
   ```typescript
   const FORBIDDEN_CONTENT_TYPES = new Set([
       "image/svg+xml",
       "text/html",
       "application/xhtml+xml"
   ])
   ```
5. **Orphan Media Tracking**: Upon token issuance, upload URLs are indexed in `media:orphans`. If an upload is attached to a message, it is removed from this set. Abandoned uploads are automatically purged by scheduled maintenance cron after 7 days.

---

## 6. Secret Management

Secrets are strictly segregated between server-only variables and browser-visible constants:

| Secret | Classification | Exposure Boundary |
| :--- | :--- | :--- |
| `NEXTAUTH_SECRET` | Server Secret | Next.js serverless functions only |
| `UPSTASH_REDIS_REST_TOKEN` | Server Secret | Next.js serverless functions only |
| `PUSHER_APP_SECRET` | Server Secret | Next.js serverless functions only |
| `BLOB_READ_WRITE_TOKEN` | Server Secret | Next.js serverless functions only |
| `CRON_SECRET` | Server Secret | Next.js serverless functions & CI/CD scheduler |
| `GOOGLE_CLIENT_SECRET` | Server Secret | Next.js serverless functions only |
| `NEXT_PUBLIC_PUSHER_APP_KEY` | Public Constant | Client-side bundle (Pusher connection) |
| `NEXT_PUBLIC_PUSHER_APP_CLUSTER` | Public Constant | Client-side bundle (Pusher datacenter) |

---

## 7. CI/CD Security Scanning & Compliance

The repository integrates automated security testing across GitHub Actions:

- **CodeQL (`codeql.yml`)**: Continuous semantic static analysis scanning for JavaScript/TypeScript vulnerabilities (CWE, OWASP Top 10, injection flaws).
- **Gitleaks (`security.yml`)**: Full git history secret scanning pinned to immutable Docker digest (`ghcr.io/gitleaks/gitleaks@sha256:...`), blocking accidental credential leaks.
- **Dependency Review Action (`security.yml`)**: Evaluates every PR's lockfile changes, failing automatically if any dependency with high or critical severity is introduced.
- **OWASP ZAP Integration**: Automated dynamic application security testing (DAST) baseline scans executed during build verification via `scripts/validate-zap-report.cjs`.
- **Security Regression Suite (`yarn test:security`)**: Continuous automated checks enforcing security contracts, dummy hash presence, and token validation.

---

## Related Documentation

- **[System Architecture](03-architecture.md)**: Architectural data flow and request lifecycles.
- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Lua scripts and rate-limiting data models.
- **[API Reference](08-api-reference.md)**: Complete authentication and authorization requirements per route.
- **[CI/CD & Staging Operations](CI-CD-and-Deployment.md)**: Details on automated security scanning pipelines.
