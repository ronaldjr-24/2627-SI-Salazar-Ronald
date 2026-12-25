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
| Organización seleccionada | GAD Municipal de Archidona, provincia de Napo, Ecuador |
| Fecha de revisión documental preliminar | 25 de diciembre de 2026 |
| Estado del documento | Borrador de avance. La validación final de fuentes y las capturas de evidencia siguen pendientes. |
| Calificación | Dejar en blanco |

> **Alcance de este avance:** se documenta una revisión preliminar de información pública y un modelo académico para las actividades 1, 2 y 3 de la guía. No es una auditoría, no confirma la arquitectura interna del GAD y no presenta vulnerabilidades como hallazgos reales.

## Introducción

La seguridad informática comprende la protección de la información y de los servicios que la utilizan. En este avance se consideran la confidencialidad, integridad y disponibilidad (CID), junto con la autenticación, autorización, trazabilidad, no repudio y continuidad de servicios que indica la guía de prácticas. La aplicación de estos principios debe partir de los activos identificados y de los riesgos del escenario, sin confundir recomendaciones con controles que ya existan.

El caso de estudio es el GAD Municipal de Archidona. Las páginas institucionales consultadas públicamente muestran servicios y requisitos municipales que permiten definir categorías de información para un ejercicio académico. Estas fuentes no describen cómo se reciben, procesan, almacenan o protegen esos datos internamente. Por esa razón, las aplicaciones internas, bases de datos, cuentas, equipos, redes y controles que se incluyen en este documento se identifican como supuestos cuando no hay evidencia pública que los confirme.

Para relacionar las recomendaciones con marcos vigentes se consideran ISO/IEC 27001:2022 e ISO/IEC 27002:2022 como referencias para la gestión de seguridad y los controles, y el Marco de Ciberseguridad NIST 2.0, publicado en 2024, como marco de gestión de riesgos. No se afirma que el GAD haya adoptado o certificado estos estándares (International Organization for Standardization, 2022a, 2022b; Pascoe et al., 2024).

Este informe corresponde a un **avance documental y de escritorio** de las secciones 1, 2 y 3. Las valoraciones son académicas y preliminares. Antes de presentar la versión final se deben volver a comprobar las fuentes, tomar e incorporar capturas propias, revisar los criterios con el docente y completar las actividades que aún están pendientes.

## Desarrollo o procedimiento

### Escenario y alcance

Se seleccionó como organización real de referencia al GAD Municipal de Archidona. El análisis se limita a las tres primeras actividades de la guía:

1. Caracterización del entorno organizacional e identificación y clasificación de activos.
2. Aplicación de fundamentos, modelos, estándares y controles de seguridad.
3. Identificación de amenazas, perfiles de posibles atacantes y priorización académica de riesgos.

El escenario es académico: describe categorías de activos y servicios que pueden ser relevantes para un municipio, pero no pretende representar la infraestructura real del GAD. El trabajo realizado hasta este avance es una revisión documental en escritorio de páginas públicas. No se visitaron instalaciones ni se accedió a servicios restringidos.

### Procedimiento de revisión documental

1. Se revisó la guía oficial para confirmar las actividades 1, 2 y 3 y el formato general solicitado para el informe.
2. Se consultaron el portal institucional y las páginas públicas de trámites, movilidad e información turística el 25 de diciembre de 2026.
3. Se registraron los datos que las páginas muestran y sus límites. La existencia de un requisito público no se tomó como prueba de que el documento se procese digitalmente.
4. Se propusieron categorías de activos y niveles CID para un escenario académico. Los elementos internos no verificados se marcaron como supuestos.
5. Se plantearon amenazas y riesgos hipotéticos con una escala explícita para que las valoraciones puedan revisarse.
6. Se identificaron las evidencias que faltan. Las capturas de pantalla deberán ser tomadas directamente por el estudiante y añadidas antes de entregar la versión final.

### Convención de procedencia y certeza

- **Público observado:** información que aparece en una página institucional consultada.
- **Supuesto académico:** elemento interno hipotético utilizado para construir el escenario; no está confirmado por las fuentes consultadas.
- **Recomendación:** control propuesto para el ejercicio; no se afirma que esté implementado.
- **Valoración académica:** estimación preliminar de criticidad, probabilidad o impacto; no equivale a una medición institucional.
- **Pendiente de validación:** dato que debe volver a comprobarse o complementarse antes de la entrega final.

### Fuentes públicas revisadas

