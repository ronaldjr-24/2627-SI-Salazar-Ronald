# Informe de prácticas del componente práctico-experimental

| Dato | Información |
|---|---|
| Universidad | Universidad Estatal Amazónica |
| Unidad de organización curricular | Profesional |
| Campo de estudio | Profesionalizante |
| Asignatura | Seguridad Informática |
| Código | UEA-L-UFPTI-015 |
| Nombre del estudiante | Salazar Ajon Ronald Javier |
| N.º de práctica | 1 |
| Título de la práctica | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| Organización de referencia | GAD Municipal A – Caso de estudio anonimizado |
| Fecha de revisión documental registrada | 25 de diciembre de 2026 |
| Estado del documento | Avance documental y académico; sujeto a revisión docente |
| Calificación | Dejar en blanco |

> **Alcance:** este avance cubre las actividades 1, 2 y 3 de la guía. No es una auditoría, no confirma la arquitectura interna de la organización y no presenta vulnerabilidades como hallazgos.

## Introducción

La seguridad informática protege información y servicios mediante principios como confidencialidad, integridad y disponibilidad (CID), junto con autenticación, autorización, trazabilidad y continuidad. Este informe estudia esos principios para **GAD Municipal A – Caso de estudio anonimizado**, denominación utilizada para una entidad real de referencia. Se omiten localidad, dominios, URLs institucionales, logotipos, nombres de funcionarios y capturas identificables para reducir el riesgo de reidentificación.

El análisis parte de páginas institucionales públicas consultadas el 25 de diciembre de 2026, descritas de manera anonimizada (GAD Municipal A, 2026a, 2026b, 2026c). Su contenido permite reconocer referencias públicas a servicios y requisitos, pero no revela cómo se reciben, procesan, almacenan o protegen los datos internamente. Por tanto, los sistemas, cuentas, equipos, redes y controles internos se marcan como no verificados o como supuestos académicos.

ISO/IEC 27001:2022 se utiliza como referencia para gestionar riesgos de seguridad; ISO/IEC 27002:2022, como referencia de controles; y NIST Cybersecurity Framework (CSF) 2.0, como una taxonomía de resultados para organizar acciones (International Organization for Standardization, 2022a, 2022b; Pascoe et al., 2024). No se afirma que la entidad haya adoptado o certificado estos marcos.

## Alcance, método y procedencia

El trabajo se limita a:

1. Caracterizar el contexto e identificar y clasificar categorías de activos.
2. Aplicar fundamentos y relacionar recomendaciones con estándares y marcos.
3. Identificar escenarios de riesgo, valorar probabilidad e impacto y justificar prioridades.

Se revisaron páginas públicas y la guía oficial. Se registró el contenido observado y sus limitaciones. No se visitaron instalaciones ni se accedió a servicios restringidos. No se ejecutaron escaneos, pruebas de vulnerabilidad, intentos de autenticación, formularios ni análisis de tráfico.

Se aplican estas etiquetas:

- **Observado públicamente:** contenido visible en páginas consultadas en la fecha indicada; no demuestra procesos internos.
- **No verificado:** información que no pudo confirmarse en las fuentes públicas revisadas.
- **Supuesto académico:** elemento hipotético utilizado para construir el escenario.
- **Propuesta académica:** control o tratamiento recomendado, no confirmado como implementado.
- **Valoración académica:** estimación CID o de riesgo; no es una medición institucional.

Las páginas públicas se referencian con títulos descriptivos anonimizados. Se omiten URLs, dominios y capturas identificables; la decisión se explica en el [registro de procedencia](../evidencias/05_registro_procedencia_datos.md). Las capturas originales se conservaron en un respaldo privado anterior a la edición y no se presentan como evidencia anónima.

## Resultados

### Actividad 1: caracterización e inventario de activos

#### Contexto documentado

Las páginas públicas revisadas mostraban información institucional, referencias a servicios y contenido sobre trámites y movilidad (GAD Municipal A, 2026a, 2026b, 2026c). La publicación de requisitos permite identificar categorías potenciales de información, pero no demuestra que esos documentos se reciban por medios digitales ni que se almacenen en una base de datos determinada.

