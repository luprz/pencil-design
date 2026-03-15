# Process Diagram — Design Spec Reference

## Type-Specific Questions

1. **Tipo de diagrama**: Que tipo necesitas? (flowchart, swimlane, fishbone/Ishikawa, mind map, state diagram, sequence diagram, arquitectura)
2. **Actores**: Quienes participan en el proceso? (personas, sistemas, equipos)
3. **Alcance**: Donde empieza y donde termina el proceso?

## Sections to Add

Estas secciones se insertan en la seccion 8 (Secciones Especificas del Tipo):

### Tipo de Diagrama
- **Tipo seleccionado**: {flowchart|swimlane|fishbone|mind map|state|sequence|architecture}
- **Justificacion**: Por que este tipo es el mas adecuado para representar este proceso
- **Complejidad estimada**: Simple (5-10 nodos), Medio (10-25 nodos), Complejo (25+ nodos, considerar dividir)

### Actores y Participantes
| Actor | Tipo | Rol en el proceso |
|-------|------|-------------------|
| {nombre} | Persona/Sistema/Equipo | {descripcion de su participacion} |

### Alcance del Proceso
- **Punto de inicio**: {evento o condicion que inicia el proceso}
- **Punto de fin**: {resultado o estado final}
- **Fuera de alcance**: {que explicitamente NO incluye este diagrama}
- **Supuestos**: {condiciones que se asumen como verdaderas}

### Convenciones Visuales
| Forma | Significado | Color |
|-------|-------------|-------|
| Rectangulo | Paso/Accion | Azul (#3B82F6) |
| Diamante | Decision | Amarillo (#F59E0B) |
| Ovalo | Inicio/Fin | Verde (#10B981) |
| Rectangulo redondeado | Subproceso | Gris (#6B7280) |
| Flecha | Flujo/Direccion | Negro (#1F2937) |
| Rectangulo rojo | Problema/Riesgo | Rojo (#EF4444) |

{Ajustar segun el tipo de diagrama seleccionado}

### Leyenda
{Leyenda completa con todos los simbolos, colores y su significado}

## Section Rules
- replace: [2. Sistema Visual → version simplificada solo con colores de nodos y formas]
- omit: [5. Estados e Interacciones, 6. Responsive]

### Replacement: Section 2 — Lenguaje Visual
Reemplaza "Sistema Visual" con esta version simplificada:

```markdown
## 2. Lenguaje Visual
- **Colores de nodos**: {tabla de formas → colores segun convenciones}
- **Tipografia**: {fuente para labels, tamano minimo legible}
- **Grosor de lineas**: {px para flechas, bordes}
- **Estilo**: Sketch/pencil (Excalidraw) o limpio/formal
```

## Content Section Note
Section 4 (Contenido) omits "Alternativas de copy" — diagrams use descriptive labels, not marketing copy. Keep only "Textos principales" with the label text for each node.

## Validation Checklist Additions
- [ ] Tipo de diagrama seleccionado y justificado
- [ ] Actores identificados
- [ ] Alcance definido (inicio, fin, fuera de alcance)
- [ ] Convenciones visuales documentadas con leyenda
- [ ] Complejidad evaluada (dividir si 25+ nodos)
