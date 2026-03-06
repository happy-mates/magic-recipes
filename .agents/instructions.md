# Work Instructions — Agent Guidelines

> **Canonical source:** All agent instructions and workflows now live in `.happymates/`.
> See `.happymates/instructions/general.md` for conventions.

This file exists for compatibility with Copilot's `.agents/` discovery.
The canonical definitions are maintained under `.happymates/`.

## Structure

```
.happymates/instructions/  ← Agent instructions (canonical)
.happymates/workflows/     ← Agent workflows (canonical)
.agents/                   ← Compatibility references (this folder)
.github/prompts/           ← GitHub Copilot prompt files (references)
happymates.dk/             ← Domain-specific SOPs
```

## Available Workflows

| Command | Canonical File | Description |
|---------|----------------|-------------|
| `/happy-help` | `.happymates/workflows/happy-help.md` | Analysér og behandl en support-email fra help@happymates.dk |
| `/happy-new-workflow` | `.happymates/workflows/happy-new-workflow.md` | Opret en ny agent-workflow med korrekt struktur og registrering |
| `/happy-blob-sync` | `.happymates/workflows/happy-blob-sync.md` | Synkronisér support-emails fra Azure Blob Storage til lokal mappe |
| `/happy-new-recipe` | `.happymates/workflows/happy-new-recipe.md` | Opret en ny Surdej-modul opskrift (super prompt) med korrekt mappestruktur og skabelon |
| `/happy-tell-me` | `.happymates/workflows/happy-tell-me.md` | Forklar hvad projektet gør — giv et overblik og spørg hvad brugeren vil dykke ned i |
| `/happy-new-tool` | `.happymates/workflows/happy-new-tool.md` | Opret et nyt agent-tool med korrekt struktur, skabelon og registrering |

## Conventions

- All agent instructions and workflows **must** be placed under `.happymates/` — see `.happymates/instructions/general.md`
- All instructions are written in **Danish**
- Each SOP has its own folder with a `README.md` as the main document
- Workflows define step-by-step procedures for Copilot to execute
- Files in `.agents/` and `.github/prompts/` **reference** the canonical definitions in `.happymates/`
