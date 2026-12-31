# Presentación de avance 01 — Fundamentos y riesgos (portada institucional)

- **Caso:** GAD Municipal A – Caso de estudio anonimizado
- **Asignatura:** Seguridad Informática | UEA-L-UFPTI-015
- **Estudiante:** Salazar Ajon Ronald Javier
- **Duración objetivo:** 6 minutos
**Alcance:** secciones 1, 2 y 3. Análisis documental y académico; no es una auditoría.

Este archivo transcribe y describe las ocho diapositivas. La presentación visual se encuentra en [PowerPoint](PRESENTACION_AVANCE_01_VISTA_PORTADA.pptx) y [PDF](PRESENTACION_AVANCE_01_VISTA_PORTADA.pdf). Para la exposición, consulta el [guion cronometrado](../guion-video/guion-exposicion-01.md).

## Diapositiva 1 — Fundamentos y riesgos

**Tiempo:** 00:00–00:35

- Entrega 01 | Avance
- Fundamentos y riesgos
- GAD Municipal A – Caso de estudio anonimizado
- Secciones 1, 2 y 3 | Seguridad Informática
- Salazar Ajon Ronald Javier
- Universidad Estatal Amazónica | UEA-L-UFPTI-015
- Duración sugerida: 6 minutos
- Análisis documental y académico; no es una auditoría.

## Diapositiva 2 — Contexto y alcance

**Tiempo:** 00:35–01:20

**Qué se revisó y qué puede sostenerse con fuentes públicas**

- Organización de referencia: GAD Municipal A – Caso de estudio anonimizado.
- Páginas consultadas el 25 de diciembre de 2026:
  - Portal institucional.
  - Trámites municipales.
  - Movilidad.
- Las páginas muestran información pública; no describen el tratamiento interno de datos.
- Las capturas originales se excluyeron para proteger la identidad.
- Las observaciones se resumen en el registro de procedencia. No se publican URLs, dominios ni identificadores visuales.

## Diapositiva 3 — Lo observado y lo no verificado

**Tiempo:** 01:20–02:05

**Distinguir evidencia pública de supuestos evita presentar hipótesis como hallazgos.**

**Observado públicamente**

- Portal institucional y enlaces a servicios.
- Requisitos publicados para trámites.
- Requisitos vehiculares (vigencia por confirmar).
- Información pública de servicios.

**No confirmado en fuentes consultadas**

- Número de usuarios, cuentas y equipos.
- Aplicaciones, bases de datos y su operación.
- Topología LAN/Wi-Fi y direcciones IP.
- Políticas, respaldos y controles internos.

La consulta en línea aparece como enlace público; no se probó su funcionamiento ni su arquitectura.

## Diapositiva 4 — Inventario preliminar de activos | CID

**Tiempo:** 02:05–02:55

Escala académica: 1 = bajo, 2 = medio, 3 = alto. CID significa confidencialidad, integridad y disponibilidad.

| Activo / categoría | C | I | D | Procedencia / límite |
|---|---:|---:|---:|---|
| Portal institucional público | 1 | 2 | 3 | Contenido público observado |
| Documentos personales / prediales | 3 | 3 | 2 | Requisitos visibles; tratamiento no verificado |
| Enlace a consulta en línea | 2 | 2 | 2 | Enlace observado; servicio no analizado |
| Registros, respaldos y recuperación | 2 | 3 | 3 | Categoría / recomendación hipotética |

La clasificación estima necesidades de protección para el ejercicio; no es un inventario oficial del GAD.

## Diapositiva 5 — Diagrama conceptual del entorno

**Tiempo:** 02:55–03:45

El diagrama separa lo observado en páginas públicas del escenario interno hipotético:

- **Parte observada:** ciudadanía consulta el portal institucional, que presenta información pública de servicios y trámites. También aparece un enlace a consulta en línea, pero el servicio no fue verificado.
- **Parte hipotética:** usuarios y roles genéricos → red LAN/Wi-Fi simulada → aplicación de trámite hipotética → base de datos hipotética.
- **Controles propuestos:** acceso, respaldo, registro y monitoreo.
- Las líneas continuas representan flujos conceptuales dentro del modelo. Las discontinuas señalan una relación no verificada o un control propuesto.
- El escenario hipotético no representa la red real.

![Diagrama conceptual del entorno anonimizado](../evidencias/diagrama_entorno_academico.svg)

## Diapositiva 6 — Fundamentos, marcos y controles propuestos

**Tiempo:** 03:45–04:35

Las recomendaciones corresponden al escenario académico; no se afirma que estén implementadas.

**Principios**

- Confidencialidad.
- Integridad.
- Disponibilidad.
- Autenticación y autorización.
- Trazabilidad y continuidad.

| Control sugerido | Referencia ISO/IEC 27002:2022 | Referencia NIST CSF 2.0 |
|---|---|---|
| Acceso por rol | 5.15 / 5.18 | PR.AA-05 |
| Registro y cambios | 8.15 / 8.32 | PR.PS-01 |
| Respaldos | 8.13 | PR.DS-11, RC.RP-01 |

**Referencias:** ISO/IEC 27001:2022 (gestión basada en riesgos); ISO/IEC 27002:2022 (controles de acceso, cambios, registros y respaldos); NIST CSF 2.0 (2024), Pascoe et al. (2024), NIST CSWP 29.

La relación es académica; no se confirmó que GAD Municipal A haya adoptado estos marcos.

## Diapositiva 7 — Riesgos prioritarios y tratamiento

**Tiempo:** 04:35–05:30

Escala académica: nivel = probabilidad × impacto. 1–2 = bajo; 3–4 = medio; 6–9 = alto.

| Riesgo | Escenario y condición no verificada | Valoración | Impacto potencial | Tratamiento propuesto |
|---|---|---:|---|---|
| R-01 — Documentos | Acceso o divulgación no autorizados; permisos internos no verificados | P × I = 2 × 3 = 6 (alto) | Posible exposición de datos personales | Minimizar datos y limitar el acceso por rol |
| R-02 — Registros | Alteración de registros hipotéticos; controles de cambio desconocidos | P × I = 2 × 3 = 6 (alto) | Errores podrían afectar la exactitud de los trámites | Separar funciones y registrar cambios |
| R-03 — Continuidad | Interrupción de un servicio público; recuperación y redundancia no verificadas | P × I = 2 × 3 = 6 (alto) | La interrupción podría limitar el acceso al servicio | Monitorear, respaldar y planificar la recuperación |

**Prioridad conjunta:** los tres riesgos empatan en 6. El impacto potencial afecta la privacidad (R-01), la exactitud de los registros (R-02) y la continuidad (R-03). Son escenarios académicos, no incidentes ni hallazgos.

## Diapositiva 8 — Conclusiones y siguientes pasos

**Tiempo:** 05:30–06:00

- La revisión pública aporta un contexto general.
- Los datos internos no están verificados.
- Inventario, controles y riesgos son académicos.
- No se realizaron pruebas ni escaneos.

**Recomendaciones de seguridad informática**

Fortalecer los controles de acceso, mantener copias de seguridad y establecer procedimientos de monitoreo y recuperación.

**Gracias.** Tiempo objetivo total del relato: 6 minutos. Ajustar al tiempo solicitado por el docente.
