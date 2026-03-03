# 🎫 The Ticket Master (Issue Management Recipe)

Welcome to the **Ticket Master** recipe! 🧑‍🍳 This module cooks up a robust, GitHub-like ticket and issue management system, perfect for tracking bugs, features, and tasks across tools. It is designed to be a seamlessly integrated module running on the Surdej framework.

## 🥘 Core Ingredients (Use Cases & User Stories)

- **Create Tickets**: As a user, I need to create a new ticket with a clear title and detailed description to report an issue or request a feature.
- **Track Status**: As a maintainer, I want to update the ticket's status (e.g., Open, In Progress, Closed) so the team knows what is currently being worked on.
- **Prioritize**: As a project manager, I want to set a priority level (Low, Medium, High) for each ticket to easily identify urgent issues.
- **List & View**: As a team member, I want to view a list of all tickets and see their current status and priority at a glance.
- **Media Support**: As a user, I need to upload document attachments and paste/drag-and-drop images directly into the ticket description.

## 🛡️ Security & Navigation (Access Control & Commands)

- **Roles & Permissions**:
  - `admin`, `system`, or `maintainer`: Full access (Create, Read, Update, Delete) to all issues.
  - `member`: Can Create and Read issues, but can only Update their own issues.
- **Command System**:
  - `module.issues.list`: Open Issue Overview (Icon: `Ticket`)
  - `module.issues.create`: Create New Issue (Icon: `Plus`)
- **Blob Storage & Media**:
  - The module must integrate with Azure Blob Storage.
  - Form UI must handle standard file uploads (documents) and clipboard paste / drag-and-drop for images.
- **Other Extensions**:
  - Must hook into the global Activity Log when an issue's status changes.
  - Integration with the Notification engine to alert assigned users.

## 🍽️ The Plating (Definitions of Done)

- [ ] A complete vertical-slice module (`core-issues`) is scaffolded with `shared`, `worker`, and `ui` packages.
- [ ] The `Issue` entity is modeled in Prisma with fields for `title`, `description` (Markdown string), `status`, and `priority`.
- [ ] Validation is handled using strict Zod schemas and shared DTOs.
- [ ] The Fastify backend supports standard CRUD REST API endpoints (`GET`, `POST`, `PUT`, `DELETE`).
- [ ] The backend handles file uploads, saves them to Azure Blob Storage, and correctly embeds the returned URLs into the generated Markdown for the description.
- [ ] The worker node properly registers itself and its heartbeats with NATS.
- [ ] The React UI provides an `IssueList` component and an `IssueForm` component using a custom `useModuleApi` hook.
- [ ] Application commands (`MODULE_COMMANDS`) and sidebar items (`MODULE_SIDEBAR_ITEMS`) are registered in the UI package.

## 🧑‍🍳 The Method (AI Chef Instructions)

Dear AI Chef, please prepare this module by following the exact workflow instructions located here:
`/Users/niels/Code/surdej-v1/.surdej/agents/workflows/surdej-newmodule.md`

### Prep Work (Step 1 parameters):
Use the following answers for the initial interview:
1. **Member name**: `core`
2. **Subject**: `issues`
3. **Entity name**: `Issue`
4. **Description**: A comprehensive ticket and issue management system similar to GitHub Issues.

### Extra Spices (Entity Additions):
When creating the `shared/src/schemas.ts` and `worker/prisma/schema/core_issues.prisma` files, please extend the standard entity with a couple of additional fields:

**Zod Schema Additions:**
```typescript
status: z.enum(['open', 'in_progress', 'closed']).default('open'),
priority: z.enum(['low', 'medium', 'high']).default('medium'),
```

**Prisma Schema Additions:**
```prisma
status   String @default("open")
priority String @default("medium")
```

Follow all workflow steps strictly from Step 1 through Step 7. **Bon Appétit!** Let's get cooking! ✨
