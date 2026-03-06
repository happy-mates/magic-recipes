---
description: Opret en ny agent-workflow i .happymates/ med korrekt struktur og registrering
---

# Opret ny workflow — happy-new-workflow

Denne workflow guider dig igennem oprettelsen af en ny agent-workflow i dette repository, så den følger den etablerede konvention.

## Brug

```
/happy-new-workflow <kort-navn> "<beskrivelse>"
```

- `<kort-navn>` — filnavn-venligt navn med bindestreger (f.eks. `happy-onboard`)
- `<beskrivelse>` — kort dansk beskrivelse af workflowens formål

## Trin

1. **Bekræft input.**
   Sørg for at du har modtaget:
   - Et kort navn (slug) til workflowen — brug formatet `happy-<navn>`
   - En kort beskrivelse på **dansk**

   Hvis input mangler, spørg brugeren.

2. **Læs konventionerne.**
   Læs `.happymates/instructions/general.md` for at forstå den gældende struktur og regler.
   Husk:
   - Kanonisk workflow-fil placeres i `.happymates/workflows/`
   - Kompatibilitetsreferencer oprettes i `.agents/workflows/` og `.github/prompts/`
   - Alt skrives på **dansk**

3. **Opret den kanoniske workflow-fil.**
   Opret filen `.happymates/workflows/<kort-navn>.md` med følgende skabelon:

   ```markdown
   ---
   description: <beskrivelse>
   ---

   # <Titel> — <kort-navn>

   <Introduktion der forklarer hvad workflowen gør.>

   ## Brug

   ​```
   /<kort-navn> <eventuelle parametre>
   ​```

   ## Kontekst

   <Links til relevante SOPs eller dokumentation i repositoryet.>

   ## Trin

   1. **<Første trin>**
      <Detaljer>

   2. **<Andet trin>**
      <Detaljer>

   <!-- Tilføj så mange trin som nødvendigt -->
   ```

   Sørg for at:
   - Frontmatter `description` er udfyldt
   - Alle trin er nummererede og har fed overskrift
   - Relevante SOPs og skabeloner er linket

4. **Opret kompatibilitetsreference i `.agents/workflows/`.**
   Opret filen `.agents/workflows/<kort-navn>.md`:

   ```markdown
   ---
   description: <beskrivelse>
   ---

   > **This is a compatibility reference.** The canonical workflow is at `.happymates/workflows/<kort-navn>.md`.

   Please execute the workflow defined in `.happymates/workflows/<kort-navn>.md`.
   ```

5. **Opret prompt-fil i `.github/prompts/`.**
   Opret filen `.github/prompts/<kort-navn>.prompt.md`:

   ```markdown
   ---
   name: <kort-navn>
   description: <beskrivelse>
   ---

   > **Canonical source:** `.happymates/workflows/<kort-navn>.md`

   Please execute the workflow defined in `.happymates/workflows/<kort-navn>.md`.
   ```

6. **Registrér workflowen i oversigterne.**
   Opdatér følgende filer med den nye workflow:

   - `.happymates/instructions/general.md` — tilføj en ny række i tabellen under **Available Workflows**:
     ```
     | `/<kort-navn>` | `workflows/<kort-navn>.md` | <beskrivelse> |
     ```

   - `.agents/instructions.md` — tilføj en ny række i tabellen under **Available Workflows**:
     ```
     | `/<kort-navn>` | `.happymates/workflows/<kort-navn>.md` | <beskrivelse> |
     ```

   - `.happymates/instructions/general.md` — opdatér **Repository Structure** blokken med den nye fil.

   - **`README.md` (repository root)** — tilføj en ny række i tabellen under **Slash-kommandoer (`/happy-*`)**:
     ```
     | `/<kort-navn>` | <beskrivelse> |
     ```
     Denne tabel skal altid holdes ajour med alle tilgængelige `/happy-*` prompts.

7. **Verificér.**
   Bekræft at alle filer er oprettet korrekt:
   - [ ] `.happymates/workflows/<kort-navn>.md` eksisterer med fuld workflow
   - [ ] `.agents/workflows/<kort-navn>.md` eksisterer som reference
   - [ ] `.github/prompts/<kort-navn>.prompt.md` eksisterer som reference
   - [ ] Tabellen i `.happymates/instructions/general.md` er opdateret
   - [ ] Tabellen i `.agents/instructions.md` er opdateret
   - [ ] Tabellen i `README.md` (root) er opdateret med den nye `/happy-*` prompt

8. **Opsummér.**
   Giv en kort opsummering:

   ```
   ✅ Ny workflow oprettet: /<kort-navn>
   📄 Kanonisk fil: .happymates/workflows/<kort-navn>.md
   🔗 Referencerl: .agents/workflows/<kort-navn>.md, .github/prompts/<kort-navn>.prompt.md
   📋 Oversigter opdateret
   ```
