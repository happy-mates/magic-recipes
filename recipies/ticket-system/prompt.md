# 🎫 The Ticket Master (Issue Management Recipe)

Welcome to the **Ticket Master** recipe! 🧑‍🍳 This module cooks up a robust, GitHub-like ticket and issue management system, perfect for tracking bugs, features, and tasks across tools. It is designed to be a seamlessly integrated module running on the Surdej framework.

## 🥘 Core Ingredients (Use Cases & User Stories)

- **Create Tickets**: As a user, I need to create a new ticket with a clear title and detailed description to report an issue or request a feature.
- **Track Status**: As a maintainer, I want to update the ticket's status (e.g., Open, In Progress, Closed) so the team knows what is currently being worked on.
- **Prioritize**: As a project manager, I want to set a priority level (Low, Medium, High) for each ticket to easily identify urgent issues.
- **List & View**: As a team member, I want to view a list of all tickets and see their current status and priority at a glance.
- **Media Support**: As a user, I need to upload document attachments and paste/drag-and-drop images directly into the ticket description.
- **Sensitive Data Protection**: As a user, I want uploaded images to be automatically analysed for sensitive information (faces, personal ID numbers, credit card details, addresses) and have those areas blurred before the image is stored, so I don't accidentally leak private data.
- **Redaction Preview**: As a user, I want to preview the detected sensitive regions and adjust the blur mask (add/remove areas) before confirming the upload, so I stay in control of what gets redacted.
- **Assign Tickets**: As a team lead, I want to assign one or more team members to a ticket so there is clear ownership and accountability for every issue.
- **Label & Categorise**: As a user, I want to tag tickets with custom labels (e.g., `bug`, `enhancement`, `docs`, `ui`) so I can filter, group, and organise my backlog effectively.
- **Comment Thread**: As a team member, I want to add comments to a ticket so we can discuss, ask questions, and document decisions directly on the issue without cluttering the description.
- **Due Dates**: As a project manager, I want to set a due date on a ticket so the team has clear deadlines and we can track overdue items.
- **Search & Filter**: As a user, I want to search tickets by free text and filter by status, priority, assignee, label, and date range so I can quickly find what I'm looking for.
- **Pagination**: As a user viewing a large backlog, I want the issue list to be paginated so the page loads quickly and I can navigate through results efficiently.
- **Audit Trail / History**: As an admin, I want to see a full history of changes on every ticket (status transitions, reassignments, edits, comments) so we have complete traceability.
- **Soft Delete & Archive**: As an admin, I want to archive (soft-delete) tickets instead of permanently removing them, so historical data is preserved and recoverable.
- **@Mentions**: As a user, I want to `@mention` team members in descriptions and comments to trigger a notification, so the right people are alerted immediately.
- **Markdown Preview**: As a user writing a ticket description or comment, I want a live split-pane Markdown preview so I can see exactly how my formatting will look before submitting.

## 🛡️ Security & Navigation (Access Control & Commands)

- **Roles & Permissions**:
  - `admin`, `system`, or `maintainer`: Full access (Create, Read, Update, Delete, Archive) to all issues. Can manage labels. Can view full audit trail.
  - `member`: Can Create and Read issues, can Update and Comment on their own issues, and can be assigned to any issue. Cannot delete or archive.
- **Command System**:
  - `module.issues.list`: Open Issue Overview (Icon: `Ticket`)
  - `module.issues.create`: Create New Issue (Icon: `Plus`)
  - `module.issues.search`: Search Issues (Icon: `Search`)
  - `module.issues.labels`: Manage Labels (Icon: `Tag`) — admin/maintainer only
- **Blob Storage & Media**:
  - The module must integrate with Azure Blob Storage.
  - Form UI must handle standard file uploads (documents) and clipboard paste / drag-and-drop for images.
