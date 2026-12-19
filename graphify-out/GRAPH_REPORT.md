# Graph Report - 2627-SI-Salazar-Ronald  (2026-12-12)

## Corpus Check
- Corpus is ~6,300 words - fits in a single context window. You may not need a graph.

## Summary
- 39 nodes · 70 edges · 9 communities (7 shown, 2 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Web and Database Security
- Network and Traffic Security
- Proposal and Outcomes
- Risk and Organization Context
- Incremental Delivery Plan
- Graphify Project Setup
- Course and Organization Profile
- Security Foundations

## God Nodes (most connected - your core abstractions)
1. `Guía de Practicas #01: seguridad informática` - 21 edges
2. `Metodología de cuatro entregas parciales e incrementales` - 7 edges
3. `Herramientas digitales, simuladores y laboratorios recomendados` - 6 edges
4. `Seguridad de aplicaciones web y referencia OWASP` - 5 edges
5. `Seguridad y control de acceso de bases de datos` - 5 edges
6. `Analisis de tráfico y monitoreo en redes autorizadas` - 5 edges
7. `Sección 2 - Fundamentos, modelos y estándares` - 5 edges
8. `Entrega 04 - Redes y propuesta final` - 5 edges
9. `Gestión de amenazas, vulnerabilidades y riesgos` - 4 edges
10. `Seguridad de redes LAN e inalámbricas` - 4 edges

## Surprising Connections (you probably didn't know these)
- `Asignatura Seguridad Informatica UEA-L-UFPTI-015` --references--> `Guía de Practicas #01: seguridad informática`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01 - Fundamentos y riesgos` --references--> `Sección 2 - Fundamentos, modelos y estándares`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 02 - Seguridad web` --references--> `Sección 4 - Seguridad para sistemas web`  [EXTRACTED]
  entregas/entrega-02-seguridad-web/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 03 - Seguridad en bases de datos` --references--> `Sección 5 - Seguridad en bases de datos`  [EXTRACTED]
  entregas/entrega-03-seguridad-bases-datos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 04 - Redes y propuesta final` --references--> `Sección 8 - Propuesta integral de seguridad`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Communities (9 total, 2 thin omitted)

### Community 0 - "Web and Database Security"
Cohesion: 0.28
Nodes (9): Seguridad y control de acceso de bases de datos, MySQL, PostgreSQL, MariaDB, SQLite y phpMyAdmin, Herramientas de diagramación: Draw.io, Lucidchart, Visio y similares, Herramientas digitales, simuladores y laboratorios recomendados, Sección 4 - Seguridad para sistemas web, Sección 5 - Seguridad en bases de datos, Prevencion conceptual de inyeccion SQL, Laboratorios web controlados: OWASP Juice Shop y DVWA (+1 more)

### Community 1 - "Network and Traffic Security"
Cohesion: 0.33
Nodes (7): Entrega 04 - Redes y propuesta final, Seguridad de redes LAN e inalámbricas, Simuladores de redes: Cisco Packet Tracer, GNS3 y EVE-NG, Sección 6 - Seguridad en redes LAN e inalámbricas, Sección 7 - Analisis de tráfico, monitoreo y evidencias, Analisis de tráfico y monitoreo en redes autorizadas, Wireshark y herramientas de monitoreo como Wazuh

### Community 2 - "Proposal and Outcomes"
Cohesion: 0.53
Nodes (5): Informe y presentacion final de la práctica, Propuesta integral de seguridad informática, Guía de Practicas #01: seguridad informática, Sección 8 - Propuesta integral de seguridad, Sección 9 - Presentacion final

### Community 3 - "Risk and Organization Context"
Cohesion: 0.67
Nodes (4): Entrega 01 - Fundamentos y riesgos, Gestión de amenazas, vulnerabilidades y riesgos, Sección 1 - Caracterización del entorno y activos, Sección 3 - Gestión de riesgos, amenazas y vulnerabilidades

### Community 4 - "Incremental Delivery Plan"
Cohesion: 0.67
Nodes (3): Entrega 02 - Seguridad web, Entrega 03 - Seguridad en bases de datos, Metodología de cuatro entregas parciales e incrementales

### Community 5 - "Graphify Project Setup"
Cohesion: 0.67
Nodes (3): Regla de consulta Graphify desde Copilot, Memoria local Graphify del proyecto, Instructivo de configuracion base del proyecto

### Community 6 - "Course and Organization Profile"
Cohesion: 0.67
Nodes (3): Asignatura Seguridad Informatica UEA-L-UFPTI-015, GAD Municipal de Archidona, Napo, Ecuador, Estudiante: Salazar Ronald

## Knowledge Gaps
- **2 isolated node(s):** `GAD Municipal de Archidona, Napo, Ecuador`, `Regla de consulta Graphify desde Copilot`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 2 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Practicas #01: seguridad informática` connect `Proposal and Outcomes` to `Web and Database Security`, `Network and Traffic Security`, `Risk and Organization Context`, `Graphify Project Setup`, `Course and Organization Profile`, `Security Foundations`?**
  _High betweenness centrality (0.676) - this node is a cross-community bridge._
- **What connects `GAD Municipal de Archidona, Napo, Ecuador`, `Regla de consulta Graphify desde Copilot` to the rest of the system?**
  _2 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Instructivo de configuracion base del proyecto` connect `Graphify Project Setup` to `Proposal and Outcomes`, `Incremental Delivery Plan`?**
  _High betweenness centrality (0.117) - this node is a cross-community bridge._
- **Why does `Herramientas digitales, simuladores y laboratorios recomendados` connect `Web and Database Security` to `Network and Traffic Security`, `Proposal and Outcomes`?**
  _High betweenness centrality (0.110) - this node is a cross-community bridge._