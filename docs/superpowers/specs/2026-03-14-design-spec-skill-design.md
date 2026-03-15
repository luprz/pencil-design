# Design Spec Skill — Specification

> Date: 2026-03-14
> Status: Draft
> Author: Luis + Claude

## Summary

A skill (`design-spec`) that generates structured design specifications as Markdown files before any agent starts designing. It works standalone via `/design-spec` and is auto-invoked by the 4 design agents (slide-designer, social-media-designer, ui-ux-designer, process-diagram-analyst).

## Problem

Agents start designing without a formalized brief, leading to:
- Misalignment between user expectations and output
- Inconsistent quality across different agent types
- Repeated back-and-forth to clarify requirements
- No reusable artifact documenting design decisions

## Architecture

### File Structure

```
.claude/skills/design-spec/
├── SKILL.md                        # Core flow + base template
├── references/
│   ├── slides.md                   # Slide-specific spec sections
│   ├── social-media.md             # Social media-specific spec sections
│   ├── ui-ux.md                    # UI/UX-specific spec sections
│   └── process-diagram.md          # Diagram-specific spec sections
```

### Output

Specs are written to `/specs/{YYYY-MM-DD}-{project-name}.md`.

## SKILL.md Design

### Frontmatter

```yaml
name: design-spec
description: >
  Generate a structured design specification before designing. Use when starting
  any design task (slides, social media, UI/UX, process diagrams) or when the user
  asks for a design spec, brief, or design document. Invokable standalone via
  /design-spec or auto-detected by design agents.
```

### Core Flow

```
1. Detect project type
   ├── Explicit from user ("spec para slides")
   ├── Inferred from calling agent (slide-designer → slides)
   └── Ask with multiple choice if unclear:
       A) Presentacion/Slides
       B) Post de redes sociales
       C) Interfaz UI/UX (web/mobile)
       D) Diagrama de proceso

2. Brief (3-5 questions, one at a time)
   ├── Objetivo/proposito
   ├── Audiencia
   ├── Tono/estilo (formal, creativo, corporativo, startup...)
   ├── Marca/branding existente (colores, logo, tipografia)
   └── Type-specific questions (loaded from references/)

3. Visual inspiration (optional)
   └── Ask: "Quieres que busque referencias visuales?"
       ├── Yes → pencil get_style_guide_tags + get_style_guide
       └── No → continue with brief only

4. Generate spec
   ├── Base sections (common to all types)
   ├── Type-specific sections (from references/)
   ├── Suggested content + copy alternatives
   └── Write to /specs/{YYYY-MM-DD}-{project-name}.md

5. Present summary to user
   └── Confirm spec is ready for agent use
```

### Base Template (all types)

```markdown
# Design Spec: {Project Name}
> Type: {slides|social-media|ui-ux|process-diagram}
> Date: {YYYY-MM-DD}
> Status: Draft

## 1. Brief
- **Objetivo**: ...
- **Audiencia**: ...
- **Tono/Estilo**: ...
- **Marca/Branding**: ...

## 2. Sistema Visual
- **Paleta de colores**: primario, secundario, acento, neutros (hex)
- **Tipografia**: fuente headings, fuente body, escala
- **Espaciado**: sistema de grid, padding/margins base
- **Bordes y sombras**: border-radius, estilo de sombras
- **Iconografia**: estilo de iconos, libreria sugerida

## 3. Layout y Estructura
{Wireframe textual: secciones, orden, jerarquia}

## 4. Contenido
### Textos principales
{Copy sugerido para cada seccion}

### Alternativas de copy
{2-3 variantes para headlines, CTAs, elementos clave}

## 5. Estados e Interacciones
{Hover, active, disabled, empty states, loading, error}

## 6. Responsive
{Breakpoints y adaptacion del layout}

## 7. Referencias Visuales
{Solo si el usuario acepto — style guides, moodboard textual}

## 8. Secciones Especificas
{Cargadas desde references/ segun el tipo}

## 9. Checklist de Validacion
- [ ] Brief completo
- [ ] Paleta definida
- [ ] Tipografia seleccionada
- [ ] Layout documentado
- [ ] Contenido con alternativas
- [ ] Responsive considerado
```

## References Design

### references/slides.md

Adds these sections to the base template:
- **Estructura del deck**: portada, agenda, secciones, conclusion, CTA
- **Specs por slide**: proposito, layout individual, transiciones
- **Guia de datos/metricas**: como presentar numeros, graficas, comparativas

Omits from base: Secciones 5 (Estados e Interacciones) y 6 (Responsive)

### references/social-media.md

Adds:
- **Plataforma objetivo**: dimensiones, formato, restricciones
- **Copy por plataforma**: limites de caracteres, hashtags, CTA
- **Calendario sugerido**: mejor horario de publicacion
- **Serie/Campana**: coherencia entre posts si aplica

Omits from base: Secciones 5 (Estados e Interacciones) y 6 (Responsive)

### references/ui-ux.md

Adds:
- **Mapa de pantallas**: listado de screens y flujo de navegacion
- **Componentes clave**: que componentes del design system usar
- **Accesibilidad**: contraste, ARIA, semantica HTML
- **Animaciones/Transiciones**: micro-interacciones sugeridas

Keeps all base sections.

### references/process-diagram.md

Adds:
- **Tipo de diagrama**: flowchart, swimlane, fishbone, mind map, etc.
- **Actores/Participantes**: quien interviene en cada paso
- **Convenciones visuales**: formas, colores por categoria, leyenda
- **Alcance**: inicio/fin del proceso, que queda fuera

Omits from base: Seccion 2 simplificada (solo colores + formas), Secciones 5, 6, y alternativas de copy en Seccion 4.

## Agent Integration

Each agent gets 3 lines added at the start of its workflow:

```
Antes de comenzar cualquier diseno, verifica si existe una spec en /specs/ para este proyecto.
Si no existe, invoca la skill `design-spec` para crear una.
Si ya existe, usala como guia para tu trabajo.
```

Type auto-detection per agent:
- `slide-designer` → `slides`
- `social-media-designer` → `social-media`
- `ui-ux-designer` → `ui-ux`
- `process-diagram-analyst` → `process-diagram`

## Design Decisions

1. **Enfoque B (base + references)** over monolithic or per-agent skills — balances context window efficiency with extensibility. Same pattern as `pencil-design` skill.

2. **Markdown output over .pen** — specs are text artifacts for alignment, not visual prototypes. Agents handle the visual work after.

3. **Optional visual inspiration** — avoids forcing Pencil tool usage when user has clear vision, but enriches the spec when they want it.

4. **Copy alternatives** — reduces iteration cycles by presenting options upfront for key elements.

5. **Agent integration is lightweight** — 3 lines per agent, no structural changes. Agents retain autonomy in how they use the spec.