- **Image Analysis & Redaction**:
  - Before an uploaded image is persisted to Blob Storage, it must pass through a server-side analysis step.
  - Detection targets: faces, personal ID numbers (CPR, passport), credit card numbers, license plates, and handwritten addresses.
  - Use Azure AI Vision (or a configurable lightweight model endpoint) for detection; return bounding-box coordinates.
  - Apply a Gaussian blur to all detected regions and store only the redacted version.
  - The original un-redacted image must **never** be persisted to Blob Storage.
  - Expose a `POST /api/module/issues/analyse-image` endpoint that accepts an image and returns the redacted preview + bounding boxes, so the UI can show a preview before final upload.
  - A toggle (`enableImageAnalysis`) in the module config allows admins to turn the feature on/off.
- **Other Extensions**:
  - Must hook into the global Activity Log when an issue's status changes, is reassigned, or receives a comment.
  - Integration with the Notification engine to alert assigned users and `@mentioned` users.
  - `@mention` parser must resolve `@username` tokens in Markdown text and emit notification events via NATS.

## 🍽️ The Plating (Definitions of Done)

### Core Module
- [ ] A complete vertical-slice module (`core-issues`) is scaffolded with `shared`, `worker`, and `ui` packages.
- [ ] Validation is handled using strict Zod schemas and shared DTOs.
- [ ] The Fastify backend supports standard CRUD REST API endpoints (`GET`, `POST`, `PUT`, `DELETE`).
- [ ] The worker node properly registers itself and its heartbeats with NATS.
- [ ] Application commands (`MODULE_COMMANDS`) and sidebar items (`MODULE_SIDEBAR_ITEMS`) are registered in the UI package.

### Data Model
- [ ] The `Issue` entity is modeled in Prisma with fields for `title`, `description` (Markdown string), `status`, `priority`, `assigneeIds`, `labelIds`, `dueDate`, `archivedAt`.
- [ ] A `Comment` entity exists with `issueId`, `authorId`, `body` (Markdown), `createdAt`, `updatedAt`.
- [ ] A `Label` entity exists with `name`, `color`, `description`, and is reusable across all issues.
- [ ] An `IssueEvent` entity stores all audit trail entries: `issueId`, `actorId`, `eventType` (e.g. `status_changed`, `assigned`, `label_added`, `commented`, `edited`), `oldValue`, `newValue`, `createdAt`.
- [ ] Issues use soft-delete via an `archivedAt` timestamp; the `DELETE` endpoint sets this field rather than removing the row. A `POST /:id/restore` endpoint un-archives.

### Media & Image Analysis
- [ ] The backend handles file uploads, saves them to Azure Blob Storage, and correctly embeds the returned URLs into the generated Markdown for the description.
- [ ] A `POST /analyse-image` endpoint accepts an image, runs it through the configured detection model, returns bounding-box metadata and a blurred preview image.
- [ ] Detected sensitive regions are blurred (Gaussian, σ ≥ 15) server-side before storage; the original un-redacted image is never persisted.

### API Capabilities
- [ ] `GET /` supports query parameters: `status`, `priority`, `assignee`, `label`, `q` (free-text search), `dueBefore`, `dueAfter`, `includeArchived`.
- [ ] `GET /` supports cursor-based pagination via `cursor` and `limit` (default 25, max 100) query parameters; the response includes `nextCursor`.
- [ ] `POST /:id/comments` creates a comment; `GET /:id/comments` lists all comments for an issue (paginated).
- [ ] `GET /:id/history` returns the full audit trail for an issue.
- [ ] `PUT /:id/assign` accepts an array of user IDs and updates the assignee list.
- [ ] CRUD endpoints for `Label` entity: `GET /labels`, `POST /labels`, `PUT /labels/:id`, `DELETE /labels/:id`.
- [ ] The description and comment `body` fields are parsed for `@username` tokens; matches emit notification events via NATS.

