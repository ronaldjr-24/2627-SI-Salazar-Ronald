# 04. Controles y matriz de riesgos

- **Caso:** GAD Municipal A – Caso de estudio anonimizado
**Estado:** escenarios, controles y valoraciones académicas; no son hallazgos.

## Principios

| Principio | Aplicación al escenario |
|---|---|
| Confidencialidad | Restringir el acceso a categorías de documentos personales si se procesaran en el escenario. |
| Integridad | Prevenir cambios no autorizados en contenido publicado y registros hipotéticos. |
| Disponibilidad | Considerar continuidad y recuperación de los servicios modelados. |
| Autenticación y autorización | Verificar identidad y asignar permisos mínimos por rol, si existieran funciones internas. |
| Trazabilidad | Registrar y revisar accesos y cambios relevantes del escenario. |
| No repudio | Conservar evidencia apropiada de aprobaciones y acciones según el proceso modelado. |
| Continuidad | Planificar respaldos y recuperación para los servicios hipotéticos. |

## Activos, amenazas y controles propuestos

| Activo/categoría | Amenaza o condición hipotética | Impacto posible | Control recomendado | Principio |
|---|---|---|---|---|
| Documentos asociados a trámites | Acceso o divulgación no autorizados | Exposición de información personal | Minimización, acceso por rol, custodia y eliminación segura según política aplicable | Confidencialidad |
| Registros de trámites hipotéticos | Alteración accidental o maliciosa | Errores de atención o pérdida de integridad | Control de cambios, separación de funciones y registro de auditoría | Integridad y trazabilidad |
| Portal o servicio público | Interrupción por falla o evento externo | Interrupción del acceso a información | Monitoreo, copias de respaldo y procedimiento de continuidad/recuperación | Disponibilidad |
| Cuentas hipotéticas | Robo de credenciales o permisos excesivos | Acceso no autorizado | Cuentas individuales, mínimo privilegio y autenticación reforzada cuando sea viable | Autenticación y autorización |
| Información pública | Contenido posiblemente desactualizado | Confusión sobre un trámite | Revisión editorial, fecha de actualización y canal oficial de consulta | Integridad |

No se verificó que estos controles estén implementados en GAD Municipal A.

## Relación académica con ISO/IEC y NIST CSF 2.0

La siguiente correspondencia vincula controles propuestos con referencias pertinentes; no es una declaración de conformidad ni de adopción.

| Necesidad del escenario | Control propuesto | ISO/IEC 27002:2022 | NIST CSF 2.0 | Justificación |
|---|---|---|---|---|
| Proteger documentos personales hipotéticos | Minimización y acceso limitado por función | 5.15 Access control; 5.18 Access rights; 5.34 Privacy and protection of PII | PR.AA-05; PR.DS-01 | Limita permisos y protege datos almacenados; la clasificación es hipotética y no afirma tratamiento real. |
| Evitar cambios no autorizados | Aprobación, registro y revisión de cambios | 8.15 Logging; 8.32 Change management | PR.PS-01; PR.DS-06 | Ayuda a mantener cambios controlados y verificar integridad de la información. |
| Detectar actividad adversa | Registrar y monitorear eventos relevantes | 8.15 Logging; 8.16 Monitoring activities | DE.CM-01 | Favorece la observación de actividad en el escenario, sin afirmar que exista monitoreo institucional. |
| Recuperar registros y servicios | Respaldos protegidos y pruebas de restauración autorizadas | 8.13 Information backup; 5.30 ICT readiness for business continuity | PR.DS-11; RC.RP-01 | Conecta respaldo y preparación de recuperación con continuidad. |
| Limitar el abuso de credenciales | Identidades individuales, permisos revisados y mínimo privilegio | 5.16 Identity management; 5.18 Access rights | PR.AA-01; PR.AA-05 | Apoya la gestión de identidades y la aplicación de permisos mínimos. |

**ISO/IEC 27001:2022** se utiliza como referencia para gestión basada en riesgos y tratamiento de riesgos; **ISO/IEC 27002:2022** como guía de controles; **NIST CSF 2.0** como taxonomía para organizar resultados y acciones. La aplicación concreta depende del contexto y autorización institucional.

## Criterios de riesgo

Se utiliza una escala académica de **1 a 3** para probabilidad (P) e impacto (I). **Nivel = P × I**: 1–2 bajo, 3–4 medio y 6–9 alto. Con esta escala no se obtiene 5. Los puntajes no son mediciones ni una metodología institucional.

| Valor | Probabilidad | Impacto |
|---:|---|---|
| 1 | Baja: pocas condiciones conocidas para el escenario | Bajo: afectación limitada y recuperable |
| 2 | Media: escenario plausible según los supuestos | Medio: afectación relevante a un proceso |
| 3 | Alta: especialmente plausible con razones explícitas | Alto: posible afectación grave a información o continuidad |

## Matriz preliminar

| ID | Activo | Amenaza/evento | Vulnerabilidad o condición | P | I | Nivel | CID | Tratamiento recomendado |
|---|---|---|---|---:|---:|---|---|---|
| R-01 | Categorías de documentos personales del escenario | Acceso o divulgación no autorizados | Manejo digital y permisos internos no verificados; supuesto académico | 2 | 3 | 6 — Alto | C | Minimizar datos; proponer acceso por rol y custodia si el proceso se modela. |
| R-02 | Registros de trámites hipotéticos | Alteración de registros | Controles de cambio y separación de funciones desconocidos | 2 | 3 | 6 — Alto | I | Proponer roles limitados, registro de cambios y revisión de operaciones relevantes. |
| R-03 | Portal o servicio público | Interrupción del servicio | Dependencia, redundancia y recuperación no verificadas | 2 | 3 | 6 — Alto | D | Recomendar monitoreo, respaldos y recuperación proporcional; no se probó resiliencia. |
| R-04 | Cuentas del escenario | Phishing o robo de credenciales | Protección de cuentas y formación no verificadas | 2 | 2 | 4 — Medio | C/I/D | Proponer cuentas individuales, mínimo privilegio, autenticación reforzada y capacitación. |
| R-05 | Registros y respaldos hipotéticos | Pérdida o recuperación imposible | Existencia, separación y pruebas desconocidas | 1 | 3 | 3 — Medio | I/D | Recomendar copias separadas y pruebas de restauración en entornos autorizados; no se afirma que falten respaldos. |
| R-06 | Información pública de movilidad | Uso de requisitos posiblemente desactualizados | La página consultada contenía referencias a años anteriores; vigencia no confirmada | 2 | 2 | 4 — Medio | I/D | Confirmar por un canal institucional y mostrar fecha de actualización; no es vulnerabilidad técnica confirmada. |

## Justificación de prioridades

R-01, R-02 y R-03 empatan en el puntaje académico más alto (6). No se presenta un orden artificial entre ellos: se agrupan como prioridades iniciales por sus posibles consecuencias sobre confidencialidad, integridad y disponibilidad. Su tratamiento efectivo requiere autorización, datos confiables y evaluación de contexto. R-04, R-05 y R-06 quedan en nivel medio. En R-05, la probabilidad 1 es un supuesto provisional de valoración con alta incertidumbre; no permite inferir que la probabilidad real sea baja ni que exista una capacidad de recuperación.

Todos los riesgos son hipótesis de análisis. No describen incidentes, vulnerabilidades comprobadas ni el estado real de GAD Municipal A.

## Referencias

International Organization for Standardization. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection—Information security management systems—Requirements*. https://www.iso.org/standard/27001

International Organization for Standardization. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection—Information security controls*. https://www.iso.org/standard/75652.html

Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.CSWP.29
