# Quickstart & Developer Onboarding

[Documentation Home](Home.md) &bull; [Product Overview](01-product-overview.md) &bull; [Local Development & Testing](Local-Development-and-Testing.md) &bull; [API Reference](08-api-reference.md)

---

## Overview

This guide walks you through setting up a complete local development environment for **Chat+**. By the end of this tutorial, you will have a local instance running with NextAuth authentication, Upstash Redis persistence, Pusher Channels real-time event broadcasting, and Vercel Blob media uploads.

---

## Prerequisites

Before beginning, ensure your workstation meets these requirements:

| Component | Minimum Version | Notes |
| :--- | :--- | :--- |
| **Node.js** | `>= 20.0.0` | Node 20 LTS or Node 22/24 recommended (`package.json` engine constraint). |
| **Package Manager** | Yarn Classic `1.22.22` | Managed seamlessly via Node.js Corepack. npm or pnpm can also be used. |
| **Upstash Redis** | Serverless REST API | Free tier database from [Upstash Console](https://console.upstash.com). |
| **Pusher Channels** | Channels App | Free sandbox app from [Pusher Dashboard](https://dashboard.pusher.com). |
| **Vercel Blob** | Blob Read/Write Token | Token generated from [Vercel Storage](https://vercel.com/dashboard/stores). |
| **Google Cloud (Optional)** | OAuth 2.0 Credentials | Required only if testing Google single sign-on. |

---

## Step-by-Step Installation

### 1. Clone the Repository

```bash
git clone https://github.com/soumya100/chatplus.git
cd chatplus
```

### 2. Activate Package Manager & Install Dependencies

The repository uses Yarn Classic (`1.22.22`) with strict dependency resolutions. Activate it via Corepack:

```bash
# Enable Corepack and prepare Yarn Classic
corepack enable
corepack prepare yarn@1.22.22 --activate

# Install locked dependencies
yarn install --frozen-lockfile
```

> [!NOTE]
> If you prefer using npm, run `npm install`. All package scripts are defined compatibly with both package managers.

### 3. Configure Environment Variables

Create your local environment file by copying the template:

```bash
# Linux / macOS / Git Bash
cp .env.example .env.local

# Windows PowerShell
Copy-Item .env.example .env.local
```

Edit `.env.local` with your preferred editor and populate the required credentials:

```ini
# ==============================================================================
# NextAuth Configuration
# ==============================================================================
# Generate a cryptographically secure 32-byte secret: openssl rand -base64 32
NEXTAUTH_SECRET="your-generated-random-secret-here"
NEXTAUTH_URL="http://localhost:3000"

# ==============================================================================
# Upstash Redis Configuration (Authoritative Datastore)
# ==============================================================================
UPSTASH_REDIS_REST_URL="https://your-database-id.upstash.io"
UPSTASH_REDIS_REST_TOKEN="your-upstash-rest-token"

# ==============================================================================
# Pusher Channels Configuration (Real-Time Fabric)
# ==============================================================================
PUSHER_APP_ID="your-pusher-app-id"
PUSHER_APP_SECRET="your-pusher-server-secret"
PUSHER_APP_CLUSTER="ap2"

# Browser-Visible Pusher Keys (Must match server credentials)
NEXT_PUBLIC_PUSHER_APP_KEY="your-pusher-public-key"
NEXT_PUBLIC_PUSHER_APP_CLUSTER="ap2"

# ==============================================================================
# Vercel Blob Storage (Media Attachments)
# ==============================================================================
BLOB_READ_WRITE_TOKEN="vercel_blob_rw_your_token_here"

# ==============================================================================
# Cron & Maintenance Secrets
# ==============================================================================
# Bearer secret for /api/cron/cleanup-expired-messages and /api/health/redis
CRON_SECRET="your-generated-cron-bearer-token"

# ==============================================================================
# Optional: Google OAuth 2.0 Provider
# ==============================================================================
# GOOGLE_CLIENT_ID="your-google-client-id.apps.googleusercontent.com"
# GOOGLE_CLIENT_SECRET="your-google-client-secret"
```

---

## Environment Variables Reference

| Variable Name | Required? | Exposed to Browser? | Purpose / Example |
| :--- | :---: | :---: | :--- |
| `NEXTAUTH_SECRET` | **Yes** | No | Signs and encrypts JWT session cookies. Minimum 32 characters. |
| `NEXTAUTH_URL` | **Yes** | No | Canonical origin URL (e.g., `http://localhost:3000` or production domain). |
| `UPSTASH_REDIS_REST_URL` | **Yes** | No | HTTPS REST endpoint for your Upstash Redis instance. |
| `UPSTASH_REDIS_REST_TOKEN` | **Yes** | No | Bearer token for authenticating Redis REST commands. |
| `PUSHER_APP_ID` | **Yes** | No | Internal Pusher application ID. |
| `PUSHER_APP_SECRET` | **Yes** | No | Server-only secret for authenticating server event broadcasts. |
| `PUSHER_APP_CLUSTER` | **Yes** | No | Server-side Pusher datacenter cluster (e.g., `ap2`, `us2`, `eu`). |
| `NEXT_PUBLIC_PUSHER_APP_KEY` | **Yes** | **Yes** | Public client key used by browser Pusher-JS client. |
| `NEXT_PUBLIC_PUSHER_APP_CLUSTER` | **Yes** | **Yes** | Public cluster location matching server cluster. |
| `BLOB_READ_WRITE_TOKEN` | **Yes** | No | Token for authorizing client uploads to Vercel Blob store. |
| `CRON_SECRET` | **Yes** | No | Bearer authorization secret protecting cleanup cron and health routes. |
| `GOOGLE_CLIENT_ID` | No | No | OAuth 2.0 client ID from Google Cloud Console. |
| `GOOGLE_CLIENT_SECRET` | No | No | OAuth 2.0 client secret from Google Cloud Console. |

> [!WARNING]
> Never commit `.env.local` or expose server secrets (`PUSHER_APP_SECRET`, `UPSTASH_REDIS_REST_TOKEN`, `BLOB_READ_WRITE_TOKEN`, `CRON_SECRET`) in public files or client-side bundles.

---

## Running the Application

### Start the Development Server

```bash
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The application should load the welcome/login page.

### Production Build & Local Emulation

To test the optimized production build locally:

```bash
# Compile and package production assets
yarn build

# Launch the production HTTP server
yarn start
```

---

## Developer Verification Commands

Chat+ ships with an exhaustive test and verification suite:

```bash
# 1. Static Type Checking
yarn typecheck

# 2. ESLint Analysis
yarn lint

# 3. Unit and API Regression Suite
yarn test

# 4. Security & Source Regression Contracts
yarn test:security

# 5. Event & Polls Authorization Suite
yarn test:events

# 6. Dependency Security Audit
yarn audit:security

# 7. End-to-End Smoke Test
yarn test:smoke

# 8. Browser Smoke Test (Playwright/Puppeteer)
yarn test:browser
```

> [!IMPORTANT]
> **Redis Integration Tests (`yarn test:redis`)**:
> Integration tests in `tests/redis-lua.integration.test.cjs` execute `FLUSHDB` to ensure clean state isolation. They require a disposable local or containerized Redis instance and must be explicitly enabled with:
> ```bash
> REDIS_HOST="127.0.0.1" REDIS_INTEGRATION_ALLOW_FLUSHDB="1" yarn test:redis
> ```
> **Never run integration tests against a shared staging or production database.**

---

## Common First-Time Setup Issues

### 1. Redis Connection Failures
* **Symptom**: `Upstash Redis is not configured. Set UPSTASH_REDIS_REST_URL and UPSTASH_REDIS_REST_TOKEN.`
* **Cause**: Database credentials missing from `.env.local` or environment variables not loaded.
* **Resolution**: Re-check `.env.local` keys and ensure the development server was restarted after creating the file.

### 2. Pusher Channel Subscription Errors
* **Symptom**: Red error toast in browser: `Unable to connect to real-time service`.
* **Cause**: Mismatch between `NEXT_PUBLIC_PUSHER_APP_KEY` and `PUSHER_APP_SECRET`, or incorrect cluster name.
* **Resolution**: Verify that the cluster in `PUSHER_APP_CLUSTER` matches `NEXT_PUBLIC_PUSHER_APP_CLUSTER` (default: `ap2`).

### 3. Media Upload Token Rejected
* **Symptom**: Upload fails with `Unable to initialize upload` or HTTP 401.
* **Cause**: Missing `BLOB_READ_WRITE_TOKEN` or attempting to upload an unauthorized MIME type (such as SVG).
* **Resolution**: Ensure a valid Vercel Blob store token is configured and test with a standard PNG or JPEG image.

---

## Next Steps

Now that your local environment is active, explore:
- **[System Architecture](03-architecture.md)**: Discover how the client, Next.js serverless functions, and Redis interact.
- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Explore the data schemas, keys, and atomic Lua scripts.
- **[API Reference](08-api-reference.md)**: Review the REST API endpoints and payload schemas.
- **[Local Development & Testing](Local-Development-and-Testing.md)**: Learn about test harnesses and development guidelines.