| Elemento solicitado | Estado |
|---|---|
| Servicios e información pública | Se observaron referencias generales en páginas públicas |
| Requisitos documentales | Se observaron algunos requisitos publicados; el tratamiento interno no está verificado |
| Número de usuarios, cuentas o equipos | No verificado; no se inventan cantidades |
| Organigrama y áreas internas | No verificados |
| Aplicaciones y bases de datos internas | No verificadas |
| Red LAN/Wi-Fi y conectividad interna | No verificadas |
| Controles, respaldos y políticas | No verificados |

#### Inventario preliminar CID

La escala es **1 (bajo), 2 (medio) y 3 (alto)** para necesidad de confidencialidad, integridad o disponibilidad. Los puntajes son estimaciones académicas.

| ID | Activo o categoría | Procedencia y certeza | C | I | D | Justificación |
|---|---|---|---:|---:|---:|---|
| A-01 | Contenido y portal institucional público | Contenido público observado | 1 | 2 | 3 | Se destina a difusión; una alteración podría desinformar y una interrupción limitar el acceso. |
| A-02 | Enlace público a consulta en línea | Enlace observado; funcionamiento y tratamiento no verificados | 2 | 2 | 2 | Valoración provisional porque no se examinó qué información consulta ni cómo opera. |
| A-03 | Categorías de documentos personales asociadas a trámites | Requisitos mencionados en páginas públicas; tratamiento interno desconocido | 3 | 3 | 2 | Si se procesaran en el escenario, su exposición o alteración podría afectar a las personas y al trámite. |
| A-04 | Cuentas, roles y credenciales | Supuesto académico | 3 | 3 | 3 | Se modelan para analizar el control de acceso; no se confirmó un sistema institucional de cuentas. |
| A-05 | Aplicaciones y bases de datos internas | Supuesto académico | 3 | 3 | 3 | Categoría hipotética; existencia y configuración no verificadas. |
| A-06 | Equipos de usuario, servidores y dispositivos | Supuesto académico | 2 | 3 | 2 | Categorías hipotéticas; no se inventan cantidades, marcas ni ubicaciones. |
| A-07 | Red LAN, Wi-Fi y conectividad | Supuesto académico | 1 | 3 | 3 | Se incluye para analizar la guía; no representa la topología real. |
| A-08 | Registros, respaldos y recuperación | Recomendación/categoría del escenario | 2 | 3 | 3 | Refleja una necesidad de preservación y recuperación; no confirma respaldos existentes. |

La clasificación CID no es un inventario oficial ni una medición de GAD Municipal A. El detalle se encuentra en [02. Inventario y clasificación de activos CID](../evidencias/02_inventario_y_clasificacion_activos_cid.md).

#### Diagrama conceptual

El diagrama separa lo observado públicamente del escenario hipotético. Las relaciones discontinuas no fueron verificadas técnicamente.

![Diagrama conceptual anonimizado del entorno público y del escenario académico hipotético](../evidencias/diagrama_entorno_academico.svg)

El modelo hipotético de usuarios, red, aplicación, base de datos y controles no representa la red real. No contiene direcciones IP, nombres de equipos, ubicaciones ni configuraciones.

### Actividad 2: fundamentos, estándares y controles

#### Principios

| Principio | Aplicación académica |
|---|---|
| Confidencialidad | Restringir acceso a categorías de documentos personales si se procesaran en el escenario. |
| Integridad | Evitar cambios no autorizados en contenido publicado y registros hipotéticos. |
| Disponibilidad | Considerar continuidad y recuperación de los servicios modelados. |
| Autenticación y autorización | Verificar identidad y asignar permisos mínimos por rol, si existieran funciones internas. |
| Trazabilidad | Registrar y revisar accesos y cambios relevantes del escenario. |
| No repudio | Conservar evidencia apropiada de aprobaciones y acciones según el proceso modelado. |
| Continuidad | Planificar respaldos y recuperación para servicios hipotéticos. |

#### Mapeo de recomendaciones a ISO/IEC y NIST CSF 2.0

La correspondencia es orientativa y académica, no una evaluación de conformidad.

