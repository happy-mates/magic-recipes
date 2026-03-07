# Happymates — General Agent Instruction

This repository follows a standardised convention for agent workflows and instructions.

## Convention

All agent-related content **must** be placed under the `.happymates/` directory:

```
.happymates/
  instructions/   ← Agent instructions (guidelines, conventions, context)
  workflows/      ← Agent workflows (step-by-step procedures / slash commands)
  
```

### Rules

1. **Instructions** live in `.happymates/instructions/`.
   These describe guidelines, conventions, and background context that agents should follow.

2. **Workflows** live in `.happymates/workflows/`.
   These define concrete, step-by-step procedures that agents execute (e.g. slash-command handlers).

3. **Recipes** (Surdej module configurations/prompts) must be placed in the `recipies/` directory at the project root.

4. External agent configuration files (`.agents/`, `.github/prompts/`, etc.) should **reference** the canonical definitions in `.happymates/` rather than duplicating content.



6. **When a new `/happy-*` slash prompt is created**, the slash-kommandoer table in `README.md` (repository root) **must** be updated with the new command and its description. This ensures the root README always reflects all available prompts.

## Available Workflows

| Command | File | Description |
|---------|------|-------------|
| `/happy-new-workflow` | `workflows/happy-new-workflow.md` | Opret en ny agent-wor kflow med korrekt struktur og registrering |
| `/happy-new-recipe` | `workflows/happy-new-recipe.md` | Opret en ny Surdej-modul opskrift (super prompt) med korrekt mappestruktur og skabelon |
| `/happy-tell-me` | `workflows/happy-tell-me.md` | Forklar hvad projektet gør — giv et overblik og spørg hvad brugeren vil dykke ned i |


