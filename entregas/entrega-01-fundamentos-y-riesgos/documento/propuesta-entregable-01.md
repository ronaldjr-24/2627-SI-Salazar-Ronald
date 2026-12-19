# Propuesta de trabajo — Entrega 01: fundamentos y riesgos

## Caso de estudio

**Escenario académico basado en el GAD Municipal de Archidona, provincia de Napo, Ecuador**

| Dato | Información |
|---|---|
| Universidad | Universidad Estatal Amazónica |
| Asignatura | Seguridad Informática |
| Código | UEA-L-UFPTI-015 |
| Estudiante | Salazar Ronald |
| Entrega | 01 — Fundamentos y riesgos |
| Secciones de la guía | 1, 2 y 3 |
| Fecha de elaboración de esta propuesta | 19 de diciembre de 2026 |
| Estado | Plan de trabajo; las actividades y resultados todavía están pendientes |

> **Alcance de este documento:** esta propuesta planifica cómo se desarrollará la Entrega 01. No constituye una auditoría, no presenta hallazgos técnicos y no afirma conocer la infraestructura interna del GAD Municipal de Archidona.

## 1. Descripción y justificación del caso

Se propone tomar como referencia académica al GAD Municipal de Archidona y elaborar un análisis documental y de escritorio de las actividades 1, 2 y 3 de la Guía de Prácticas #01. El portal institucional publica información sobre trámites municipales y movilidad, y enlaza servicios para la ciudadanía. Esa información pública permite definir un contexto para estudiar, de manera académica, activos de información, principios de seguridad y riesgos posibles.

En la página pública de trámites se enumeran gestiones relacionadas, entre otras, con acometidas de agua potable y alcantarillado y certificaciones de servicios básicos. La página menciona documentos personales y prediales como requisitos (GAD Municipal de Archidona, s. f.-d). La página de movilidad, por su parte, publica requisitos para gestiones vehiculares (GAD Municipal de Archidona, s. f.-c). Esto permite proponer el análisis de **categorías de información** que podrían ser relevantes para esos trámites; no demuestra que esos documentos se almacenen digitalmente, cómo se procesan ni qué sistemas utiliza la institución.

La selección es pertinente para estudiar la protección de la información y la continuidad de servicios municipales sin acceder a sistemas internos. La propuesta separará en todo momento:

- **Información pública consultada:** contenido localizado en páginas institucionales, con su URL y fecha de revisión.
- **Supuesto académico:** elemento hipotético que se use para construir un escenario cuando no haya información pública verificable.
- **Recomendación:** control o medida que se propondría; no debe confundirse con un control implementado por el GAD.

## 2. Objetivos

### 2.1 Objetivo general

Planificar un análisis académico de fundamentos y riesgos de seguridad informática para un escenario basado en el GAD Municipal de Archidona, utilizando fuentes públicas y supuestos identificados, sin realizar pruebas sobre sistemas reales.

### 2.2 Objetivos específicos

1. Consultar y registrar fuentes públicas pertinentes para caracterizar el contexto municipal seleccionado.
2. Proponer un inventario de categorías de activos y un método para clasificarlos según confidencialidad, integridad y disponibilidad.
3. Relacionar principios y marcos de seguridad con el escenario, y planificar una tabla de controles recomendados.
4. Definir un método transparente para identificar, valorar y priorizar riesgos posibles.
5. Organizar los productos y evidencias que se prepararán al desarrollar las actividades de la Entrega 01.

## 3. Alcance, supuestos y límites

### 3.1 Alcance previsto

El trabajo cubrirá exclusivamente las secciones 1, 2 y 3 de la guía:

- **Sección 1:** caracterización del entorno organizacional y activos de información.
- **Sección 2:** fundamentos, modelos, estándares y controles de seguridad.
- **Sección 3:** amenazas, vulnerabilidades y gestión del riesgo.

Se revisarán fuentes institucionales disponibles al público, se diseñará un escenario académico y se elaborarán propuestas documentales. No se pretende describir exhaustivamente la organización ni certificar su postura de seguridad.

### 3.2 Supuestos que deberán declararse

