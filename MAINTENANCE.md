# Mantenimiento de este fork

Notas para retomar el trabajo sin tener que reconstruir el contexto.

## Estado actual (2026-11-30)

- Repo: `matbott/redmine-modern-theme-mf-v7`, rama `main`.
- Último trabajo: **tarjetas KPI con consultas con fechas** (v1.9.1). Ver *Tarjetas KPI
  sin pintar con consultas que traen fechas* abajo.
- Estado del repo: `main` limpio, tags `v1.2.4`, `v1.2.5`, `v1.3.0`, `v1.3.1`,
  `v1.4.0`, `v1.5.0`, `v1.5.1`, `v1.6.0`, `v1.7.0`, `v1.7.1`, `v1.7.2`, `v1.7.3`, `v1.7.4`, `v1.7.5`,
  `v1.7.6`, `v1.7.7`, `v1.7.8`, `v1.8.0`, `v1.8.4`, `v1.8.5`, `v1.8.6`, `v1.8.7`, `v1.8.8`, `v1.8.9`, `v1.8.10`, `v1.9.0` y `v1.9.1` en origin.
- **Lumen va en paridad**: `redmine-lumen` 1.8.7 lleva los mismos arreglos
  (`parseCellDate`, MTTR, filas de grupo). Al cambiar algo acá, replicarlo allá.
- Server: Redmine **7.0.3**, container `redmine-redmine-1`, theme instalado en
  `/usr/src/redmine/themes/redmine-modern-theme-mf-v7`.
- **Pendiente inmediato**: deployar `v1.8.0` + el fix de tabs con el bloque de *Deploy* y
  `Ctrl+F5`. Validar: que **ya no aparezca el popup de usuario/contraseña** en el Vistazo ni
  en Mi página; que los chips, el panel de atención, el MTTR y las tarjetas de Mi página
  muestren los mismos números que antes de la API; y **que no haya scroll horizontal** en
  `/issues`, `/settings/edit` y `/time_entries` (ver *Validación en vivo 2026-11-23*).
  Portar a **Lumen** al validar.
  Los pendientes de v1.7.7 / v1.7.8 (taskboard, CMS iframe, scroll horizontal, Help &
  Support, custom fields del Vistazo) ya fueron **validados contra el server real** — ver
  esa sección; solo resta el deploy.

### Tarjetas KPI sin pintar con consultas que traen fechas — v1.9.1

Síntoma: en el listado de incidencias, con **una consulta guardada que incluye la columna
*Due date*** (`query_id=9`, "prueba1"), no aparecían las tarjetas por tracker. Con la vista
por defecto sí. Sólo pasaba con esa consulta.

Causa: **otra vez el alcance de `parseCellDate`**. El bloque de tarjetas KPI llama a
`colorDueDates()` antes del fetch, y éste usa `parseDate()` → `parseCellDate()`. Pero
`parseCellDate` vivía dentro de `init()` del IIFE del Vistazo, que **sale enseguida** si la
página no es el overview del proyecto — y el listado no lo es. Resultado:

```
Uncaught ReferenceError: parseCellDate is not defined  (theme.js:2077)
```

La excepción cortaba `start()` antes del `fetch` del reporte → cero tarjetas. Y sólo se
disparaba cuando había `td.due_date` en la tabla, es decir, cuando la consulta incluía esa
columna: por eso dependía de la query.

Arreglo:

- `parseCellDate` y su export a `window.rmParseCellDate` se movieron **al ámbito del IIFE,
  fuera de `init()`**, así se definen en cualquier página.
- `parseDate` del bloque KPI usa `window.rmParseCellDate` y, si no estuviera, cae a un
  parseo ISO mínimo para no perder el coloreado.

Efecto colateral corregido: el **coloreado de vencimientos del listado nunca había
funcionado** (mismo `ReferenceError`, silenciado por el `safe()` del bloque). Ahora colorea
las filas vencidas / por vencer.

Verificado con `query_id=9`: 5 tarjetas (Tareas 15, Errores 7, Soporte 5, Virtuales 4,
Total 31), 22 de 25 fechas coloreadas y sin errores en consola.

**Lección:** cualquier función usada desde más de un IIFE tiene que vivir en un ámbito
común y definirse **antes** del primer IIFE que la usa, no dentro de un `init()` con guard
de página.

### Resumen de filtros colapsados — v1.9.0

Adaptado de `acosonic/redmine-modern-theme` (MIT), rama `redmine-7` (`initFilterSummary`).

Con el fieldset *Filtros* colapsado, una línea dice qué se está filtrando
(`Estado: abierta · Tipo: Errores · Prioridad: Normal`) y al hacer click lo reabre.
El estado se recuerda por navegador (`localStorage`, clave `rm-filters-collapsed`).

Trampas que traía el original y se mantienen resueltas:

- El `toggleFieldset` de core usa `.toggle()` de jQuery, que **muestra** lo que un CSS
  oculta. Por eso el early script pone `data-rm-filters="collapsed"` antes del primer
  paint (el CSS esconde el contenido, sin salto) y luego el bloque aplica el estado
  recordado **con la función de core**, en la misma tarea.
- Core arma las filas de filtros en su propio ready y las agrega/quita después, así que
  el resumen se relee con un `MutationObserver` sobre `#filters-table`.
- El resumen se recalcula al colapsar, no al marcar un filtro (igual que el original):
  el usuario marca y después colapsa.

Textos en ES/EN vía `RM_I18N` (`showFilters`, `noFilters`) — el original los tenía
hardcodeados en inglés.

Verificado en el server real: resumen con 3 filtros, ciclo colapsar/expandir, click en el
resumen, Enter sobre el `legend`, ARIA (`aria-expanded`, `aria-controls`), y el caso sin
filtros ("Sin filtros seleccionados").

### Custom fields del proyecto fuera del theme — v1.8.8

**Eliminada** la regla de `custom.css` que ocultaba custom fields en el issue details:

```css
body.controller-issues .issue.details .attribute[class*="text_cf"], … { display: none !important; }
```

Se había agregado en v1.7.7 para que los campos de *aviso* de los proyectos no se
colaran en el Vistazo. El problema es que seleccionaba por **formato** de campo
(`text_cf`, `date_cf`), no por campo: ocultaba **cualquier** campo de texto o de fecha
en los issues, incluidos los legítimos. Se descubrió cuando un campo nuevo no aparecía.

Era un tema puramente estético y muy particular de un proyecto, así que **no corresponde
al theme**: se resuelve con una regla puntual en `view_customized` del plugin del
proyecto, apuntando al campo concreto (`cf_<id>`), no al formato.

Regla para el theme: **ocultar por formato de campo es siempre demasiado amplio.** Si
hace falta esconder algo, `cf_<id>`.

### Fechas del listado — v1.8.4

