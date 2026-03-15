# UI/UX — Design Spec Reference

## Type-Specific Questions

1. **Tipo de interfaz**: Que estas disenando? (landing page, dashboard, formulario, app mobile, web app, componente, pagina interna)
2. **Framework/Stack**: Hay algun framework definido? (React, Next.js, Vue, Svelte, HTML/CSS, mobile nativo)
3. **Design system existente**: Usas algun design system? (Material, shadcn/ui, propio, ninguno)
4. **Pantallas/Flujo**: Cuantas pantallas o pasos tiene el flujo?

## Sections to Add

Estas secciones se insertan en la seccion 8 (Secciones Especificas del Tipo):

### Mapa de Pantallas
{Listado de todas las pantallas/vistas con su relacion}

| Pantalla | Proposito | Navega a |
|----------|-----------|----------|
| Home | Punto de entrada | Dashboard, Profile, Settings |
| Dashboard | Vista principal de datos | Detail, Export |
| ... | ... | ... |

### Flujo de Navegacion
{Descripcion del flujo de usuario principal: paso a paso desde entrada hasta objetivo completado}

### Componentes Clave
Para cada componente principal:
- **Nombre**: Nombre del componente
- **Tipo**: Boton, card, formulario, tabla, modal, nav, sidebar...
- **Design system**: Si existe en el design system, cual usar. Si no, describir.
- **Variantes**: Estados y variaciones (primary/secondary, sizes, con/sin icono)

### Accesibilidad
- **Contraste**: Ratio minimo (4.5:1 AA o 7:1 AAA)
- **Navegacion por teclado**: Tab order, focus visible, atajos
- **Semantica HTML**: Landmarks, headings, ARIA labels
- **Lectores de pantalla**: Alt text, live regions, anuncios

### Animaciones y Transiciones
- **Micro-interacciones**: Hover, focus, click feedback
- **Transiciones de pagina**: Tipo y duracion
- **Loading states**: Skeleton screens, spinners, progress bars
- **Libreria sugerida**: CSS transitions, Framer Motion, etc.

## Section Rules
- omit: [] (UI/UX keeps all base sections)

## Validation Checklist Additions
- [ ] Mapa de pantallas completo
- [ ] Flujo de navegacion documentado
- [ ] Componentes mapeados al design system
- [ ] Accesibilidad WCAG 2.1 AA considerada
- [ ] Estados interactivos definidos (hover, focus, active, disabled, loading, error, empty)
- [ ] Breakpoints responsive definidos (mobile 375, tablet 768, desktop 1280+)