### Frontend / UI
- [ ] The React UI provides an `IssueList` component with filtering controls (status, priority, assignee, label dropdowns) and a search input.
- [ ] The `IssueList` component implements infinite-scroll or "Load more" pagination using the cursor from the API.
- [ ] An `IssueForm` component supports creating and editing issues with assignee picker, label picker, due date picker, and priority selector.
- [ ] An `IssueDetail` view shows the full issue with a comment thread below, an activity/history sidebar or tab, and an assignee/label sidebar.
- [ ] The `IssueForm` and comment input use a split-pane Markdown editor with live preview (edit on the left, rendered HTML on the right).
- [ ] The React UI shows an `ImageRedactionPreview` component where users can see detected regions, add/remove blur areas, and confirm before the final upload.
- [ ] A `LabelManager` component (admin/maintainer only) for creating, editing, and deleting labels with color pickers.
- [ ] `@mention` autocomplete is available in the Markdown editor — typing `@` shows a dropdown of team members.

## 🧑‍🍳 The Method (AI Chef Instructions)

Dear AI Chef, please prepare this module by following the exact workflow instructions located here:
`/Users/niels/Code/surdej-v1/.surdej/agents/workflows/surdej-newmodule.md`

### Prep Work (Step 1 parameters):
Use the following answers for the initial interview:
1. **Member name**: `core`
2. **Subject**: `issues`
3. **Entity name**: `Issue`
4. **Description**: A comprehensive ticket and issue management system similar to GitHub Issues, with assignees, labels, comments, audit trail, search, pagination, soft-delete, @mentions, and image redaction.

### Extra Spices (Entity Additions):
When creating the `shared/src/schemas.ts` and `worker/prisma/schema/core_issues.prisma` files, please extend the standard entity with the following additional fields and relations:

**Zod Schema Additions (Issue):**
```typescript
status: z.enum(['open', 'in_progress', 'closed']).default('open'),
priority: z.enum(['low', 'medium', 'high']).default('medium'),
assigneeIds: z.array(z.string().uuid()).default([]),
labelIds: z.array(z.string().uuid()).default([]),
dueDate: z.string().datetime().nullable().default(null),
archivedAt: z.string().datetime().nullable().default(null),
imageAnalysisEnabled: z.boolean().default(true),
```

**Zod Schema — Comment:**
```typescript
export const CommentSchema = z.object({
    id: z.string().uuid(),
    issueId: z.string().uuid(),
    authorId: z.string().uuid(),
    body: z.string().min(1),
    createdAt: z.string().datetime(),
    updatedAt: z.string().datetime(),
});
export type Comment = z.infer<typeof CommentSchema>;

export const CreateCommentSchema = CommentSchema.omit({
    id: true,
    createdAt: true,
    updatedAt: true,
});
export type CreateComment = z.infer<typeof CreateCommentSchema>;
```

**Zod Schema — Label:**
```typescript
export const LabelSchema = z.object({
    id: z.string().uuid(),
    name: z.string().min(1).max(50),
    color: z.string().regex(/^#[0-9a-fA-F]{6}$/),
    description: z.string().optional(),
});
export type Label = z.infer<typeof LabelSchema>;

export const CreateLabelSchema = LabelSchema.omit({ id: true });
export type CreateLabel = z.infer<typeof CreateLabelSchema>;
```

**Zod Schema — IssueEvent (audit trail):**
```typescript
export const IssueEventSchema = z.object({
    id: z.string().uuid(),
    issueId: z.string().uuid(),
    actorId: z.string().uuid(),
    eventType: z.enum([
        'created', 'edited', 'status_changed', 'priority_changed',
        'assigned', 'unassigned', 'label_added', 'label_removed',
        'commented', 'archived', 'restored', 'due_date_set',
    ]),
    oldValue: z.string().nullable().default(null),
    newValue: z.string().nullable().default(null),
    createdAt: z.string().datetime(),
});
export type IssueEvent = z.infer<typeof IssueEventSchema>;
```

