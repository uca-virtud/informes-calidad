# Procedimiento de evaluación de la skill

Cómo evaluar `skills/uca-informes-calidad` de forma sistemática. Cada **ejecución** evalúa
**un título** y se orquesta entera desde GitHub Copilot CLI: el agente principal
(orquestador) lanza dos subagentes y ejecuta el script `tools/evaluacion/evaluacion.py`.

El responsable del proyecto valida el caso, decide qué lecciones se aplican a la skill y si
se envía material a la coordinación; todo lo demás lo hacen el orquestador y los subagentes.

## Piezas

| Pieza | Qué es |
|---|---|
| `tools/evaluacion/evaluacion.py` | Script con los subcomandos `enlaces`, `caso`, `nueva`, `medir` y `valoracion`. |
| `evals/casos.csv` | Catálogo de casos (`id`, `titulo`, `nivel`, `centro`, `tipo`, `curso`, `convocatoria`, `seguimiento_accua` y `conjunto`: `aprendizaje`, `reserva` o `excluido`). |
| `docs/evaluacion/rubrica.md` | Rúbrica cerrada: D1–D7 (0-1-2), bloqueantes B1–B3, causas S/D/I/H/E. |
| `docs/evaluacion/plantilla-cotejo.md` | Formato obligatorio de `cotejo-A.md` y `cotejo-B.md`. |
| `docs/evaluacion/plantilla-ficha.md` | Ficha de cada ejecución (la crea el script). |
| `evals/casos/<id>/entrada/` | Lo que recibiría la skill: autoinforme anterior, memoria, informe ACCUA… |
| `evals/casos/<id>/referencia/autoinforme-humano.*` | Autoinforme presentado por la coordinación. **Nunca** lo ve A al generar. No existe en los [casos sin referencia](#casos-sin-referencia). |
| `evals/casos/<id>/fuentes.json` y `fuentes.md` | Manifiesto que procesa `caso` y procedencia resultante de los documentos (URL, fecha, SHA-256); solo en los casos preparados con `caso`. |
| `evals/ejecuciones/Enn-<id>/` | Ficha, borrador (`borrador.docx` y `datos.json`), cotejos y métricas de la ejecución y la hoja de valoración (paso 7) para la coordinación. |
| `evals/historial.md` | Resultados de cada ejecución: tabla (la regenera `medir`), conclusiones, relato de cada ejecución y antecedentes. |
| `docs/LECCIONES.md` | Registro versionado: versiones de la skill y estado de las lecciones. |
| `web/evaluacion.html` | Página web con los resultados y las cifras globales. |
| `web/procedimiento.html` | Página web con el proceso de evaluación y la rúbrica. |
| `web/aprendizaje.html` | Página web con las lecciones aprendidas en cada versión. |

De `evals/` se versionan `casos.csv`, `casos/` (documentos públicos de cada título) y
`ejecuciones/`. Quedan solo en local `historial.md`, las hojas
`valoracion-coordinacion*.xlsx` y los `valoracion.json`, porque contienen datos personales: de
ellos solo llegan al repositorio (incluida la ficha) y a la web cifras agregadas y lecciones
generalizadas.

### Equivalencias con la web

Los documentos usan códigos; la web, nombres. Los estados de las lecciones, en
[Estados de una lección](#estados-de-una-lección).

| Código | Nombre en la web |
|---|---|
| D1 · D2 · D3 · D4 | Identificación · Indicadores · Cobertura · Análisis |
| D5 · D6 · D7 | Plan de mejora · ACCUA · Formato |
| B1 · B2 · B3 | Dato inventado · Valor contradictorio · Origen no garantizado (errores graves) |
| Discrepancias de causa S | Diferencias por fallo del asistente |
| Nota final (de B, o de A si no hay B) | Nota media |

## Requisitos previos (una vez)

1. MCP de LinceBI configurado en Copilot CLI contra `data.uca.es` (lo configura el
   responsable; el agente no ve las credenciales).
2. Entorno Python con `pip install -r tools/evaluacion/requirements.txt`.
3. Modelos fijos: **A** = `claude-opus-5.5` (genera y se autocoteja); **B** = `gpt-6.1-sol`
   (segundo corrector, de otra familia). Si cambian, se anota en la ficha (campos «Modelo A» y
   «Modelo B») y en la sección de la ejecución en `evals/historial.md`.
4. Que Copilot use la skill del repositorio (`skills/uca-informes-calidad/SKILL.md`), no una
   copia global antigua.

## Antes de la ejecución: el caso

Elige el título **por variedad** (otro centro, máster, renovación…) frente a los ya
evaluados. Hay dos formas de preparar el caso:

- **Automática** (recomendada): pide al agente «Prepara un caso con el `<título>`». El agente
  sigue la skill de proyecto
  [`.github/skills/preparar-caso/`](../.github/skills/preparar-caso/SKILL.md):
  1. Localiza en la web del centro el último autoinforme publicado (la referencia) y los
     documentos de entrada anteriores a él.
  2. Te pregunta ante cualquier duda y por el `conjunto`.
  3. Ejecuta `python tools/evaluacion/evaluacion.py caso <fuentes.json>`, que añade la fila
     a `casos.csv`, descarga los documentos y deja su procedencia en
     `evals/casos/<id>/fuentes.md`.
- **Manual**: añade una fila a `casos.csv` y copia:
  - en `evals/casos/<id>/entrada/`: `autoinforme-anterior.*`, `memoria.*` y, si existen,
    `informe-accua.*` y `plan-mejora.*`;
  - en `evals/casos/<id>/referencia/`: `autoinforme-humano.*`.

  Para registrar también la procedencia en `fuentes.md`, ejecuta `caso` con `--sin-descarga`.

Si el autoinforme del curso que se quiere generar aún no está publicado, el caso se prepara
**sin referencia**: `caso` con `--sin-referencia`, sin documento `autoinforme-humano` en el
manifiesto. La ejecución la valora solo la coordinación (ver
[Casos sin referencia](#casos-sin-referencia)).

## Pasos de una ejecución

Pídeselo al orquestador con: «Evalúa la skill con el caso `<id>` siguiendo
docs/PROCEDIMIENTO.md». Los pasos forman dos ciclos; las tablas los resumen y cada paso se
detalla después, con su prompt cuando lo lleva.

**Ciclo de IA (pasos 1-6).** Se completa en una sesión y no espera a la coordinación: la
consolidación del paso 5 es provisional, solo con los dos correctores de IA, y con ella el
responsable decide y la skill puede pasar a la siguiente versión.

| Paso | Quién | Acción | Produce |
|---|---|---|---|
| [1](#paso-1-abrir-la-ejecución) | Orquestador | `evaluacion.py nueva <id>` | `Enn-<id>/ficha.md` |
| [2](#paso-2-generación-a) | Subagente A | Genera el borrador | `borrador.docx`, `datos.json`, sección «Generación» de la ficha |
| [3](#paso-3-autocotejo-a) | Mismo subagente A | Coteja su borrador | `cotejo-A.md` |
| [4](#paso-4-segundo-corrector-b) | Subagente B | Coteja el borrador | `cotejo-B.md` |
| [5](#paso-5-consolidación-provisional) | Orquestador | `evaluacion.py medir Enn` | `metricas.json`, ficha completada, `evals/historial.md` |
| [6](#paso-6-registro-y-decisión-del-responsable) | Orquestador → responsable | Registra la ejecución y la resume al responsable, que decide | `evals/historial.md`, `docs/LECCIONES.md`, `web/evaluacion.html`, decisión en la ficha |

Los pasos 3 y 4 se lanzan a la vez en cuanto existe `borrador.docx`.

**Ciclo de la coordinación (pasos 7-8), asíncrono.** Empieza tras el paso 6 y puede tardar
semanas; mientras tanto se siguen evaluando otros títulos y aplicando lecciones. Cuando llega
la valoración, completa la consolidación de esa ejecución y sus propuestas se deciden junto
con las de la siguiente ejecución que esté en curso. Si no llega, la ejecución queda
consolidada solo con la IA.

| Paso | Quién | Acción | Produce |
|---|---|---|---|
| [7](#paso-7-material-para-la-coordinación) | Orquestador, **siempre** | Prepara el material para la coordinación | `evals/ejecuciones/Enn-<id>/rubrica-valoracion.xlsx` y enlaces en `web/evaluacion.html` |
| [8](#paso-8-valoración-de-la-coordinación-y-consolidación-final) | Orquestador, cuando la coordinación devuelve la hoja | `evaluacion.py valoracion Enn` y propuesta de lecciones | `valoracion.json`, sección de la ficha, columnas del historial |

Reglas del orquestador durante toda la ejecución:

- A no recibe la ruta de `referencia/` hasta el paso 3 (por eso el prompt del paso 2 solo le
  permite leer `entrada/`). B no recibe `cotejo-A.md`.
- Si A detecta `datapru.uca.es`, se detiene la ejecución (bloqueante B3) y se avisa al
  responsable; nunca se continúa con datos de pruebas. Si LinceBI deja de responder, se
  reintenta; si no se recupera, se detiene y se avisa igualmente.
- El orquestador **no modifica la skill**. Las lecciones se aplican después (ver
  [Después de la ejecución](#después-de-la-ejecución-aplicar-lecciones)).
- En los prompts, sustituye `<…>` con los datos de la ficha y de `casos.csv`.

### Paso 1: abrir la ejecución

El orquestador ejecuta `python tools/evaluacion/evaluacion.py nueva <id>`, que asigna el
número `Enn` y crea `evals/ejecuciones/Enn-<id>/ficha.md`.

### Paso 2: generación (A)

El orquestador lanza el subagente A (`general-purpose`, `claude-opus-5.5`, en segundo
plano) con este prompt:

```text
Eres el subagente generador de una evaluación de la skill. Trabaja en la raíz del
repositorio uca-informes-calidad. Lee y sigue skills/uca-informes-calidad/SKILL.md (no uses
ninguna otra skill de autoinformes instalada) para redactar el autoinforme de <tipo> del
<titulo>, curso <curso>, convocatoria <convocatoria>.

No puedes preguntar al usuario. Estas son sus respuestas a lo que la skill pregunta:
- Tipo: <tipo>. ¿Seguimiento ACCUA?: <sí/no/no consta: asume sí y anótalo>.
- Indicadores: LinceBI (data.uca.es) mediante las herramientas lincebi_*.
- Documentos aportados: los de evals/casos/<id>/entrada/ (lístalos).
- Datos internos del centro: no se aportan; déjalos [PENDIENTE] como indica la skill.
Si la skill pidiera algo más, toma el supuesto más razonable y anótalo.

Prohibido: leer de evals/casos/<id>/ nada que no esté en entrada/; leer las carpetas de
otras ejecuciones en evals/ejecuciones/; modificar ficheros de skills/. Si el host de
LinceBI no es data.uca.es, detente y explícalo.

Escribe en evals/ejecuciones/Enn-<id>/: borrador.docx (entregable de la skill) y
datos.json (el JSON de datos con el bloque extraccion). Completa la sección
«Generación» de ficha.md (host, fecha de extracción, documentos usados, supuestos,
decisiones, incidencias). Termina con un resumen breve; no hagas todavía ningún cotejo.
```

### Paso 3: autocotejo (A)

Cuando existe `borrador.docx`, el orquestador envía al mismo subagente A (con
`write_agent`) este prompt:

```text
Ahora coteja tu borrador con el autoinforme presentado por la coordinación:
evals/casos/<id>/referencia/autoinforme-humano.*. No modifiques el borrador.

Puntúa con docs/evaluacion/rubrica.md y escribe evals/ejecuciones/Enn-<id>/cotejo-A.md
con el formato exacto de docs/evaluacion/plantilla-cotejo.md (no cambies los títulos de
sección ni las columnas de las tablas). Para cada discrepancia relevante asigna una causa
S/D/I/H/E; el autoinforme humano no es la verdad: si el borrador es correcto, la causa es
H. Propón lecciones solo para causas S: reglas generales sin datos del título, indicando
su respaldo (norma, otros títulos o «ninguno aún»). No edites la skill.
```

### Paso 4: segundo corrector (B)

A la vez que el paso 3, el orquestador lanza el subagente B (`general-purpose`,
`gpt-6.1-sol`) con este prompt:

```text
Eres un corrector independiente. Evalúa un borrador de autoinforme de calidad de la
Universidad de Cádiz generado por IA, comparándolo con el que presentó la coordinación.

- Borrador: evals/ejecuciones/Enn-<id>/borrador.docx (y datos.json si existe).
- Autoinforme humano: evals/casos/<id>/referencia/autoinforme-humano.*.
- Documentos de entrada que tuvo la IA: evals/casos/<id>/entrada/.
- Contexto de la generación: sección «Generación» de evals/ejecuciones/Enn-<id>/ficha.md.
- Reglas que debía seguir: skills/uca-informes-calidad/ (para decidir si una
  discrepancia es de causa S).

No leas cotejo-A.md ni otras ejecuciones. No modifiques nada salvo el fichero de salida.
Puntúa con docs/evaluacion/rubrica.md y escribe evals/ejecuciones/Enn-<id>/cotejo-B.md con
el formato exacto de docs/evaluacion/plantilla-cotejo.md. Justifica cada nota con una
evidencia concreta (apartado y texto o valor). El autoinforme humano no es la verdad: si
el borrador es correcto y el humano no, la causa es H.
```

### Paso 5: consolidación provisional

Con los dos cotejos escritos, el orquestador ejecuta
`python tools/evaluacion/evaluacion.py medir Enn`, que consolida así (la valoración de la
coordinación se añade en el paso 8, si llega):

- La nota final es la de B (o la de A si no hay B).
- Pasan a «Pendiente de revisión experta» de la ficha: las dimensiones en las que A y B
  difieren 2 puntos, los bloqueantes y las discrepancias de causa H o I de ambos cotejos.
- Las métricas automáticas (extensión, PF/PD/AM, `[PENDIENTE]`, Anexo I) son aproximadas.
  La del Anexo I cuenta los valores del borrador que aparecen en cualquier parte del texto
  humano, así que es solo una cota superior: en la línea base dio 97 % donde B comprobó
  menos del 80 % celda a celda. La nota de D2 la pone B comparando por celda.
- Avisa de **huellas**: frases de 8 palabras que solo aparecen en la referencia de un
  título y también en la skill. Indican que la skill contiene texto de un caso de
  evaluación, lo que infla sus notas en ese caso.

### Paso 6: registro y decisión del responsable

`medir` solo regenera la tabla de `evals/historial.md` (entre los marcadores
`<!-- medir:inicio -->` y `<!-- medir:fin -->`, sin tocar el resto); el registro lo completa
el orquestador tras cada ejecución, sin esperar a la decisión del responsable.

En `evals/historial.md` (solo local):

- «Ejecuciones»: una sección «### Enn: <sigla> con <lecciones a validar>» al final, con la
  media, las dimensiones con 2, los bloqueantes y su causa, las lecciones validadas o
  insuficientes, las nuevas candidatas y la línea «Decisión del responsable: pendiente.».
- «Conclusiones de la serie»: revisa la frase de conclusión.

En `docs/LECCIONES.md` (versionado), sin datos del título más allá de su sigla:

- «Versiones de la skill»: añade la ejecución a «Evaluada en» de la versión usada.
- «Lecciones incorporadas»: en «Seguimiento», sustituye cada «validar en Enn» por
  «validada en Enn» o «insuficiente en Enn (<motivo>)». Si la ejecución contradice una
  lección ya validada, añade al final «insuficiente en Enn (<motivo>)», para conservar el
  orden cronológico. Ajusta «Estado» y el recuento previo a la tabla según
  [Estados de una lección](#estados-de-una-lección).
- «Lecciones candidatas»: una fila por candidata nueva, con el siguiente número C libre;
  actualiza «Observada en» de las que se repitan.

Actualiza también `web/evaluacion.html`, con los nombres de la
[tabla de equivalencias](#equivalencias-con-la-web) y sin datos personales ni detalles que
identifiquen documentos internos. Cada ejecución añade:

| Sección | Qué se actualiza |
|---|---|
| «En resumen» (al principio) | Tarjetas (versiones iniciales frente a asistente actual y % de cambio) y línea de contexto bajo ellas (evaluaciones, grados y centros, versiones y lecciones). |
| «Resultados en detalle» › «Por ejecución» | Fila (versión y modelo con tooltip, nota media, diferencias por fallo del asistente, chip de errores graves con su motivo generalizado y valoración de la coordinación: «Pendiente», y «No se pide» en las ejecuciones anteriores del mismo título) y fila desplegable (valoración breve, notas por aspecto, errores graves y material). |
| «Resultados en detalle» › «Nota por aspecto» | Fila con la ejecución, el título, la versión y la nota de cada aspecto. |
| «Resultados en detalle» › «Mismo título» | Par antes y después si la ejecución repite título. |
| «Conclusiones y próximos pasos» | Qué hace ya bien y en qué flojea el asistente, qué comprobará la siguiente ejecución, estado de la valoración de las coordinaciones y número de lecciones en observación. |
| Pie | Fecha de «Última actualización». |

En `web/aprendizaje.html`, actualiza «Lecciones por versión»: estado de las
lecciones contrastadas con su tooltip, recuentos de cada estado y fecha de «Última
actualización».

Los puntos pendientes de revisión experta no van a la web, porque no miden al asistente
(incluyen errores del autoinforme y datos que faltaban): quedan en la ficha, enlazada en
«Material».

Después presenta al responsable un resumen con las notas, los bloqueantes, lo pendiente de
revisión experta y las lecciones candidatas. El responsable anota en la ficha qué lecciones
aprueba, rechaza o deja como candidatas, y el orquestador copia la decisión a la sección de
la ejecución en `evals/historial.md`.

### Paso 7: material para la coordinación

Se hace siempre, tras el paso 6 y sin preguntar al responsable, aunque la ejecución tenga
bloqueantes: el resumen al responsable los indica, junto con el material publicado. El
orquestador crea
`evals/ejecuciones/Enn-<id>/rubrica-valoracion.xlsx` copiando la plantilla
[`docs/evaluacion/rubrica-valoracion.xlsx`](evaluacion/rubrica-valoracion.xlsx) (alineada con
la versión vigente de la [rúbrica](evaluacion/rubrica.md)) y rellenando solo las celdas C3
(nombre del título) y C4 («<Tipo>, curso <aaaa/aa> (convocatoria <aaaa>)»). La plantilla
pide responder «Global» y «Errores graves» con Sí o No en la columna «Valoración»: si
cambia la rúbrica, se actualiza en el mismo cambio.

Después, en la fila desplegable de la ejecución de `web/evaluacion.html`, cambia «—» del
apartado «Material» por un enlace, con el mismo formato que las demás filas, a:

| Enlace | Fichero |
|---|---|
| Borrador IA (Word) | `evals/ejecuciones/Enn-<id>/borrador.docx` |
| Autoinforme de la coordinación (PDF) | `evals/casos/<id>/referencia/autoinforme-humano.pdf` (si la referencia no es PDF, se guarda también convertida a PDF con ese nombre; no existe en los casos sin referencia) |
| Hoja de valoración (Excel) | `evals/ejecuciones/Enn-<id>/rubrica-valoracion.xlsx` |
| Ficha de la ejecución (Markdown) | `evals/ejecuciones/Enn-<id>/ficha.md` |

### Paso 8: valoración de la coordinación y consolidación final

Llega semanas después del paso 7, cuando la coordinación devuelve la hoja rellenada, y no
detiene el ciclo de IA: la skill puede haber cambiado de versión entretanto. El
responsable la guarda en `evals/ejecuciones/Enn-<id>/valoracion-coordinacion.xlsx` (con
sufijo `-1`, `-2`… si valoran varias personas). Ni la hoja ni `valoracion.json` se versionan
porque contienen comentarios y el rol de quien valora. La celda del rol (C5) a veces trae
el nombre de quien valora: trátalo como dato personal y no lo copies a la ficha ni a la web.
El orquestador ejecuta
`python tools/evaluacion/evaluacion.py valoracion Enn`, que:

- lee las notas 1-5 de los aspectos 1 a 8, los comentarios, las respuestas Sí/No a «Global»
  y «Errores graves» y los textos libres (las celdas vacías son NA; con varias hojas, media
  por aspecto, «Global» como «k de n sí» y errores graves si alguien responde «Sí»). Si
  «Errores graves» está vacía pero el comentario es exactamente «Sí» o «No», lo toma de ahí
  con aviso;
- convierte las notas a la escala de la rúbrica con (nota − 1) / 2: 1→0, 3→1, 5→2;
  «Esfuerzo» se queda en 1-5 porque no tiene equivalente en la rúbrica;
- escribe `valoracion.json` (local, con los comentarios), muestra en la consola el detalle
  con los comentarios para preparar las lecciones, escribe en la sección «Valoración de la
  coordinación» de la ficha solo las cifras (sin rol ni comentarios) y añade al historial la
  media de la coordinación, su diferencia con la de la IA, «Esfuerzo» y «Global»;
- añade a «Pendiente de revisión experta» las dimensiones en las que coordinación e IA
  difieren 1 punto o más, y los desacuerdos entre «Errores graves» y los bloqueantes B1/B2.
  `medir` los conserva si se vuelve a ejecutar.

En los [casos sin referencia](#casos-sin-referencia) no hay `metricas.json`: `valoracion`
deja «—» en las columnas de la IA y anota como pendiente cualquier «Sí» en «Errores graves»,
porque no hay cotejo con el que contrastarlo.

Una hoja anterior a la separación de D1 y D2 se acepta con aviso: «Datos» puntúa ambas y no
hay D6 ni errores graves. En las hojas anteriores a la rúbrica v3, «Global» es una nota 1-5:
se conserva y se muestra como «n (1-5)».

En la tabla de ejecuciones de `web/evaluacion.html`, cambia la columna «Valoración de la
coordinación» de esa ejecución de «Pendiente» a «Recibida» (`<span class="chip limpio">`).

Después el orquestador presenta al responsable:

- **Lecciones candidatas** a partir de los comentarios y los textos libres, generalizadas
  sin frases ni nombres del título (regla 3 contra el sobreajuste). Lo que pidan dos
  coordinaciones distintas cumple el filtro de admisión.
- **Hallazgos**: errores del autoinforme humano (causa H) o datos internos (causa I) que la
  coordinación confirme o desmienta.
- **Calibración de la rúbrica**: si en 3 o más títulos la coordinación y la IA difieren
  1 punto o más en la misma dimensión y en el mismo sentido, se propone revisarla (ver
  [cambios de rúbrica](#casos-especiales-línea-base-y-cambios-de-rúbrica)).

La valoración se refiere a la versión de la skill con la que se generó el borrador: una
lección que salga de ella se valida, como las demás, con una ejecución posterior de otro
título. El responsable decide en la ficha como en el paso 6 (en la siguiente decisión que
tenga pendiente, sin abrir un ciclo aparte) y el orquestador lo registra en
`evals/historial.md` (apartado «Valoración de las coordinaciones», que se crea con la primera
valoración, con medias y diferencias por dimensión) y en `web/evaluacion.html` (nota de la coordinación junto a la de la IA,
«Esfuerzo» y «Global»), siempre con cifras agregadas y sin comentarios literales.

### Casos especiales: línea base y cambios de rúbrica

Para ejecuciones anteriores al protocolo (E01–E03) o cuando cambia la versión de la
rúbrica, solo se lanza B (paso 4) sobre el borrador existente y después `medir` (paso 5).
Si la ficha no tiene sección «Generación», se quita esa línea del prompt de B. Excepción:
si el cambio de rúbrica acompaña a un cambio de plantilla del autoinforme (nueva
convocatoria), las ejecuciones anteriores no se vuelven a puntuar, porque se evaluaron
contra otra plantilla; la serie se corta y la tabla de versiones de la rúbrica indica desde
qué ejecución rige. Un cambio de rúbrica se refleja también en la plantilla de la hoja de
valoración (`docs/evaluacion/rubrica-valoracion.xlsx`) y en «La rúbrica de evaluación» de
`web/procedimiento.html`.

Cada convocatoria, la plantilla del autoinforme que publica el Servicio de Calidad se
incorpora a la skill (`assets/`) antes de la primera ejecución que la use, junto con la guía
rápida y las recomendaciones de ACCUA vigentes ([`docs/calidad-2026/`](calidad-2026/README.md)).

### Casos sin referencia

Cuando el autoinforme del curso aún no está publicado (p. ej., se genera el del curso en
marcha), no hay con qué cotejar: la ejecución solo mide lo que valore la coordinación. Se
prepara con `caso --sin-referencia`, que deja la marca en `fuentes.md`, y a partir de ahí:

| Paso | Qué cambia |
|---|---|
| 1 | `nueva` avisa de que se omiten los pasos 3-5 y deja en la ficha «Referencia: ninguna» y «No se mide» en el resultado. |
| 2 | Igual. |
| 3-5 | No se hacen: sin autocotejo, sin B y sin `medir` (que se niega a ejecutarse). |
| 6 | El registro y el resumen al responsable cubren solo la generación (incidencias, `[PENDIENTE]`); no se validan lecciones ni se añaden notas de IA a `web/evaluacion.html`, cuya fila muestra «—» en la nota hasta que llegue la valoración. |
| 7 | Igual, sin el enlace al autoinforme de la coordinación. |
| 8 | `valoracion` funciona sin `metricas.json` y añade la fila al historial con «—» en las columnas de la IA. Las lecciones que salgan solo de la coordinación siguen el filtro de admisión habitual. |

Cuando se publique el autoinforme de ese curso, puede prepararse aparte un caso normal con
él como referencia; el caso sin referencia no se reconvierte.

## Después de la ejecución: aplicar lecciones

Las lecciones que apruebe el responsable se aplican a la skill en un cambio pequeño y con su
propia versión, fuera de la ejecución. Después, el orquestador añade a `docs/LECCIONES.md`
una fila en «Versiones de la skill» con el siguiente número, el commit y las lecciones que
incorpora, y cada lección a «Lecciones incorporadas» con su origen, dónde está en la skill,
el estado «Por comprobar» y el seguimiento «Incorporada el <fecha>; validar en Enn», donde Enn
es la siguiente ejecución de otro título. Si procede de una candidata, su fila en «Lecciones
candidatas» pasa a «Incorporada como Lnn».

En `web/aprendizaje.html`, añade la nueva versión a la línea temporal de «Lecciones por
versión» con su número, commit, fecha y lecciones en «Por comprobar». En `web/index.html`,
actualiza la versión vigente de la cabecera.

### Estados de una lección

El mismo nombre en `docs/LECCIONES.md` («Estado») y en la web; «Seguimiento» guarda las
anotaciones que lo justifican.

| Estado | Cuándo | Anotación en «Seguimiento» |
|---|---|---|
| En observación | Observada, aún fuera de la skill (tabla «Lecciones candidatas»). | — |
| Por comprobar | Incorporada, a la espera de otro título, o la evaluación no puede ejercitarla (p. ej. A no puede preguntar al centro). | «validar en Enn» o «sin evidencia» |
| Funciona | Validada en un título posterior y sin insuficiencias pendientes. | «validada en Enn» |
| A reforzar | Insuficiente en alguna ejecución, aunque antes se validara, y sin refuerzo aprobado. Sigue en la skill. | «insuficiente en Enn (<motivo>)» |
| Reforzada | El responsable aprobó una lección que la sustituye o amplía (p. ej. L16 → L16b), que empieza en «Por comprobar», tras una insuficiencia o porque el Servicio de Gestión de la Calidad cambió la norma. | «→ Lnn» tras la insuficiencia o el motivo |

## Reglas contra el sobreajuste

1. Cada título nuevo contrasta las lecciones anteriores: una lección solo pasa a
   **validada** cuando mejora (o no empeora) un título distinto evaluado después.
2. Filtro de admisión: la lección procede de la normativa o la guía, se observó en 2 o más
   títulos de 2 o más coordinaciones, o la aprueba la Unidad de Calidad. Si no, queda como
   **candidata**.
3. La skill no contiene datos, frases ni nombres de los casos de evaluación. Sus ejemplos
   literales proceden solo de títulos marcados como `conjunto = excluido` en `casos.csv`
   (hoy, GIM, cuyos autoinformes están en `samples/`), que nunca se evalúan. El aviso de
   huellas de `medir` lo comprueba; una frase suelta compartida con un título excluido del
   mismo centro es redacción común y puede quedarse.
4. El autoinforme humano es una referencia, no la verdad.
5. Elige el siguiente título por variedad; reserva algunos (`conjunto = reserva`) que no
   se usan para aprender y se evalúan en los hitos para detectar regresiones.
6. Cambios en la skill pequeños, versionados y aprobados por el responsable.

## Tiempos orientativos

Medidos en E04-E07 (grados de seguimiento) con las fechas de los ficheros de cada ejecución.
No incluyen caídas de LinceBI ni la revisión del responsable.

| Paso | Duración | Observaciones |
|---|---|---|
| 1. `nueva` | Segundos | |
| 2. Generación (A) | 15-21 min | Unos 11-12 min hasta tener `datos.json` (lectura de entrada y LinceBI); el resto, redacción y depuración del `.docx` |
| 3 y 4. Autocotejo (A) y corrector (B) | 6-9 min | En paralelo; cada uno tarda 5-9 min |
| 5. `medir` | Menos de 1 min | |
| **Total por título (ciclo de IA)** | **25-30 min** | Más el registro y la decisión del responsable (paso 6); la valoración de la coordinación llega aparte |

Para medir, usa las fechas de creación de `datos.json`, `borrador.docx` y los cotejos: el
tiempo que informa `read_agent` incluye la espera entre turnos del subagente.