| Necesidad del escenario | Control propuesto | ISO/IEC 27002:2022 | NIST CSF 2.0 | Relación |
|---|---|---|---|---|
| Proteger documentos personales hipotéticos | Minimización y acceso limitado por función | 5.15 Access control; 5.18 Access rights; 5.34 Privacy and protection of PII | PR.AA-05; PR.DS-01 | Permisos mínimos y protección de datos almacenados. |
| Evitar cambios no autorizados | Aprobación, registro y revisión de cambios | 8.15 Logging; 8.32 Change management | PR.PS-01; PR.DS-06 | Gestión de cambios y verificación de integridad. |
| Detectar actividad adversa | Registrar y monitorear eventos relevantes | 8.15 Logging; 8.16 Monitoring activities | DE.CM-01 | Observación de actividad en el escenario; monitoreo institucional no confirmado. |
| Recuperar registros y servicios | Respaldos protegidos y pruebas de restauración autorizadas | 8.13 Information backup; 5.30 ICT readiness for business continuity | PR.DS-11; RC.RP-01 | Preparación de respaldos y recuperación. |
| Limitar abuso de credenciales | Identidades individuales y revisión de permisos | 5.16 Identity management; 5.18 Access rights | PR.AA-01; PR.AA-05 | Gestión de identidades y aplicación de permisos mínimos. |

ISO/IEC 27001:2022 orienta la gestión basada en riesgos y el tratamiento de riesgos. ISO/IEC 27002:2022 ofrece guía de controles. NIST CSF 2.0 organiza resultados en Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar. Las medidas concretas deben ajustarse al contexto y solo implementarse en entornos autorizados.

### Actividad 3: amenazas y gestión de riesgos

#### Perfiles genéricos de amenaza

Estos perfiles se incluyen por su pertinencia académica; no se atribuyen a personas ni a incidentes de la entidad.

| Perfil | Posible escenario |
|---|---|
| Usuario interno negligente | Error al manejar documentos, credenciales o equipos |
| Usuario interno malintencionado | Uso indebido de permisos legítimos en el escenario |
| Atacante externo | Intento de afectar un servicio públicamente expuesto; no se comprobó exposición vulnerable |
| Herramienta automatizada | Búsqueda oportunista de servicios accesibles; no se observó actividad |
| Ingeniería social | Intento hipotético de obtener información mediante engaño; no se contactó personal |

#### Escala

Se usa una escala académica de **1 a 3**. **Nivel = probabilidad × impacto**: 1–2 bajo, 3–4 medio y 6–9 alto. Con esta escala no se obtiene 5.

| Valor | Probabilidad | Impacto |
|---:|---|---|
| 1 | Baja: pocas condiciones conocidas para el escenario | Bajo: afectación limitada y recuperable |
| 2 | Media: escenario plausible según supuestos declarados | Medio: afectación relevante a un proceso |
| 3 | Alta: especialmente plausible con razones explícitas | Alto: posible afectación grave a información o continuidad |

#### Matriz preliminar

| ID | Activo | Amenaza/evento | Vulnerabilidad o condición | P | I | Nivel | CID | Tratamiento recomendado |
|---|---|---|---|---:|---:|---|---|---|
| R-01 | Categorías de documentos personales del escenario | Acceso o divulgación no autorizados | Manejo digital y permisos internos no verificados; supuesto académico | 2 | 3 | 6 — Alto | C | Minimizar datos; proponer acceso por rol y custodia si el proceso se modela. |
| R-02 | Registros de trámites hipotéticos | Alteración de registros | Controles de cambio y separación de funciones desconocidos | 2 | 3 | 6 — Alto | I | Proponer roles limitados, registro de cambios y revisión de operaciones relevantes. |
| R-03 | Portal o servicio público | Interrupción del servicio | Dependencia, redundancia y recuperación no verificadas | 2 | 3 | 6 — Alto | D | Recomendar monitoreo, respaldos y recuperación proporcional; no se probó resiliencia. |
| R-04 | Cuentas del escenario | Phishing o robo de credenciales | Protección de cuentas y formación no verificadas | 2 | 2 | 4 — Medio | C/I/D | Proponer cuentas individuales, mínimo privilegio, autenticación reforzada y capacitación. |
| R-05 | Registros y respaldos hipotéticos | Pérdida o recuperación imposible | Existencia, separación y pruebas desconocidas | 1 | 3 | 3 — Medio | I/D | Recomendar copias separadas y pruebas de restauración autorizadas; no se afirma que falten respaldos. |
| R-06 | Información pública de movilidad | Uso de requisitos posiblemente desactualizados | La página consultada contenía referencias a años anteriores; vigencia no confirmada | 2 | 2 | 4 — Medio | I/D | Confirmar por canal institucional y mostrar fecha de actualización; no es vulnerabilidad técnica confirmada. |

