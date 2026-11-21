# CI/CD Pipeline & Staging Operations

[Documentation Home](Home.md) &bull; [System Architecture](03-architecture.md) &bull; [Operations & Troubleshooting](09-operations-troubleshooting.md) &bull; [Local Development & Testing](Local-Development-and-Testing.md)

---

## 1. Continuous Integration Architecture (`chatapp-ci.yml`)

Chat+ enforces rigorous quality and security gates on every Pull Request and commit to `main`. Every code change is verified across Node 22 and Node 24 on `ubuntu-latest`.

```mermaid
flowchart TD
  subgraph StaticGates["Phase 1: Static Analysis & Unit Suite"]
    A["Install Dependencies (Yarn Classic 1.22.22)"] --> B["Event & Polls Suite (yarn test:events)"]
    B --> C["Unit & API Regression (yarn test)"]
    C --> D["Security Contracts (yarn test:security)"]
    D --> E["Typecheck (yarn typecheck)"]
    E --> F["ESLint (yarn lint)"]
  end

  subgraph IntegrationGates["Phase 2: Real-Service & Build Verification"]
    F --> G["Redis Lua Integration (Real Redis Docker Container)"]
    G --> H["Production Build (yarn build)"]
    H --> I["HTTP Smoke Suite (yarn test:smoke)"]
    I --> J["Browser Smoke Suite (yarn test:browser)"]
  end

  subgraph SecurityGates["Phase 3: Security & Supply Chain"]
    J --> K["OWASP ZAP Dynamic VAPT Scan"]
    K --> L["Dependency Security Audit (yarn audit:security)"]
    L --> M["Gate Passed (Ready for Merge)"]
  end
```

### CI Pipeline Steps in Detail

1. **Matrix Execution**: Evaluates code across Node 22 and Node 24 to guarantee future Node.js LTS compatibility.
2. **Deterministic Installation**: Utilizes `corepack prepare yarn@1.22.22 --activate` and `yarn install --frozen-lockfile --non-interactive`.
3. **Containerized Redis Integration**: Spins up an ephemeral `redis:alpine` service container and executes `yarn test:redis` to validate atomic Lua scripts against a real Redis engine.
4. **End-to-End Smoke Tests**:
   - Compiles production assets via `yarn build`.
   - Boots the local Next.js server.
   - Probes live HTTP endpoints (`scripts/smoke-test.cjs`).
   - Executes headless browser interactions (`scripts/browser-smoke.cjs`).
5. **DAST & Dependency Policy**: Runs automated OWASP ZAP dynamic baseline scans (`scripts/validate-zap-report.cjs`) and checks locked dependencies against the vulnerability policy.

---

## 2. Supply Chain & Code Security Workflows

In addition to the primary CI pipeline, dedicated security workflows run asynchronously:

```mermaid
flowchart LR
    Commit["Commit / Pull Request"] --> SecWorkflow["Dependency and Secret Security (security.yml)"]
    Commit --> CodeQLWorkflow["CodeQL Security Analysis (codeql.yml)"]

    SecWorkflow --> DepReview["Dependency Review Action\n(Blocks High/Critical CVEs)"]
    SecWorkflow --> Gitleaks["Gitleaks Secret Scanner\n(Digest-Pinned ghcr.io/gitleaks)"]
    
    CodeQLWorkflow --> CodeQL["GitHub CodeQL Semantic Analysis\n(JavaScript / TypeScript)"]
```

### 1. Secret Scanning with Gitleaks (`security.yml`)
Scans full git commit history (`fetch-depth: 0`) for exposed API tokens, private keys, or passwords. The action is pinned to an immutable Docker container digest:
```yaml
ghcr.io/gitleaks/gitleaks@sha256:c00b6bd0aeb3071cbcb79009cb16a60dd9e0a7c60e2be9ab65d25e6bc8abbb7f
```

### 2. Dependency Review Action (`security.yml`)
Evaluates package manifest and lockfile changes on pull requests, automatically failing the build if a dependency with a `high` or `critical` severity advisory is introduced.

### 3. Semantic CodeQL Analysis (`codeql.yml`)
Executes GitHub's semantic analysis engine against the JavaScript and TypeScript codebase to identify potential injection, path traversal, or prototype pollution vulnerabilities.

---

## 3. Authenticated Staging Soak Validation

To validate authenticated role boundaries and server stability under traffic without risking production data, the repository includes a manual staging soak workflow (`.github/workflows/authenticated-staging-validation.yml`).

```mermaid
sequenceDiagram
    autonumber
    actor Engineer as DevOps Engineer
    participant GH as GitHub Actions
    participant Staging as Dedicated Staging Environment
    participant Redis as Staging Upstash Redis

    Engineer->>GH: Trigger "Authenticated Staging Validation" (type: "staging-only")
    GH->>Staging: 1. Sign in 3 dedicated accounts (Admin, Member, Outsider)
    GH->>Staging: 2. Validate role ACLs (Admin vs Member vs Outsider rejection)
    GH->>Staging: 3. Send message & verify idempotent retry (same requestId)
    GH->>Staging: 4. Verify message visibility to Admin & Member; Outsider denied
    GH->>Staging: 5. Execute 3-account concurrent read soak (30-600s)
    GH->>Staging: 6. Test session invalidation after signout
    GH-->>Engineer: Reports latency metrics (p50, p95, max) & test assertions
```

### Three Dedicated Test Personas
The staging runbook configures three isolated test accounts:
1. **Admin**: Creator and administrator of a disposable test group.
2. **Member**: Ordinary member of the test group (lacks admin privileges).
3. **Outsider**: Authenticated user with no membership in the test group.

### Verification Matrix
- Confirms that outsiders receive HTTP 403 when requesting group history or group features.
- Asserts that members cannot execute admin-only actions (such as group settings updates or admin-only polls).
- Validates message persistence, idempotency, and recipient unread badge increments.
- Executes a concurrent multi-threaded read soak (default: 180 seconds) reporting p50, p95, and max latency.

---

## 4. Production Health Monitoring (`production-health-monitor.yml`)

The repository includes an automated production health monitor workflow that runs on a recurring schedule:
- Invokes `GET /api/health/redis` supplying the `CRON_SECRET` bearer token.
- Validates that Redis latency remains nominal and that queue backlogs (`chat:expiring`, `media:cleanup`, `media:orphans`) remain bounded.
- Triggers operational alerts if the probe returns HTTP 503 or `status: "degraded"`.

---

## Related Documentation

- **[Operations & Troubleshooting](09-operations-troubleshooting.md)**: Production deployment checklists and incident runbooks.
- **[Local Development & Testing](Local-Development-and-Testing.md)**: Local test suites and Redis harnesses.
- **[Authentication & Security](04-authentication-security.md)**: Complete security architecture and VAPT mitigations.
