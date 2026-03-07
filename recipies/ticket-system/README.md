<div align="center">

# 🎫 The Ticket Master
### *Your Ultimate Issue & Ticket Management Kitchen Helper*

[![Recipe Status: Ready to Cook](https://img.shields.io/badge/Recipe%20Status-Ready%20to%20Cook-success?style=for-the-badge)](prompt.md)
[![Powered by Surdej](https://img.shields.io/badge/Powered%20By-Surdej--Framework-orange?style=for-the-badge)](#)

</div>

---

## 🍽️ What's on the Menu?

Are you tired of losing track of bugs, feature requests, and tasks? Introducing **The Ticket Master**! This recipe automatically scaffolds a complete, GitHub-like issue tracking system directly into your application. 

Seamlessly integrated with the Surdej framework, it provides your team with a beautiful, role-governed interface to collaborate, prioritize, and crush bugs efficiently.

## ✨ Signature Features

- 📝 **Split-Pane Markdown Editor**: Write beautifully formatted ticket descriptions and comments with a live preview side-by-side — what you see is what you get.
- 🖼️ **Drag & Drop Media**: Instantly paste or drag-and-drop images into the editor. The module seamlessly handles Azure Blob Storage uploads and injects the markdown URL automatically!
- 🔍 **Smart Image Analysis**: Every uploaded image is automatically scanned for sensitive data — faces, ID numbers, credit cards, license plates — using Azure AI Vision. Detected regions are blurred before storage, so private data never leaves your control.
- ✏️ **Redaction Preview & Editing**: Before an image is saved, a visual preview shows all detected sensitive areas. Add or remove blur regions with a click to fine-tune exactly what gets redacted.
- 📎 **Document Attachments**: Upload supporting documents to any issue with ease.
- 👤 **Assignees & Ownership**: Assign one or more team members to every ticket. Clear ownership means clear accountability.
- 🏷️ **Custom Labels**: Create reusable, colour-coded labels (`bug`, `enhancement`, `docs`, `ui` — whatever you need) to categorise and filter your backlog.
- 💬 **Comment Threads**: Discuss, ask questions, and document decisions right on the ticket. No more context-switching to Slack or email.
- 📅 **Due Dates & Deadlines**: Set deadlines on any ticket and instantly see overdue items in your backlog.
- 🔎 **Full-Text Search & Filtering**: Find any ticket in seconds — filter by status, priority, assignee, label, date range, or plain text search.
- 📄 **Cursor-Based Pagination**: Handles backlogs of any size with fast, efficient pagination.
- 📜 **Complete Audit Trail**: Every status change, reassignment, label update, edit, and comment is logged in a full event history — nothing gets lost.
- 🗃️ **Soft Delete & Archiving**: "Delete" moves tickets to an archive instead of erasing them. Restore at any time with full history intact.
- 🔔 **@Mentions & Smart Notifications**: Type `@username` in any description or comment to instantly notify anyone. Integrates with the global Activity Log and Notification engine.
- 🛡️ **Role-Based Access Control**: Granular permissions ensure `admin` and `maintainer` roles have full control, while `member` roles can report and manage their own findings securely.
- 🚦 **Prioritization & Status Tracking**: Easily sort tickets by priority (Low, Medium, High) and track their lifecycle (Open, In Progress, Closed).
- 🧭 **Global Navigation Integration**: Automatically registers with your global Command System for quick access from anywhere.

---

## 👨‍🍳 How to Cook This Recipe

Ready to add the Ticket Master to your project? It's as simple as feeding the recipe to the AI Chef!

1. Open up your Surdej agent or terminal.
2. Hand the chef the super prompt located in [prompt.md](./prompt.md) and ask it to execute the recipe.
3. The AI will immediately run the `surdej-newmodule.md` workflow, using "Ticket Master" specifications to scaffold:
   - The React Frontend UI components (issue list, form, detail view, comment thread, label manager, markdown editor, image redaction preview)
   - The Fastify backend APIs, search, pagination & Azure Blob logic
   - The Prisma Database schemas (Issue, Comment, Label, IssueEvent, IssueLabel)
   - The Zod validation, NATS worker connectivity, audit trail & @mention parsing
4. *Voila!* A fully functioning ticket system is now served.

---

### [👉 View the Super Prompt (prompt.md)](./prompt.md) to start cooking today!