v1.8.0 sacó la API JSON del Vistazo y el panel Atención pasó a leer las fechas del
**HTML del listado**. Ahí Redmine las entrega **ya formateadas** (`07/11/2026`,
`11/13/2026 07:47 AM`), no en ISO como la API. El `isoFromText` original sólo aceptaba
`^(\d{4})-(\d{2})-(\d{2})`, así que no matcheaba, la fecha quedaba inválida y la resta
daba `NaN`: cada fila mostraba **«en NaN d»** / **«hace NaN d»**. Los títulos
(`Vencidas (2)`) seguían bien porque `vzTotal()` no toca fechas.

Trampa: un servidor con `lang="en"` formatea **mes/día**, y la UI del theme puede salir
en español. `07/11/2026` es ambiguo a la vista y equivocarse corre la fecha sin dar NaN.
Por eso **no se adivina por idioma**: `parseCellDate()` valida las dos variantes como
fechas reales (`31/02` se descarta), y si ambas son válidas consulta el orden de
`Intl.DateTimeFormat` para el locale de la página (`RM_I18N.dayFirst()`, deducido con
`25/12/2001`, donde el orden es inequívoco).

Se unificaron los tres parsers de fecha del theme, que tenían el mismo error:
`colorDueDates` (adivinaba por `lang`, y en `en` leía `07/11` como 7 de noviembre) y el
del **MTTR** (`new Date(texto)` cruzaba meses). Los tres usan ahora `parseCellDate`.

`dueDays()` / `staleDays()` devuelven `null` si la celda no trae fecha válida, y la fila
**omite la nota** en lugar de imprimir `NaN`.

Verificado contra el server real (`/issues`, 98 filas): 98/98 fechas parseadas, cero
`NaN`, días coherentes (`due` de hoy → `0`). Casos límite: `31/02/2026` → vacío,
`garbage` → vacío, `7/4/2026` → `2026-07-04` en `en` y `2026-04-07` en `es`.
**Sin probar**: el panel entero renderizado en la página (sólo se validó el parseo y el
cálculo con el HTML real). Pendiente en el deploy.

#### Corrección de alcance (v1.8.6)

Lo anterior quedó **incompleto y no se notó al probar**: `parseCellDate` se definió
dentro de `vzRenderAttn`, así que existía sólo en el closure de *Atención*. Las filas del
panel andaban, pero el **MTTR** (en `safe('operacion')`) lanzaba
`parseCellDate is not defined`, caía al `catch` y el chip quedaba en `—`.

La verificación anterior probó el parser **extrayéndolo del archivo**, que reproduce el
código pero no el ámbito — por eso pasó. Lección: para validar código que vive en
closures distintos, hay que **ejecutar la página con la consola capturada**
(`Page.addScriptToEvaluateOnNewDocument` + `console.error`), no sólo el fragmento.

`parseCellDate`, `keyOf` y `pad2` viven ahora en el ámbito del módulo, junto a los demás
helpers. `parseDate` (coloreado de vencimientos) delega en `parseCellDate` para no
duplicar la lista de formatos.


### select2 (tags / multi-select) — v1.8.2

`redmineup.css` incluye el tema por defecto de select2 con colores fijos: `background-color:
white`, `border: 1px solid #ccc`, chips `#efefef`, focus `#5ad`, placeholder `#999` y flecha
`#888`. En este theme desentonaba en claro y **en oscuro era ilegible**: el control seguía
blanco con el texto casi blanco encima.

El bloque `── RedmineUP select2 (tags / multi-select) — theme tokens ──` de `custom.css`
lleva todo a tokens, de modo que un campo select2 queda igual a un `<select>` nativo
(mismo `--rm-surface`, `--rm-border-2`, `--rm-r` y anillo de foco). Los chips toman tinte
`--rm-accent-soft` y el dropdown / opción resaltada usan `--rm-surface`, `--rm-accent` y
`--rm-on-accent`.

Medido en dark: control `rgb(255,255,255)` → `rgb(30,44,58)`, borde `#ccc` → `#3A5068`,
radio `3px` → `8px`, chip `#efefef` → tinte accent; dropdown `#1E2C3A` con la opción
resaltada sobre el accent. Contraste 12.36:1 (texto sobre surface), 9.39:1 (on-accent sobre
accent), 17.74:1 en claro — todo AA con margen.

**El bloque lleva `!important` a propósito y no hay que sacarlo.** El bundle de RedmineUP se
carga *después* de las hojas del theme; con igual especificidad
(`.select2-container--default .select2-selection--multiple` = 0,2,0 en ambos lados) gana el
plugin y las reglas quedan inertes. Verificado montando el select2 con el CSS del theme
primero y el del plugin después:

| | Fondo | Borde | Radio |
|---|---|---|---|
| solo plugin | `#fff` | `#ccc` | `3px` |
| theme **sin** `!important` | `#fff` ❌ | `#ccc` ❌ | `3px` ❌ |
| theme **con** `!important` | `#1E2C3A` ✅ | `#3A5068` ✅ | `8px` ✅ |

El plugin no usa `!important` en select2, así que gana limpio. Los chips además compiten con
`.filter .select2-container--default …` (0,4,0) del propio plugin.

Lección para futuros overrides de plugin en este theme: **no asumir que `custom.css` gana
por ser "del theme"**. El core sí va en capa (`layer(core)`) y pierde, pero los bundles de
plugin cargan sin capa y después → hace falta `!important` o más especificidad.

Validado montando un select2 real con el `redmineup.css` del server (la instancia de test
no tiene el plugin de tags; la página `/tags` da 404). **Falta verlo en producción**, donde
vive el plugin.

### Validación en vivo 2026-11-23 (server real, Redmine 7.0.3)

Validado contra `http://192.168.1.210:8080` logueado como `admin2` (credenciales en el
vault de Hermes, nunca en el repo). Browser real, `getComputedStyle` + medición de
`scrollWidth`/`clientWidth` a 1440 / 1024 / 780 / 600 / 420 px.

**Confirmado OK**
- Versión desplegada: `Modern Theme MF v1.8.0` visible en `/my/account`.
- Taskboard (`/projects/prueba/rdb`): `#content` toma el fondo del body en light
  (`#F0F4F8`) y dark (`#161E2A`); el board sigue el token. Sin desborde.
- Taskboard móvil: a 780 y 420 px pasa a `display:flex` + `flex-direction:column`.
- CMS iframe (`/projects/prueba/pages/1`): `padding-top: 0`, 1 iframe.
- Help & Support (`/questions_sections`): tile con `--rm-surface`/`--rm-fg` en light y
  dark, borde con `--rm-border`. La regla de v1.7.8 **sí aplica**.
- `#content` transparente en desktop (home / issues / projects), ambos modos.

