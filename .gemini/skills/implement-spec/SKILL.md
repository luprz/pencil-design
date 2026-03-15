---
name: implement-spec
description: >
  Implement a design spec in Pencil. Takes a spec from /specs/, configures
  the visual system (variables/tokens) in the active .pen file, and dispatches
  the appropriate design agent to build the design. Requires an open .pen file.
  Triggers on: "implementa la spec", "implement spec", "construye el diseno",
  "build the design", or after a design-spec has been created.
metadata:
  author: Luis Perez
  version: "1.0"
---

# Implement Spec Skill

Orchestrator that bridges design specs to Pencil implementation. Configures the visual system and dispatches the right agent.

## When to Use

- After a design spec has been created with `design-spec`
- When the user wants to implement/build a spec in Pencil
- When an agent needs to materialize a spec into a `.pen` file

## Prerequisites

- A `.pen` file must be open in the editor
- A spec file must exist in `specs/` (created by `design-spec`)

## Agent Mapping

| Spec Type | Agent |
|-----------|-------|
| `slides` | `slide-designer` |
| `social-media` | `social-media-designer` |
| `ui-ux` | `ui-ux-designer` |
| `process-diagram` | `process-diagram-analyst` |

## Flow

### Step 1: Validate Editor State

Call `pencil get_editor_state`.

- No `.pen` open → STOP: "Abre un archivo .pen antes de usar esta skill."
- `.pen` open → proceed.

### Step 2: Locate Spec

Priority order:

1. **User provides path** → use it (e.g., `specs/2026-03-14-landing.md`)
2. **Search `specs/`** at project root (git root or dir containing `.claude/`) → find most recent `.md`. If multiple, list and ask user to choose.
3. **No specs** → STOP: "No hay spec en /specs/. Usa /design-spec primero."

### Step 3: Read and Parse Spec

Read the spec file. Extract:

- **Type**: from the `> Tipo:` line
- **Sistema Visual** (Section 2): colors (hex), typography, spacing, borders
- **Referencias Visuales** (Section 7): style guide references if present
- **Full content**: to pass to the agent

### Step 4: Configure Visual System in Pencil

**4a.** Call `pencil get_variables` to read existing tokens.

**4b.** Map spec → Pencil variables using this table. Apply direct values from the spec. For derived values, calculate automatically.

| Spec Field | Pencil Variable | Derivation |
|------------|-----------------|------------|
| Paleta → Primario | `primary` | Direct |
| Paleta → Primario | `primary-foreground` | Auto: white if primary is dark, black if light |
| Paleta → Secundario | `secondary` | Direct |
| Paleta → Secundario | `secondary-foreground` | Auto: contrast against secondary |
| Paleta → Acento | `accent` | Direct |
| Paleta → Acento | `accent-foreground` | Auto: contrast against accent |
| Paleta → Neutro claro | `background` | Direct |
| Paleta → Neutro medio | `muted` | Direct |
| Paleta → Neutro medio | `muted-foreground` | Auto: readable on muted |
| Paleta → Neutro oscuro | `foreground` | Direct |
| (derived) | `card` | Same as background |
| (derived) | `card-foreground` | Same as foreground |
| (derived) | `border` | Auto: between muted and background |
| (derived) | `ring` | Same as primary |
| (derived) | `destructive` | Default `#EF4444`, override if spec provides |
| Tipografia → Headings | `font-sans` | Direct (primary font) |
| Tipografia → Body mono | `font-mono` | Direct if provided, else skip |
| Bordes → border-radius | `radius-sm` | Auto: radius-md / 2 |
| Bordes → border-radius | `radius-md` | Direct |
| Bordes → border-radius | `radius-lg` | Auto: radius-md * 1.5 |
| Bordes → border-radius | `radius-xl` | Auto: radius-md * 2 |

**4c.** Call `pencil set_variables` to apply. **Merge** with existing variables — do NOT overwrite tokens not in the spec.

### Step 5: Load Style Guide (Conditional)

Only if Section 7 (Referencias Visuales) has content:

1. Call `pencil get_style_guide_tags` to find matching tags
2. Call `pencil get_style_guide` with relevant tags

If Section 7 is empty → skip entirely.

### Step 6: Dispatch Agent

Map spec type → agent (see Agent Mapping table).

Use the **Agent tool** to launch the agent as a subagent (synchronous). Pass this prompt:

```
Implementa el siguiente diseno en el archivo .pen activo.

## Contexto
- Las variables/tokens del sistema visual ya estan configurados en el archivo .pen.
- Carga la skill `frontend-design` para obtener la direccion estetica.
- Usa la skill `pencil-design` para seguir las mejores practicas de diseno en Pencil.
- NO necesitas crear las variables — ya existen.

## Instrucciones
1. Lee el spec completo a continuacion
2. Implementa el layout y estructura descrito en "Layout y Estructura"
3. Aplica el contenido de "Contenido" (usa la opcion A de las alternativas de copy a menos que el usuario indique otra)
4. Implementa los estados e interacciones de "Estados e Interacciones" (si existe en la spec)
5. Considera el responsive de "Responsive" (si existe en la spec)
6. Implementa las "Secciones Especificas del Tipo" (si existen en la spec)
7. Al terminar, toma un screenshot final del resultado completo

## Spec Completa
{contenido completo del archivo de spec}
```

### Step 7: Final Verification

After the agent completes:

1. Call `pencil get_screenshot` on the root artboard
2. Present to the user with summary:
   - Spec implemented: `{filename}`
   - Type: `{type}`
   - Variables configured: `{count}` tokens
   - Agent used: `{agent name}`

## Error Handling

| Error | Action |
|-------|--------|
| No `.pen` file open | STOP: "Abre un archivo .pen antes de usar esta skill." |
| No specs in `specs/` | STOP: "No hay spec. Usa /design-spec primero." |
| Multiple specs, no user choice | List files, ask user to choose |
| Spec type not recognized | Ask user which agent to use |
| Agent fails mid-implementation | Surface error, suggest manual continuation |
| `set_variables` fails | Log warning, continue — agent can set manually |
