# 02. Inventario y clasificación de activos CID

- **Caso:** GAD Municipal A – Caso de estudio anonimizado
**Estado:** clasificación académica preliminar; no es inventario institucional.

| Dato | Información |
|---|---|
| Universidad | Universidad Estatal Amazónica |
| Asignatura | Seguridad Informática — UEA-L-UFPTI-015 |
| Estudiante | Salazar Ajon Ronald Javier |
| Fecha de revisión documental | 25 de diciembre de 2026 |

## Criterio de clasificación

Se asigna una necesidad de protección **1 (baja), 2 (media) o 3 (alta)** para confidencialidad (C), integridad (I) y disponibilidad (D). Las valoraciones son juicios académicos; no proceden de una medición ni de información interna.

- **Confidencialidad:** impedir divulgación no autorizada.
- **Integridad:** preservar exactitud y evitar modificaciones no autorizadas.
- **Disponibilidad:** mantener acceso oportuno a la información o servicio.

## Inventario preliminar

| ID | Activo o categoría | Procedencia y certeza | C | I | D | Justificación académica |
|---|---|---|---:|---:|---:|---|
| A-01 | Contenido y portal institucional público | Existencia de contenido público observada | 1 | 2 | 3 | El contenido se difunde públicamente; una modificación indebida podría desinformar y una interrupción limitar el acceso. |
| A-02 | Enlace público a consulta en línea | Enlace observado; servicio y tratamiento no verificados | 2 | 2 | 2 | Valoración provisional porque no se examinó qué datos consulta ni cómo opera. |
| A-03 | Categorías de documentos personales asociadas a trámites | Requisitos mencionados en páginas públicas; tratamiento interno desconocido | 3 | 3 | 2 | Si se procesaran en el escenario, su exposición o alteración podría afectar a las personas y al trámite. |
| A-04 | Cuentas, roles y credenciales | Supuesto académico | 3 | 3 | 3 | Categoría incluida para analizar acceso; no se confirmó un sistema institucional de cuentas. |
| A-05 | Aplicaciones y bases de datos internas | Supuesto académico; no identificadas | 3 | 3 | 3 | Modelo hipotético para el ejercicio; existencia y configuración no verificadas. |
| A-06 | Equipos de usuario, servidores y dispositivos | Supuesto académico | 2 | 3 | 2 | Categorías hipotéticas; no se inventan cantidades, marcas ni ubicaciones. |
| A-07 | Red LAN, Wi-Fi y conectividad | Supuesto académico | 1 | 3 | 3 | Se incluyen para analizar la guía; no representan la topología real. |
| A-08 | Registros, respaldos y recuperación | Recomendación/categoría del escenario; no verificada | 2 | 3 | 3 | Representa una necesidad de preservación y recuperación; no confirma respaldos existentes. |

## Interpretación y límites

A-01 a A-03 se vinculan con información pública observada o mencionada en requisitos. A-04 a A-08 son supuestos o necesidades propuestas. La referencia pública a documentos no demuestra que se digitalicen, almacenen en bases de datos o procesen mediante infraestructura determinada.

Las puntuaciones CID no son hallazgos, certificaciones ni declaraciones sobre la postura de seguridad de **GAD Municipal A**. Un inventario real requeriría información autorizada.

## Fuentes

- Registro anonimizado de procedencia: [05. Registro de procedencia de datos](05_registro_procedencia_datos.md).
- Marcos de referencia y mapeo: [04. Controles y matriz de riesgos](04_tablas_controles_y_matriz_riesgos.md).
