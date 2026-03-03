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

- 📝 **Markdown Rich Editing**: Write beautiful, formatted ticket descriptions.
- 🖼️ **Drag & Drop Media**: Instantly paste or drag-and-drop images into the editor. The module seamlessly handles Azure Blob Storage uploads and injects the markdown URL automatically!
- 📎 **Document Attachments**: Upload supporting documents to any issue with ease.
- 🛡️ **Role-Based Access Control**: Granular permissions ensure `admin` and `maintainer` roles have full control, while `member` roles can report and manage their own findings securely.
- 🚦 **Prioritization & Status Tracking**: Easily sort tickets by priority (Low, Medium, High) and track their lifecycle (Open, In Progress, Closed).
- 🧭 **Global Navigation Integration**: Automatically registers with your global Command System (`module.issues.list`, `module.issues.create`) for quick access from anywhere.
- 🔔 **Activity & Notifications**: Hooks right into your global Activity Log and Notification engine so no one misses an update.

---

## 👨‍🍳 How to Cook This Recipe

Ready to add the Ticket Master to your project? It's as simple as feeding the recipe to the AI Chef!

1. Open up your Surdej agent or terminal.
2. Hand the chef the super prompt located in [prompt.md](./prompt.md) and ask it to execute the recipe.
3. The AI will immediately run the `surdej-newmodule.md` workflow, using "Ticket Master" specifications to scaffold:
   - The React Frontend UI components
   - The Fastify backend APIs & Azure Blob logic
   - The Prisma Database schemas
   - The Zod validation and NATS worker connectivity
4. *Voila!* A fully functioning ticket system is now served.

---

### [👉 View the Super Prompt (prompt.md)](./prompt.md) to start cooking today!
