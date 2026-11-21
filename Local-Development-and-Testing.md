# Local Development & Testing

[Documentation Home](Home.md) &bull; [Quickstart Guide](02-getting-started.md) &bull; [CI/CD & Staging Operations](CI-CD-and-Deployment.md) &bull; [API Reference](08-api-reference.md)

---

## 1. Project Directory Structure

Chat+ is organized into clean functional modules under `src/`:

```
chatplus/
├── .github/workflows/                 ── Continuous Integration, CodeQL & deployment
├── docs/                              ── Runbooks, wiki source & staging validation
├── scripts/                           ── Smoke, browser, audit & staging validation scripts
│   ├── audit-dependencies.cjs         ── Custom dependency security policy auditor
│   ├── browser-smoke.cjs              ── Headless browser interaction verification
│   ├── smoke-test.cjs                 ── HTTP API endpoint smoke suite
│   ├── staging-validation.cjs         ── 3-role authenticated staging soak runner
│   └── wait-for-server.cjs            ── Local HTTP port readiness probe
├── src/
│   ├── app/                           ── Next.js App Router
│   │   ├── (auth)/                    ── Login and registration page routes
│   │   ├── (dashboard)/               ── Main authenticated workspace shell
│   │   │   ├── dashboard/chats/[id]   ── Active chat conversation container
│   │   │   ├── dashboard/communities  ── Communities management panel
│   │   │   └── dashboard/requests     ── Friend requests inbox
│   │   └── api/                       ── 31 REST API route handlers
│   ├── common/                        ── Shared UI primitives (ThemeToggle, SignoutButton)
│   ├── components/                    ── Feature-specific React components
│   │   ├── Chat/                      ── Message list, composer, polls, events, pins
│   │   └── dashboardLayout/           ── Sidebar conversation lists and group creation modals
│   ├── helpers/                       ── Redis data retrieval and relationship helpers
│   ├── hooks/                         ── Custom React hooks (audio & video recording)
│   ├── lib/                           ── Core infrastructure and architectural logic
│   │   ├── auth.ts                    ── NextAuth configuration and bcrypt logic
│   │   ├── chat-access.ts             ── Centralized authorization helper
│   │   ├── db.ts                      ── Upstash Redis client with lazy Proxy initialization
│   │   ├── group-atomic-commit.ts     ── Atomic Lua script for group membership
│   │   ├── group-preferences.ts       ── Per-user group privacy preferences accessor
│   │   ├── group.ts                   ── Centralized admin resolution helper
│   │   ├── mediaUpload.ts             ── Vercel Blob client upload helper
│   │   ├── offline-message-queue.ts   ── Client-side IndexedDB offline queue
│   │   ├── pusher.ts                  ── Pusher Channels server/client SDK proxies
│   │   ├── ratelimit.ts               ── Atomic sliding-window rate limiter (Lua)
│   │   └── validations/               ── Zod schemas for auth, messages, and friends
│   ├── types/                         ── TypeScript ambient declarations
│   ├── instrumentation.ts             ── Next.js runtime instrumentation
│   └── middleware.ts                  ── Edge session guard middleware
├── tests/                             ── Unit, API regression, and security tests
├── .env.example                       ── Environment variable template
├── next.config.mjs                    ── Next.js configuration
├── package.json                       ── Package manifest, dependencies & scripts
└── tailwind.config.ts                 ── Tailwind CSS design tokens
```

---

## 2. Command & Script Registry

All commands are defined in `package.json` and can be executed via `yarn` (or `npm run`):

| Script | Command | Purpose |
| :--- | :--- | :--- |
| `yarn dev` | `next dev` | Launches local development server on `http://localhost:3000` |
| `yarn build` | `next build` | Compiles and packages production assets |
| `yarn start` | `next start` | Runs the compiled production server |
| `yarn lint` | `next lint` | Executes ESLint against all source files |
| `yarn typecheck` | `tsc --noEmit` | Validates TypeScript static types across the codebase |
| `yarn test` | `node --test "tests/**/*.test.cjs"` | Executes the primary unit and API regression suite |
| `yarn test:security` | `node --test tests/security-*.cjs` | Evaluates security contracts (dummy bcrypt hash, token logic) |
| `yarn test:events` | `node --test tests/event-polls-*.cjs` | Runs the interactive group polls, events, and RSVP suite |
| `yarn test:smoke` | `node scripts/smoke-test.cjs` | Runs an end-to-end HTTP smoke test against active server |
| `yarn test:browser` | `node scripts/browser-smoke.cjs` | Runs automated headless browser smoke checks |
| `yarn audit:security` | `node scripts/audit-dependencies.cjs` | Audits dependencies against the security policy |
| `yarn test:redis` | Integration suite | Real-Redis integration tests using Lua scripts (Requires disposable Redis) |
| `yarn test:all` | Comprehensive suite | Runs test, test:redis, typecheck, lint, build, and audit:security |

---

## 3. Testing Architecture

### 1. Fast In-Memory Unit & Regression Suite (`yarn test`)
- Built on Node.js native test runner (`node --test`).
- Tests cover API route handlers, Zod schema validation, authorization guards, and error cases using lightweight in-memory storage mocks.
- Runs in seconds without requiring network connectivity or external databases.

### 2. Security & Source Regression Suite (`yarn test:security`)
- Validates that essential security contracts remain intact:
  - Confirms the presence and utilization of the constant-time dummy bcrypt hash.
  - Verifies that `password` fields are never exposed in user responses.
  - Confirms that SVG, HTML, and XHTML uploads are rejected.
  - Asserts that rate limiters are wired into mutation handlers.

### 3. Real-Redis Integration Tests (`yarn test:redis`)
Tests the actual execution of Lua scripts (`tests/redis-lua.integration.test.cjs` and `tests/redis-message-scripts.integration.test.cjs`) against an active Redis server:

```bash
# Launch a temporary local Redis container
docker run --rm -d -p 6379:6379 --name redis-test redis:7-alpine

# Execute the integration tests against the container
REDIS_HOST="127.0.0.1" REDIS_PORT="6379" REDIS_INTEGRATION_ALLOW_FLUSHDB="1" yarn test:redis

# Teardown the container
docker stop redis-test
```

> [!CAUTION]
> The integration tests execute `FLUSHDB` to ensure state isolation between test cases. **Never** set `REDIS_INTEGRATION_ALLOW_FLUSHDB="1"` against a staging, shared, or production Redis instance.

---

## 4. Local Development Tips & Debugging

1. **Lazy SDK Proxies**: The Redis and Pusher SDK clients are instantiated lazily via Proxies. Missing credentials will not block `yarn build` or `yarn typecheck`, but will throw when database or WebSocket operations are executed.
2. **Inspect Upstash REST Traffic**: Use `console.log` inside `fetchRedis` in `src/helpers/redis.ts` to inspect raw REST command payloads dispatched to Upstash.
3. **Pusher Debugging**: Enable client-side Pusher logging in your browser console by running:
   ```javascript
   Pusher.logToConsole = true
   ```

---

## Related Documentation

- **[Quickstart Guide](02-getting-started.md)**: Initial environment setup.
- **[CI/CD & Staging Operations](CI-CD-and-Deployment.md)**: Automated CI checks and staging soak validation.
- **[API Reference](08-api-reference.md)**: Full API route contracts.
