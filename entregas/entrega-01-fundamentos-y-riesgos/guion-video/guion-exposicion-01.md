# Guion cronometrado — Entrega 01

- **Caso:** GAD Municipal A – Caso de estudio anonimizado
- **Duración objetivo:** 6 minutos
- **Uso:** exposición sobre las 8 diapositivas de `PRESENTACION_AVANCE_01_VISTA_PORTADA.pptx`.
- **Estado:** video grabado; enlace de YouTube pendiente.

> Las valoraciones y controles son académicos. No describen hallazgos ni la configuración real de la entidad.

## 00:00–00:35 | Diapositiva 1 — Presentación

**En pantalla:** diapositiva 1. Cambia a la diapositiva 2 al llegar a 00:35.

Buenos días. Soy Salazar Ronald y voy a presentar el avance de la Entrega 01 de Seguridad Informática: fundamentos, entorno y riesgos. Para proteger la identidad de la entidad real que tomamos como referencia, la llamamos **GAD Municipal A – Caso de estudio anonimizado**. Este trabajo es documental y académico; no es una auditoría y no hicimos pruebas en sus sistemas.

## 00:35–01:20 | Diapositiva 2 — Contexto y alcance

**En pantalla:** diapositiva 2. Cambia a la diapositiva 3 al llegar a 01:20.

Para describir el contexto, revisé páginas institucionales públicas sobre el portal, trámites y movilidad. La consulta quedó registrada con fecha 25 de diciembre de 2026. Las páginas mostraban información de servicios y algunos requisitos. En esta versión omitimos las direcciones web, la ubicación, los logotipos y las capturas porque podrían revelar la identidad de la entidad. Esta decisión también queda explicada en el registro de procedencia.

## 01:20–02:05 | Diapositiva 3 — Lo observado y lo no verificado

**En pantalla:** diapositiva 3. Cambia a la diapositiva 4 al llegar a 02:05.

Aquí es importante separar lo que observamos de lo que no pudimos verificar. Las páginas públicas muestran información institucional y algunos requisitos, pero no explican cómo se procesan los documentos ni qué sistemas los soportan. No confirmamos usuarios, cuentas, aplicaciones, bases de datos, equipos, políticas, respaldos o topología de red. Por eso, los elementos internos del modelo se presentan como supuestos académicos, no como hechos. Tampoco afirmamos que hayan ocurrido incidentes o que existan vulnerabilidades.

## 02:05–02:55 | Diapositiva 4 — Activos y clasificación CID

**En pantalla:** diapositiva 4. Cambia a la diapositiva 5 al llegar a 02:55.

El inventario reúne el portal y su contenido público, un enlace de consulta, categorías de documentos mencionadas en requisitos y otros activos hipotéticos, como cuentas, aplicaciones, equipos, redes y respaldos. Los clasificamos de uno a tres según la necesidad de confidencialidad, integridad y disponibilidad. Por ejemplo, si se procesaran documentos personales en el escenario, su confidencialidad e integridad serían importantes. En cambio, el contenido público requiere disponibilidad para que la ciudadanía pueda consultarlo. Son valoraciones académicas, no un inventario institucional.

## 02:55–03:45 | Diapositiva 5 — Diagrama conceptual

**En pantalla:** diapositiva 5. Cambia a la diapositiva 6 al llegar a 03:45.

El diagrama tiene dos partes. Arriba está lo que se observó en páginas públicas: ciudadanía, portal e información de servicios. La línea discontinua hacia el enlace de consulta indica que vimos el enlace publicado, pero no comprobamos su funcionamiento ni cómo está conectado. Abajo aparece un escenario hipotético con usuarios, red, aplicación y base de datos. Esas flechas muestran solo un flujo conceptual; no representan la red real de GAD Municipal A.

## 03:45–04:35 | Diapositiva 6 — Fundamentos, estándares y controles

**En pantalla:** diapositiva 6. Cambia a la diapositiva 7 al llegar a 04:35.

Relacionamos confidencialidad, integridad y disponibilidad con autenticación, autorización, trazabilidad y continuidad. ISO/IEC 27001:2022 orienta la gestión de riesgos; ISO/IEC 27002:2022 ofrece controles de referencia. En el modelo, el acceso por rol se relaciona con los controles 5.15 y 5.18, y con NIST CSF 2.0, categoría PR.AA-05. Para respaldos y recuperación usamos ISO 27002 8.13 y las categorías NIST PR.DS-11 y RC.RP-01. Esta correspondencia es académica: no significa que la entidad haya adoptado esos marcos.

## 04:35–05:30 | Diapositiva 7 — Riesgos y prioridades

**En pantalla:** diapositiva 7. Cambia a la diapositiva 8 al llegar a 05:30.

La matriz multiplica probabilidad por impacto en una escala de uno a tres. Los riesgos R-01, R-02 y R-03 obtienen seis y empatan en nivel alto. En R-01, el impacto potencial es la exposición de documentos personales; en R-02, la alteración de registros podría afectar la exactitud de los trámites; y en R-03, una interrupción podría limitar el acceso a un servicio público. Por eso se priorizan juntos, cada uno por una dimensión distinta: confidencialidad, integridad y disponibilidad. Proponemos limitar accesos, registrar cambios y planificar monitoreo y recuperación. Son escenarios hipotéticos, no incidentes ni vulnerabilidades comprobadas.

## 05:30–06:00 | Diapositiva 8 — Cierre

**En pantalla:** diapositiva 8 durante el cierre. Termina la exposición al llegar a 06:00.

En resumen, la revisión pública aporta un contexto inicial, pero no permite conocer la operación interna. El inventario, el diagrama, los riesgos y los controles son académicos y requieren revisión docente. No escaneamos sistemas ni accedimos a servicios reales. El siguiente paso es revisar el enfoque con el docente y grabar la exposición dentro del tiempo solicitado. Gracias.

## Antes de grabar

- Ensayar con las diapositivas en orden para mantener una duración cercana a seis minutos.
- Mantener la denominación anonimizada y no mostrar URLs, ubicaciones, logotipos ni nombres de terceros.
- Explicar como hipótesis todo elemento no verificado.
- Añadir al README únicamente el enlace real del video después de grabarlo y comprobar que el docente pueda abrirlo.
