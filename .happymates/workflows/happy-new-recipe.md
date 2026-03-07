---
description: Opret en ny Surdej-modul opskrift (super prompt) med korrekt mappestruktur og skabelon
---

# Opret ny opskrift — happy-new-recipe

Denne workflow guider dig igennem oprettelsen af en ny "Magic Recipe" — et super prompt der beskriver og specificerer et nyt Surdej-modul. Resultatet er en komplet mappe med `prompt.md` og `README.md`, klar til at blive kørt af en AI-kok.

## Brug

```
/happy-new-recipe <slug> "<kort beskrivelse>"
```

- `<slug>` — mappenavn med bindestreger (f.eks. `ticket-system`, `document-manager`)
- `<kort beskrivelse>` — én sætning der opsummerer hvad modulet gør

## Kontekst

- Eksisterende opskrift som reference: [`recipies/ticket-system/prompt.md`](../../recipies/ticket-system/prompt.md)
- Surdej newmodule workflow: `/Users/niels/Code/surdej-v1/.surdej/agents/workflows/surdej-newmodule.md`
- Repository-konventioner: [`.happymates/instructions/general.md`](../instructions/general.md)

## Trin

1. **Indsaml information.**
   Spørg brugeren om følgende, hvis det ikke allerede er givet:
   - **Slug** — mappenavnet (f.eks. `ticket-system`)
   - **Emoji** — en passende emoji til opskriften (f.eks. 🎫)
   - **Kokkens titel** — et kreativt kokketemanavn (f.eks. "The Ticket Master")
   - **Member name** — Surdej-medlemsnavn (f.eks. `core`)
   - **Subject** — Surdej-emne (f.eks. `issues`)
   - **Entity name** — primær entity (f.eks. `Issue`)
   - **Kort beskrivelse** — én sætning om modulet
   - **Use cases** — en liste af brugerhistorier (mindst 3-5 stk.)
   - **Roller og rettigheder** — hvem har adgang til hvad?
   - **Commands** — modulets kommandoer til command-systemet
   - **Ekstra entity-felter** — yderligere felter udover standard `title` og `description` (med Zod- og Prisma-syntaks)
   - **Integrationer** — eventuelle hooks til Activity Log, Notifications, Blob Storage osv.

2. **Opret opskriftsmappen.**
   Opret mappen `recipies/<slug>/` (inde i `recipies`-mappen).

3. **Opret `prompt.md`.**
   Opret filen `recipies/<slug>/prompt.md` med følgende skabelon (tilpas alle `<placeholders>`):

   ```markdown
   # <emoji> <Kokkens Titel> (<Kort Beskrivelse> Recipe)

   Welcome to the **<Kokkens Titel>** recipe! 🧑‍🍳 <Én sætning der sælger modulets koncept>. It is designed to be a seamlessly integrated module running on the Surdej framework.

   ## 🥘 Core Ingredients (Use Cases & User Stories)

   - **<Use Case 1>**: As a <rolle>, I want to <handling> so that <værdi>.
   - **<Use Case 2>**: ...
   <!-- Mindst 3-5 use cases -->

   ## 🛡️ Security & Navigation (Access Control & Commands)

   - **Roles & Permissions**:
     - `admin`, `system`, or `maintainer`: <Beskriv fuld adgang>
     - `member`: <Beskriv begrænset adgang>
   - **Command System**:
     - `module.<subject>.list`: <Beskrivelse> (Icon: `<Ikon>`)
     - `module.<subject>.create`: <Beskrivelse> (Icon: `Plus`)
   - **Blob Storage & Media**:
     <Beskriv eventuel blob-integration, eller fjern sektionen>
   - **Other Extensions**:
     <Beskriv eventuelle hooks til Activity Log, Notifications osv.>

   ## 🍽️ The Plating (Definitions of Done)

   - [ ] A complete vertical-slice module (`<member>-<subject>`) is scaffolded with `shared`, `worker`, and `ui` packages.
   - [ ] The `<Entity>` entity is modeled in Prisma with fields for `title`, `description`, <og ekstra felter>.
   - [ ] Validation is handled using strict Zod schemas and shared DTOs.
   - [ ] The Fastify backend supports standard CRUD REST API endpoints (`GET`, `POST`, `PUT`, `DELETE`).
   - [ ] <Eventuelle ekstra DoD-punkter for blob storage, worker, osv.>
   - [ ] The worker node properly registers itself and its heartbeats with NATS.
   - [ ] The React UI provides a `<Entity>List` component and a `<Entity>Form` component using a custom `useModuleApi` hook.
   - [ ] Application commands (`MODULE_COMMANDS`) and sidebar items (`MODULE_SIDEBAR_ITEMS`) are registered in the UI package.

   ## 🧑‍🍳 The Method (AI Chef Instructions)

   Dear AI Chef, please prepare this module by following the exact workflow instructions located here:
   `/Users/niels/Code/surdej-v1/.surdej/agents/workflows/surdej-newmodule.md`

   ### Prep Work (Step 1 parameters):
   Use the following answers for the initial interview:
   1. **Member name**: `<member>`
   2. **Subject**: `<subject>`
   3. **Entity name**: `<Entity>`
   4. **Description**: <Kort beskrivelse af modulet>.

   ### Extra Spices (Entity Additions):
   When creating the `shared/src/schemas.ts` and `worker/prisma/schema/<member>_<subject>.prisma` files, please extend the standard entity with a couple of additional fields:

   **Zod Schema Additions:**
   ```typescript
   <Zod-felter her>
   ```

   **Prisma Schema Additions:**
   ```prisma
   <Prisma-felter her>
   ```

   Follow all workflow steps strictly from Step 1 through Step 7. **Bon Appétit!** Let's get cooking! ✨
   ```