**Corregido en esta sesión**
- **Scroll horizontal de tabs (causa raíz).** `redmineup_cms.css` inyecta
  `#content .tabs ul { width: 10000px }` en *todas* las páginas. Eso es lo que generaba
  el scroll lateral en `/issues`, `/settings` y `/time_entries` — eran los tabs, no el
  contenido. Se neutraliza con `#content .tabs ul { width: auto !important }`.
  Medido en `/settings/edit`: ul 10000px → 1129px, `#content` scrollWidth 10028px →
  1185px, tabs cortados 2 → 0. Vale a 1440/1024/780/600/420 px.
  **Se quitó** el `overflow-x: hidden` que ocultaba el síntoma: recortaba los últimos
  tabs ("Correos entrantes", "Repositorios") sin forma de alcanzarlos.
- `/time_entries` tenía el mismo bug (10016px → 765px). Ahora arreglado por el mismo fix.

**Descartado (era falso positivo)**
- Se sospechó que el tile de Help & Support quedaba blanco en dark mode. Es incorrecto:
  la medición anterior se hizo mientras la página cargaba. Medido en reposo da
  `bg rgb(30,44,58)` / `color rgb(232,240,248)`. No hay nada que corregir.

**Notas de nomenclatura (para no repetir el error)**
- Settings es su **propio controller**: `/settings/edit` renderiza
  `controller-settings action-edit`, **no** `controller-admin`. El selector de v1.7.4
  (`body.controller-admin.action-settings`) nunca matcheó. La ruta
  `/admin/settings/configuration` **no existe** en Redmine 7 (404): la correcta es
  `/settings/edit`.
- Help & Support es `controller-questions` / `controller-questions_sections`.
  `/helpdesk` da 404.
- El taskboard es `controller-rdb_taskboard`, ruta `/projects/<id>/rdb` (menú "Tablero").

**Sin validar todavía**
- ~~La regla de custom fields (`text_cf` / `date_cf`) es **dormida**~~ — **ELIMINADA en
  v1.8.8**, ver *Custom fields del proyecto fuera del theme*. Era un parche estético
  demasiado amplio: el selector matcheaba por *formato* de campo, así que ocultaba
  cualquier campo de texto o de fecha en el issue details, incluso los legítimos.

### Última sesión (2026-11-23, v1.8.0)

- **Causa del popup de credenciales**: la API REST de Redmine (`/issues.json`) **no
  autentica por cookie**. Responde `401` con `WWW-Authenticate` y el navegador abre el
  diálogo usuario/contraseña; ningún `fetch` puede suprimirlo. `credentials: 'same-origin'`
  no alcanza porque el problema es del servidor, no del cliente.
- **Solución aplicada**: todas las llamadas `.json` del Vistazo y de Mi página pasaron a
  leer el **listado HTML** (misma sesión que la página), que ya funcionaba para la dona y
  las tarjetas de tipo. El total sale de `.pagination .items` → `(1-25/342)`, con fallback a
  contar filas y descartar `tr.nodata` cuando hay una sola página.
- **Bloques cambiados** (`javascripts/theme.js`):
  - `vzCount` / `vzTotal` nuevos: helper con cache y deduplicación de requests por URL.
  - Chips de operación: `count(qs)` → `count(url)` usando el mismo `queryUrl` del link.
  - MTTR: lee `td.closed_on` y `td.created_on` del listado pidiendo `c[]=closed_on&c[]=created_on`.
  - Panel de atención: tres listados HTML, `toItems()` reconstruye el shape que consumía la API.
  - Chip de estancadas: `vzCount(url)`.
  - Mi página: `total(url)` en lugar de `api(...)`; se quitó el helper `api()`.
- **Bug preexistente corregido**: `queryUrl` serializaba un filtro de rango (`><`) como un
  solo valor (`2026-11-23%2C2026-11-30`), que Redmine rechaza por fecha inválida — afectaba
  también el link "Por vencer" de Mi página desde v1.4.0. Ahora emite dos `v[]`. Los arrays
  también los soporta `query()` en el bloque de Mi página.
- **Verificado en Chromium** con HTML de muestra: total `(1-4/342)` → 342; página única sin
  paginador → cuenta filas; tabla vacía → 0; separador en guion unicode → ok; MTTR con fechas
  con y sin hora; rango `><` produce dos `v[]` que pasan la validación de Redmine.
- **Costo asumido**: una request por indicador (igual que antes) pero con HTML completo en
  vez de una fila. El Vistazo pasa de ~6 requests JSON livianas a ~6 HTML; Mi página de 6 a 6.

### Última sesión (2026-11-23)

- **Alcance de `overflow-x` (v1.7.8)**: pasó de `body.controller-issues` / `body.controller-admin`
  (todas sus actions) a `body.controller-issues.action-index` y `body.controller-admin.action-settings`.
- **Alcance del fondo de `#content` (v1.7.8)**: `html > body #content` (todas las páginas)
  quedó en `html > body:has(#rdb-board) #content` y `:has(#rdb-taskboard)`.
- **Custom fields del Vistazo (v1.7.8)**: se sumaron los selectores nativos
  `.attribute:has(> .label[for*="text_cf"])` y `[for*="date_cf"]`, que cubren el `.attribute`
  que arma Redmine cuando el plugin lista el campo en el issue details.
- Verificado en Chromium headless sobre un fixture con `custom.css` completo: `:has` oculta
  los tres campos de prueba y deja visible `.attribute` normal; `overflow-x` da `hidden` solo
  en `issues/index` y `admin/settings`; el fondo de `#content` solo se fuerza con `#rdb*` en el
  DOM. No se validó en el server porque esta máquina no tiene Docker ni acceso al
  contenedor `redmine-redmine-1`; el navegador del usuario (Chrome actual) soporta `:has`.
  **Corrección posterior (2026-11-23, validado contra el server):** el fixture era
  engañoso — `admin/settings` no es el controller real (`/settings/edit` es
  `controller-settings action-edit`, ver *Validación en vivo 2026-11-23*), y el scroll
  horizontal no venía del contenido sino de `#content .tabs ul { width: 10000px }` del
  plugin CMS. El agarre de `overflow-x` sobre `issues/index` se quitó: el fix de tabs lo
  deja innecesario.

#### Sesión 2026-11-20

- **RedmineUP Vistazo — custom fields de mensajes y fechas (v1.7.7)**: se agregó un override en
  `custom.css` para ocultar los custom fields de formato `text_cf` y `date_cf` en el issue details.
- **Taskboard / board — móvil (v1.7.6)**: el taskboard agrupa sus columnas en una fila
  horizontal; en móvil se apilan en una sola columna y las cards pasan a una columna con el
  grid del taskboard. Se agregó el media query en `custom.css`.
- **Taskboard / board — fondo contenedor `#content` (v1.7.3)**: el fix de v1.7.2 no resolvió
  el fondo blanco; el F12 mostró el CSS del plugin con
  `html > body #content { padding: 0 !important; background-color: #ffffff; }`. Se agregó el
  override en `custom.css` con fondo token:
  `html > body #content { background-color: var(--rm-bg) !important; }`.
