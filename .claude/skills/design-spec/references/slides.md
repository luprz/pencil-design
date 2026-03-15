# Slides — Design Spec Reference

## Type-Specific Questions

1. **Numero de slides**: Cuantas slides necesitas aproximadamente?
2. **Tipo de presentacion**: Que tipo es? (pitch deck, reporte de resultados, keynote, educativa, propuesta comercial)
3. **Datos/Metricas**: Vas a incluir datos, graficas o metricas? Cuales?

## Sections to Add

Estas secciones se insertan en la seccion 8 (Secciones Especificas del Tipo):

### Estructura del Deck
{Listado ordenado de slides con proposito de cada una}

| # | Slide | Proposito |
|---|-------|-----------|
| 1 | Portada | Primera impresion, titulo + branding |
| 2 | Agenda/Indice | Orientar a la audiencia sobre el contenido |
| ... | ... | ... |
| N | Cierre/CTA | Call to action final |

### Specs por Slide
Para cada slide documentar:
- **Proposito**: Que comunica esta slide
- **Layout**: Descripcion del layout (full bleed, split, centrado, grid...)
- **Elementos**: Lista de elementos visuales (titulo, subtitulo, imagen, grafica, icono...)
- **Contenido sugerido**: Texto para cada elemento
- **Notas de diseno**: Consideraciones especiales (animacion de entrada, transicion...)

### Guia de Datos y Metricas
Si la presentacion incluye datos:
- **Tipo de visualizacion**: Bar chart, line chart, pie chart, tabla, big number...
- **Datos clave**: Numeros o metricas a destacar
- **Contexto**: Comparativa, tendencia, snapshot...
- **Jerarquia**: Que dato es el protagonista vs. soporte

### Transiciones y Animaciones
- **Entre slides**: Tipo de transicion sugerida (fade, slide, none)
- **Dentro de slides**: Aparicion de elementos (secuencial, simultanea)

## Section Rules
- omit: [5. Estados e Interacciones, 6. Responsive]

## Validation Checklist Additions
- [ ] Estructura del deck definida con proposito por slide
- [ ] Datos/metricas con tipo de visualizacion asignado
- [ ] Transiciones definidas
- [ ] Portada y cierre con impacto visual