4. **Opret `README.md`.**
   Opret filen `recipies/<slug>/README.md` med følgende skabelon:

   ```markdown
   <div align="center">

   # <emoji> <Kokkens Titel>
   ### *<Tagline — kort, fængende undertitel>*

   [![Recipe Status: Ready to Cook](https://img.shields.io/badge/Recipe%20Status-Ready%20to%20Cook-success?style=for-the-badge)](prompt.md)
   [![Powered by Surdej](https://img.shields.io/badge/Powered%20By-Surdej--Framework-orange?style=for-the-badge)](#)

   </div>

   ---

   ## 🍽️ What's on the Menu?

   <2-3 sætninger der sælger modulets koncept med entusiasme og emojis.>

   ## ✨ Signature Features

   - <emoji> **<Feature 1>**: <Beskrivelse>
   - <emoji> **<Feature 2>**: <Beskrivelse>
   <!-- Mindst 5-7 features -->

   ---

   ## 👨‍🍳 How to Cook This Recipe

   Ready to add <Kokkens Titel> to your project? It's as simple as feeding the recipe to the AI Chef!

   1. Open up your Surdej agent or terminal.
   2. Hand the chef the super prompt located in [prompt.md](./prompt.md) and ask it to execute the recipe.
   3. The AI will immediately run the `surdej-newmodule.md` workflow, using the specifications to scaffold:
      - The React Frontend UI components
      - The Fastify backend APIs
      - The Prisma Database schemas
      - The Zod validation and NATS worker connectivity
   4. *Voila!* <Kort beskrivelse af resultatet>.

   ---

   ### [👉 View the Super Prompt (prompt.md)](./prompt.md) to start cooking today!
   ```

5. **Verificér resultatet.**
   Bekræft at begge filer er oprettet:
   - [ ] `recipies/<slug>/prompt.md` eksisterer med alle sektioner udfyldt
   - [ ] `recipies/<slug>/README.md` eksisterer med salgsbeskrivelse
   - [ ] Alle `<placeholders>` er erstattet med faktisk indhold
   - [ ] `prompt.md` refererer korrekt til `surdej-newmodule.md` workflowen
   - [ ] Ekstra entity-felter er angivet i både Zod og Prisma syntaks

6. **Opsummér.**
   Giv en kort opsummering:

   ```
   ✅ Ny opskrift oprettet: recipies/<slug>/
   📄 Super prompt: recipies/<slug>/prompt.md
   📖 Salgsbeskrivelse: recipies/<slug>/README.md
   🧑‍🍳 Klar til at blive kørt mod surdej-newmodule.md
   ```
