# Chat+ Documentation

> **Chat+** &mdash; A modern real-time communication platform for individuals, groups, and communities.

[![Next.js](https://img.shields.io/badge/Next.js-14.1%20App%20Router-black?logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?logo=typescript)](https://www.typescriptlang.org)
[![Upstash Redis](https://img.shields.io/badge/Upstash_Redis-Serverless%20REST-red?logo=redis)](https://upstash.com)
[![Pusher](https://img.shields.io/badge/Pusher-Channels%20Realtime-purple?logo=pusher)](https://pusher.com)
[![Vercel Blob](https://img.shields.io/badge/Vercel_Blob-Client%20Uploads-0070f3?logo=vercel)](https://vercel.com/blob)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3-38bdf8?logo=tailwind-css)](https://tailwindcss.com)
[![Security Policy](https://img.shields.io/badge/Security-VAPT%20Hardened-green)](https://github.com/soumya100/chatplus/blob/main/SECURITY.md)

Welcome to the enterprise technical documentation portal for **Chat+** (also referenced as NextChat in codebase branding). This portal provides architectural specifications, sequence diagrams, API schemas, security guarantees, data models, and operational runbooks directly derived from the application source code.

---

## System Architecture at a Glance

Chat+ separates durable persistence from real-time event dissemination. Upstash Redis serves as the authoritative transactional datastore, while Pusher Channels acts as an ephemeral real-time broadcast conduit. Vercel Blob provides direct-to-cloud media storage, ensuring file payloads never bottleneck serverless API execution.

```mermaid
flowchart TD
  subgraph ClientLayer["Client Layer (Web & Mobile Browser)"]
    UI["React 18 UI (Tailwind CSS)"]
    Queue["IndexedDB Queue (chatapp-offline-queue)"]
    PusherSDK["Pusher-JS Client (WebSockets)"]
    BlobClient["Vercel Blob Client SDK"]
  end

  subgraph NextApp["Next.js App Server (Vercel)"]
    MW["Edge Middleware (Session Guard)"]
    AppRouter["App Router (SSR & RSC Dashboard)"]
    API["API Route Handlers (/api/*)"]
    Auth["NextAuth.js (Credentials & Google OAuth)"]
    RateLimiter["Sliding-Window Rate Limiter (Lua)"]
  end

  subgraph StateLayer["Authoritative State & Storage"]
    Redis[("Upstash Redis (REST & Atomic Lua)")]
    BlobStore[("Vercel Blob Storage")]
  end

  subgraph RealtimeLayer["Real-Time Broadcast Fabric"]
    PusherServer["Pusher Channels Server (Cluster ap2)"]
  end

  UI --> MW --> AppRouter
  UI --> API
  UI --> Queue
  UI --> BlobClient
  BlobClient -.->|"Direct Upload (30MB Max)"| BlobStore

  API --> Auth
  API --> RateLimiter
  API -->|"Transactional Lua & Pipelines"| Redis
  API -->|"Event Publish (Outbox Pattern)"| PusherServer

  PusherSDK <-->|"WebSocket Sync & Presence"| PusherServer
  API -.->|"Token Minting & MIME Audit"| BlobStore
```

---

## Core Capabilities Matrix

| Capability | Implementation Mechanism | Authoritative Storage / Protocol | Real-Time Sync Event |
| :--- | :--- | :--- | :--- |
| **Direct Messaging** | 1-on-1 friendship check, sliding rate limits | `chat:{chatId}:messages` (Sorted Set) | `incoming-message` via `private-chat:{chatId}` |
| **Group Messaging** | Admin/member ACLs, announcement-only mode | `chat:group--{groupId}:messages` | `incoming-message` via `private-chat:group--{groupId}` |
| **Polls & Voting** | Single/multi-choice, atomic vote counting | `group:{groupId}:features` + inbox timeline | `group_feature_updated` on group channel |
| **Events & RSVPs** | Future dates, location, time-slot polls, RSVPs | `group:{groupId}:features` + inbox timeline | `group_feature_updated` on group channel |
| **Communities** | Hierarchical grouping of multiple groups | `community:{id}` + member/group sets | Synchronized across community admin actions |
| **Message Lifecycle** | Inline editing, soft deletion, emoji reactions | Atomic Lua replacement in sorted set | `message_edited`, `message_deleted`, `message_reaction_updated` |
| **Media Attachments** | Client direct uploads, strict MIME filtering | Vercel Blob + `media:orphans` cleanup | Integrated with `incoming-message` payload |
| **Disappearing Messages** | Configurable group TTLs, background purge | `chat:expiring` Sorted Set + Cron Job | Purged from Redis and Blob storage |
| **Presence & Typing** | Pusher Presence channels, ephemeral typing | Channel membership + `user_typing` events | `presence-chat__*` & `presence-online-users` |
| **Offline Resilience** | Client IndexedDB queue with deduplication | `chatapp-offline-queue` (Client DB) | Automatic flush on network reconnection |

---

## Documentation Directory

Explore the documentation across six core functional domains:

```
Documentation Index
├── 1. Getting Started & Overview
│   ├── Product Overview                 ── Capabilities, user experience, roles
│   ├── Quickstart Guide                 ── Prerequisites, installation, environment setup
│   └── Local Development & Testing      ── Workflows, test runners, Redis harnesses
├── 2. Architecture & Data Engineering
│   ├── System Architecture              ── App Router, client-server model, optimistic UI
│   ├── Redis Data Architecture          ── Key schemas, TTLs, Lua scripts, pipelines
│   ├── Real-Time Events & Pusher        ── WebSockets, private/presence channels, outbox
│   └── Media & Message Lifecycle        ── Blob storage, attachments, disappearing cron
├── 3. Product Features & Community
│   ├── Messaging & Groups               ── Direct chats, group roles, admin controls, pins
│   ├── Communities Architecture         ── Cross-group organizational containers, invites
│   └── Polls, Events & Announcements    ── Interactive group features and timeline integration
├── 4. Security & Compliance
│   └── Authentication & Security        ── NextAuth, bcrypt work factor 12, VAPT hardening
├── 5. API Reference
│   └── API Reference                    ── All 31 verified REST endpoints, schemas, codes
└── 6. Operations & Maintenance
    ├── Operations & Troubleshooting     ── Production deploy, health probes, runbooks
    └── CI/CD & Staging Operations       ── GitHub Actions, CodeQL, Gitleaks, soak testing
```

### Quick Navigation

#### 1. Getting Started & Architecture
- **[Product Overview](01-product-overview.md)**: Product positioning, UX philosophy, role definitions, and capability inventory.
- **[Quickstart Guide](02-getting-started.md)**: System prerequisites, repository cloning, `.env.local` configuration, and verification.
- **[System Architecture](03-architecture.md)**: In-depth technical architecture, client-side caching, optimistic state updates, and IndexedDB queuing.
- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Complete key registry, sorted set indexing, and all 10 production Lua scripts.

#### 2. Communication & Community Systems
- **[Messaging & Groups](05-messaging-and-groups.md)**: 1-on-1 friendship constraints, group membership models, admin resolution, and pinned messages.
- **[Communities Architecture](Communities-Architecture.md)**: Multi-group community containers, invitation state machines, and atomic ownership transfers.
- **[Polls, Events & Announcements](Polls-Events-and-Announcements.md)**: Single/multi-choice polls, event time slot scheduling, RSVPs, and dual-commit inbox messages.
- **[Real-Time Events & Pusher](06-realtime-events.md)**: Channel naming conventions, socket authentication, connection recovery, and presence channels.
- **[Media & Message Lifecycle](07-media-and-message-lifecycle.md)**: Vercel Blob direct uploads, SVG/HTML injection defense, orphan pruning, and disappearing message cron.

#### 3. Security, API, & Operations
- **[Authentication & Security](04-authentication-security.md)**: NextAuth architecture, constant-time dummy hash timing defense, generic error sanitization, and sliding rate limits.
- **[API Reference](08-api-reference.md)**: Exhaustive reference of all 31 Next.js App Router API routes, Zod schemas, payloads, and status codes.
- **[Local Development & Testing](Local-Development-and-Testing.md)**: Toolchains, local test execution, disposable Redis integration tests, and smoke tests.
- **[CI/CD & Staging Operations](CI-CD-and-Deployment.md)**: GitHub Actions workflows, CodeQL, Gitleaks, dependency reviews, and staging soak tests.
- **[Operations & Troubleshooting](09-operations-troubleshooting.md)**: Deployment guidelines, health monitoring via `/api/health/redis`, diagnostic triage, and recovery runbooks.

---

## Core Engineering Principles

1. **Implementation is Authoritative**: Every page and diagram in this documentation directly mirrors the checked-in source code (`src/` and `tests/`). No hypothetical or unverified features are documented.
2. **Authoritative Persistence Before Broadcast**: Real-time broadcasts (`Pusher`) never substitute for durable state. Messages and feature updates are committed to Upstash Redis before triggering socket notifications.
3. **Multi-Key Invariants Via Atomic Lua Scripts**: Multi-step operations (group creation, member enrollment, poll voting, message sending with orphan cleanup) run within atomic server-side Redis Lua scripts, eliminating race conditions under concurrent load.
4. **Defense in Depth & VAPT Hardened**: The platform actively prevents timing attacks via dummy bcrypt comparisons, enforces generic authentication errors to defeat user enumeration, enforces strict MIME type filtering against script injection (disallowing SVG, HTML, XHTML), and applies sliding-window rate limiters.
5. **Fail-Closed Privacy**: Privacy settings such as `hideProfilePhoto` and `showReadReceipts` fail closed. If a user's preference record cannot be decoded or is corrupt, profile photos and read receipts are withheld by default.

---

## Quick Setup Summary

```bash
# 1. Clone repository
git clone https://github.com/soumya100/chatplus.git
cd chatplus

# 2. Activate Yarn Classic (Engine: Node >=20.0.0)
corepack prepare yarn@1.22.22 --activate
yarn install --frozen-lockfile

# 3. Configure environment
cp .env.example .env.local

# 4. Start local development server
yarn dev
```

For complete local setup instructions, see the **[Quickstart Guide](02-getting-started.md)** and **[Local Development & Testing](Local-Development-and-Testing.md)**.
