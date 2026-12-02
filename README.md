# Informes de calidad — UCA

Automatización asistida de la preparación de informes de calidad de títulos oficiales
de la Universidad de Cádiz.

## Documentación

- [Visión del proyecto](docs/VISION.md): contexto, objetivo y fases.
- [Skill de autoinformes](skills/uca-informes-calidad/SKILL.md): procedimiento de
  elaboración, recursos y criterios de entrega.
- [Procedimiento de evaluación](docs/PROCEDIMIENTO.md): cómo se evalúa la skill frente a
  autoinformes reales, paso a paso.
- [Lecciones](docs/LECCIONES.md): versiones de la skill y lecciones aprendidas en su
  evaluación, con su estado.
- [Instrucciones para agentes](AGENTS.md): reglas de trabajo de los agentes de IA en este
  repositorio.

## Estructura del repositorio

Las carpetas marcadas como *solo local* contienen datos personales o documentos internos y
no se versionan.

| Carpeta | Contenido |
|---|---|
| `skills/uca-informes-calidad/` | Skill vigente (seguimiento y renovación de la acreditación). |
| `.github/skills/preparar-caso/` | Skill de proyecto que prepara un caso de evaluación a partir del nombre del título, buscando sus documentos en la web del centro. |
| `dist/` | Zip de la skill para instalarla en Claude; se descarga desde la portada de la web (`index.html#instalar`). Se regenera con `python3 tools/empaquetar_skill.py`. |
| `tools/empaquetar_skill.py` | Script que genera el zip de `dist/` a partir de la skill vigente. |
| `tools/evaluacion/` | Script `evaluacion.py` (`enlaces`, `caso`, `nueva`, `medir`, `valoracion`) del procedimiento de evaluación. |
| `docs/` | Visión, procedimiento de evaluación y lecciones. |
| `docs/evaluacion/` | Rúbrica y plantillas de cotejo y ficha. |
| `docs/calidad-2026/` | Materiales del Servicio de Calidad para la convocatoria 2027: plantilla, guía rápida, recomendaciones de ACCUA y comparativas (ver su `README.md`). Las revisiones comentadas y los censos del PTGAS son *solo locales*. |
| `docs/peticiones-cartera/` | Peticiones de cartera de los centros y solicitud de la fase 1 al Sistema de Información (modelo de datos e informe de indicadores del Anexo I). *Solo local.* |
| `evals/casos.csv` | Catálogo de casos de evaluación. |
| `evals/casos/<id>/` | Por cada caso: documentos de entrada (`entrada/`), autoinforme humano de referencia (`referencia/`, si ya está publicado) y procedencia de los documentos (`fuentes.json` y `fuentes.md`). |
| `evals/ejecuciones/Enn-<id>/` | Por cada ejecución: ficha, borrador, cotejos, métricas y, si se envió a la coordinación, `rubrica-valoracion.xlsx` (copia de la plantilla `docs/evaluacion/rubrica-valoracion.xlsx`). Las hojas devueltas (`valoracion-coordinacion*.xlsx`) y su consolidación (`valoracion.json`) son *solo locales*. |
| `evals/historial.md` | Resultados y relato de cada ejecución. *Solo local.* |
| `samples/` | Autoinformes reales de ejemplo (seguimiento y renovación). *Solo local.* |
| `old-skills/autoinforme-seguimiento-uca/` | Versión anterior de la skill, solo de seguimiento, usada en las primeras evaluaciones. *Solo local.* |
| `web/` | Web del proyecto (ver abajo). |

## Web del proyecto

`web/` contiene cuatro páginas estáticas para los colectivos implicados de la UCA, con una hoja
de estilos común (`styles.css`); los estilos propios de cada página van en línea.

- `index.html`: portada del asistente: qué es, cómo funciona (agente de IA, skill y MCP de
  LinceBI), requisitos, activación de la skill publicada en la organización (y el zip para
  cuentas ajenas a ella), uso, problemas frecuentes y
  acceso al área de desarrollo.
- Área de desarrollo, con navegación propia:
  - `procedimiento.html`: cómo se evalúa la skill: proceso de evaluación y rúbrica.
  - `evaluacion.html`: resultados de la evaluación: resumen de cifras al principio, evolución de
    la nota, tabla por ejecución (nota de cada aspecto, media, errores graves y ficha resumida),
    próximos pasos y material para que las coordinaciones la revisen.
  - `aprendizaje.html`: lecciones aprendidas en cada versión de la skill (línea temporal).

Al hacer push a `main`, `.github/workflows/pages.yml` cifra las cuatro páginas con una
contraseña compartida (StatiCrypt, secreto `SITE_PASSWORD`; sin él el despliegue falla) y las
publica en GitHub Pages junto con `styles.css`, que no se cifra. Para verlas en local, abre
`web/index.html` en el navegador.
