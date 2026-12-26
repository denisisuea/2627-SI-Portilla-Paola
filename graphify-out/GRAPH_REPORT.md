# Graph Report - 2627-SI-Portilla-Paola  (2026-12-26)

## Corpus Check
- Corpus is ~3,144 words - fits in a single context window. You may not need a graph.

## Summary
- 24 nodes · 38 edges · 4 communities (3 shown, 1 thin omitted)
- Extraction: 89% EXTRACTED · 11% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.88)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Guía UEA y Entrega 4 (Redes y Cierre)
- Entregas 2 y 3 (Seguridad Web y BD)
- Entrega 1 (Fundamentos, Estándares y Riesgos)
- Estado y Hoja de Ruta del Proyecto

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01 (UEA-L-UFPTI-015)` - 12 edges
2. `Entrega 4: Redes LAN/Wi-Fi + Propuesta Final` - 8 edges
3. `Entrega 1: Fundamentos y Riesgos` - 7 edges
4. `Estructura de 4 Entregas Incrementales` - 5 edges
5. `Entrega 2: Seguridad Web` - 5 edges
6. `Proyecto 2627-SI-Portilla-Paola (README Principal)` - 4 edges
7. `Entrega 3: Seguridad en Bases de Datos` - 4 edges
8. `Formato UEA y Norma APA 7ma Edición` - 2 edges
9. `Sección 1: Caracterización del Entorno y Activos` - 2 edges
10. `Sección 2: Fundamentos, Modelos y Estándares (ISO 27001/27002, NIST)` - 2 edges

## Surprising Connections (you probably didn't know these)
- `Entrega 2: Seguridad Web` --implements--> `Sección 4: Seguridad para Sistemas Web (OWASP)`  [EXTRACTED]
  entregas/entrega-02-seguridad-web/README.md → guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf
- `Proyecto 2627-SI-Portilla-Paola (README Principal)` --references--> `Guía de Prácticas #01 (UEA-L-UFPTI-015)`  [EXTRACTED]
  README.md → guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf
- `Entrega 4: Redes LAN/Wi-Fi + Propuesta Final` --references--> `Formato UEA y Norma APA 7ma Edición`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf
- `Entrega 1: Fundamentos y Riesgos` --implements--> `Sección 1: Caracterización del Entorno y Activos`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf
- `Entrega 1: Fundamentos y Riesgos` --implements--> `Sección 2: Fundamentos, Modelos y Estándares (ISO 27001/27002, NIST)`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf

## Hyperedges (group relationships)
- **Flujo Incremental de 4 Entregas (Semanas 1-16)** — entrega_01_doc, entrega_02_doc, entrega_03_doc, entrega_04_doc [EXTRACTED 1.00]

## Communities (4 total, 1 thin omitted)

### Community 0 - "Guía UEA y Entrega 4 (Redes y Cierre)"
Cohesion: 0.29
Nodes (9): Simulación LAN/Wi-Fi, Evidencias Wireshark y Video Final 10-15 min, Entrega 4: Redes LAN/Wi-Fi + Propuesta Final, Formato UEA y Norma APA 7ma Edición, Guía de Prácticas #01 (UEA-L-UFPTI-015), Sección 4: Seguridad para Sistemas Web (OWASP), Sección 6: Seguridad en Redes LAN e Inalámbricas (WPA2/WPA3, VLAN), Sección 7: Análisis de Tráfico, Monitoreo y Logs (Wireshark, Wazuh), Sección 8: Propuesta Integral de Seguridad Informática (+1 more)

### Community 1 - "Entregas 2 y 3 (Seguridad Web y BD)"
Cohesion: 0.47
Nodes (6): Entrega 2: Seguridad Web, Análisis OWASP, Superficie de Ataque y Desarrollo Seguro, Entrega 3: Seguridad en Bases de Datos, Control de Acceso SGBD, Prevención SQLi y Hardening, Sección 5: Seguridad en Bases de Datos e Inyección SQL, Estructura de 4 Entregas Incrementales

### Community 2 - "Entrega 1 (Fundamentos, Estándares y Riesgos)"
Cohesion: 0.40
Nodes (5): Entrega 1: Fundamentos y Riesgos, Matriz de Riesgos y Tabla Relacional Activo-Amenaza-Control, Sección 1: Caracterización del Entorno y Activos, Sección 2: Fundamentos, Modelos y Estándares (ISO 27001/27002, NIST), Sección 3: Gestión del Riesgo, Amenazas y Vulnerabilidades

## Knowledge Gaps
- **2 isolated node(s):** `Hoja de Ruta Incremental (Fases 0 a 9)`, `Simulación LAN/Wi-Fi, Evidencias Wireshark y Video Final 10-15 min`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 3 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Prácticas #01 (UEA-L-UFPTI-015)` connect `Guía UEA y Entrega 4 (Redes y Cierre)` to `Entregas 2 y 3 (Seguridad Web y BD)`, `Entrega 1 (Fundamentos, Estándares y Riesgos)`, `Estado y Hoja de Ruta del Proyecto`?**
  _High betweenness centrality (0.438) - this node is a cross-community bridge._
- **What connects `Hoja de Ruta Incremental (Fases 0 a 9)`, `Simulación LAN/Wi-Fi, Evidencias Wireshark y Video Final 10-15 min` to the rest of the system?**
  _2 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Entrega 4: Redes LAN/Wi-Fi + Propuesta Final` connect `Guía UEA y Entrega 4 (Redes y Cierre)` to `Entregas 2 y 3 (Seguridad Web y BD)`, `Entrega 1 (Fundamentos, Estándares y Riesgos)`?**
  _High betweenness centrality (0.208) - this node is a cross-community bridge._
- **Why does `Estructura de 4 Entregas Incrementales` connect `Entregas 2 y 3 (Seguridad Web y BD)` to `Guía UEA y Entrega 4 (Redes y Cierre)`, `Entrega 1 (Fundamentos, Estándares y Riesgos)`, `Estado y Hoja de Ruta del Proyecto`?**
  _High betweenness centrality (0.168) - this node is a cross-community bridge._