- **RedmineUP Help & Support — form panel border (v1.7.5)**: el plugin usa un borde claro
  que no aplica con el theme. Se agregó un override acotado a la página del plugin con
  `border: 1px solid var(--rm-border) !important`.
- **Issues / admin settings — no horizontal scroll (v1.7.4)**: Redmine pone `overflow-x: auto`
  en `#content`, lo que genera scroll horizontal cuando el contenido se amplía
  (`/issues` y `/settings/edit`). Se agregó el override con
  `overflow-x: hidden` para los controllers afectados.
- **RedmineUP CMS — iframes (v1.7.1)**: `custom.css` limpia el `padding-top` que el CMS
  aplica a `#content` cuando la página contiene un iframe, para que los dashboards de
  Grafana no queden con una franja vacía arriba. Aplica a todas las páginas con iframe y
  conserva el resto del espaciado del plugin. Selector
  `html body:has(#content iframe) #content` con `!important` y prefijo `html` para ganarle
  al CSS del plugin.
- El theme anterior `redmine-modern-theme-mf` sigue instalado y se puede volver a él
  desde Administración → Configuración → Mostrar → Tema.

- **Taskboard / board — fondo con tokens (v1.7.2)**: `custom.css` aplica el fondo token
  (`--rm-surface` / `--rm-bg`) al board y sus filas/tablas, cubriendo el estado vacío.
- **Inicio — panel “Abiertas por tipo” restaurado con límite (v1.7.0)**: se volvió a mostrar,
  pero como **torta con top 5 y “Otros”**. El loader escanea listado agrupado secuencialmente
  con máximo de **1.000 abiertas** y, si hay más, aclara “Calculado sobre las primeras 1.000 de
  {total} abiertas” con link **Ver todas**.
- **Plugin de estadísticas (diferido)**: si se quiere recuperar el desglose sin límite cliente,
  debe hacerse con un plugin de Redmine con `GROUP BY tracker_id` y cache. Ver el bloque
  equivalente en `docs/DEVELOPMENT.md` de Lumen.

- **Inicio — paneles 50/50 (v1.5.1)**: `.rh-grid` pasó de `1.15fr / .85fr` a
  `repeat(2, minmax(0, 1fr))`, así “Abiertas por tipo” y “Actividad reciente” ocupan el
  mismo ancho. En móvil sigue apilado en una columna.
- **Inicio — “Abiertas por tipo” (v1.5.0)**: el bloque ya no toma solo los primeros 10
  trackers de `/trackers.json` ni pide un conteo por tracker. Lee el listado global
  agrupado por tipo (`/issues?...&group_by=tracker&sort=tracker:asc&per_page=100`) y
  recorre sus páginas; los totales por grupo salen de la cabecera `span.badge-count`, que
  Redmine calcula sobre todos los resultados, no solo la página. `/trackers.json` queda
  solo para mapear nombre → id y construir el link de cada barra.
- La vista muestra el **top 10 por abiertas, de mayor a menor**, y un pie con
  `+ N tipos · M abiertas` para el resto (link al listado agrupado). El selector
  **Barras / Dona** se recuerda en `localStorage['rm-home-trackers-view']`; la dona usa
  top 8 + “Otros” y reutiliza la paleta y el layout de la dona del Vistazo.
- Validado por inyección con 44 trackers simulados (990 abiertas): barras top 10
  (44→35), pie `+34 tipos · 595 abiertas`; dona 8 + Otros, centro 990, pie
  `+36 tipos · 666 abiertas`; EN/ES, ida y vuelta del selector, persistencia y móvil
  390 px, sin errores de JS. Falta confirmar contra el server real.
- **Mi página — horas de la semana (v1.4.0)**: séptima tarjeta en `#vz-my`, con las horas
  registradas por el usuario logueado en la semana actual (lunes a domingo). Lee
  `/time_entries.csv?from=<lunes>&to=<domingo>&user_id=<id>&c[]=hours` con la sesión, así
  respeta proyectos privados. El link abre el listado de tiempo filtrado por usuario.
- **Traducciones EN/ES (v1.4.0)**: se agregó `RM_I18N` al inicio de los bloques locales.
  Inglés es el idioma por defecto (para compartir el theme) y español se elige solo si
  `<html lang>` empieza con `es`. Se tradujeron el Vistazo, las tarjetas del listado, Mi
  página y el ancho de barra lateral. Las claves faltantes caen a inglés.
- Validado por inyección sobre el server: Mi página admin 18,5 h (link `18:30`), usuario
  `lumen` 0 h; Vistazo y listado en EN/ES; móvil 390 px; sin errores de JS. El deploy
  real queda pendiente para el usuario.
- **Inicio — dashboard general (v1.3.1)**: bloque `#rh-home` sobre el texto de bienvenida,
  con hero + 5 KPIs principales + 5 métricas rápidas + “Abiertas por tipo” y “Actividad
  reciente”. Incluye usuarios (solo admin), proyectos, incidencias, nuevas/cerradas/
  actualizadas en 7 días, horas registradas, cierre promedio y actividad reciente.
  La tarjeta de usuarios muestra también los usuarios nuevos de los últimos 7 días.
- Los conteos se leen de las **páginas HTML** de Redmine con la sesión actual, no de la
  API JSON: en este server la API JSON no autentica por cookie y devolvía solo datos
  públicos. Así el admin ve los totales globales, un usuario común ve sus proyectos e
  incidencias visibles y el anónimo ve solo lo público.
- **Usuarios activos**: se cuentan con el filtro propio de Redmine
  (`last_login_on >= hace 7 días`), no parseando fechas del CSV. La tarjeta muestra
  además cuántos usuarios se crearon en esos 7 días. “Activo” = con último acceso, no
  alguien que solo fue creado o que abrió incidencias.
- Validado con un proyecto privado temporal: admin 4 proyectos / 93 incidencias, usuario
  miembro 4 / 93, anónimo 3 / 92. El proyecto de prueba se eliminó al terminar.
- Validado en claro/oscuro, español/inglés y móvil (390 px), sin errores de JS.


### Verificación pendiente (para mañana)

1. **Inicio — dashboard (v1.3.1)**: como admin deben verse Usuarios 4 / 3 activos / 2 nuevos,
   Proyectos 3 (3 abiertos · 0 cerrados), Incidencias 92 (77 abiertas · 15 cerradas),
   Nuevas 45, Cerradas 14, Actualizadas 88, Horas 18,5 h y Cierre promedio 34,3 d.
   Como usuario común la tarjeta de Usuarios se oculta y el chip debe decir
   “Según tus permisos”. Como anónimo debe decir “Resumen público” y no mostrar horas.