| Fuente | Información observada en la consulta | Uso y límite en este informe |
|---|---|---|
| [Portal institucional](https://archidona.gob.ec/) | La portada enlaza servicios en línea, turismo, trámites y movilidad. También presenta información institucional y horarios de atención. | Sirve para reconocer servicios públicos y orientar el caso. No confirma sistemas internos, responsables técnicos ni controles de seguridad. |
| [Trámites](https://archidona.gob.ec/tramites/) | La página enumera requisitos para gestiones municipales, incluidos documentos personales y prediales. | Permite identificar categorías de información que podrían requerir protección. No demuestra recepción digital, almacenamiento ni flujo interno de esos documentos. |
| [Movilidad](https://archidona.gob.ec/movilidad/) | La página enumera requisitos para gestiones vehiculares y menciona documentos personales y del vehículo. El texto consultado contiene referencias a los años 2021 y 2023. | Se usa solo como referencia pública preliminar. La vigencia de esos requisitos no está confirmada y debe verificarse directamente antes de presentarlos como actuales. |
| [Información turística](https://archidona.gob.ec/informacion-turistica/) | Presenta información general sobre el cantón, atractivos y actividades turísticas. | Da contexto territorial; no se usa como evidencia de infraestructura informática ni de seguridad municipal. |

La portada enlaza un servicio de consulta en línea en `consultaenlinea.archidona.gob.ec`. En este avance se observó el enlace público, pero no se validaron su funcionamiento, operador, arquitectura, tratamiento de datos ni relación técnica con los sistemas internos del GAD.

## Resultados

### Actividad 1: caracterización del entorno y activos de información

#### Contexto organizacional preliminar

El GAD Municipal de Archidona es la organización real seleccionada para el caso académico. La portada institucional presenta enlaces a servicios en línea, trámites, movilidad y turismo (GAD Municipal de Archidona, s. f.-a). Las páginas de trámites y movilidad publican requisitos documentales para algunas gestiones municipales y vehiculares (GAD Municipal de Archidona, s. f.-c, s. f.-d).

La información disponible permite identificar como usuarios del escenario a la ciudadanía que consulta información pública y a usuarios municipales que participarían en la atención de trámites. La cantidad de usuarios, las áreas internas completas, los sistemas de información, los roles, los dispositivos y la conectividad de la institución **no se pudieron confirmar** en las fuentes consultadas. No se inventa una cifra de usuarios ni un organigrama. Si la guía o el docente requiere esos datos para completar la actividad, se deberán solicitar por una fuente autorizada o establecer como supuestos explícitos y aprobados para el modelo.

| Elemento solicitado por la guía | Estado preliminar |
|---|---|
| Actividad y servicios públicos | Se observaron enlaces institucionales a trámites, movilidad, turismo y consulta en línea. |
| Número aproximado de usuarios | No verificado; pendiente de fuente autorizada o supuesto académico acordado. |
| Áreas o departamentos | No se dispone de un organigrama completo. Una referencia a Recaudación en requisitos públicos no se considera evidencia de toda la estructura organizacional. |
| Servicios tecnológicos | Se observó el portal web y un enlace público a consulta en línea; no se analizó su funcionamiento ni su arquitectura. |
| Sistemas de información principales | No verificados. No se asignan nombres de plataformas internas. |
| Conectividad interna y externa | La existencia de un portal público implica publicación en Internet; la red LAN, Wi-Fi y su topología interna no se conocen. |
| Necesidades de protección | Se estiman académicamente para categorías de información y continuidad de servicios; no son controles ni incidentes confirmados. |

#### Inventario preliminar y clasificación CID

La escala de esta tabla es académica: **1 = bajo, 2 = medio, 3 = alto**. Los valores expresan la necesidad de protección para el escenario, no una medición del GAD. C corresponde a confidencialidad; I, a integridad; D, a disponibilidad.

| ID | Activo o categoría | Procedencia y estado | C | I | D | Justificación preliminar |
|---|---|---|---:|---:|---:|---|
| A-01 | Contenido y portal institucional público | Portal público observado | 1 | 2 | 3 | El contenido está destinado a difundirse públicamente; su modificación indebida podría desinformar y su indisponibilidad limitaría el acceso a información. |
| A-02 | Enlace a consulta en línea | Enlace observado; servicio y tratamiento interno no verificados | 2 | 2 | 2 | La clasificación es provisional porque no se examinó qué datos consulta el servicio ni cómo opera. |
| A-03 | Categorías de documentos personales y prediales asociadas a trámites | Requisitos mencionados en página pública; tratamiento interno desconocido | 3 | 3 | 2 | Si se procesaran en el escenario, su divulgación o alteración podría afectar a las personas y a la gestión del trámite. |
| A-04 | Categorías de documentos personales y vehiculares | Requisitos mencionados en página pública; vigencia de algunos requisitos no confirmada | 3 | 3 | 2 | Se considera la posible sensibilidad y necesidad de exactitud de la información; no se afirma que exista una base digital. |
| A-05 | Cuentas, roles y credenciales de usuarios internos | Supuesto académico | 3 | 3 | 3 | Se incluyen para representar acceso a información y servicios del escenario; no se confirmó un sistema de cuentas institucional. |
| A-06 | Aplicaciones internas y bases de datos | Supuesto académico; no identificadas en las páginas consultadas | 3 | 3 | 3 | Se modelan únicamente como categorías que podrían soportar trámites; su existencia y configuración no están verificadas. |
| A-07 | Equipos de usuario, servidores y dispositivos móviles | Supuesto académico | 2 | 3 | 2 | Se incluyen como activos posibles para un escenario de escritorio; no se inventaría cantidad, marca ni ubicación real. |
| A-08 | Red LAN, Wi-Fi y equipos de conectividad | Supuesto académico | 1 | 3 | 3 | Se modelan para analizar la guía; no representan la topología real del GAD. |
| A-09 | Registros, respaldos y recuperación | Recomendación / elemento del escenario, no verificado | 2 | 3 | 3 | La clasificación refleja el valor de preservar y recuperar registros ante un evento hipotético; no confirma que existan respaldos actuales. |

#### Diagrama conceptual preliminar

El siguiente diagrama separa lo observado públicamente del escenario hipotético. Las líneas discontinuas representan relaciones que no se han podido verificar técnicamente.

```mermaid
flowchart LR
    C[Ciudadanía]
    WEB[Portal institucional público<br/>observado]
    LINK[Enlace público a consulta en línea<br/>funcionamiento y arquitectura no verificados]
    TR[Información pública de trámites y movilidad]

    C --> WEB
    WEB --> TR
    WEB -. enlace publicado; relación técnica no verificada .-> LINK
    C -. consulta pública posible; flujo no verificado .-> LINK

    subgraph H["Escenario académico hipotético; no representa la red real"]
        U[Usuarios y roles genéricos]
        LAN[Red LAN y Wi-Fi simuladas]
        APP[Aplicación de trámite hipotética]
        DB[Base de datos hipotética]
        CTRL[Controles propuestos:<br/>acceso, respaldo, registro y monitoreo]
        U --> LAN
        LAN --> APP
        APP --> DB
        CTRL -. protección propuesta .-> LAN
        CTRL -. protección propuesta .-> APP
        CTRL -. protección propuesta .-> DB
    end
```

El diagrama es una herramienta de análisis académico. No contiene direcciones IP, nombres de equipos, servidores ni configuraciones reales de la institución.

### Actividad 2: fundamentos, modelos y controles

#### Principios aplicados al escenario

| Principio | Aplicación académica al caso |
|---|---|
| Confidencialidad | Restringir el acceso a categorías de documentos personales y prediales si se procesaran en el escenario. |
| Integridad | Evitar alteraciones no autorizadas de información publicada y de registros de trámites hipotéticos. |
| Disponibilidad | Considerar la continuidad del portal público y la recuperación de servicios modelados. |
| Autenticación | Verificar la identidad de los usuarios antes de acceder a funciones no públicas, si existieran. |
| Autorización | Asignar permisos por rol y limitar el acceso a lo necesario para cada tarea. |
| Trazabilidad | Registrar accesos y cambios relevantes en el escenario, con protección y revisión de registros. |
| No repudio | Conservar evidencia apropiada de aprobaciones y acciones según el proceso modelado. |
| Continuidad de servicios | Planificar respaldos y recuperación de los servicios académicamente propuestos. |

#### Relación preliminar entre activos, amenazas e iniciativas de control

| Activo o servicio del escenario | Amenaza y condición | Impacto posible | Control recomendado | Principio relacionado |
|---|---|---|---|---|
| Documentos asociados a trámites | Divulgación o acceso no autorizado; condición hipotética | Exposición de información personal y afectación de la confianza | Minimización de datos, acceso por rol, custodia y eliminación segura según política aplicable | Confidencialidad |
| Registros de trámites hipotéticos | Alteración accidental o maliciosa; condición hipotética | Errores en la atención y pérdida de integridad de registros | Control de cambios, separación de funciones y registro de auditoría | Integridad y trazabilidad |
| Portal o servicio público | Indisponibilidad por falla o evento externo; escenario hipotético | Interrupción de consulta de información pública | Monitoreo, respaldos y procedimiento de continuidad y recuperación | Disponibilidad y continuidad |
| Cuentas de usuarios hipotéticas | Robo de credenciales o permisos excesivos | Acceso no autorizado a funciones o información | Cuentas individuales, autenticación reforzada cuando sea viable y mínimo privilegio | Autenticación y autorización |
| Información publicada de movilidad | Posible desactualización de requisitos | Confusión o trámites preparados con información no vigente | Revisión editorial periódica, fecha de actualización visible y canal de consulta oficial | Integridad y disponibilidad de información confiable |

Las medidas anteriores son recomendaciones para el escenario. No se verificó su implementación en el GAD.

#### Marcos de referencia

- **ISO/IEC 27001:2022:** referencia para organizar la gestión de seguridad de la información según riesgos y necesidades de la organización.
- **ISO/IEC 27002:2022:** referencia de controles que pueden orientar recomendaciones de acceso, activos, registros, respaldo y protección.
- **NIST Cybersecurity Framework 2.0:** marco para organizar la gestión de riesgos mediante las funciones Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar.

La relación es académica y no implica que el GAD haya adoptado, certificado o auditado esos marcos. La selección final de controles debe ajustarse a las actividades de la guía, a la pertinencia del escenario y a las indicaciones del docente.

### Actividad 3: amenazas, perfiles y gestión preliminar del riesgo

#### Perfiles de posibles atacantes

Los perfiles siguientes son categorías previstas por la guía; no se atribuyen a personas ni a incidentes del GAD.

| Perfil | Posible interés o condición en el escenario |
|---|---|
| Usuario interno negligente | Podría cometer errores al manejar documentos, contraseñas o equipos. |
| Usuario interno malintencionado | Podría intentar usar permisos legítimos para consultar o alterar información sin autorización. |
| Atacante externo | Podría intentar afectar un servicio públicamente expuesto; no se comprobó ninguna exposición vulnerable. |
| Ciberdelincuente o bot automatizado | Podría buscar servicios accesibles en Internet de forma oportunista; es una amenaza general, no un evento observado aquí. |
| Actor oportunista o ingeniería social | Podría intentar obtener información mediante engaño; no se realizó ninguna prueba ni contacto con personal. |

#### Criterios de valoración

Se usa una escala preliminar de **1 a 3**, elegida para este ejercicio y no presentada como metodología institucional:

| Valor | Probabilidad | Impacto |
|---:|---|---|
| 1 | Baja: existen pocas condiciones conocidas que favorezcan el escenario. | Bajo: afectación limitada y recuperable. |
| 2 | Media: el escenario es plausible bajo los supuestos declarados. | Medio: podría afectar un proceso o requerir recuperación y revisión. |
| 3 | Alta: el escenario es especialmente plausible según razones documentadas. | Alto: podría afectar información sensible, registros importantes o continuidad. |

**Nivel = probabilidad × impacto.** Para esta escala: 1–2 = bajo, 3–4 = medio y 6–9 = alto. No se obtiene un puntaje de 5. Los valores son estimaciones académicas preliminares, no datos estadísticos ni resultados de una evaluación técnica del GAD.

#### Matriz básica de riesgos

| ID | Activo | Amenaza | Vulnerabilidad o condición | Prob. | Impacto | Nivel | CID | Tratamiento recomendado y fundamento |
|---|---|---|---|---:|---:|---|---|---|
| R-01 | Documentos personales o prediales del escenario | Acceso o divulgación no autorizados | Manejo digital y permisos internos no verificados; supuesto académico | 2 | 3 | 6 — Alto | C | Aplicar minimización, acceso por rol y custodia adecuada si el proceso se modela. La página pública solo evidencia que ciertos requisitos se mencionan, no cómo se procesan. |
| R-02 | Registros de trámites hipotéticos | Alteración de datos | Controles de cambio y separación de funciones desconocidos; supuesto académico | 2 | 3 | 6 — Alto | I | Proponer roles limitados, registro de cambios y revisión de operaciones relevantes. |
| R-03 | Portal o servicio municipal público | Interrupción del servicio | Dependencia, redundancia y recuperación no verificadas; supuesto académico | 2 | 3 | 6 — Alto | D | Recomendar monitoreo, copias de respaldo y un plan de recuperación proporcional. No se probó la disponibilidad ni la resiliencia del portal. |
| R-04 | Cuentas del escenario | Phishing o robo de credenciales | Protección de cuentas y formación de usuarios no verificadas; supuesto académico | 2 | 2 | 4 — Medio | C / I / D | Proponer cuentas individuales, mínimo privilegio, autenticación reforzada si está disponible y capacitación. |
| R-05 | Registros y respaldos hipotéticos | Pérdida o imposibilidad de recuperación | Existencia, separación y prueba de respaldos desconocidas | 1 | 3 | 3 — Medio | I / D | Recomendar copias separadas y pruebas de restauración en entornos propios o autorizados; no se afirma que el GAD carezca de respaldos. |
| R-06 | Información pública de movilidad | Uso de requisitos que podrían no estar vigentes | La página consultada contiene referencias a 2021 y 2023; vigencia actual no confirmada | 2 | 2 | 4 — Medio | I / D | Confirmar la información con el canal institucional competente y publicar fecha de actualización. Este es un riesgo de confiabilidad de contenido; no es una vulnerabilidad técnica confirmada. |

#### Priorización preliminar

R-01, R-02 y R-03 obtienen el nivel alto dentro de la escala académica porque combinan una probabilidad media con un impacto potencial alto en información o continuidad. R-04, R-05 y R-06 se mantienen en nivel medio. Esta priorización no significa que esos eventos hayan ocurrido ni que existan las condiciones hipotéticas descritas en la infraestructura real.

La primera mejora para este informe es cerrar la incertidumbre documental: capturar las páginas públicas consultadas, verificar la vigencia de la información de movilidad y acordar con el docente cómo representar los datos organizacionales que no sean públicos.

## Conclusiones

1. Las páginas públicas consultadas permiten reconocer el portal institucional, enlaces a servicios y categorías de documentos mencionados en trámites municipales y vehiculares.
2. Estas fuentes no permiten confirmar cuántos usuarios tiene la institución, su organigrama completo, sus aplicaciones internas, bases de datos, topología de red ni controles de seguridad.
3. El inventario, las clasificaciones CID, los perfiles y los puntajes de riesgo de este avance son propuestas académicas. Las vulnerabilidades descritas son hipótesis y no hallazgos técnicos.
4. La página de movilidad consultada contiene referencias a años anteriores; se requiere confirmar la vigencia antes de utilizar sus requisitos como información actual.
5. El avance todavía necesita capturas auténticas de las páginas, revisión de los supuestos con el docente y ajuste final de citas, matrices y formato UEA. No se realizaron escaneos, intentos de acceso, pruebas de credenciales ni análisis de sistemas reales.

## Bibliografía

GAD Municipal de Archidona. (s. f.-a). *Inicio*. Recuperado el 25 de diciembre de 2026, de https://archidona.gob.ec/

GAD Municipal de Archidona. (s. f.-b). *Información turística*. Recuperado el 25 de diciembre de 2026, de https://archidona.gob.ec/informacion-turistica/

GAD Municipal de Archidona. (s. f.-c). *Movilidad*. Recuperado el 25 de diciembre de 2026, de https://archidona.gob.ec/movilidad/

GAD Municipal de Archidona. (s. f.-d). *Trámites*. Recuperado el 25 de diciembre de 2026, de https://archidona.gob.ec/tramites/

International Organization for Standardization. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection—Information security management systems—Requirements*. https://www.iso.org/standard/27001

International Organization for Standardization. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection—Information security controls*. https://www.iso.org/standard/75652.html

Pascoe, C., Quinn, S., & Scarfone, K. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.CSWP.29

Universidad Estatal Amazónica. (s. f.). *Guía de prácticas del componente práctico-experimental: Guía de Prácticas #01: diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado* [Guía de prácticas].

## Anexos y evidencias

Las capturas de pantalla **no están incluidas en este borrador**. Para completar los anexos, el estudiante debe tomar capturas directamente desde el navegador y guardarlas en `../evidencias/`, procurando que sean legibles y que permitan identificar la página y su URL. En el informe final se añadirá la fecha real en que se tomó cada captura.

| Anexo | Evidencia prevista | Estado |
|---|---|---|
| A | Captura del portal institucional y sus enlaces públicos | Pendiente de captura por el estudiante |
| B | Captura de la página pública de trámites | Pendiente de captura por el estudiante |
| C | Captura de la página pública de movilidad | Pendiente de captura por el estudiante; verificar vigencia de los requisitos |
| D | Inventario, tabla de controles y matriz de riesgos de este informe | Incluidos como resultados preliminares; requieren revisión |
| E | Diagrama conceptual del escenario | Incluido como modelo académico; no representa la red real |

> Antes de entregar: verificar las páginas y fechas, completar las capturas propias, confirmar con el docente los datos que deban manejarse como supuestos, revisar las referencias en formato APA 7.ª edición y adaptar el documento al formato UEA solicitado.
