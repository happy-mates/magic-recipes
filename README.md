![A Pristine Digital Kitchen](digital%20kitchen.png)

# 🍳 Magic Recipes

Welcome to the **Magic Recipes** repository, the central cookbook for the Happy Mates team! 🧑‍🍳👩‍🍳

![Our Happy Mates Group](happy%20mates%20group.png)

Here in our beautifully clean digital kitchen, we craft **super prompts** (our "recipes") that serve up perfectly balanced, fully-featured modules for our projects. We believe in keeping our kitchen spotless and our code even cleaner! ✨

---

## 📖 What is a Recipe?

A recipe is a specialized "super prompt"—a beautifully designed markdown document that "sells" the concept of a new feature to the team while providing the exact technical specifications needed to bring it to life. 

Each recipe outlines a distinct new module. It clearly defines:
- **The Core Ingredients** (User stories and use cases)
- **The Plating** (Rigorous Definitions of Done and acceptance criteria)
- **The Security & Navigation** (Required access control roles, permissions, and command system integration)
- **The Method** (Specific instructions for the Surdej framework)

## 📁 How Our Cookbook is Organized

To keep our digital kitchen perfectly organized, every recipe is generated into its own dedicated subfolder inside the `recipies/` directory. 

The structure looks like this:

```text
magic-recipies/
├── README.md                 # You are here!
├── digital kitchen.png       
├── happy mates group.png     
└── recipies/                 # The main cookbook directory
    ├── your-awesome-recipe/  # A subfolder generated for a new module
    │   └── prompt.md         # The actual recipe (the super prompt)
    └── another-tasty-module/
        └── prompt.md
```

Whenever a new module is conceptualized, a subfolder is created in the `recipies/` directory. The heart of that folder is the `prompt.md` file, which is the finished recipe ready to be executed by our AI chefs.

## 🚀 Cooking with Surdej (Execution)

How do these recipes turn into real, working code? They plug directly into the powerful Surdej framework!

When a `prompt.md` recipe is interpreted and run in our environment, it automatically hooks into the master workflow instructions located at:
`surdej-v1/.surdej/agents/workflows/surdej-newmodule.md`

By passing the recipe's instructions to this workflow, it automates the kitchen prep:
1. **Preps the ingredients:** Captures the module subject, entity name, and description defined in `prompt.md`.
2. **Mixes the logic:** Scaffolds the shared package with Zod schemas and NATS messaging subjects.
3. **Bakes the backend:** Generates a Fastify worker with Prisma database mapping and automatic service registration.
4. **Garnishes the frontend:** Creates the React UI components (Lists, Forms) and connects them to the API via custom hooks.

By feeding a `prompt.md` recipe into the Surdej framework, you guarantee that every feature baked in our kitchen perfectly supports your use cases and meets our Definitions of Done right out of the oven!

## 🔧 Slash-kommandoer (`/happy-*`)

| Kommando | Beskrivelse |
|----------|-------------|
| `/happy-new-recipe` | Opret en ny Surdej-modul opskrift (super prompt) med korrekt mappestruktur og skabelon |
| `/happy-new-workflow` | Opret en ny agent-workflow med korrekt struktur og registrering |
| `/happy-tell-me` | Forklar hvad projektet gør — giv et overblik og spørg hvad brugeren vil dykke ned i |

---

**Bon Appétit! Let's get cooking and build some amazing modules together.** 🍕🥘🍰
