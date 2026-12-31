# Graph Report - 2627-SI-Salazar-Ronald  (2026-12-19)

## Corpus Check
- Corpus is ~8,885 words - fits in a single context window. You may not need a graph.

## Summary
- 60 nodes · 90 edges · 8 communities
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `4fc41feb`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Entrega 01 Proposal
- Scope and Ethical Limits
- Entrega 01 Activity Plan
- Proposal Objectives
- Web and Database Security
- Network and Traffic Security
- Guide and Risk Foundations
- Graphify Project Setup

## God Nodes (most connected - your core abstractions)
1. `Guía de Practicas #01: seguridad informática` - 21 edges
2. `Propuesta de trabajo — Entrega 01: fundamentos y riesgos` - 12 edges
3. `Metodología de cuatro entregas parciales e incrementales` - 7 edges
4. `Herramientas digitales, simuladores y laboratorios recomendados` - 6 edges
5. `Seguridad y control de acceso de bases de datos` - 5 edges
6. `Seguridad de aplicaciones web y referencia OWASP` - 5 edges
7. `Analisis de tráfico y monitoreo en redes autorizadas` - 5 edges
8. `Entrega 04 - Redes y propuesta final` - 5 edges
9. `Sección 2 - Fundamentos, modelos y estándares` - 5 edges
10. `3. Alcance, supuestos y límites` - 4 edges

## Surprising Connections (you probably didn't know these)
- `Asignatura Seguridad Informatica UEA-L-UFPTI-015` --references--> `Guía de Practicas #01: seguridad informática`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 04 - Redes y propuesta final` --references--> `Sección 8 - Propuesta integral de seguridad`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 04 - Redes y propuesta final` --references--> `Sección 9 - Presentacion final`  [EXTRACTED]
  entregas/entrega-04-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 02 - Seguridad web` --references--> `Sección 4 - Seguridad para sistemas web`  [EXTRACTED]
  entregas/entrega-02-seguridad-web/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 03 - Seguridad en bases de datos` --references--> `Sección 5 - Seguridad en bases de datos`  [EXTRACTED]
  entregas/entrega-03-seguridad-bases-datos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Communities (8 total, 0 thin omitted)

### Community 3 - "Entrega 01 Proposal"
Cohesion: 0.20
Nodes (9): 10. Referencias preliminares, 1. Descripción y justificación del caso, 4. Fuentes públicas iniciales y plan de validación, 5. Metodología propuesta, 7. Productos y evidencias previstos, 8. Organización y cronograma, 9. Criterios de revisión de la propuesta, Caso de estudio (+1 more)

### Community 4 - "Scope and Ethical Limits"
Cohesion: 0.50
Nodes (4): 3.1 Alcance previsto, 3.2 Supuestos que deberán declararse, 3.3 Límites éticos y de seguridad, 3. Alcance, supuestos y límites

### Community 6 - "Entrega 01 Activity Plan"
Cohesion: 0.50
Nodes (4): 6.1 Actividad 1 — Caracterización organizacional y activos, 6.2 Actividad 2 — Fundamentos, modelos, estándares y controles, 6.3 Actividad 3 — Gestión de amenazas, vulnerabilidades y riesgos, 6. Plan de actividades según la guía

### Community 7 - "Proposal Objectives"
Cohesion: 0.67
Nodes (3): 2.1 Objetivo general, 2.2 Objetivos específicos, 2. Objetivos

### Community 0 - "Web and Database Security"
Cohesion: 0.18
Nodes (12): Seguridad y control de acceso de bases de datos, Prevencion conceptual de inyeccion SQL, Laboratorios web controlados: OWASP Juice Shop y DVWA, Seguridad de aplicaciones web y referencia OWASP, Entrega 02 - Seguridad web, Entrega 03 - Seguridad en bases de datos, Metodología de cuatro entregas parciales e incrementales, Sección 4 - Seguridad para sistemas web (+4 more)

### Community 1 - "Network and Traffic Security"
Cohesion: 0.24
Nodes (10): MySQL, PostgreSQL, MariaDB, SQLite y phpMyAdmin, Herramientas de diagramación: Draw.io, Lucidchart, Visio y similares, Seguridad de redes LAN e inalámbricas, Simuladores de redes: Cisco Packet Tracer, GNS3 y EVE-NG, Herramientas digitales, simuladores y laboratorios recomendados, Analisis de tráfico y monitoreo en redes autorizadas, Wireshark y herramientas de monitoreo como Wazuh, Entrega 04 - Redes y propuesta final (+2 more)

### Community 2 - "Guide and Risk Foundations"
Cohesion: 0.32
Nodes (11): Informe y presentacion final de la práctica, Propuesta integral de seguridad informática, Estandares y marcos ISO/IEC 27001, ISO/IEC 27002 y NIST, Gestión de amenazas, vulnerabilidades y riesgos, Entrega 01 - Fundamentos y riesgos, Sección 1 - Caracterización del entorno y activos, Sección 2 - Fundamentos, modelos y estándares, Sección 3 - Gestión de riesgos, amenazas y vulnerabilidades (+3 more)

### Community 5 - "Graphify Project Setup"
Cohesion: 0.67
Nodes (3): Memoria local Graphify del proyecto, Regla de consulta Graphify desde Copilot, Instructivo de configuracion base del proyecto

## Knowledge Gaps
- **2 isolated node(s):** `GAD Municipal A ? Caso de estudio anonimizado`, `Regla de consulta Graphify desde Copilot`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 19 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Practicas #01: seguridad informática` connect `Guide and Risk Foundations` to `Web and Database Security`, `Network and Traffic Security`, `Graphify Project Setup`?**
  _High betweenness centrality (0.278) - this node is a cross-community bridge._
- **What connects `GAD Municipal A ? Caso de estudio anonimizado`, `Regla de consulta Graphify desde Copilot` to the rest of the system?**
  _2 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Propuesta de trabajo — Entrega 01: fundamentos y riesgos` connect `Entrega 01 Proposal` to `Scope and Ethical Limits`, `Entrega 01 Activity Plan`, `Proposal Objectives`?**
  _High betweenness centrality (0.102) - this node is a cross-community bridge._
- **Why does `Instructivo de configuracion base del proyecto` connect `Graphify Project Setup` to `Web and Database Security`, `Guide and Risk Foundations`?**
  _High betweenness centrality (0.048) - this node is a cross-community bridge._