2. **Inicio — panel por tipo restaurado (v1.7.0)**: debe existir el panel con una torta
   top 5 y **Otros**, el pie con aviso/link y el escaneo acotado a 1.000 abiertas.
   Los paneles de Inicio deben quedar 50/50; en móvil se apilan.
   En la pestaña Network no debe superar las 10 páginas del listado agrupado.
3. **Mi página** (`/my/page`): que las 7 tarjetas cuenten y que cada link abra el
   listado con resultados (usan el id del usuario, no `me`). La última es **Horas esta
   semana** (lunes a domingo) y debe mostrar el total del usuario, no el de todos. Con
   Redmine Admin deben dar: vencidas 20, cerradas 7 días 8, estancadas 2 (verificado
   contra la API). El valor de horas cambia según la semana; comprobar que el link
   `/time_entries?from=<lunes>&to=<domingo>&user_id=<id>` muestre el mismo total.
4. **Listado de incidencias**: agregar la columna **Fecha fin** (Opciones → Columnas) y
   comprobar rojo vencida, naranja ≤7 días, amarillo ≤30 días. Una fecha a +30 días no
   debe tener color ni barra. La barra roja izquierda debe aparecer **solo** en vencidas
   reales (no en `behind-schedule`).
5. **Vistazo**: columnas 50/50, dona debajo de Incidencias, panel de atención 4+4+4,
   panel **Personalizar** con los 16 checks (incluye los 3 de colores).
6. **Búsqueda del header**: al enfocar debe crecer hasta ~400 px (si solo llega a 220,
   el deploy no tomó la regla con `#header`). El buscador de proyectos y los campos
   autocompletar deben mostrar una sola lupa (sin mosaico).
7. **Mi cuenta**: al final de la sección *Sidebar position* debe verse
   `Modern Theme MF v1.8.0` en chico. Ya **no** debe aparecer en el pie del sidebar.
8. **Listado de incidencias**: en las columnas **Asignado** y **Autor** debe aparecer
   un círculo con iniciales antes del nombre. El color tiene que coincidir con el
   avatar del menú de cuenta (misma clase `avatar-color-<id % 16>` de Redmine).
9. **Listado de incidencias**: tarjetas de abiertas por tipo arriba de los filtros y
   link “Total abiertas”.
10. **Calendario** (`/projects/<id>/issues/calendar`) en modo oscuro: las celdas del mes,
    las de otros meses, la cabecera y los bordes deben usar superficies oscuras del
    theme, no blanco/gris claro.
11. **Cambio de modo**: al tocar el sol/luna debe aparecer abajo, centrado, el popup
    `Dark mode — <scheme>` / `Light mode — <scheme>` completo y legible. No debe quedar
    corrido hacia un costado ni cortado.
12. **Páginas CMS con iframe** (por ejemplo Grafana): no debe quedar una franja vacía
    entre el encabezado de Redmine y el dashboard embebido. La regla del theme limpia
    solo el `padding-top` del `#content`; el resto del espaciado debe seguir igual.

### Decisiones vigentes

- La configuración del Vistazo es **por proyecto y por navegador**:
  `localStorage['rm-vz-stats:<ident>']`. No hay backend ni configuración compartida.
  Para compartirla habría que usar un `ProjectCustomField` o un plugin.
- Los datos de las tarjetas del listado son una **foto fija** de abiertas por tipo; no
  siguen los filtros de la página (decisión tomada).
- “Mi vistazo” no tiene toggles propios; el umbral de estancadas está fijo en 7 días.
- Los colores de vencimiento solo corren en listados de **proyecto** y necesitan la
  columna Fecha fin visible.

### Versionado

- **Dos** cosas llevan versión. Actualizar **ambas** o la pantalla miente:
  1. `javascripts/theme.js`, bloque `LOCAL CUSTOMISATIONS — sidebar width`:
     `var VERSION = '1.8.10';` ← **esta es la que se ve en pantalla**.
  2. El tag de git (`git tag -a vX.Y.Z`) y la fila de tags de *Estado actual*.
  Lumen, en cambio, declara `RM_THEME.version` al principio del archivo.
- Se muestra al final del fieldset `#rm-layout` de **Mi cuenta** (`controller-my
  action-account`), como `Modern Theme MF vX.Y.Z`.
- Al publicar: subir `VERSION`, commit, `git tag -a vX.Y.Z` y push del tag.
  **Verificar en `/my/account`** que el número visible coincide — es el chequeo que
  faltó en 1.8.4–1.8.9 y dejó la pantalla en 1.8.3.

### Backlog acordado / ideas

Los fixes de `v1.7.1` a `v1.8.0` ya están en el código y commiteados: salen del backlog y
solo quedan a la espera del deploy/validación descrito en *Pendiente inmediato*.

#### Pendiente de deploy / validar en el server

- **`v1.7.7`** (deploy + `Ctrl+F5`): taskboard con fondo token en `#content`, taskboard en móvil
  con columnas apiladas, CMS con iframe sin franja arriba, `/issues` y
  `/settings/edit` sin scroll horizontal, borde del panel Help & Support, y
  custom fields de mensajes y fechas del Vistazo. Al validar, portar a **Lumen**.

#### Pendiente de fix

- **Vistazo (v1.7.8) — selector por validar**: además de `.attribute[class*="text_cf"]` /
  `[class*="date_cf"]`, la regla ahora oculta `.attribute:has(> .label[for*="text_cf"])` y
  `:has(> .label[for*="date_cf"])`, que es como Redmine arma el `.attribute` nativo
  (`<p class="attribute"><span class="label">…</span><span class="value">…</span></p>`).
  Confirmar con F12 cuál de los dos patrones usa el plugin; si es el nativo, la regla por
  `.label[for*="…_cf"]` es la que oculta, y conviene comparar **solo el id completo**:
  `text_cf` como subcadena también matchea `attachment_text_cf` u otros campos con ese
  sufijo. Una vez validado, dejar solo el patrón que aplica.

#### Corregido en v1.7.8 (pendiente de validar en el server)

- **Help & Support — controller equivocado (v1.7.5, corregido)**: `body.controller-help`
  **nunca matcheó**. El body real es `controller-questions_sections action-index` y los
  tickets viven en `controller-questions`; el CSS sale de `redmine_questions.css`
  (`#e0e0e0` en `.section-list .section-tile`, `#f8f8f8` en hover, `#999` descripción) y
  `helpdesk.css` (`.metrics.box #eee/#c0c0c0`, `#ticket_data_form`, journals, `.comments_container #f5f5f5`).
  El bloque se reescribió con `body:is([class*="controller-questions"], [class*="controller-helpdesk"])`
  y tokens `--rm-surface` / `--rm-surface-2` / `--rm-border` / `--rm-muted`; los badges de
  estado de pregunta (`question-status-badge`, `ticket-status`) conservan su color.
  Verificado sobre el HTML real del plugin con `custom.css` encima: tiles con fondo,
  borde, texto y descripción del theme; `controller-issues` y `controller-projects` sin cambios.