- Los grupos de usuarios, procesos internos, áreas, aplicaciones, bases de datos, servidores y redes que no estén descritos en fuentes públicas **no se considerarán hechos confirmados**.
- Si se requiere representar esos elementos en un diagrama o inventario, se marcarán como **“supuesto del escenario académico”**.
- Las valoraciones de riesgo serán estimaciones académicas justificadas, no mediciones de incidentes ni resultados de una auditoría.
- La presencia de requisitos documentales en una página pública no permite concluir que la información se tramite por Internet o se almacene en una base de datos determinada.

### 3.3 Límites éticos y de seguridad

- No se escanearán puertos, buscarán vulnerabilidades, probarán credenciales ni realizarán intentos de acceso.
- No se accederá a cuentas, sistemas, redes ni bases de datos del GAD.
- No se capturará tráfico de la institución ni se recopilarán datos personales de ciudadanos.
- Las actividades serán documentales, de diseño o simuladas. Cualquier actividad técnica futura requerirá un entorno propio o una autorización expresa, específica y previa.
- Las evidencias serán auténticas y no expondrán información personal innecesaria.

## 4. Fuentes públicas iniciales y plan de validación

La consulta inicial del portal se realizó el **19 de diciembre de 2026**. Antes de usar un dato en el informe final se volverá a revisar la página, se guardará su título y URL exacta, y se comprobará que el contenido siga disponible.

