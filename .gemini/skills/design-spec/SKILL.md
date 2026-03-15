---
name: design-spec
description: >
  Generate a structured design specification before designing. Use when starting
  any design task (slides, social media, UI/UX, process diagrams) or when the user
  asks for a design spec, brief, or design document. Invokable standalone via
  /design-spec or auto-detected by design agents. Triggers on: "spec de diseno",
  "design spec", "brief de diseno", "quiero disenar", or when a design agent needs
  a spec before starting work.
metadata:
  author: Luis Perez
  version: "1.0"
---

# Design Spec Skill

Generate structured design specifications as Markdown files before any design agent starts working. Ensures alignment between user expectations and design output.

## When to Use

- Before starting any design task (slides, social media, UI/UX, diagrams)
- When the user asks for a design spec, brief, or design document
- When a design agent detects no existing spec in `specs/`

## Project Types

| Type | Agent | Reference |
|------|-------|-----------|
| `slides` | slide-designer | [references/slides.md](references/slides.md) |
| `social-media` | social-media-designer | [references/social-media.md](references/social-media.md) |
| `ui-ux` | ui-ux-designer | [references/ui-ux.md](references/ui-ux.md) |
| `process-diagram` | process-diagram-analyst | [references/process-diagram.md](references/process-diagram.md) |

## Core Flow

### Step 1: Detect Project Type

Determine the type from one of these sources (in priority order):
1. **Calling agent** — if invoked by an agent, map automatically (slide-designer → slides, etc.)
2. **User's message** — parse for explicit type mentions
3. **Ask** — if unclear, present multiple choice:

> Que tipo de diseno necesitas?
> A) Presentacion / Slides
> B) Post de redes sociales
> C) Interfaz UI/UX (web/mobile)
> D) Diagrama de proceso

### Step 2: Brief (One Question at a Time)

Ask these 4 base questions sequentially:

1. **Objetivo**: Cual es el proposito de este diseno? Que quieres lograr?
2. **Audiencia**: Para quien es? Describe tu publico objetivo.
3. **Tono/Estilo**: Que estilo buscas? (formal, creativo, corporativo, startup, minimalista, bold...)
4. **Marca/Branding**: Tienes branding existente? (colores, logo, tipografia). Si no, lo definimos.

Then load the reference file for the detected type (`references/{type}.md`) and ask the **type-specific questions** listed there. Total questions should be 5-8 (4 base + 1-4 type-specific).

**If the user cancels mid-brief** (e.g., "dejalo", "mejor empieza directo"): Do NOT write a spec file. If called by an agent, the agent proceeds with whatever context was gathered conversationally.

### Step 3: Visual Inspiration (Optional)

Ask once:

> Quieres que busque referencias visuales para enriquecer la spec?

- **Yes** — Use Pencil MCP tools `get_style_guide_tags` and `get_style_guide` to find relevant style references. If Pencil is not available (no active editor), generate a textual moodboard instead: describe 2-3 visual directions with color palette, typography feel, and layout style in words.
- **No** — Continue with brief only. Leave section 7 empty in the spec.

### Step 4: Generate Spec

1. Ensure `specs/` directory exists at project root. Create it if it doesn't.
2. Build the spec using the **Base Template** below.
3. Load the type reference file and apply its rules:
   - **add**: Insert type-specific sections into section 8
   - **omit**: Remove listed base sections entirely
   - **replace**: Swap a base section with the type-specific version
4. Generate suggested content with 2-3 copy alternatives for key elements (headlines, CTAs).
5. Write to `specs/{YYYY-MM-DD}-{project-name}.md`

### Step 5: Present and Confirm

Show a brief summary of the spec to the user:
- Project name and type
- Key visual decisions (palette, typography)
- Layout overview
- File path

Confirm the spec is ready for agent use.

### Existing Spec Handling

When checking for existing specs (called by agents or standalone):
- If a spec exists for this project, present a summary and ask:
  > Ya existe una spec para este proyecto ({filename}). Quieres: A) Usarla tal cual, B) Actualizarla, C) Crear una nueva?
- If the user chooses A, skip spec generation. If B, load and modify. If C, generate fresh.

## Base Template

The generated `.md` file follows this structure:

```markdown
# Design Spec: {Nombre del Proyecto}
> Tipo: {slides|social-media|ui-ux|process-diagram}
> Fecha: {YYYY-MM-DD}
> Estado: Draft

## 1. Brief
- **Objetivo**: {respuesta del usuario}
- **Audiencia**: {respuesta del usuario}
- **Tono/Estilo**: {respuesta del usuario}
- **Marca/Branding**: {respuesta del usuario}

## 2. Sistema Visual
- **Paleta de colores**:
  - Primario: {hex + nombre}
  - Secundario: {hex + nombre}
  - Acento: {hex + nombre}
  - Neutros: {hex claro, hex medio, hex oscuro}
- **Tipografia**:
  - Headings: {fuente, peso, escala}
  - Body: {fuente, peso, tamano base}
- **Espaciado**: {sistema de grid, padding/margins base}
- **Bordes y sombras**: {border-radius, estilo de sombras}
- **Iconografia**: {estilo, libreria sugerida}

## 3. Layout y Estructura
{Descripcion textual del wireframe: secciones, orden, jerarquia visual.
Usa indentacion o listas para representar la jerarquia de contenedores.}

## 4. Contenido
### Textos principales
{Copy sugerido para cada seccion del layout}

### Alternativas de copy
{Para cada elemento clave (headline, CTA, subtitulo), 2-3 variantes:}
- **Headline opcion A**: ...
- **Headline opcion B**: ...
- **Headline opcion C**: ...

## 5. Estados e Interacciones
{Hover, active, disabled, empty states, loading, error — segun aplique al tipo}

## 6. Responsive
{Breakpoints y como se adapta el layout en cada uno}

## 7. Referencias Visuales
{Solo si el usuario acepto — style guides consultados, moodboard textual, direcciones visuales}

## 8. Secciones Especificas del Tipo
{Contenido cargado desde references/ — varia segun el tipo de proyecto}

## 9. Checklist de Validacion
- [ ] Brief completo y aprobado
- [ ] Paleta de colores definida con hex
- [ ] Tipografia seleccionada
- [ ] Layout documentado con jerarquia
- [ ] Contenido con alternativas de copy
- [ ] Responsive considerado (si aplica)
- [ ] Referencias visuales incluidas (si aplica)
- [ ] Secciones especificas del tipo completas
```

## Reference File Format

Each file in `references/` follows this structure:

```markdown
# {Type Name} — Design Spec Reference

## Type-Specific Questions
{1-4 additional questions to ask during the brief}

## Sections to Add
{Content for section 8 of the base template}

## Section Rules
- omit: [list of base sections to remove]
- replace: [list of base sections to swap with type-specific versions, include the replacement]

## Validation Checklist Additions
{Extra checklist items for section 9}
```