- **CMS / Help & Support — icono de mundo repetido**: el icono es `.icon-web`
  (`world-d90be913.png`) del plugin Help & Support, no del CMS. La regla
  `.icon-web:not(:has(svg)) { background-image: none !important; }` quita solo el bitmap
  duplicado cuando ya hay un SVG. **Falta confirmar en el server** que ese sea el icono
  repetido que se ve: si el campo de páginas muestra dos glifos que no son `.icon-web`,
  capturar el `outerHTML` del campo con F12 y ajustar la regla.
- ~~**`overflow-x: hidden` (v1.7.4) — alcance acotado**~~ → **resuelto 2026-11-23 de otra
  forma**. El scroll no lo causaba el contenido sino `#content .tabs ul { width: 10000px }`
  de `redmineup_cms.css`. Se neutraliza esa regla y se retira el `overflow-x: hidden`
  (ver *Validación en vivo 2026-11-23*). No reintroducir el clip: corta los últimos tabs.
- **`html > body #content` (v1.7.3) — alcance acotado**: pasó de todas las páginas a
  `html > body:has(#rdb-board) #content` y `:has(#rdb-taskboard)`. Verificar en light y dark
  que el taskboard sigue sin fondo blanco y que el resto de las páginas no cambió de fondo
  (con un scheme activo además del default: `--rm-bg` sí sigue al scheme, a diferencia de
  `--rm-surface`, que no está mapeado en `schemes.css`).

#### Mejoras acordadas

- Mi página: toggles por usuario, dona o mini-gráficos, umbral de estancadas configurable.
  (Horas de la semana ya está implementado en `v1.4.0`.)
- Home, panel de tiempo dedicado: tarjetas por usuario con horas, usando los últimos 5–6
  usuarios según las últimas horas cargadas; si un proyecto tiene 20 usuarios, no se
  esperan 20 tarjetas, solo los últimos que sumaron horas.
- Colores de vencimiento en `/issues` global y en los listados de Mi página; banda de
  60/90 días (hoy el amarillo corta en ≤30 días y solo corre en listados de proyecto).
- Home: cache por sesión, selector de período (7/30/90 días) y tarjeta de usuarios activos
  con último acceso.
- Navegación: Ctrl+K, proyectos favoritos, chips de filtros rápidos, cabecera sticky,
  barra de acciones al seleccionar filas, detalle de incidencia con barra sticky.

#### Diferido (cambio mayor)

- Plugin de estadísticas: endpoint con permisos y cache para conteos agregados de Inicio,
  Vistazo y listados. Debe usar `Issue.visible` y `GROUP BY tracker_id`, nunca recorrer
  páginas del listado. Ver el bloque equivalente en `docs/DEVELOPMENT.md` de Lumen.
- Grafana: sincronizar `theme=dark|light` y `kiosk` en los iframes, envolverlos con
  tokens del theme y definir altura por dashboard. Ver la sección de ideas al final.

## Notas de performance (v1.8.0)

Los totales salen de páginas HTML completas. Cada `.pagination .items` exige que Redmine
haga el `COUNT`, así que el costo por indicador es parecido al de la API, pero el payload
es más grande. Dónde duele:

- **Chips de operación**: 5 requests en paralelo (unassigned, overdue, nodue, new, closed)
  + 1 del MTTR + 1 de estancadas. `vzCount` cachea y deduplica por URL, así que reabrir el
  Vistazo en la misma sesión no repite requests ya hechas.
- **Panel de atención**: 3 requests (vencidas, por vencer, estancadas) con `per_page=4`.
  Usa el mismo endpoint que los chips pero con otro filtro; no comparte cache.
- **Mi página**: 6 requests, uno por tarjeta.

Si en el server resulta lento:

1. Los chips ya piden `per_page=1` (el total sale del paginador; no se traen 25 filas).
2. Servir el panel de atención desde una sola request agrupada y leer los `badge-count`
   de cada grupo, como ya se hace en Inicio con `group_by=tracker`.
3. Cachear los conteos por sesión con una marca de tiempo (hoy `vzCount` cachea por carga
   de página; al reabrir el Vistazo se vuelve a pedir).
4. Última opción: clave de API en un plugin, nunca en el JS del theme (el theme es público).

## Origen