| Fuente consultada | Información pública observada | Uso previsto y límite |
|---|---|---|
| [Portal institucional del GAD Municipal de Archidona](https://archidona.gob.ec/) | Presenta enlaces a servicios en línea, trámites, turismo y movilidad (GAD Municipal de Archidona, s. f.-a). | Orientar la búsqueda documental. La portada no confirma sistemas internos ni controles de seguridad. |
| [Trámites](https://archidona.gob.ec/tramites/) | Publica requisitos para algunas gestiones municipales e incluye referencias a documentos personales y prediales (GAD Municipal de Archidona, s. f.-d). | Identificar categorías de información que podrían requerir protección en el escenario. No prueba cómo se reciben, procesan o almacenan esos documentos. |
| [Movilidad](https://archidona.gob.ec/movilidad/) | Publica requisitos para trámites vehiculares y menciona documentación personal y vehicular (GAD Municipal de Archidona, s. f.-c). | Orientar la identificación de categorías de información del escenario. La página incluye referencias a años anteriores; la vigencia de cada requisito debe verificarse antes de presentarlo como actual. |
| [Información turística](https://archidona.gob.ec/informacion-turistica/) | Presenta información general del cantón, sus actividades y atractivos (GAD Municipal de Archidona, s. f.-b). | Contexto general de la jurisdicción; no se usará como evidencia de infraestructura informática municipal. |

La portada también enlaza un portal de servicios en línea. El contenido de ese portal no se da por revisado en esta propuesta; si se consulta después, se registrará por separado la fecha, la URL y el contenido público efectivamente observado. No se intentará evadir restricciones ni acceder a secciones privadas.

Para cada nueva fuente se completará una ficha:

| Campo | Registro por completar |
|---|---|
| Entidad autora | GAD Municipal de Archidona u otra entidad identificada en la fuente |
| Título de la página o documento | Título tal como aparece publicado |
| URL exacta | Enlace consultado |
| Fecha de publicación o actualización | Solo si la fuente la indica |
| Fecha real de consulta | Día en que se revisó |
| Dato utilizado | Resumen fiel del contenido público |
| Limitación | Dato no confirmado, contenido desactualizado o alcance de la fuente |

## 5. Metodología propuesta

El trabajo se desarrollará de forma documental, descriptiva y académica:

1. **Preparación:** revisar la guía, delimitar las secciones 1–3 y registrar el alcance y las reglas éticas.
2. **Revisión de fuentes:** consultar páginas oficiales y documentos públicos pertinentes; registrar URLs, fechas y limitaciones.
3. **Caracterización:** redactar un perfil basado en información verificable y separar expresamente cualquier supuesto.
4. **Identificación de activos:** definir categorías de activos relevantes para el escenario y justificar su inclusión.
5. **Clasificación CIA:** aplicar criterios explícitos de confidencialidad, integridad y disponibilidad a los activos seleccionados.
6. **Fundamentos y controles:** relacionar los principios y marcos pertinentes con los activos y los riesgos del escenario.
7. **Análisis de riesgos:** identificar eventos posibles, explicar las vulnerabilidades como hipótesis si no hay evidencia y aplicar una escala uniforme.
8. **Revisión:** comprobar trazabilidad de las afirmaciones, coherencia entre activos, riesgos y controles, citas y límites éticos antes de preparar el informe.

## 6. Plan de actividades según la guía

### 6.1 Actividad 1 — Caracterización organizacional y activos

Se preparará una descripción breve de la entidad y del contexto de estudio utilizando información institucional pública. Se documentarán las funciones o servicios que las fuentes consultadas efectivamente publiquen, sin inferir la composición interna de la institución.

Se propondrá un inventario con categorías como:

- información y documentos relacionados con trámites descritos públicamente;
- contenido y servicios publicados en el portal institucional;
- categorías de equipos, aplicaciones, redes o servicios que se necesiten para el escenario, identificadas como hipotéticas mientras no haya evidencia pública;
- usuarios y roles del escenario, descritos de forma genérica y académica.

El inventario que se elabore durante la actividad tendrá, como mínimo, estas columnas:

| Identificador | Activo o categoría | Tipo | Base documental o supuesto | Necesidad de confidencialidad | Necesidad de integridad | Necesidad de disponibilidad | Justificación |
|---|---|---|---|---|---|---|---|
| Por asignar | Por completar al desarrollar la actividad | Información, servicio, persona, equipo u otro | Fuente pública o supuesto explícito | Alta / media / baja, con justificación | Alta / media / baja, con justificación | Alta / media / baja, con justificación | Explicar la valoración |

Las categorías de información y el nivel CIA no se darán por resueltos con solo revisar una lista de requisitos: deberán analizarse y justificarse al realizar la actividad.

Se preparará un diagrama general conceptual con los componentes solicitados en la guía. Cada componente no comprobado se etiquetará como **hipotético**, **propuesto** o **simulado**. El diagrama no representará una topología real del GAD.

### 6.2 Actividad 2 — Fundamentos, modelos, estándares y controles

Se explicará cómo se aplicarían al escenario los principios indicados por la guía: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios. Se revisará la pertinencia de ISO/IEC 27001, ISO/IEC 27002, el Marco de Ciberseguridad del NIST y buenas prácticas, sin afirmar que el GAD los haya adoptado.

Se planificará una tabla de relación entre activos, riesgos y controles:

| Activo | Amenaza posible | Vulnerabilidad o condición hipotética | Impacto posible | Control recomendado | Propiedad CIA relacionada |
|---|---|---|---|---|---|
| Se completará con el inventario | Se justificará para el escenario | Se identificará como hipotética si no está comprobada | Se explicará sin presentarlo como incidente ocurrido | Se propondrá, no se describirá como existente | C / I / D, con justificación |

### 6.3 Actividad 3 — Gestión de amenazas, vulnerabilidades y riesgos

Se considerarán amenazas internas y externas pertinentes al escenario, como errores humanos, pérdida de información, phishing, malware, uso no autorizado de cuentas, fallas de configuración o indisponibilidad de servicios. Su inclusión en la propuesta no significa que hayan ocurrido en Archidona.

Para mantener consistencia se propone una escala académica de **1 a 3**:

**Probabilidad**

- **1 — Baja:** el escenario ofrece pocos motivos o condiciones para que ocurra; la estimación deberá explicarse.
- **2 — Media:** el evento es plausible dadas las condiciones asumidas o documentadas.
- **3 — Alta:** el evento es especialmente plausible en el escenario, con razones explícitas.

**Impacto**

- **1 — Bajo:** afectación limitada y recuperable, con efecto reducido en el servicio o la información.
- **2 — Medio:** afectación importante que puede interrumpir un proceso o requerir recuperación y revisión.
- **3 — Alto:** afectación grave a información sensible, integridad de registros, servicios importantes o continuidad.

El nivel preliminar se calculará como **probabilidad × impacto**: 1–2 bajo, 3–4 medio y 6–9 alto. Con factores de 1, 2 o 3 no se obtiene un resultado 5. Esta escala es una propuesta para el trabajo académico, no una metodología institucional del GAD; el docente puede pedir otra.

La matriz de riesgos que se prepare al ejecutar la actividad incluirá:

| ID | Activo | Amenaza | Vulnerabilidad o supuesto | Probabilidad (1–3) | Impacto (1–3) | Nivel | CIA afectada | Tratamiento y control recomendado | Justificación / fuente |
|---|---|---|---|---:|---:|---|---|---|---|
| Se asignará al desarrollar la actividad | Se vinculará al inventario | Evento posible | Se marcará como confirmado o hipotético | Pendiente | Pendiente | Pendiente | C / I / D | Se propondrá una medida | Se documentará la razón |

La prioridad no se basará únicamente en el puntaje: también se explicarán las consecuencias, los servicios involucrados, la calidad de las fuentes y las incertidumbres del escenario.

## 7. Productos y evidencias previstos

Al completar posteriormente las actividades, se espera preparar:

1. perfil documental del escenario y ficha de fuentes;
2. inventario de activos y clasificación CIA justificada;
3. diagrama conceptual del entorno;
4. explicación de fundamentos y relación con marcos pertinentes;
5. tabla de activos, amenazas, vulnerabilidades posibles, impactos y controles;
6. matriz de riesgos con escala definida y prioridades justificadas;
7. conclusiones y referencias en formato APA 7.

Las evidencias se limitarán a materiales auténticos, como referencias a páginas públicas y capturas que se tomen al realizar la consulta. En esta propuesta no se incluyen capturas ni se afirma que esos productos ya se hayan elaborado.

## 8. Organización y cronograma

La Entrega 01 se organizará en `documento/`, `presentacion/`, `guion-video/` y `evidencias/`, conforme a la estructura del proyecto. Este documento corresponde únicamente a la planificación inicial. El informe de resultados, la presentación o el video se prepararán cuando el docente indique que corresponden y cuando las actividades hayan sido realizadas.

La guía señala una duración de **32 horas para la práctica completa**. La distribución de esas horas entre las cuatro entregas deberá ajustarse a las indicaciones del docente; esta propuesta no asigna las 32 horas únicamente a la Entrega 01.

## 9. Criterios de revisión de la propuesta

Antes de iniciar la ejecución, se comprobará que:

- el alcance corresponde solo a las secciones 1, 2 y 3;
- las fuentes tienen título, URL y fecha real de consulta;
- toda afirmación sobre Archidona puede rastrearse a una fuente pública;
- los supuestos y las recomendaciones están etiquetados como tales;
- el diagrama no se presenta como arquitectura real;
- la metodología CIA y la escala de riesgo son consistentes y se pueden explicar;
- las matrices vinculan activos, riesgos, impactos y controles;
- no se han realizado ni insinuado pruebas técnicas no autorizadas;
- las referencias se preparan en APA 7 y se revisa la vigencia de la información antes del informe final.

## 10. Referencias preliminares

Las páginas web consultadas no muestran en el contenido revisado una fecha de publicación uniforme. Se usa **s. f.** y se indica la fecha de consulta. Al desarrollar el informe se confirmará el título exacto y cualquier fecha de actualización que aparezca en cada página.

- GAD Municipal de Archidona. (s. f.-a). *Inicio*. Recuperado el 19 de diciembre de 2026, de https://archidona.gob.ec/
- GAD Municipal de Archidona. (s. f.-b). *Información turística*. Recuperado el 19 de diciembre de 2026, de https://archidona.gob.ec/informacion-turistica/
- GAD Municipal de Archidona. (s. f.-c). *Movilidad*. Recuperado el 19 de diciembre de 2026, de https://archidona.gob.ec/movilidad/
- GAD Municipal de Archidona. (s. f.-d). *Trámites*. Recuperado el 19 de diciembre de 2026, de https://archidona.gob.ec/tramites/
- Universidad Estatal Amazónica. (s. f.). *Guía de prácticas del componente práctico-experimental: Seguridad Informática, Guía de Prácticas #01* [Guía de curso]. Archivo oficial proporcionado para la asignatura.

> **Pendiente para el desarrollo de la Entrega 01:** ampliar las fuentes bibliográficas académicas y normativas recientes, contrastar los datos institucionales, completar las matrices y elaborar el diagrama. Esta propuesta por sí sola no acredita que esas actividades se hayan realizado.