#### Justificación de prioridades

R-01, R-02 y R-03 empatan en el puntaje académico más alto (6). Se agrupan como prioridades iniciales por sus posibles consecuencias sobre confidencialidad, integridad y disponibilidad; no se inventa un orden entre riesgos empatados. R-04, R-05 y R-06 quedan en nivel medio. En R-05, la probabilidad 1 es un supuesto provisional con alta incertidumbre; no permite inferir que la probabilidad real sea baja ni que exista una capacidad de recuperación.

Todos los riesgos son hipótesis de análisis. No describen incidentes, vulnerabilidades comprobadas ni el estado real de GAD Municipal A. La matriz extendida se encuentra en [04. Controles y matriz de riesgos](../evidencias/04_tablas_controles_y_matriz_riesgos.md).

## Conclusiones

1. Las páginas públicas revisadas permitieron describir referencias generales a servicios y requisitos, pero no conocer procesos ni infraestructura interna.
2. El inventario, la clasificación CID, el diagrama y los riesgos son modelos y valoraciones académicas, no hallazgos institucionales.
3. La relación con ISO/IEC 27001/27002 y NIST CSF 2.0 brinda trazabilidad entre necesidades del escenario y controles propuestos; no demuestra adopción o certificación.
4. R-01, R-02 y R-03 empatan en el nivel alto de la escala escogida; la justificación considera las dimensiones CID sin fingir precisión superior a la evidencia disponible.
5. No se realizaron pruebas ni accesos a sistemas reales. Las capturas identificables se excluyeron de los materiales de entrega y se conservaron en un respaldo privado.
6. Antes de entregar, corresponde revisar el formato con el docente, grabar el video y añadir el enlace real. La vigencia de requisitos públicos y cualquier dato organizacional adicional requerirían validación autorizada.

## Bibliografía

GAD Municipal A. (2026a, 25 de diciembre). *Portal institucional* [Descripción anonimizada de página pública consultada; URL omitida].

GAD Municipal A. (2026b, 25 de diciembre). *Información pública de trámites* [Descripción anonimizada de página pública consultada; URL omitida].

GAD Municipal A. (2026c, 25 de diciembre). *Información pública de movilidad* [Descripción anonimizada de página pública consultada; URL omitida].

International Organization for Standardization. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection—Information security management systems—Requirements*. https://www.iso.org/standard/27001

International Organization for Standardization. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection—Information security controls*. https://www.iso.org/standard/75652.html

Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.CSWP.29

Universidad Estatal Amazónica. (s. f.). *Guía de prácticas del componente práctico-experimental: Seguridad Informática, Guía de Prácticas #01* [Guía de prácticas].

## Anexos y evidencias

Los productos documentales están disponibles en:

- [02. Inventario y clasificación CID](../evidencias/02_inventario_y_clasificacion_activos_cid.md).
- [03. Diagrama conceptual](../evidencias/03_diagrama_general_entorno_inicial.md) y [archivo editable](../evidencias/diagrama_entorno_academico.drawio).
- [04. Controles y matriz de riesgos](../evidencias/04_tablas_controles_y_matriz_riesgos.md).
- [05. Registro de procedencia](../evidencias/05_registro_procedencia_datos.md).

Las capturas originales se excluyeron por riesgo de reidentificación. No se fabricaron ni alteraron capturas para presentarlas como originales anónimos.
