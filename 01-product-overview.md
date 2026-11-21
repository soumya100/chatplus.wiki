# Product Overview

[Documentation Home](Home.md) &bull; [Quickstart Guide](02-getting-started.md) &bull; [System Architecture](03-architecture.md) &bull; [API Reference](08-api-reference.md)

---

## Executive Summary

**Chat+** (branded as NextChat in codebase assets) is a real-time communication platform engineered for high-throughput, low-latency collaboration across individuals, groups, and multi-group communities. Built on **Next.js 14 App Router**, **TypeScript**, **NextAuth.js**, **Upstash Redis**, **Pusher Channels**, and **Vercel Blob**, the platform delivers an enterprise communication experience combining durable serverless persistence with immediate WebSocket synchronization.

```mermaid
flowchart LR
    A["Direct Messaging\n(1-on-1 Friendships)"] --- D["Chat+ Core Engine"]
    B["Group Chats\n(Admin & Privacy Controls)"] --- D
    C["Communities\n(Multi-Group Ecosystems)"] --- D
    D --- E["Interactive Features\n(Polls, Events, RSVPs)"]
    D --- F["Rich Media & Files\n(Vercel Blob Direct Uploads)"]
    D --- G["Real-Time Synchronization\n(Pusher WebSockets)"]
```

---

## Core Product Pillars

### 1. Direct Messaging (1-on-1)
- **Friendship Request Workflow**: Mutual consent model where users search for contacts by email or username, dispatch requests, and accept/deny them via real-time private channels.
- **Strict Authorization Boundary**: 1-on-1 conversations are strictly restricted to authenticated friends. Non-friends cannot view message history or initiate chat streams.
- **Sliding-Window Rate Limits**: Friend requests and message sends are protected against automated spam using Redis sliding-window limiters.

### 2. Group Chats & Administrative Governance
- **Dynamic Group Creation**: Instantly create groups with custom descriptions, initial member rosters, and SVG initials avatar generation.
- **Granular Administrative Controls**:
  - `onlyAdminsCanEditInfo`: Restricts group title, image, and description updates to admins.
  - `onlyAdminsCanAddMembers`: Restricts inviting new participants to admins.
  - `onlyAdminsCanSendMessages`: Converts the group into a read-only broadcast channel for regular members.
  - `onlyAdminsCanPinMessages`: Protects the pinned message banner from unauthorized modifications.
  - `onlyAdminsCanCreatePolls` & `onlyAdminsCanCreateEvents`: Restricts collaborative poll/event creation.
  - `announcementsOnly`: Forces strict one-way administrative announcements.
  - `disappearingMessagesSeconds`: Automates message self-destruction after a specified interval.
- **Robust Admin Resolution**: Handled through the centralized server-side helper `resolveAdminIds`, guaranteeing that groups without explicit `adminIds` always fallback safely to the `creatorId`.

### 3. Communities
- **Organizational Aggregation**: Communities group multiple related group chats under a single administrative umbrella.
- **Cross-Group Discovery**: Members of a community gain discoverability of associated groups while maintaining individual group ACL boundaries.
- **Invitation & Membership State Machines**: Supports direct admin additions and pending invitations (`acceptInvite` / `declineInvite`) synchronized across Redis indexes atomically.
- **Self-Healing Ownership**: If a community owner departs, ownership automatically transfers to the next senior member in the roster; if the final member leaves, the community and associated invitations are cleaned up completely.

### 4. Interactive Group Activities (Polls, Events & Announcements)
- **Interactive Polls**: Support single-choice and multiple-choice questions with up to 10 options, real-time vote recalculation, and duplicate vote neutralization.
- **Event Scheduling & RSVPs**: Organize events with titles, future timestamps, location details, multi-slot time voting, and three-state attendance tracking (`going`, `maybe`, `not-going`).
- **Timeline Dual-Commit**: Creating a poll, event, or announcement atomically commits the feature record and publishes a formatted message into the group conversation stream, guaranteeing conversation continuity.

