# Communities Architecture

[Documentation Home](Home.md) &bull; [Messaging & Groups](05-messaging-and-groups.md) &bull; [Redis Data Architecture](Redis-Data-Architecture.md) &bull; [API Reference](08-api-reference.md)

---

## 1. Communities vs Groups Conceptual Model

In Chat+, **Communities** serve as macro-organizational umbrellas that group multiple related **Group Chats** together under unified administrative governance.

```mermaid
flowchart TD
  subgraph Community["Community Container (e.g., 'Engineering Division')"]
    Owner["Community Owner & Admins"]
    CommMembers["Community Member Directory (user:{id}:communities)"]
    
    subgraph GroupA["Group: #frontend-arch"]
      M_A["Group Members"]
      Msg_A["chat:group--frontend:messages"]
    end
    
    subgraph GroupB["Group: #backend-infra"]
      M_B["Group Members"]
      Msg_B["chat:group--backend:messages"]
    end

    subgraph GroupC["Group: #devops-alerts"]
      M_C["Group Members (Announcement Mode)"]
      Msg_C["chat:group--devops:messages"]
    end
  end

  Owner -.-> GroupA
  Owner -.-> GroupB
  Owner -.-> GroupC
```

### Architectural Distinctions

| Characteristic | Group Chat (`group:{id}`) | Community (`community:{id}`) |
| :--- | :--- | :--- |
| **Primary Scope** | Tactical conversation space | Strategic organization / workspace container |
| **Messaging** | Direct chronological message timeline | Does not hold direct messages; holds affiliated groups |
| **Exclusivity** | Belongs to at most **one** community (`communityId`) | Groups together up to 50 distinct groups |
| **Membership** | Enrolled members can read/write in this group | Members discover affiliated groups and coordinate cross-group |
| **Administration** | `adminIds` & `creatorId` govern chat settings & pins | `ownerId` & `adminIds` govern group affiliations & invites |

---

## 2. Community Data Structures & Key Schemas

```typescript
interface Community {
    id: string              // Unique identifier (nanoid)
    name: string            // Display name (2-60 chars)
    description?: string    // Purpose / description (max 500 chars)
    ownerId: string         // Primary owner with ultimate administrative control
    adminIds: string[]      // Roster of delegated administrators
    memberIds: string[]     // Global set of all users enrolled in the community
    groupIds: string[]      // Array of group IDs affiliated with this community
    createdAt: number       // Creation millisecond timestamp
    updatedAt: number       // Last mutation timestamp
}
```

### Redis Key Patterns
- `community:{communityId}`: Serialized `Community` JSON document.
- `user:{userId}:communities`: Redis Set storing all community IDs the user belongs to.
- `community:{communityId}:invites`: Redis Set storing user IDs with pending invites to this community.
- `user:{userId}:community-invites`: Reciprocal Redis Set storing community IDs a user has been invited to.

---

## 3. Community Lifecycle & Operations

```mermaid
stateDiagram-v2
    [*] --> Draft: Select Name & Groups
    Draft --> ActiveCommunity: POST /api/community (Admin of all groups)
    
    state ActiveCommunity {
        [*] --> MemberManagement
        MemberManagement --> InviteDispatched: inviteMember
        InviteDispatched --> MemberEnrolled: acceptInvite / addMember
        InviteDispatched --> InviteVoided: declineInvite
        
        MemberManagement --> MemberRemoved: removeMember
        MemberManagement --> OwnershipTransferred: Owner Leaves (Next member promoted)
    }

    ActiveCommunity --> [*]: Last Member Leaves (Community auto-deleted)
```

### 1. Creation (`POST /api/community`)
- **Strict Group Ownership Rule**: When a user creates a community with associated groups, the server validates that the caller is an administrator of **every single selected group**:
  ```typescript
  if (!(group.adminIds || [group.creatorId]).includes(userId)) {
      return Response.json({ message: "Only admins of every selected group can add it to a community" }, { status: 403 })
  }
  ```
- **Conflict Prevention**: If any chosen group already belongs to another community (`group.communityId` is populated), the request is rejected with HTTP 409 Conflict.
- **Member Ingestion**: All members of associated groups are automatically enrolled into the new community's `user:{memberId}:communities` index.

### 2. Group Affiliation (`addGroup` & `removeGroup`)
- Adding a group dynamically verifies admin permissions, unlinks it from any previous community atomically, updates the group's `communityId`, and enrolls its members into the community set.
- Removing a group clears its `communityId` attribute without deleting the group itself or its message history.

### 3. Invitation State Machine
- `inviteMember`: Adds candidate user to `community:{communityId}:invites` and `user:{targetId}:community-invites`.
- `acceptInvite`: Atomically clears both invite sets and adds community ID to `user:{userId}:communities`.
- `declineInvite`: Idempotently purges both invite sets.
- `addMember`: Direct admin enrollment; automatically purges any obsolete pending invite records.

---

## 4. Self-Healing Governance & Automated Teardown

To prevent orphaned or inaccessible communities, `POST /api/community/[communityId]` enforces self-healing invariants inside its atomic Lua script:

1. **Owner Protection**: The owner cannot be arbitrarily removed by other admins without transferring ownership first (`"Transfer ownership before removing the owner"`).
2. **Automated Succession**: If the community owner voluntarily leaves (`action: "leave"`):
   ```typescript
   if (community.ownerId === userId) {
       next.ownerId = next.memberIds[0]
       next.adminIds = Array.from(new Set([...next.adminIds, next.ownerId]))
   }
   ```
   The most senior remaining member in `memberIds` is automatically elevated to owner and admin.
3. **Automated Teardown**: If the final member departs:
   - The community record is deleted (`DEL community:{communityId}`).
   - All pending invitations are purged across both indices.
   - All affiliated groups have their `communityId` cleared back to unassociated status.

---

## 5. Concurrency & Compare-and-Set Execution

Community actions are processed via `atomicCommunityMutation` (an atomic Lua script) within an optimistic retry loop (up to 4 attempts):
- The script checks that the community document matches the version read by the server before applying changes.
- If concurrent administrative modifications are detected, the request re-reads fresh state and retries, eliminating lost updates.

---

## Related Documentation

- **[Messaging & Groups](05-messaging-and-groups.md)**: Group administration and permissions.
- **[Redis Data Architecture](Redis-Data-Architecture.md)**: Redis schema and key patterns.
- **[API Reference](08-api-reference.md)**: Community endpoint schemas and status codes.
