# Seguridad Informática — Guía de Prácticas #01

## Ficha de la asignatura

| Dato | Información |
|---|---|
| Asignatura | Seguridad Informática |
| Código | UEA-L-UFPTI-015 |
| Universidad | Universidad Estatal Amazónica |
| Estudiante | Salazar Ronald |
| Institución seleccionada | GAD Municipal A – Caso de estudio anonimizado |
| Práctica | Guía de Prácticas #01: diseño, análisis y evaluación de un esquema integral de seguridad informática |
| Duración indicada en la guía | 32 horas |

## Descripción y objetivo

La práctica integra fundamentos de seguridad informática, sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado. Su objetivo es describir conceptos, objetivos, modelos, estándares y componentes de seguridad; aplicar principios de diseño web seguro; evaluar amenazas y riesgos en sistemas y bases de datos; y diseñar soluciones para redes mediante herramientas digitales, simuladores y laboratorios autorizados.

El trabajo se documentará en el formato de la Universidad Estatal Amazónica, con introducción, desarrollo, resultados, conclusiones, bibliografía en APA 7.ª edición y anexos. La guía recomienda fuentes recientes (preferentemente de los últimos cinco años) y permite trabajo individual o en grupos de hasta tres personas.

## Análisis de las nueve secciones

1. **Caracterización del entorno organizacional y activos:** describir la organización, sus servicios, áreas y conectividad; identificar y clasificar activos según confidencialidad, integridad y disponibilidad; representar el entorno tecnológico.
2. **Fundamentos, modelos y estándares:** explicar principios como confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad; relacionar el caso con ISO/IEC 27001/27002, NIST y buenas prácticas; identificar controles físicos y lógicos y relacionarlos con activos y riesgos.
3. **Gestión del riesgo, amenazas y vulnerabilidades:** identificar amenazas internas y externas y perfiles de riesgo; elaborar una matriz con activo, amenaza, vulnerabilidad, probabilidad, impacto, nivel y tratamiento; priorizar los riesgos.
4. **Seguridad para sistemas web:** proponer un escenario y arquitectura web; identificar superficie de ataque y riesgos de referencia OWASP; usar únicamente laboratorios controlados disponibles y realizar una revisión básica autorizada; proponer controles de desarrollo seguro.
5. **Seguridad en bases de datos:** definir una base de datos pertinente; identificar activos, amenazas y riesgos; diseñar roles y privilegios de mínimo acceso; describir o aplicar controles básicos en un entorno propio/autorizado; analizar conceptualmente la inyección SQL y proponer mitigaciones, respaldo, auditoría y hardening.
6. **Seguridad en redes LAN e inalámbricas:** diseñar o simular una topología; identificar amenazas LAN; proponer segmentación, control de acceso y hardening; diseñar una red inalámbrica protegida y comparar configuraciones seguras e inseguras.
7. **Análisis de tráfico, monitoreo y evidencias:** observar tráfico propio, simulado o autorizado; interpretar protocolos, extremos y riesgos; complementar, cuando sea posible, con registros/monitoreo y documentar evidencias.
8. **Propuesta integral de seguridad informática:** integrar escenario, activos, riesgos y controles físicos, lógicos, web, de bases de datos y red; incluir políticas, monitoreo, respaldos, recuperación y respuesta a incidentes; justificar su aporte a los objetivos de seguridad y representar la solución.
9. **Presentación final:** elaborar el informe UEA y una exposición o video de 10 a 15 minutos; presentar escenario, activos, riesgos, análisis web y de bases de datos, diseño de red, evidencias, propuesta y conclusiones; incorporar anexos y enlace accesible al video.

## Restricciones éticas y legales

- Toda actividad técnica debe mantenerse en escenarios académicos, propios, simulados o expresamente autorizados.
- No se permite probar, escanear, acceder ni intervenir sistemas reales sin autorización expresa.
- Las revisiones web deben limitarse a laboratorios controlados y no ejecutar acciones sobre sistemas no autorizados.
- El análisis de tráfico debe realizarse únicamente en redes propias, simuladas o autorizadas.
- La inyección SQL se aborda desde un enfoque preventivo y conceptual, con medidas de mitigación.
- Las evidencias deben corresponder al trabajo realizado; no se deben fabricar capturas, resultados ni datos institucionales.
- El caso real se presenta como **GAD Municipal A – Caso de estudio anonimizado**. No se incluyen ubicación, dominio, nombres de funcionarios ni capturas identificables.
- Se diferencian los datos públicos revisados, los elementos no verificados y las propuestas académicas; no se presumen detalles internos.

## Herramientas recomendadas por la guía

| Uso | Herramientas mencionadas |
|---|---|
| Diagramación y presentaciones | Draw.io, Lucidchart, Visio, PowerPoint, Canva |
| Diseño y simulación de redes | Cisco Packet Tracer, GNS3, EVE-NG |
| Laboratorios web controlados | OWASP Juice Shop, DVWA, WebGoat |
| Revisión web básica | OWASP ZAP, Burp Suite Community, herramientas del navegador o listas manuales |
| Bases de datos | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| Tráfico y monitoreo | Wireshark, herramientas del simulador, registros del sistema, Wazuh |
| Otros | Kali Linux o herramientas equivalentes, únicamente en escenarios controlados y autorizados |

## Hoja de ruta y checklist

- [x] **Entrega 01 — Secciones 1, 2 y 3:** avance documental preparado; quedan pendientes la revisión docente y la grabación del video.
- [ ] **Entrega 02 — Sección 4:** diseñar el escenario web, analizar riesgos de referencia OWASP y documentar controles y revisión autorizada.
- [ ] **Entrega 03 — Sección 5:** definir controles de acceso y protección de la base de datos y explicar la prevención de inyección SQL.
- [ ] **Entrega 04 — Secciones 6, 7, 8 y 9:** diseñar la red LAN/Wi-Fi, analizar tráfico autorizado, integrar la propuesta y preparar informe y exposición final.
- [ ] Mantener informes, presentaciones, guiones y evidencias en las carpetas correspondientes.
- [ ] Usar fuentes académicas recientes, citar en APA 7.ª edición y anexar evidencias auténticas.

## Estructura de entregas

La distribución y los objetivos de cada etapa se detallan en [entregas/README.md](entregas/README.md). Cada entrega dispone de espacios para documento, presentación, guion de video y evidencias. Esta organización no implica que las actividades técnicas ya hayan sido realizadas.

## Estado del proyecto

- **Configuración base:** documentación y estructura preparadas; guía oficial e instructivo conservados en `guia/`.
- **Institución de referencia:** GAD Municipal A – Caso de estudio anonimizado.
- **Entrega 01:** informe, presentación, guion, inventario, diagrama y matriz preparados como avance documental/académico. El [README de la entrega](entregas/entrega-01-fundamentos-y-riesgos/README.md) incluye el enlace de OneDrive con acceso restringido al docente.
- **Actividades técnicas:** no se realizaron escaneos, pruebas, intentos de acceso ni análisis de sistemas institucionales.
- **Git:** repositorio local inicializado en `main`, conectado al repositorio público de GitHub; la configuración base se publica desde esta rama.
- **Graphify:** instalado y configurado para VS Code y el formato `.agents`; el grafo inicial, el informe, la visualización y la wiki están generados en `graphify-out/`.
- **Siguiente paso:** confirmar que el docente pueda abrir la grabación de OneDrive.