**Zod Schema — Pagination & Filtering:**
```typescript
export const IssueFilterSchema = z.object({
    status: z.enum(['open', 'in_progress', 'closed']).optional(),
    priority: z.enum(['low', 'medium', 'high']).optional(),
    assignee: z.string().uuid().optional(),
    label: z.string().uuid().optional(),
    q: z.string().optional(),
    dueBefore: z.string().datetime().optional(),
    dueAfter: z.string().datetime().optional(),
    includeArchived: z.boolean().default(false),
    cursor: z.string().uuid().optional(),
    limit: z.number().int().min(1).max(100).default(25),
});
export type IssueFilter = z.infer<typeof IssueFilterSchema>;

export const PaginatedIssueListSchema = z.object({
    items: z.array(IssueSchema),
    total: z.number(),
    nextCursor: z.string().uuid().nullable(),
});
export type PaginatedIssueList = z.infer<typeof PaginatedIssueListSchema>;
```

**Prisma Schema Additions:**
```prisma
model Issue {
    id                   String        @id @default(uuid())
    title                String
    description          String?
    status               String        @default("open")
    priority             String        @default("medium")
    assigneeIds          String[]
    dueDate              DateTime?
    archivedAt           DateTime?
    imageAnalysisEnabled Boolean       @default(true)
    createdAt            DateTime      @default(now())
    updatedAt            DateTime      @updatedAt

    comments             Comment[]
    events               IssueEvent[]
    labels               IssueLabel[]

    @@schema("core_issues")
}

model Comment {
    id        String   @id @default(uuid())
    issueId   String
    authorId  String
    body      String
    createdAt DateTime @default(now())
    updatedAt DateTime @updatedAt

    issue     Issue    @relation(fields: [issueId], references: [id])

    @@schema("core_issues")
}

model Label {
    id          String       @id @default(uuid())
    name        String       @unique
    color       String
    description String?

    issues      IssueLabel[]

    @@schema("core_issues")
}

model IssueLabel {
    issueId String
    labelId String

    issue   Issue  @relation(fields: [issueId], references: [id])
    label   Label  @relation(fields: [labelId], references: [id])

    @@id([issueId, labelId])
    @@schema("core_issues")
}

model IssueEvent {
    id        String   @id @default(uuid())
    issueId   String
    actorId   String
    eventType String
    oldValue  String?
    newValue  String?
    createdAt DateTime @default(now())

    issue     Issue    @relation(fields: [issueId], references: [id])

    @@schema("core_issues")
}
```

### Image Analysis Service:
Create a dedicated service file `worker/src/services/imageAnalysis.ts` that:
1. Accepts a raw image buffer.
2. Calls the configured vision endpoint (env var `IMAGE_ANALYSIS_ENDPOINT`) to detect sensitive regions.
3. Returns an array of `{ label: string, confidence: number, bbox: { x: number, y: number, w: number, h: number } }` detections.
4. Applies Gaussian blur (σ ≥ 15) to each detected region using [sharp](https://sharp.pixelplumbing.com/).
5. Returns the redacted image buffer + detection metadata.

### @Mention Parser Service:
Create a dedicated service file `worker/src/services/mentionParser.ts` that:
1. Accepts a Markdown string.
2. Extracts all `@username` tokens using the regex `/@([a-zA-Z0-9_-]+)/g`.
3. Returns a deduplicated array of mentioned usernames.
4. The calling route handler must resolve usernames to user IDs and publish a NATS notification event for each mentioned user.

### Audit Trail Service:
Create a dedicated service file `worker/src/services/auditTrail.ts` that:
1. Exports an `emitEvent(issueId, actorId, eventType, oldValue?, newValue?)` function.
2. Inserts an `IssueEvent` row in the database.
3. Publishes a NATS event on `module.issues.event.<eventType>` for downstream consumers (Activity Log, Notifications).
4. Every mutation endpoint (`POST`, `PUT`, `DELETE`, assign, label, comment, archive, restore) must call `emitEvent`.

Add the following environment variables to `worker/.env`:
```dotenv
IMAGE_ANALYSIS_ENDPOINT=https://<your-region>.api.cognitive.microsoft.com/vision/v3.2/analyze
IMAGE_ANALYSIS_KEY=<your-key>
```

Follow all workflow steps strictly from Step 1 through Step 7. **Bon Appétit!** Let's get cooking! ✨