### 5. Message Lifecycle & Real-Time Presence
- **Cursor-Based History Pagination**: Efficiently retrieves 30 messages per page with `rev: true` sorted-set ranges, avoiding memory bloat and unbounded fetches.
- **Editing & Soft Deletion**: In-place edits with `(edited)` indicators; soft deletions replace content with `"This message was deleted"` and queue associated cloud attachments for asynchronous deletion.
- **Interactive Emoji Reactions**: Aggregate emoji counts (`👍`, `❤️`, `😂`, `😮`, `🔥`) updated in real time with duplicate protection.
- **Live Typing & Online Presence**: Pusher Presence channels reflect live subscriber states and typing animations with automatic timeouts.
- **Offline Message Queuing**: Client-side IndexedDB database (`chatapp-offline-queue`) stages messages locally when disconnected, automatically flushing on reconnection.

---

## User Roles & Authorization Hierarchy

Authorization is enforced server-side for every API route. Client UI element toggles are aesthetic conveniences, not security boundaries.

```mermaid
flowchart TD
    Guest["Unauthenticated Visitor"] -->|"Sign Up / Sign In"| AuthUser["Authenticated User"]
    AuthUser -->|"Friend Request Accepted"| Friend["Mutual Friend (1-on-1 DM Access)"]
    AuthUser -->|"Enrolled in Group"| Member["Group Member (Read/Write Chat)"]
    Member -->|"Promoted or Creator"| GroupAdmin["Group Administrator"]
    AuthUser -->|"Enrolled in Community"| CommMember["Community Member"]
    CommMember -->|"Promoted or Owner"| CommAdmin["Community Admin / Owner"]
```

| Role | Scope | Capabilities | Authorization Mechanism |
| :--- | :--- | :--- | :--- |
| **Unauthenticated Visitor** | Public routes | Register credentials, sign in, OAuth flow, view landing page | Next.js Edge Middleware redirect |
| **Authenticated User** | Global system | Search users, update personal avatar, view friends and group lists | NextAuth session token resolution |
| **Friend** | 1-on-1 Chat | Send messages, view message history, send typing indicators | Redis Set check: `sismember user:{id}:friends {friendId}` |
| **Group Member** | Specific Group | View message history, send messages, vote on polls, RSVP to events | Redis Set check: `sismember group:{id}:members {userId}` |
| **Group Administrator** | Specific Group | Manage settings, promote/demote/remove members, pin messages, create admin-only polls/events | `resolveAdminIds(group).includes(userId)` |
| **Community Member** | Community | View community details, list affiliated groups and members | Redis Set check: `sismember user:{id}:communities {communityId}` |
| **Community Admin** | Community | Add/remove groups, invite/remove members, update community metadata | `community.adminIds.includes(userId)` or `ownerId` |

---

## Technology Stack

The platform is designed around a modern, serverless-native stack:

| Functional Area | Technology / Library | Purpose in Chat+ |
| :--- | :--- | :--- |
| **Framework** | Next.js 14 (App Router) | Server-side rendering, React Server Components, API route handlers |
| **Language** | TypeScript 5 | Strict static typing across domain types, API routes, and database entities |
| **Authoritative Database** | Upstash Redis (REST) | Serverless durable storage, sorted sets for messages, atomic Lua scripts |
| **Real-Time Fabric** | Pusher Channels (v5 Server / v8 Client) | WebSocket pub/sub for private and presence channels |
| **Blob Storage** | Vercel Blob (`@vercel/blob`) | Direct-from-client uploads for images, video notes, audio, and documents |
| **Authentication** | NextAuth.js v4 | Credentials provider, Upstash Redis adapter, optional Google OAuth |
| **Password Hashing** | bcryptjs (Work Factor 12) | Secure salted password hashing with constant-time dummy hash defense |
| **Schema Validation** | Zod (v4.6.6) | Runtime payload verification for all API routes and form submissions |
| **Styling & UI** | Tailwind CSS + Headless UI + Lucide | Responsive design, system theme detection (dark/light), accessible controls |
| **Offline Storage** | IndexedDB (`chatapp-offline-queue`) | Client-side queue ensuring zero message loss during network drops |

---

## Related Documentation

- **[Quickstart Guide](02-getting-started.md)**: Set up the project locally in under 10 minutes.
- **[System Architecture](03-architecture.md)**: High-level architectural diagrams and data flow.
- **[Messaging & Groups](05-messaging-and-groups.md)**: Detailed group governance and messaging workflows.
- **[Polls, Events & Announcements](Polls-Events-and-Announcements.md)**: Interactive group activity architecture.
- **[Communities Architecture](Communities-Architecture.md)**: Multi-group organizational hierarchy.
- **[Authentication & Security](04-authentication-security.md)**: Complete security architecture and VAPT mitigations.