- Base: [`acosonic/redmine-modern-theme`](https://github.com/acosonic/redmine-modern-theme),
  rama `redmine-7`, commit `2685821` (MIT).
- Este repo es **independiente** del theme anterior `redmine-modern-theme-mf` (linaje
  Redmine 6 con parches). Los dos pueden estar instalados a la vez en `themes/`.
- Pensado para **Redmine 7.0.3** (verificado en el server de producción).
- El theme no usa `!important` en los archivos del autor: el core va en `@layer(core)` y
  todo lo que está fuera de la capa gana. Nuestro `custom.css` es unlayered.

## Estructura

```
stylesheets/application.css   upstream — solo se agregó @import url(custom.css)
stylesheets/schemes.css       upstream
stylesheets/custom.css        TODO lo local (≈800 líneas, con secciones comentadas)
javascripts/theme.js          upstream + bloques locales (Vistazo, sidebar width,
                              tarjetas del listado, Mi página)
README.md                     instalación y resumen
MAINTENANCE.md                este archivo (empezar por “Estado actual”)
```

Archivos clave para retomar: `stylesheets/custom.css` (todo lo visual),
`javascripts/theme.js` (bloques al final + `init` del Vistazo), esta guía, y el bloque
de *Deploy* más abajo.

Regla: **no editar los archivos del autor** salvo el `@import`. Así se puede rebasear
contra upstream sin conflictos.

## Mapa de tokens

El theme nuevo no tiene los tokens del anterior (`--c-*`) sino `--rm-*`; además deriva la
paleta de core (`--oc-*`) con `color-mix()`, y `light-dark()` resuelve los modos.

| Viejo (`mf`)        | Nuevo (`-v7`)            |
| ------------------- | ------------------------ |
| `--c-bg`            | `--rm-bg`                |
| `--c-surface`       | `--rm-surface`           |
| `--c-surface-2`     | `--rm-surface-2`         |
| `--c-border`        | `--rm-border`            |
| `--c-border-2`      | `--rm-border-2`          |
| `--c-text`          | `--rm-fg`                |
| `--c-text-muted`    | `--rm-muted`             |
| `--c-text-subtle`   | `--rm-muted`             |
| `--c-primary`       | `--rm-accent`            |
| `--c-primary-hover` | `--rm-accent-hover`      |
| `--c-primary-light` | `--rm-accent-soft`       |
| `--c-primary-ring`  | `--rm-ring`              |
| `--c-focus-ring`    | `--rm-ring`              |
| `--c-success`       | `--rm-green`             |
| `--c-warning`       | `--rm-yellow`            |
| `--c-danger`        | `--rm-red`               |
| `--c-info`          | `--rm-blue`              |
| `--c-on-primary`    | `--rm-on-accent`         |
| `--c-topbar-bg`     | `--rm-topbar`            |
| `--c-topbar-text`   | `--rm-topbar-fg`         |
| `--c-header-bg`     | `--rm-surface`           |
| `--c-sidebar-bg`    | `--rm-surface`           |
| `--r-sm` / `--r` / `--r-md` | `--rm-r-sm` / `--rm-r` / `--rm-r-md` |
| `--shadow-*`        | `--rm-shadow-*`          |
| `--t-fast` / `--t`  | `--rm-t`                 |

`custom.css` define aliases locales (`--sp-*`, `--text-*`, `--r*`, `--shadow-*`,
`--t-fast`) para que el código portado siga legible. Si upstream renombra un `--rm-*`,
se cambia **solo el alias**.

### Orden de carga (importante)

`@import` va antes que el resto de `application.css`, o sea que `custom.css` se evalúa
**antes** que las reglas del autor. Para pisar una regla del autor de igual especificidad
hace falta más especificidad o `!important` (documentado en cada caso). Contra el core no
hay problema: el core está en una capa.

## Qué se portó

| Feature | Dónde |
| --- | --- |
| Filas seleccionadas (`:has`) | `custom.css` — Issue list |
| Ancho de sidebar (180–360 px) | `theme.js` — bloque final + `custom.css` (slider) |
| Admin index en tarjetas | `custom.css` — Admin index |
| Hero + KPIs + dona + chips de operación (“Vistazo moderno”) | `custom.css` — Project overview + bloque final de `theme.js` |
| Dashboard general de Inicio (permisos, KPIs, tipos y actividad) | `custom.css` — Home + bloque final de `theme.js` |
| Plugins RedmineUP Agile / Testcase / Vault | `custom.css` — Plugin compatibility |
| RedmineUP CMS (páginas con iframe) | `custom.css` — Plugin compatibility |
| Pins toolbar | `custom.css` — final |
| View Customize — bloques `<pre>` | `custom.css` — Plugin compatibility |
| Taskboard (`#rdb*`, `.rdb-*`) | `custom.css` — Taskboard / board |
| Lista compacta del taskboard (`.rdb-compact`) | `custom.css` — Taskboard compact |
| RedmineUP Checklists (campo nuevo ítem) | `custom.css` — Checklists |

El plugin `redmine_task_weight` (repo aparte) usa `--rm-*` con fallback a `--c-*`, así
funciona con los dos themes.

## Qué NO se portó (y por qué)

En Redmine 7 el core se adapta solo vía `--oc-*`/`light-dark()`, así que estos parches del
theme anterior ya no hacen falta:

- Overrides de dark mode del core 6 (sección enorme del `mf`).
- Hover de filas de `table.list` (upstream lo hace con `--rm-accent-soft`).
- Separador de día en Actividad, fix del icono en flash, padding compacto del sidebar,
  barras de progreso `div`: **se sacaron** después de probar el theme nuevo, ya estaban
  resueltos.
- Scrollbar, botón “new object”, layout de Mi cuenta, clear-query del sidebar, inputs de
  Actividad, drag de My page: los resuelve el core 7 o el propio theme.

También se descartaron por específicos del theme viejo: `.contextual { clear: both }`,
`#main.nosidebar #content`, la corrección del ancho del botón “new object”, y la sección
de overrides por esquema (`html[data-scheme]`), que el nuevo resuelve con sus tokens.

## Actualizar desde upstream

```bash
git remote add upstream https://github.com/acosonic/redmine-modern-theme.git
git fetch upstream redmine-7
git merge upstream/redmine-7     # o: git rebase upstream/redmine-7
```

Conflictos esperados: **solo** `stylesheets/application.css` (la línea del `@import`) y
`javascripts/theme.js` (los bloques al final). `custom.css` no debería chocar.

Después de actualizar:

1. Revisar que sigan existiendo los `--rm-*` usados (ver mapa arriba).
2. Probar en el server (deploy abajo) y mirar: overview de proyecto, lista de issues
   (hover/selección), admin, taskboard (normal y compacta), Pins, Distribución de Carga.
3. Si upstream agrega estilos para un plugin, quitar el bloque duplicado de `custom.css`.

## Deploy

```bash
docker exec -it redmine-redmine-1 /bin/bash << 'EOF'
set -e
cd /usr/src/redmine/themes
if [ -d redmine-modern-theme-mf-v7/.git ]; then
  cd redmine-modern-theme-mf-v7
  git fetch origin
  git reset --hard origin/main
else
  rm -rf redmine-modern-theme-mf-v7
  git clone https://github.com/matbott/redmine-modern-theme-mf-v7.git
fi

# Plugin task_weight: si está como repo se actualiza; si se copió a mano,
# se baja solo la vista nueva.
VIEW=$(find /usr/src/redmine/plugins -path '*/app/views/task_weights/index.html.erb' 2>/dev/null | head -1)
if [ -n "$VIEW" ]; then
  PLUGIN_DIR=$(dirname "$(dirname "$(dirname "$VIEW")")")
  if [ -d "$PLUGIN_DIR/.git" ]; then
    git -C "$PLUGIN_DIR" fetch origin && git -C "$PLUGIN_DIR" reset --hard origin/main
  else
    curl -fsSL https://raw.githubusercontent.com/matbott/redmine_task_weight/main/app/views/task_weights/index.html.erb -o "$VIEW"
  fi
fi

cd /usr/src/redmine
rm -rf public/assets/*
RAILS_ENV=production bundle exec rake tmp:cache:clear
RAILS_ENV=production bundle exec rake assets:precompile
exit
EOF
docker restart redmine-redmine-1
```

El theme se elige en **Administración → Configuración → Mostrar → Tema →
`redmine-modern-theme-mf-v7`**. El anterior queda instalado para volver con un clic.
`Ctrl+F5` después de cambiar.

## Dónde tocar cada cosa

- **Textos de los bloques locales**: tabla `RM_I18N` antes del bloque del Vistazo.
  Inglés es el default; español se usa si `<html lang>` empieza con `es`. Al agregar una
  clave, agregarla en `en` y `es` (si falta, cae a inglés).
- **Colores de todo**: tokens en `application.css` §1, o `schemes.css` para esquemas.
  No agregar colores fijos en `custom.css`.
- **Hero/KPIs/dona/chips**: markup y fetch en el bloque final de `theme.js`; estilos en la
  sección *Project overview* de `custom.css`.
  - Dona: se inserta en la columna izquierda, justo debajo de la caja *Incidencias*
    (`.splitcontentleft .issues.box`). Conteos por tipo desde `table.issue-report` del
    overview (sin request); por asignado desde `/projects/<id>/issues/report/assigned_to`
    (una request, cacheada). Colores en el array `PALETTE` (`--rm-*`).
  - Chips: un `total_count` por indicador vía `/issues.json?...&limit=1` (sin asignar,
    vencidas, sin fecha, nuevas/cerradas 7 d, estancadas) y el cierre promedio sobre las
    últimas 30 cerradas. Los links usan el formato de query de Redmine
    (`f[]=campo&op[campo]=operador&v[campo][]=valor`); si un filtro deja de existir, el
    chip muestra “—”.
  - Estancadas: abiertas con `updated_on <= hoy - N` (N configurable: 3/7/15/30/60).
  - **Panel de atención** (columna derecha): tres listas de 4 ítems cada una — vencidas,
    por vencer en 7 días y estancadas — con el total real en el título (vía
    `total_count`). Filtros API: `due_date<=ayer`, `due_date=><hoy|hoy+7` y
    `updated_on<=hoy-N`, ordenadas por fecha. El umbral de estancadas es el mismo que
    el del chip; al cambiarlo se recargan ambas cosas sin refrescar la página.
  - **Visibilidad por proyecto**: botón *Personalizar* en el hero. Cada indicador
    (KPI básicas, dona, cada chip, estancadas y cada lista del panel de atención) se
    puede prender/apagar; se guarda en `localStorage['rm-vz-stats:<ident>']`, o sea
    **por proyecto y por navegador**. No requiere server ni afecta a otros usuarios.
    Si todo el panel de atención queda apagado, se oculta la caja completa. Para un
    default distinto, editar `vzDefault` (bloque de configuración antes de los KPIs en
    `theme.js`); para un valor compartido habría que moverlo a un plugin/custom field.
  - **Colores de vencimiento** (listado de incidencias): toggles *dueLate*, *dueWeek* y
    *dueMonth* en el panel *Personalizar*. El bloque del listado pinta
    `td.due_date` con rojo (`--rm-red`), naranja (`--rm-red` + `--rm-yellow`) o amarillo
    (`--rm-yellow`) según falten 0-7 o 0-30 días. La columna Fecha fin tiene que estar
    visible en el listado. Las filas vencidas reciben `tr.vz-row-late` (barra roja a la
    izquierda): no usamos `behind-schedule` de Redmine porque ese flag se basa en el
    `done_ratio` y también marca incidencias que todavía no vencieron.
  - Tamaño de la dona: `.vz-donut` en `custom.css`.
- **Tarjetas de abiertas por tipo** (listado de incidencias): bloque final de `theme.js`
  (`issue list KPI cards`), sólo en `/projects/<id>/issues`. Lee
  `/projects/<id>/issues/report/tracker` (una request), ordena por abiertas y agrega una
  tarjeta de Total. Es una foto fija: no sigue los filtros de la página. Cada tarjeta
  linkea al listado filtrado por ese tipo y estado abierto. Se prende/apaga con
  *Tarjetas del listado* en el panel *Personalizar* del Vistazo.
- **Mi vistazo** (Mi página): bloque final de `theme.js` (`My page`). Inserta una fila de
  KPI arriba de los bloques de `/my/page` con datos del usuario logueado: asignadas
  abiertas, vencidas, vencen en 7 días, reportadas abiertas, cerradas en 7 días,
  estancadas +7 días y horas de la semana actual (lunes a domingo). Resuelve el id del
  usuario desde el menú (`.flyout-menu__avatar a[href^="/users/"]`, fallback `a.user`) y
  lo usa en los links (`f[]` + `op[]=` + `v[]`) y en `/issues.json?assigned_to_id=<id>`;
  si no lo encuentra cae a `me`. No usar `op[assigned_to_id]=me`: el operador va vacío
  (`=`) y `me` es el valor. Las horas salen de
  `/time_entries.csv?from=<lunes>&to=<domingo>&user_id=<id>&c[]=hours` con la sesión, no
  de la API JSON.
- **Calendario**: sección *Calendar* al final de `custom.css`. El core pinta
  `ul.cal .calbody.this-month` con `--oc-white` y el resto con `--oc-gray-1`, valores
  fijos que no cambian en dark. Además, el CSS de RedmineUP se carga después del theme
  y repinta fines de semana (`#f1f1f1`), columna de semana (`#def`) y hoy (`#ffd`).
  Por eso estas reglas usan `!important`: es CSS de plugin, el caso permitido. Se usan
  `--rm-surface`, `--rm-surface-2`, `--rm-border` y `--rm-muted`; aplica a calendarios
  de proyecto y globales.
- **Toast de cambio de modo**: final de `custom.css`. La regla responsive de
  `application.css` para `#rm-toast-container` deja `left/right: .75rem` pero conserva
  `transform: translateX(-50%)`, así que el popup se va media pantalla a la izquierda.
  Se restaura el centrado con `html #rm-toast-container` (mayor especificidad, sin
  `!important`) y se limita el ancho a `min(420px, calc(100vw - 24px))`.
- **Avatares del listado**: bloque final de `theme.js` (`initials avatars in issue list
  user columns`). Antepone un `span` con iniciales a `td.assigned_to a.user` y
  `td.author a.user`. Reutiliza las clases nativas `avatar s16 avatar-color-<id % 16>`,
  así que el color es exactamente el que Redmine usa en el menú de cuenta; no hay
  requests extra. Iniciales: primera letra del primer y del último token del nombre;
  una sola palabra → sus dos primeras letras. El CSS solo ajusta margen y font-size.
- **Taskboard**: sección *Taskboard / board* y *Taskboard compact*.
- **Plugins**: sección *Plugin compatibility*; usar `html.dark-mode` cuando el plugin pisa
  colores y `!important` solo para ganarle a CSS del plugin o a estilos inline.
- **Sidebar**: lado en el theme (My account) + ancho en nuestro bloque de `theme.js`.

## Grafana (idea para retomar)

Hoy los iframes se inyectan con View Customize y con el CMS de RedmineUP. El iframe es
un documento aparte, así que el CSS del theme no puede tocar su fondo. Plan:

- Bloque en `theme.js` que detecte claro/oscuro y reescriba el `src` de los iframes de
  Grafana agregando `theme=dark|light`, `kiosk` y `refresh=...`.
- Envolver el iframe en un contenedor con tokens (`--rm-surface`, borde, radio, sombra).
- Altura por dashboard: Grafana no expone su alto por `postMessage`, así que conviene un
  mapa URL→alto o una configuración por tablero.
- En Grafana, paneles con fondo transparente + `kiosk` es lo que mejor se funde.

## Notas sueltas

- Si se agregan más plugins, sumar un bloque por plugin con su comentario.
- El hero podría mostrar más datos (próximamente).
