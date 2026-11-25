# Instrucciones para agentes

Repositorio de la skill que redacta autoinformes de calidad de títulos de la Universidad de
Cádiz y de su evaluación frente a autoinformes reales. Contexto, objetivo y fases:
[`docs/VISION.md`](docs/VISION.md). Escribe en español de España, salvo que el usuario pida
otro idioma.

## Dónde está cada cosa

Cada contenido vive en una sola fuente: enlázala en lugar de copiarla.

| Tarea | Fuente |
|---|---|
| Elaborar o revisar un autoinforme | [`skills/uca-informes-calidad/SKILL.md`](skills/uca-informes-calidad/SKILL.md) y las referencias que indique su flujo |
| Preparar un caso de evaluación a partir del nombre de un título | [`.github/skills/preparar-caso/SKILL.md`](.github/skills/preparar-caso/SKILL.md) |
| Evaluar la skill: ejecución, registro de resultados y material para las coordinaciones | [`docs/PROCEDIMIENTO.md`](docs/PROCEDIMIENTO.md) |
| Versiones de la skill y estado de las lecciones | [`docs/LECCIONES.md`](docs/LECCIONES.md) |
| Plantilla, guía rápida y recomendaciones de ACCUA del Servicio de Calidad | [`docs/calidad-2026/README.md`](docs/calidad-2026/README.md) |
| Resultados de cada ejecución | `evals/historial.md` (solo local) |
| Estructura del repositorio y funcionamiento de la web | [`README.md`](README.md) |

## Cambiar la skill

- La skill cambia solo con lecciones aprobadas por el responsable y fuera de una evaluación:
  durante una ejecución queda congelada y las lecciones se proponen.
- Cumple las [reglas contra el sobreajuste](docs/PROCEDIMIENTO.md#reglas-contra-el-sobreajuste):
  los ejemplos literales proceden solo de títulos con `conjunto = excluido` en
  `evals/casos.csv`.
- En el mismo cambio, actualiza `SKILL.md`, las referencias afectadas y las tablas de
  versiones y lecciones de `docs/LECCIONES.md`, y regenera el zip que se descarga desde la web
  con `python3 tools/empaquetar_skill.py` (`dist/uca-informes-calidad.zip`).

## Datos personales

`evals/historial.md`, `evals/ejecuciones/*/valoracion-coordinacion*.xlsx`,
`evals/ejecuciones/*/valoracion.json`, `samples/`,
`old-skills/`, `docs/peticiones-cartera/`, `docs/calidad-2026/revisiones/` y
`docs/calidad-2026/censos-ptgas/` contienen datos personales y solo existen en local
(`.gitignore`). De ellos llegan al repositorio y a la web únicamente cifras agregadas y
lecciones generalizadas. `evals/casos.csv`, `evals/casos/` (documentos públicos de cada título)
y `evals/ejecuciones/` (incluido el material del paso 7) sí se versionan; no añadas ahí nada
con datos personales.

La web publica solo el avance y cifras globales. Nunca publica datos personales (nombres,
correos, teléfonos), documentos (PDF, DOCX, Excel, JSON) ni contenido de
`docs/peticiones-cartera/`. Única excepción: los enlaces de `evaluacion.html` al material del
paso 7 (borrador, ficha y hoja de valoración de `evals/ejecuciones/Enn-<id>/` y autoinforme
de `evals/casos/<id>/referencia/`), que está en el repositorio, no en `web/`.

## Web

- `web/index.html` es la portada del asistente (qué es, cómo funciona, requisitos, instalación,
  uso y problemas frecuentes): actualízalo cuando cambien la skill, el MCP, la instalación o el
  uso, y la versión vigente de su cabecera con cada versión nueva.
- `web/evaluacion.html` (resultados) se actualiza tras cada ejecución (pasos 6 y 7 del
  procedimiento). `web/procedimiento.html` explica el proceso y la rúbrica: actualízalo cuando
  cambien en `docs/PROCEDIMIENTO.md` o en `docs/evaluacion/rubrica.md`. `web/aprendizaje.html`
  muestra qué ha aprendido el asistente en cada versión: actualízalo cuando cambie el estado de
  las lecciones (paso 6 del procedimiento).
- Cada versión nueva de la skill recibe el siguiente número (v7, v8…) en `docs/LECCIONES.md`
  y en la línea temporal de `web/aprendizaje.html`.
- Los estilos comunes van en `web/styles.css`; los propios de una página, en línea. Si añades
  una página, inclúyela en la lista de StatiCrypt de `.github/workflows/pages.yml`.
- Al modificar una página, cambia su fecha de «Última actualización».
- La sal de `web/.staticrypt.json` es fija (no es secreta): cambiarla invalida el
  «Recordarme» de quienes ya accedieron.

## Entorno

- Comprueba que un comando exista en el repositorio antes de usarlo o documentarlo.
- Pide consentimiento al usuario antes de añadir pruebas automatizadas.
- El Python del sistema no trae las librerías necesarias y no hay `pdftotext`. Usa un entorno
  virtual temporal con `python-docx` para los scripts de la skill, `pypdf` para leer PDF y
  `tools/evaluacion/requirements.txt` para `evaluacion.py`.
- Con `python-docx`, `p.runs` no incluye el texto de los hipervínculos: usa `p.text` o recorre
  `p.iter_inner_content()` para leer el párrafo completo. Para añadir filas a una tabla de la
  plantilla sin perder el formato, localiza la tabla por el texto de su cabecera en minúsculas
  y clona el XML de una fila existente.
