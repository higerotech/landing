# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/),
y este proyecto se adhiere a [Versionado Semántico](https://semver.org/lang/es/).

## [Unreleased]

### Añadido
- **`scripts/verificar-publicable.mjs`: el sitio no se empaqueta con marcadores `<TODO: …>` sin
  resolver.** Hoy hay veinte, todos en la política de privacidad y los términos de uso, y son la
  identificación de la entidad —razón social, RIF, domicilio— más la institución arbitral. El
  motivo del bloqueo es directo: **una política de privacidad cuyo responsable es «&lt;TODO: razón
  social&gt;» no identifica a nadie**, y unos términos sin titular no obligan a nada. La
  diferencia entre un documento y un borrador con estilo.
  **Dónde muerde:** `npm run preparar` lo invoca antes de copiar nada, y ese comando es el paso
  previo a `wrangler deploy` en el workflow de despliegue, así que el camino canónico queda
  cerrado por construcción. El de contingencia se levanta a mano, así que no hay CI que lo
  intercepte: para eso está `npm run verificar:publicable`, ahora el paso 0 del despliegue manual
  en `deployment.md`.
  **Y dónde NO muerde, que es una decisión:** no está en `npm test`. El propio workflow de
  despliegue tiene escrita la razón — «un CI que falla por diseño enseña a ignorar los fallos» —
  y unas unitarias en rojo hasta que alguien rellene un RIF dejarían de significar algo en una
  semana. El bloqueo va donde el fallo es accionable y no se puede rodear.
  **Detecta las dos formas del marcador**, y la segunda es la que importa: `<TODO: …>` tal cual
  —en un comentario, en el CSS, en el JS— y `&lt;TODO: …&gt;` escapado, que es como viaja cuando
  el marcador es **texto visible** de la página. Un `grep '<TODO'` a secas no encuentra esa
  segunda forma, que es precisamente la de las páginas legales.
- **U14, seis pruebas que comprueban que el guardia funciona — no que hoy pase.** La distinción
  importa: un guardia que nadie ha visto detener nada es indistinguible de uno roto. U14.6 lanza
  `preparar-assets.mjs` de verdad y exige que salga con código 1 y diga por qué; **se salta
  cuando no quede ningún marcador**, porque ese día el comando debe pasar y exigir que «falle»
  sería exigir que el repositorio siga incompleto. U14.3 cuida el falso positivo que ya mordió dos
  veces hoy —la palabra castellana «todo» y los *design tokens*— y U14.5 no exige que haya
  marcadores, sino que **no aparezcan en ninguna otra página publicada**: si el owner rellena los
  datos, la lista se vacía y la prueba sigue pasando.
- **Cuatro documentos legales, ocho archivos** (**ADR-0008**): política de privacidad, términos
  de uso, aviso de cookies y política de IA responsable, con un archivo por idioma —
  `privacidad.html` ↔ `privacy.html` y sus tres hermanos—. **La versión castellana es la única
  que produce efectos** y lo dice en su propio texto; la inglesa es traducción de cortesía.
  **Por qué no con `data-es`/`data-en` como la landing**, que era la decisión inicial: la
  investigación de marco legal cambió una premisa —si se publica en inglés, la versión castellana
  debe declararse prevalente— y con 9.000 palabras por idioma ese patrón pone cada párrafo legal
  tres veces en el archivo. El riesgo **R2** del charter, «editar el texto visible y olvidar el
  atributo», estropea un titular en la landing; en una política de privacidad deja publicados dos
  textos distintos de los cuales uno tiene efectos jurídicos. Y con un solo archivo que conmuta en
  caliente no hay forma de declarar cuál de las dos versiones vale.
  **El contenido sale de la investigación y necesita revisión de un abogado venezolano** antes de
  considerarse definitivo, sobre todo para clientes regulados por SUDEBAN. Los campos de
  identificación de la entidad están como `<TODO>`: no se inventa una razón social.
- **El conmutador ES/EN navega en las páginas de idioma fijo**, en vez de reescribir el DOM. La
  página lo declara con `data-idioma-fijo` y `data-href-*` en el `<html>`, y `setLang()` aprendió
  a cambiar el **destino** de un enlace y no solo su etiqueta, que es lo que necesita el pie para
  llevar a un visitante inglés a `privacy.html` y no a un documento en castellano con efectos
  jurídicos. Dos detalles con motivo:
  **al cargar manda el idioma del documento y no la preferencia guardada** —aplicar el inglés
  dejaría el cromo traducido sobre un texto legal en español y un `<html lang>` que miente— y
  **esa carga no pisa la preferencia** de quien llegó por un enlace directo.
  El destino sale del `<html>` y **no del `hreflang`**: ese lleva la URL canónica, sin extensión,
  que es la del Worker y da 404 por el camino de nginx. Son dos necesidades distintas y forzarlas
  en el mismo atributo obliga a romper una.
- **`assets/legal.css`**, una hoja para las ocho páginas. Los tokens de `:root` sí se duplican
  desde `index.html` —la landing no puede depender de un archivo externo para pintar su primera
  vista— y **U2.8** compara los dos bloques. Esa prueba encontró un bug en su primera ejecución:
  el comentario sobre contraste del `:root` de la landing menciona `--dark-3` y `--text-dim`, y el
  parser los leía como declaraciones.
- **U13, con 38 aserciones sobre las ocho páginas**, más **U2.8**, **U12.6** y las nueve **E11**.
  La tabla `DOCUMENTOS` de `u13-paginas-legales.test.mjs` es la especificación: añadir un quinto
  documento legal son dos archivos y una fila. U13.9 encontró un hueco real al primer intento —al
  aviso de cookies en castellano le faltaba la nota de versión prevalente que sí llevaban los
  otros tres—.
- **`docs/00-project/legal/`**: la investigación de marco legal (893 líneas, 78 fuentes con fecha
  de consulta) y la **plantilla de DPA** firmable para cuando Higerotech trate datos por cuenta de
  un cliente. El DPA trae su propio tope de responsabilidad en vez de remitir a un contrato marco
  que todavía no existe: un anexo sin tope y sin contrato al que remitir es un anexo sin tope.
- **`assets/sitio.js`**: todo el JavaScript del sitio, fuera del HTML (**ADR-0007**). El
  disparador no fue el que ADR-0003 había previsto —no ha aparecido ninguna entrada de usuario—
  sino que **el sitio deja de ser una sola página**: las cuatro páginas legales en camino
  necesitan el mismo conmutador ES/EN, el mismo menú móvil y el mismo año del pie, y con el
  script dentro del HTML la única salida era copiarlo cinco veces. Cinco copias de `setLang()`
  divergiendo, en un sitio cuyo riesgo **R2** documentado es justamente la deriva del texto
  bilingüe, es crear el problema a sabiendas: U2.5 existe porque un `@font-face` duplicado se
  desvió, y U12 entera existe porque las cabeceras viven en dos archivos.
  **Sigue sin haber build step**: el archivo se sirve tal cual, sin minificar y sin hash en el
  nombre. Se carga al final del `<body>` y **sin `defer`**, porque el script desreferencia nodos
  en su nivel superior; el `<link rel="preload">` del `<head>` es lo que evita que esa posición
  cueste un viaje extra, y no es cosmético: con `.reveal` en `opacity: 0`, cada milisegundo de
  espera es página en blanco, no solo latencia.
- **U2.6, U2.7, U11.8 y U12.5**, una por cada forma nueva de romperse que introduce la
  extracción, y ninguna de las cuatro es hipotética:
  **U2.6** — el `preload` y el `src` apuntan al mismo archivo. Divergir no rompe nada visible:
  devuelve el viaje que el `preload` ahorra, una regresión de rendimiento que nadie atribuiría a
  un preload mal escrito.
  **U2.7** — el `<script>` sigue al final del `<body>` y sin `defer`/`async`. En el `<head>` sin
  `defer` no encontraría el DOM: la cadena de T17 por otra puerta.
  **U11.8** — no queda ni un `<script>` inline ejecutable ni un manejador `on*=` en el marcado.
  Si vuelve uno, la CSP lo bloquea **en silencio** y la página se queda en blanco; esto lo dice
  en la unitaria, no en el navegador.
  **U12.5** — `nginx.conf` sigue teniendo su `location =` para el script, y el Worker sigue sin
  fijar `Cache-Control` para ninguno de los dos.
- **Sección ERPi (`#erpi`)**: el producto propio entra en el landing con sus cuatro diferenciadores
  (opera sin internet, IGTF determinista, agentes con frenos en tres capas, compliance venezolano),
  sus tres perfiles de cliente y un CTA «Solicita un piloto» (`mailto:` con asunto). **Sin precios
  públicos**: el brief lo deja como pregunta abierta.
- **Sección Empresa (`#empresa`)**: absorbe la franja Tierra/Cielo y los valores, con la misión
  resumida. El equipo fundador y la entidad Higerotech Inc. **no se publican** hasta estar
  confirmados; queda un comentario en el HTML donde irán.
- **`assets/isotipo_adaptable.svg`**: el isotipo cambia su trazo (Antracita o blanco) con el tema del
  sistema. Sirve de favicon, de isotipo en la barra móvil y de adorno del hero.
- **`assets/logo_antracita_trans.png`**: el logotipo horizontal recoloreado para fondos claros, a
  partir de `logo_white_trans.png` (mismo trazado, «tech» sigue en Azul Cielo).
- **E1.11**: en modo oscuro la barra sirve el logotipo blanco.
- **Tres assets de marca se pueden incrustar desde otros orígenes**:
  `/assets/isotipo_charcoal.svg`, `/assets/og-card.png` y `/assets/logo_white_trans.png`. Salen
  con `Cross-Origin-Resource-Policy: cross-origin`; **el resto del sitio sigue en `same-origin`**.
  **Solo CORP, y no `Access-Control-Allow-Origin: *`.** CORP es lo que permite *incrustar* la
  imagen; ACAO permitiría además *leerla* con `fetch()` o dibujarla en un `<canvas>`, que no es lo
  que se pidió. No se añade «por si acaso» porque tiene un precio medido: **el gate DAST lo cazó**
  —ZAP lo marca como «Cross-Domain Misconfiguration» (10098)— y el formato de `.zap/rules.tsv` no
  permite aceptar un hallazgo solo para tres rutas: la excepción sería para **todo el sitio** y
  dejaría de avisar el día que un `ACAO: *` aparezca donde sí importa. Si algún día hace falta
  leerlas por `fetch()`, se añade entonces y se documenta esa ceguera.
  De las dos cabeceras que se señalaban como culpables, solo una bloqueaba: **`Referrer-Policy:
  strict-origin-when-cross-origin` no impide nada** —únicamente recorta la cabecera `Referer` que
  envía el navegador— así que se queda como está.
- **E10.1 y E10.2**, y son dos niveles de evidencia distintos a propósito. E10.1 mira lo que dice
  la respuesta; **E10.2 abre una página de un tercero y comprueba que el navegador cargue las
  imágenes de verdad**, con **control negativo**: un asset cerrado tiene que seguir bloqueado. Sin
  esa última línea, la prueba daría verde aunque CORP no estuviera haciendo nada.
- **`verificar-zona.mjs` comprueba lo mismo sobre el sitio publicado**, leyendo la lista de
  `wrangler.jsonc` en vez de copiarla. Hoy **falla contra producción**, que todavía no tiene el
  cambio, y eso es exactamente lo que debe hacer.
- **U12.4**: las dos listas de assets abiertos —el `map` de `nginx.conf` y `run_worker_first` de
  `wrangler.jsonc`— tienen que coincidir. Divergir ahí no rompe nada visible: el asset se
  incrustaría por un camino y no por el otro según qué hostname sirvió la página.
- **El logotipo de la barra se adapta a pantallas estrechas.** Importado del proyecto de Claude
  Design. Por debajo de 560px el logotipo completo cede el sitio al isotipo: pasa de **160px de
  ancho a 47**, y en un móvil de 360px eso era casi la mitad de la barra. Un `<picture>` descarga
  **una sola** de las dos imágenes, y el isotipo ya viene en caché —es el favicon y el adorno del
  hero—, así que en móvil además se ahorran los **11 KB del PNG**.
  El `width: auto` que acompaña al cambio no es decorativo: el reset aplica `max-width: 100%` y
  las dos imágenes tienen proporciones distintas (4:1 y 1,18:1), así que sin él una se deformaría
  al estrecharse el contenedor.
- **E1.8, E1.9 y E1.10**, porque el cambio llegaba sin una sola prueba que lo viera: ninguna
  tocaba el logotipo, así que el suite daba verde con él y sin él. Comprueban el umbral por sus
  **dos lados exactos** —560 y 561px, como ya hacían E1.1 y E1.2 con el menú— y que el nombre
  accesible del enlace sobreviva en ambos anchos, que es lo que se rompería sin ruido si alguien
  reescribe esto con dos `<img>` y un `display: none`.
  Miden sobre **`currentSrc`**, no sobre el marcado: `<source>` e `<img>` están los dos en el DOM
  en todos los anchos, así que afirmar sobre el HTML habría dado verde a ambos lados del umbral.
  Verificado moviendo el breakpoint a 400px: **E1.8 cae y E1.9 aguanta**, que es exactamente lo
  que debe pasar.

### Cambiado
- **La cobertura y el mutation testing miden `assets/sitio.js`**, no un trozo de `index.html`.
  `tests/cobertura.mjs` ya no localiza el bloque dentro del HTML ni desplaza números de línea, y
  `stryker.config.json` muta el archivo. Las dos métricas salen **idénticas** a las de antes de
  mover nada —100 % de funciones (17/17), 100 % de líneas (99/99) y **92,36 % de mutación con los
  mismos 144 mutantes y 133 muertos**—, que es la prueba de que esto fue un traslado y no una
  reescritura.
  Lo que había que cuidar era el **«0 sin cobertura»**: el puente de realms del arnés detectaba
  la instrumentación de Stryker mirando el HTML, y de no haberlo movido a mirar el JS, los 144
  mutantes habrían salido sin cobertura con un score del 0 % que no mide nada. Ya pasó una vez y
  está documentado en `docs/04-testing/mutacion.md`.
- **El arnés de las unitarias inserta el JS en el `index.html` real** en lugar de encontrarlo
  dentro. Se hace así, y no con `resources: 'usable'` de jsdom, por tres razones concretas: el
  documento se parsea con la URL de producción y jsdom saldría a buscar el script **por red**;
  esa carga es asíncrona y `cargarDOM()` es sincrónico; y un script externo que lanza **no pasa
  por `jsdomError`**, que es el mecanismo que pone U1.1 y U1.5 en rojo. `sustituir` aplica ahora
  sobre el fuente que case —el marcado o el script— manteniendo el guardia que impide el test
  vacuo, y `fuente()` se acompaña de `fuenteJS()`: una prueba que afirma sobre el script debe
  decir que mira el script.
- **`assets/sitio.js` no hereda el `immutable` de 30 días de `/assets/`.** Tiene su propio
  `location =` en `nginx.conf` con la política del HTML, porque el HTML se revalida siempre y un
  visitante podría quedarse un mes con el script viejo y la página nueva — no falla, se comporta
  raro, que es peor de diagnosticar. Con el JS dentro del HTML el problema no existía: viajaban
  en la misma respuesta. En el camino del Worker la política se comparte sin hacer nada, porque
  `cloudflare/_headers` no fija `Cache-Control` para ninguno de los dos.
- **Tema claro por defecto, oscuro automático.** Decidido el 2026-12-04: el sitio sigue el manual de
  marca (regla 60/30/10) y pasa a oscuro solo con `prefers-color-scheme: dark`. Los colores se
  reorganizan en tokens semánticos (`--bg`, `--heading`, `--teal-ink`…). **Para texto sobre claro se
  usan variantes oscurecidas** de la paleta: el Azul Cielo `#8AD6CC` da 1,67:1 sobre blanco y no
  llega ni al 3:1 de texto grande. Todos los pares están medidos en el bloque de tokens; axe queda
  sin violaciones en claro y oscuro, ES y EN, escritorio y móvil.
- **Terracota solo para la acción principal**: «Agenda un diagnóstico» (hero, barra, CTA final) y
  «Solicita un piloto». El botón secundario del hero pasa a «Conoce ERPi».
- **Arquitectura y cumplimiento en una sola sección.** `#cumplimiento` se conserva como ancla de un
  bloque interno para no romper enlaces ya compartidos.
- **Menú**: Servicios · ERPi · Metodología · Arquitectura · Empresa. E1.4 y E4.3 siguen la lista
  nueva; E1.8/E1.9 esperan los nuevos archivos de logo.
- El CTA final y el pie quedan en Antracita en ambos temas: es el bloque estructural que cierra la
  página.
- **Las páginas legales siguen el tema de la landing.** Al traer `main` a esta rama, U2.8 cayó:
  `assets/legal.css` conservaba los tokens del tema oscuro anterior. La hoja adopta ahora los
  tokens semánticos de `index.html` (claro por defecto, oscuro con `prefers-color-scheme`) y el pie
  queda en Antracita en ambos temas, como el de la landing. En las ocho páginas, la barra sirve el
  logotipo Antracita, o el blanco en modo oscuro, con el mismo `<picture>` que la landing; el
  favicon pasa a `isotipo_adaptable.svg` y hay un `theme-color` por tema. **U13.14 y U13.15** (nuevas)
  comparan ese marcado con el de la landing: U2.8 vigilaba los colores, pero nada vigilaba el
  logotipo, y el blanco habría quedado invisible sobre fondo claro. Medido con axe en claro y
  oscuro, escritorio y móvil: **ninguna violación de contraste**. Siguen dos reglas que ya fallaban
  antes del cambio, con los mismos nodos: `link-in-text-block` (enlaces dentro de párrafos
  distinguidos solo por color) y `scrollable-region-focusable` (las tablas con desplazamiento en
  móvil).
- **El sitio deja de ser «solo assets» en el borde** (enmienda a ADR-0006, que ya contemplaba
  este caso). Hay ahora un `worker/index.mjs` de quince líneas, y hace falta porque
  **`cloudflare/_headers` no puede expresar la excepción** — medido con `wrangler dev`, no
  supuesto: una regla específica **añade** la cabecera en vez de sustituirla, y el asset salía con
  **dos** `Cross-Origin-Resource-Policy` contradictorios. Prefijarla con `!` para borrarla tampoco
  surtió efecto.
  Dos valores contradictorios no son «gana el último»: el navegador no reconoce el resultado
  combinado, y confiar en que un valor inválido se lea como permisivo es el tipo de cosa que
  funciona hasta que deja de funcionar.
  **Alcance mínimo**: `run_worker_first` enumera las tres rutas, así que solo esas ejecutan
  código; el resto lo sigue sirviendo el Asset Worker sin pasar por el script.
- **En nginx la excepción se hace con un `map`, no con un `location` aparte**, por la misma razón
  que existe ADR-0002: `add_header` **acumula**. Un segundo `add_header` habría dejado la
  respuesta con dos CORP, el mismo defecto por el otro camino. Con un `map` sale una sola cabecera
  cuyo valor depende de la ruta.
- **Segundo barrido de coherencia, y esta vez el hallazgo principal es una contradicción, no un
  dato viejo.** El **Gate 3** tenía el primer checkbox **sin marcar**, describiendo como pendiente
  la seguridad dinámica —mientras el checkbox del DAST, tres líneas más abajo, ya estaba en ✅ y el
  resumen del mismo documento afirmaba que todos estaban cumplidos—. Un gate que se contradice a
  sí mismo no se puede leer, así que se marca y se deja escrito por qué se quedó atrás.
- **Los conteos de pruebas**, desfasados en cinco documentos: el Gate 3 decía **50 unitarias y 51
  E2E** cuando hay **64 y 61**; `e2e-tests.md`, ADR-0006, `dast.md`, el árbol del `README` y su
  badge repetían variantes de lo mismo. Añadida además la fila de E1.8/E1.9 a la tabla de «lo que
  solo un navegador puede decir», que es donde le toca.
- **La cabecera de `e2e-tests.md`** seguía diciendo «Gate 3 sigue no superado: faltan rendimiento,
  DAST y mutation testing». Los tres existen desde el 2026-07-31.
- **El comentario de los badges del `README`** justificaba el ámbar con que «la pirámide continúa
  incompleta». Ya no lo está: el ámbar es ahora porque **cerrar el gate es una decisión del owner
  que no se ha tomado**, que es un motivo distinto. Arrastrar el viejo habría hecho parecer que
  falta trabajo donde lo que falta es una firma.
- **El `preload` de HSTS** figuraba en el `README` como «solicitarlo sigue sin hacerse a
  propósito». Se solicitó el 2026-07-31 y está en `pending`.
- **`SECURITY.md`** recoge ahora el criterio de forzar con `overrides` una dependencia transitiva
  anclada por un **pin exacto** de su padre: es lo que hizo falta con `qs` y lo que
  `npm audit fix` no podía resolver solo.

Los conteos de las entradas ya publicadas **no se tocan**: dicen lo que se midió el día que se
escribieron, y reescribirlos convertiría el registro en una foto del presente.

### Corregido
- **El gate de dependencias (SCA) vuelve a verde** tras tres avisos publicados después del último
  CI verde de `main`: `undici` 7.29.0 (alta, vía `wrangler` → `miniflare`), `brace-expansion` 5.0.9
  (alta, vía `minimatch`) y `fast-uri` 3.1.7 (moderada, vía `ajv`). `wrangler` pasa a `^4.147.0`,
  que trae `undici` 7.29.1, y las otras dos suben a 5.0.12 y 3.1.8 **dentro de los rangos ya
  declarados**, sin `overrides`. Las dos correcciones van juntas porque el SCA es obligatorio y
  estricto: la PR de Dependabot que subía `wrangler` (#40) no podía pasar sola, y el arreglo de
  `brace-expansion` tampoco. No se usa `npm audit fix`, que de paso re-resuelve medio árbol. La
  auditoría queda en cero hallazgos y las 65 pruebas unitarias siguen pasando.
- **Los tres gates de seguridad que estaban en rojo vuelven a verde**, y uno de ellos no estaba
  midiendo nada. **Detección de secretos**: `gitleaks-action` exige licencia de pago en repositorios
  de organización y sin ella abortaba antes de leer un solo commit, así que el gate aparentaba cubrir
  los secretos sin haber mirado. Se ejecuta la imagen oficial de gitleaks, como en yggdrasil: ahora
  escanea los 54 commits de verdad. Al no publicar review comments, el job deja de necesitar
  `pull-requests: write`.
- **Container scan**: la imagen arrastraba CVEs de `expat` y `openssl` que Alpine ya tenía
  corregidos, porque el tag de nginx se repuntea cada pocas semanas y entre repuntes queda atrás.
  El Dockerfile actualiza los paquetes en cada construcción y Trivy ya no encuentra nada.
- **Dependencias (SCA)**: `undici` (alta, vía `miniflare` y `wrangler`), `qs` (moderada, vía
  `typed-rest-client`) y `sharp` (alta, vía `miniflare`). Se fijan las versiones corregidas con
  `overrides` en vez de aceptar el `npm audit fix --force`, que **degradaba wrangler** a una versión
  anterior. `qs` pasa de `^6.15.2` a `^6.15.4` porque el aviso llega hasta la 6.15.3 y el rango
  anterior aún permitía instalar una versión vulnerable. La auditoría queda en cero hallazgos y las
  65 pruebas unitarias siguen pasando.
- **La clasificación de datos afirmaba algo que no era cierto.** `data-classification.md` decía
  en su portada que «este sistema no recolecta, procesa ni almacena datos personales», y a la vez
  reconocía en sus notas que una dirección IP es dato personal y clasificaba los logs como
  Confidencial. La contradicción estaba dentro del mismo archivo, y había dos huecos más:
  **Cloudflare no figuraba en ninguna fila** del inventario, siendo el encargado que ve la IP de
  cada visitante, y el charter había convertido «no hay formulario» en «no hay tratamiento», que
  es un salto inválido mientras se publique un `mailto:`. Corregido: el documento sube a 0.2.0,
  entra Cloudflare con su transferencia internacional, entra la correspondencia de prospectos con
  su base de licitud y su plazo, y queda **pendiente de re-aprobación del owner** — era un
  artefacto aprobado en Gate 0 y que la corrección sea correcta no la convierte en aprobada.
- **Se citaba una norma que no existe.** El mismo documento decía que «no aplican GDPR, LOPD ni
  normativa de protección de datos». **No hay ninguna «LOPD» venezolana**, ni ley general de
  protección de datos, ni autoridad de control: lo que aplica son los artículos 28 y 60 de la
  Constitución y la jurisprudencia vinculante de la Sala Constitucional. Citar una norma
  inexistente en un documento aprobado es peor que no citar ninguna.
- **El registro de IP en nginx, desactivado** — el `<TODO>` que llevaba abierto desde julio. Hay
  un `log_format sin_ip` propio, porque el `combined` de serie empieza por `$remote_addr`, y omite
  también `$http_x_forwarded_for`. Los logs bajan de **Confidencial a Interno**: sin IP no
  identifican a nadie.
  Lo que desatascó la decisión no fue un argumento técnico nuevo, fue tener que escribir en un
  documento público qué se registra: la versión honesta de «guardamos la IP unos días» es peor
  producto que «no la guardamos». **U12.6** la vigila, y no por pulcritud — la política publicada
  afirma que no se conservan IPs, así que volver al formato de serie deja de ser una regresión de
  configuración y pasa a ser una declaración falsa.
  El precio se asume y queda escrito: sin IP no se distingue un rastreo abusivo de tráfico
  legítimo repartido, ni se correlacionan las peticiones de un mismo visitante.
- **E8.2 exigía un único landmark `nav`** y el pie legal de la landing añade un segundo. Varios
  landmarks de navegación son correctos —en las páginas legales son tres— con una condición: que
  cada uno tenga nombre accesible, o un lector de pantalla anuncia «navegación» tres veces sin
  decir cuál es cuál. La aserción pasa de «hay exactamente uno» a «hay al menos uno y todos tienen
  nombre», que es lo que la pauta pide de verdad.
- **El charter decía «página única»** y el sitio tiene nueve. Corregido, junto con la
  justificación del no-scope del formulario.
- **`scripts/preparar-assets.mjs` construía `dist/` por el mero hecho de ser importado.** U12.3 lo
  importa para leer `PUBLICABLES`, así que **cada `npm test` borraba y rehacía `dist/` de
  refilón** — sin que se notara, hasta el día que otro proceso tenía el directorio abierto y la
  prueba cayó con un `EPERM` que no hablaba ni de cabeceras ni de listas. Ahora solo construye si
  se invoca. Una prueba no debería tener efectos secundarios sobre el árbol de trabajo.

### Seguridad
- **Siete vulnerabilidades de dependencias a cero**, cuatro de ellas *high*, que dejaban el gate
  SCA (`npm audit --audit-level=high`) en rojo. Todas transitivas y todas de desarrollo:

  | Paquete | Severidad | Cadena | Arreglo |
  |---|---|---|---|
  | `fast-uri` | high ×5 | `@stryker-mutator/core` → `ajv` | 3.1.4 → **3.1.8** |
  | `qs` | moderate ×2 | `@stryker-mutator/core` → `typed-rest-client` | 6.15.3 → **6.16.0** |
  | `sharp` | high | `wrangler` → `miniflare` | 0.35.2 → **0.35.4** |
  | `undici` | high, +4 moderate | `wrangler` → `miniflare` | 7.28.0 → **7.29.0** |

  **Ninguna necesitó forzar un major ni un `override` nuevo**, y eso es el hallazgo que conviene
  recordar: el rango vulnerable de `fast-uri` acaba en 3.1.5 y `ajv` acepta `^3.0.1`, así que
  bastaba refrescar el lockfile. Con `qs` pasó algo parecido y más sutil — el `override` de
  `^6.15.2` que ya existía **permitía** 6.16.0; lo que lo mantenía en la versión vulnerable era un
  lockfile resuelto cuando 6.16.0 todavía no existía. Un `override` no protege por sí solo: hay
  que volver a resolver.
  `sharp` y `undici` salen los dos de la misma `miniflare`, así que subir **wrangler a 4.132.0**
  cierra ambas. Detalle que evitó trabajo de más: el `undici` que arrastra jsdom (7.29.0) ya
  estaba fuera del rango vulnerable — el vulnerable era solo el de miniflare.
  Verificado que la cadena de herramientas sigue entera: 112 unitarias en verde y
  `wrangler deploy --dry-run` leyendo los 29 archivos de `dist/` con el binding `ASSETS`
  correcto, que es el riesgo real de subir la herramienta de despliegue.
  **Superado al fusionar `main`**: allí estos avisos ya se habían cerrado por su cuenta y llegaron
  otros nuevos, así que el lockfile que queda es el de `main` (`wrangler ^4.147.0`, `undici`
  7.29.1, `fast-uri` 3.1.8, `brace-expansion` 5.0.12), descrito en *Corregido*.
- **El escaneo de imagen sigue limpio**: Trivy sobre `nginx:1.30-alpine` (alpine 3.24.1) no
  reporta ninguna vulnerabilidad, ni siquiera de las que el gate ignora por no tener arreglo.
  Comprobado a mano, no supuesto.
- **El DAST tenía un punto ciego con las páginas legales, y estaba MEDIDO, no supuesto.** El
  primer escaneo con los ocho documentos alcanzó las cuatro versiones castellanas y **ninguna de
  las cuatro inglesas**: el spider de ZAP no ejecuta JavaScript, y las URL inglesas viven en
  `data-href-en` hasta que `setLang()` las convierte en `href`. Es la misma clase de ceguera que
  este archivo ya había corregido para `/404.html` —«el spider solo sigue enlaces»— así que se
  arregla igual, con un objetivo más. Bastó **uno y no cuatro**: entrando por `/privacy.html`, sus
  enlaces estáticos ya son los ingleses (ADR-0008) y el spider llega a las otras tres desde ahí.
  Verificado: el objetivo inglés alcanza las ocho páginas.
  Dar las inglesas por buenas «porque son iguales que las castellanas» era exactamente la
  suposición que `tests/dast.mjs` se negó a hacer con el 404.
- **Aceptada la regla 10027 de ZAP** («Suspicious Comments»), que apareció con ADR-0007: al
  servirse el JS como archivo propio, ZAP lee sus comentarios —dentro del HTML no los miraba— y
  salta con la palabra castellana **«todo»**, porque su lista de marcadores incluye el inglés
  `TODO` y compara sin distinguir mayúsculas. La frase que lo dispara es «Todo el JavaScript de
  index.html…».
  No se arregla reescribiendo: «todo» es una de las palabras más comunes del idioma y volvería en
  el siguiente comentario. Y el sitio publica sus comentarios **a propósito** —sin minificado ni
  build, ADR-0003 y ADR-0007—, así que la premisa de la regla choca con una decisión de
  arquitectura.
  **La ceguera la cubre U11.9**, que es más afilada que la regla: exige `TODO` en mayúsculas
  seguido de `:` o `>` —la forma que este repositorio usa para una decisión pendiente— y busca
  **secretos literales** (una clave seguida de una asignación a un valor no trivial, o un prefijo
  de credencial reconocible) en vez de palabras sueltas.
  Su primera versión buscaba palabras y **repitió el error que venía a corregir**: «token» casó
  con los *design tokens* de `legal.css`. Queda escrito junto a la lista, porque el fallo es más
  instructivo que la regla.
- **El gate de cabeceras comprueba tres tipos de ruta más**: `/privacidad.html`,
  `/assets/sitio.js` y `/assets/legal.css`. Es un hueco que abrieron ADR-0007 y ADR-0008: ese job
  existe porque `add_header` no se hereda (ADR-0002) y enumera **un tipo de ruta por cada
  `location` de nginx.conf**, y los dos `location =` nuevos —los que evitan que el JS y el CSS
  hereden el `immutable` de `/assets/`— son justo donde se puede caer el `include` del snippet sin
  que nada más falle. U12.5 comprueba que esté escrito; esto comprueba que llegue a la respuesta.
  Verificado sobre el contenedor: las siete rutas salen con las cinco cabeceras.
- **La CSP ya no lleva `'unsafe-inline'` en `script-src`** (**ADR-0007**). Es la mitad de la
  deuda **T4** que ADR-0003 dejó registrada, y se paga porque el JS salió de `index.html` a
  `assets/sitio.js`: con el marcado sin JavaScript, la directiva puede cerrarse a `'self'` y la
  CSP vuelve a hacer aquello para lo que existe — un `<script>` inyectado en el marcado no se
  ejecuta. El cambio va en los **dos** caminos a producción, `security-headers.conf` y
  `cloudflare/_headers`, y U12.2 falla si se separan.
  **`style-src 'unsafe-inline'` se queda**: el CSS sigue dentro de `index.html` por ADR-0003.
  T4 no desaparece del threat model, reduce alcance a la mitad. El aviso 10055 de ZAP sigue en
  IGNORE por eso mismo, y por una limitación del formato de `.zap/rules.tsv`, que no distingue
  directivas: aceptar el de estilos y vigilar el de scripts en la misma regla no se puede
  expresar. La ceguera la cubren U11.8 y U12.2, que fallan antes de que ZAP corra.
  **El `<script type="application/ld+json">` no estorbaba**: es un bloque de datos, el parser no
  lo prepara como script y la CSP no lo evalúa. E5.1 lo confirma contra un navegador real.
- **Actualizado el `package-lock.json` con `npm audit fix`** (sin cambios incompatibles). El gate
  SCA estaba en rojo en todos los PR por avisos publicados después del último verde en `main`
  (2026-10-04): **1 crítica y 8 altas**, todas en dependencias de desarrollo (`cross-spawn`,
  `fast-uri`, `qs`, `undici`, `source-map-js`, `ws` 7 vía Lighthouse…). Quedan **4 moderadas**
  (`minimatch`/`glob` que exige Stryker 9), por debajo del `--audit-level=high` del gate: su único
  arreglo es bajar Stryker a 6.x, incompatible. Unitarias en verde y Stryker arranca (dry run).
- **Dependabot deja de intentar actualizar `minimatch` y `glob`** (`.github/dependabot.yml`, el
  primero del repositorio). Sus PRs de seguridad fallaban en cada ejecución con *conflicting
  dependencies*: los dos llegan solo por Stryker, que fija `minimatch ~10.2.4`, y no hay versión
  corregida dentro de ese rango. **Los avisos no se ocultan**: el gate SCA sigue ejecutando
  `npm audit --audit-level=high` y se pone en rojo si cualquiera de los dos sube a alto. El
  archivo lleva `open-pull-requests-limit: 0` para no activar de paso las actualizaciones de
  versión programadas, que el repositorio no usaba. Hay que retirar las dos reglas cuando Stryker
  acepte un `minimatch` corregido.
- **Forzada una versión parcheada de `qs`** (GHSA-q8mj-m7cp-5q26, DoS moderado). Dependabot lo
  avisó y `npm audit fix` **no pudo arreglarlo**: `typed-rest-client` —que llega por
  `@stryker-mutator/core`— declara `qs` con una **versión exacta**, `6.15.1`, así que npm no
  tenía margen para subir. Se resuelve con un `overrides` a `^6.15.2`; el árbol queda en 6.15.3 y
  `npm audit` en **0 vulnerabilidades**. Verificado que Stryker sigue arrancando (dry run en verde).
  El gate SCA **no estaba fallando y no era un fallo suyo**: corre con `--audit-level=high` a
  propósito, y esto era moderado y de desarrollo. Pero era arreglable, así que se arregla.
- **Sincronizada la versión del `package-lock.json`**, que se quedó en `0.4.0` al cortar la
  v0.5.0. Sin efecto funcional, pero es la clase de desajuste que luego hace dudar de qué se
  instaló.

- **Solicitada la precarga de HSTS para `higerotech.com`.** El chequeo oficial de
  hstspreload.org devolvió **cero errores y cero avisos**, y tras el envío el dominio figura como
  `pending`, con `force-https` e `include_subdomains`. Entrar no es inmediato: hay que esperar a
  que Chromium incorpore la lista y a que cada navegador publique una versión con ella.
- **Auditados los subdominios antes de enviar**, porque `includeSubDomains` los alcanza a todos.
  `www`, `web` y `demo` responden 200; **`media`, `encuesta` y `bots` devuelven 502** — pero **no
  por HTTPS**: el TLS termina correctamente en 0,15 s con el certificado comodín, y Cloudflare se
  rinde a los ~21 s porque el origen no contesta. Son túneles de **otros servicios ajenos a este
  repositorio**; lo único que había que establecer era si la precarga empeoraba su situación, y
  no lo hace: su `http://` ya redirigía a `https://` antes del envío.
- **Corregida una advertencia propia que la medición no sostuvo.** Este repositorio venía
  repitiendo que la precarga «rompería los subdominios que no sirven HTTPS». Medido, ese riesgo
  no existía: Cloudflare termina TLS para todo el comodín, así que cada subdominio tiene HTTPS
  aunque su origen esté muerto, y el `http://` ya devolvía 301 en toda la zona. Los tres rotos lo
  están igual antes y después.
  Lo que la precarga **sí** cierra es otra puerta —volver a servir algún subdominio por HTTP
  plano—, y la redirección 301 de la zona ya la tenía prácticamente cerrada. El precio real es
  ese, y es distinto del que se venía anunciando. La irreversibilidad sigue siendo cierta: salir
  tarda meses en llegar a los navegadores.

### Pendiente de decisión humana
- **Cerrar el Gate 3.** Los cinco checkboxes están cumplidos y con evidencia ejecutable desde el
  2026-07-31. Se mantiene abierto por decisión del owner, no por falta de trabajo.
- **Segundo objetivo del DAST.** El escaneo apunta a `/404.html`, que en el contenedor devuelve
  404 y en el Worker responde **307 hacia `/404`**. Mientras el DAST mida el contenedor no
  cambia nada; el día que se mida el camino canónico hay que elegir entre seguir la redirección
  o cambiar el objetivo.
- **Reetiquetar E3.6 y E9.2 como específicas del contenedor.** Comprueban que no se filtre
  `nginx/x.y`; contra el Worker eso es trivialmente cierto porque no hay nginx. Dejarlas como
  están sería meter a propósito el patrón que este repositorio lleva semanas desmontando: una
  comprobación que no puede fallar.
- Arreglar `gitgraph_from_log.py` (vive en el skill de AI-DLC) y regenerar después
  `docs/03-implementation/repo-history.md`, cuyo grafo se quedó en `a0b767b`. Se intentó
  regenerarlo y la salida no es publicable: el `gitGraph` incluye solo la rama de la primera PR
  y omite las tres siguientes, la bitácora duplica commits no mergeados porque recorre refs
  remotas además de `main`, y los autores de los merges salen con mojibake. Publicar eso sería
  cambiar un documento desactualizado por uno incorrecto.

## [0.5.0] - 2026-07-31

**El release del cutover.** La landing deja de depender de una máquina doméstica: el apex y `www`
se sirven desde un **Worker de Cloudflare** desplegado por CI, y el contenedor nginx queda como
contingencia — probada en cada PR, no declarada. De paso se completó la pirámide de pruebas
(rendimiento, DAST, mutación y la matriz OWASP) y `main` pasó a estar protegido de verdad.

El hilo que recorre casi todo lo de abajo es el mismo: **comprobaciones que pasaban sin medir
nada.** Un healthcheck que nunca llegó a verde, una cobertura del 100 % del conjunto vacío, un
gate SCA en verde «por ausencia de dependencias», un DAST que nunca pedía la página 404, una
verificación de despliegue apuntando a una URL que no existía y otra apuntando a una pantalla de
login. Cada una se documentó en vez de arreglarse en silencio, porque el patrón importa más que
el caso.

### Añadido
- **Cutover completado**: el apex y `www` sirven desde el Worker, `demo.` y `web.` siguen en el
  túnel como contingencia. Los dos hallazgos del paso 3 quedan cerrados —`www` resuelve y el
  beacon ya no se inyecta— y el suite contra el apex pasa de 54/58 a **58/58**. `www` se comprobó
  forzando la IP de Cloudflare y pasa las seis comprobaciones.
- **La verificación del despliegue mide el hostname canónico, no `*.workers.dev`.** El primer
  despliegue tras enganchar los dominios falló con **48 de 58 pruebas caídas** y un
  `element(s) not found` que no decía nada: `workers.dev` había quedado **detrás de Cloudflare
  Access** y devolvía un 302 a una pantalla de login, que es lo que el suite estaba midiendo.
  Que la URL de preview quede protegida está bien; verificar contra ella no. Y había una razón de
  fondo: `workers.dev` no pertenece a la zona, así que nunca podría haber visto lo que el borde
  añade — el hueco del hallazgo anterior.
- **Comprobación 7 de `verificar:zona`: lo publicado es el artefacto de este build.** Compara
  **byte a byte** el HTML servido contra `dist/index.html`, y repone —más fuerte— la garantía que
  daba derivar la URL de la salida de `wrangler deploy`: aquella probaba que *una URL responde*,
  esta prueba que **el contenido es el de este build**. Es la que faltaba el 2026-07-30, cuando
  todo estaba en verde sobre una versión de dos semanas antes.
  Byte a byte **y no por `ETag`**, porque el que devuelve Cloudflare no es el hash del contenido;
  **con reintentos**, porque el borde tarda unos segundos en servir lo nuevo y reintentar una
  lectura no enmascara nada; y **si `dist/` no existe lo dice en voz alta** en vez de saltarse la
  comprobación en silencio.
- **Registrada la caché negativa de DNS** como detalle operativo: tras enganchar `www`, el
  resolver local siguió devolviendo NXDOMAIN media hora —el SOA declara 1800 s— y limpiar la
  caché del cliente no toca la del router ni la del ISP. Confundirlo con un fallo de
  configuración lleva a deshacer algo que estaba bien; se distingue en diez segundos preguntando
  a un resolver público por DoH o forzando la IP con `curl --resolve`.
- **`npm run verificar:zona`** — la comprobación que faltaba, y que existe por lo que destapó el
  paso 3: el suite corría contra `localhost`, el contenedor y `workers.dev`, y **el borde de la
  zona no interviene en ninguno de los tres**. Para cada hostname canónico comprueba que lo sirve
  el Worker (por la redirección de `/index.html`, porque proxiados los dos ni la IP ni `Server`
  los distinguen), las ocho cabeceras **con su valor exacto** leídas de `cloudflare/_headers` en
  vez de copiadas, el HSTS, el 404 real, que **el HTML sea el mismo pidiéndolo con dos `Accept`
  distintos**, y que nada que el navegador vaya a *descargar* venga de fuera.
  La penúltima es la clave: Cloudflare **inyecta solo a peticiones de navegador**, así que pedir
  la página dos veces y comparar tamaños caza cualquier reescritura del borde **sin depender de
  saber qué inyecta**. Hoy el script **falla**, y falla por los dos motivos correctos.
- El paso 4 del `curl -sI` de verificación del `README` y de `deployment.md` pasa a ser este
  script. El `curl` no podía ver una inyección del borde ni teniéndola delante: recibe el HTML
  byte a byte idéntico al desplegado y da verde mientras el visitante recibe otra cosa. Es el
  mismo modo de fallo que esas dos secciones ya describían, una capa más abajo.
- **Pasos 2 y 3 del cutover**: el apex ya sirve desde el Worker —**200 donde antes daba 530**— con
  las cinco cabeceras, COOP/COEP/CORP y HSTS correctos. Que lo sirva el Worker y no el túnel se
  confirmó con **el discriminador que salió del paso 1** (la redirección de `/index.html`): una
  diferencia que se documentó como curiosidad y acabó siendo la herramienta de diagnóstico.
- **El suite contra el apex dio 54 de 58, y los cuatro fallos destaparon algo real**: Cloudflare
  inyecta el beacon de **Web Analytics** (`static.cloudflareinsights.com`) en el HTML de **todos**
  los hostnames de la zona —también en los que van por el túnel a nginx— y **la CSP lo bloquea**.
  La analítica nunca funcionó y, a la vez, ningún dato de visitante llegó a salir. Choca con
  ADR-0004, que autoaloja las fuentes justo para no filtrar la IP de los visitantes. Solo se
  inyecta a peticiones **de navegador**: con `curl` normal el HTML es byte a byte idéntico al
  desplegado (84 034), con `Accept: text/html` son 84 393. Por eso no lo había visto nadie.
- **Registrado que `www.higerotech.com` dejó de resolver** (NXDOMAIN en dos resolvers
  independientes) en la ventana en que se engancharon los dominios propios. Respondía 200 esta
  misma madrugada. El daño es acotado —`canonical`, `hreflang`, `og:url`, `sitemap` y `robots`
  apuntan al apex, que funciona— pero rompe enlaces externos y las instrucciones de verificación
  del `README`.
- **Registrado que el suite nunca se había ejecutado contra un hostname de la zona** —siempre
  `localhost`, el contenedor o `workers.dev`—. Todo lo que el borde añade era invisible para los
  diez gates: la misma familia que la deriva de dos semanas.
- **Paso 1 del cutover completado**: la landing está desplegada en un Worker
  (`higerotech-landing.jeremialcala.workers.dev`) con las **58 E2E en verde contra el sitio real**
  desde el propio workflow, más comprobación aparte de las cinco cabeceras, la tríada
  COOP/COEP/CORP, el 404 real y —esto se miró expresamente— que **las propias redirecciones
  también salen con las cabeceras**: una redirección sin CSP sería un hueco pequeño y fácil de no
  ver. **Sin tocar un solo registro DNS**: producción siguió sirviéndose por el túnel durante
  toda la operación.
- **Documentada la fricción de puesta en marcha**, porque ninguno de los tres fallos era obvio:
  `DESPLIEGUE_WORKER` creado como *secreto* en vez de *variable* —`vars.` no lee secretos, así
  que el job **se saltaba en silencio**, el modo de fallo más caro—; y un token que
  **autenticaba pero no autorizaba**, con `wrangler whoami` funcionando perfectamente sin tener
  `Workers Scripts: Edit`. Que la autenticación funcione no dice nada sobre si podrá desplegar, y
  el error que sale —`Authentication error [code: 10000]`— suena a credencial inválida cuando es
  un permiso ausente. El log además sugiere `User → Memberships → Read`, que no es la causa y
  solo amplía el token.
- **Registrada una diferencia de comportamiento entre los dos caminos**: el Worker responde
  `307 → /` a `/index.html` y `307 → /404` a `/404.html`, mientras nginx da 200 y **404**
  respectivamente —esta última porque la página está declarada como *interna*, un idiom del
  servidor—. Ninguna prueba lo detectó, y con razón: Playwright sigue redirecciones y ambas rutas
  acaban en el mismo contenido. Pero el DAST apunta a `/404.html` como segundo objetivo, así que
  hay que decidir antes de moverlo al Worker.
- **Plan de despliegue en Cloudflare Workers** ([ADR-0006](docs/00-project/adr/0006-servir-desde-cloudflare-workers.md)
  y `docs/05-deployment/plan-cloudflare-workers.md`), con todas las piezas del repositorio ya
  preparadas e **inertes** hasta que se active el interruptor `DESPLIEGUE_WORKER`. El apex y
  `www` pasarían a servirse desde el borde; `demo.` y `web.` siguen por el túnel contra el
  contenedor, que **se conserva como contingencia** y se mantiene verificado gratis porque las 58
  E2E y el DAST ya corren contra él en cada PR. Enrutar el apex desbloquea de una vez el
  canonical, el `sitemap`, el `og:url` y el `preload` de HSTS.
- **Corregida la premisa de la petición inicial**, que era apuntar el túnel al Worker. No es lo
  que se hace: un túnel existe para exponer un origen *privado*, y si el contenido vive en un
  Worker ya está en el borde. Enrutarlo por el túnel sería Cloudflare → LAN → Cloudflare, más
  latencia y seguir dependiendo del host que el cambio busca eliminar. Lo que se apunta al Worker
  es el **hostname**. Queda escrito en el ADR para que la pregunta no se repita.
- **U12: guarda de deriva entre los dos caminos a producción.** El plan crea dos definiciones de
  las mismas cabeceras —`security-headers.conf` y `cloudflare/_headers`— sin build que las
  sincronice, que es la misma deriva que ya obligó a escribir U2.5 para el `@font-face` y con más
  motivo, porque son cabeceras de seguridad. U12.1 y U12.2 comparan nombres y valores; U12.3
  comprueba que la lista de publicables y los `COPY` del Dockerfile coincidan. Verificado que
  detecta: cambiar `DENY` por `SAMEORIGIN` en uno de los dos pone el suite en rojo con el diff.
- **Validado el gate DAST antes de darlo por bueno**, y aparecieron dos cosas. Primera: se midió
  qué recorre el escaneo de verdad —desde el log de nginx, no desde el informe de ZAP, que solo
  dice dónde se levantó cada alerta—. Son **8 URLs y 14 peticiones**, así que el spider funciona;
  pero **nunca pedía la página 404**, porque solo sigue enlaces y a `/404.html` no apunta ninguno:
  la sirve nginx ante una ruta inexistente. Punto ciego real sobre una página que los visitantes
  sí ven, corregido escaneando **dos objetivos**. Segunda: la afirmación «un baseline pasivo basta
  aquí» pasa de suposición a hecho medido — se ejecutó `zap-full-scan.py`, que **ataca** (SQLi,
  inyección de comandos, SSTI, path traversal, XSS, XXE): **140 reglas, más del doble que las 64
  del baseline, y ni un hallazgo nuevo**. Queda como comando bajo demanda
  (`npm run dast -- --activo`) y no como gate, porque en un sitio sin formularios ni API gastaría
  minutos por PR para confirmar lo mismo. **El disparador para volver a él está automatizado:**
  la premisa «no hay superficie de entrada» la vigila U11.1, así que el día que aparezca un
  formulario esa prueba se pone roja y avisa de que toca cambiar de escaneo.
- **Matriz de verificación OWASP Top 10**, con la trazabilidad categoría → prueba en
  `.ai-dlc/owasp-mapping.md`. Antes el mapeo describía controles sin decir quién los comprobaba:
  tres categorías no tenían ninguna prueba y dos descansaban en una premisa que nadie vigilaba.
  Ahora **nueve de diez** tienen verificación automatizada; la única sin ella es **A09**, y no
  por descuido — es la brecha abierta del Gate 5, no hay observabilidad que verificar.
- **14 pruebas nuevas** para cerrar esos huecos: 7 unitarias (**U11**) y 7 E2E (**E9**). Cubren
  la **premisa** de A01/A07 —sin formularios, sin entradas, sin cookies—, un payload real en
  `?lang` que el threat model daba por verificado en T12 y no lo estaba, las **directivas
  concretas** de la CSP —E5 comprobaba que la política se aplicara, no que conservara
  `frame-ancestors`, `object-src`, `base-uri` y `form-action`—, la versión de nginx y las cinco
  cabeceras **en una respuesta 404**, que es otro `location` y justo donde la herencia rota de
  `add_header` se cuela, la tríada COOP/COEP/CORP, el endurecimiento declarado en el compose, la
  pila de fuentes que nunca cae a serif, y el comportamiento ante un método y una ruta anómalos.
- **Pruebas de las categorías «No aplica».** A01 y A07 lo están porque no hay autenticación ni
  entradas de usuario, pero eso es una **premisa, no un control**. Este repositorio ya vio
  caducar una: el gate SCA estuvo en ✅ «por ausencia de dependencias» hasta que entró `jsdom`, y
  el ✅ no se movió solo. U11.1 y U11.2 hacen que la premisa falle en voz alta el día que aparezca
  un formulario, en vez de dejar que la etiqueta envejezca en silencio.
- **Mutation testing con Stryker: 92,36 %**, umbral propio en **90**, ejecución **semanal** en su
  propio workflow. Cierra el último checkbox del Gate 3. Con 100 % de cobertura de líneas y
  funciones, **encontró cinco huecos reales** donde las pruebas no habrían detectado el fallo:
  `Escape` robaba el foco con el menú cerrado —`aria-expanded` ya era `'false'`, así que la
  aserción existente no notaba nada—; cualquier tecla cerraba el menú; el handler de breakpoint
  cerraba también al salir de escritorio; y `idiomaInicial` podía devolver un idioma inválido sin
  que se notara, **porque `setLang` valida otra vez y el DOM acababa igual**. Cerrados con U7.5
  ampliada, U7.8, U7.9 y U4.8: el score subió de 88,19 % a 92,36 %. Son 54 unitarias.
- **DAST con ZAP baseline, gateado en el CI** (`npm run dast`): 0 fallos, 0 avisos nuevos, 64
  reglas en verde y 3 hallazgos aceptados con su motivo en `.zap/rules.tsv`. Cierra el último
  nivel de la pirámide del Gate 3 **y** el gate canónico `DAST` del Gate 4, que pasa de 5 a
  **6 de 7** — solo queda `license`. Se usa la imagen oficial por **Docker y no la acción de
  GitHub**, para que el comando sea el mismo en local y en CI: un gate que solo corre en el
  runner se depura a ciegas. Ventaja secundaria: no añade dependencias npm, así que el gate SCA
  no se entera; el mismo criterio que descartó `@lhci/cli`.
- **Verificado que el gate DAST puede ponerse en rojo**, y el primer intento enseñó algo. Quitar
  `X-Frame-Options` **no** produjo hallazgo: ZAP acepta `frame-ancestors 'none'` de la CSP como
  equivalente, así que el sitio seguía protegido y el gate tenía razón. Con
  `X-Content-Type-Options`, que no tiene sustituto, salta `WARN-NEW: 1` y sale con código 2.
  Comprobarlo con un solo caso habría dado la conclusión contraria y falsa.
- **Presupuesto de rendimiento con Lighthouse, gateado en el CI** (`npm run perf`). Comprueba las
  dos métricas que el charter declara: **LCP 1 933 ms** de mediana contra un objetivo de 2 500 en
  **3G lento**, y **104 KB** contra 350. Tres decisiones de medición que cambian el resultado y
  quedan escritas en `docs/04-testing/rendimiento.md`:
  **(1)** throttling **real** y no simulado — el simulado daba **5 260 ms** donde el navegador
  mide 1 608, una diferencia de 3,6 s que estuvo a punto de registrarse como «presupuesto
  incumplido»; **(2)** 3G lento **de verdad** (400 kbps / 400 ms) y no el preset móvil por
  defecto, que es Slow 4G y verifica una condición distinta de la declarada; **(3)** **mediana de
  tres ejecuciones**, porque cuatro medidas de la misma página dieron 2 404 / 2 673 / 2 491 /
  2 478 ms, un rango de 270 ms que cruza la línea del presupuesto.
- **Landmarks y skip link.** La página no tenía `<main>`, ni `<header>`, ni forma de saltarse la
  navegación con el teclado. Ejecutando axe **sin el filtro de etiquetas** aparecían **70
  incidencias**: 69 de `region` —contenido fuera de todo landmark— y `landmark-one-main`. Para
  quien usa lector de pantalla eso es no poder saltar al contenido ni moverse por regiones.
  Añadidos los tres; axe pasa a **cero violaciones con todas las reglas activas**.
- **8 pruebas de accesibilidad que axe no cubre** (grupo E8): skip link operativo (2.4.1),
  indicador de foco visible (2.4.7), sin trampa de foco en el menú móvil (2.1.2), reflow a 320px
  (1.4.10), zoom al 200 % (1.4.4), `prefers-reduced-motion` (2.3.3) y **el contraste de los 13
  nodos del hero que axe devolvía como «incompleto»** —ni aprobado ni suspenso— por no poder
  determinar el fondo tras un pseudo-elemento. Todos cumplen: se resuelve el fondo efectivo por
  la cadena de ancestros y, en el texto recortado sobre degradado, se miden **ambos extremos**
  (`--teal` 10,67 y `--sage` 8,76 sobre un mínimo de 3:1). Son 51 pruebas E2E.
- **43 pruebas E2E y de accesibilidad** con Playwright y axe-core (`npm run e2e`, ~15 s),
  **contra el contenedor** y no contra un servidor de ficheros: es lo que permite comprobar lo
  que jsdom no puede ver. Cubren el breakpoint **real** de 980/981px, la página **sin
  JavaScript** —la prueba que ADR-0005 se propuso a sí mismo y nunca se escribió—, que la CSP
  **bloquee** de verdad, el 404 de nginx, las cinco cabeceras en cuatro rutas, cero peticiones a
  terceros y axe-core en español, inglés, menú móvil abierto y página 404. Job obligatorio en el
  CI. Diseño en `docs/04-testing/e2e-tests.md`.
- **El botón de WhatsApp se publica**: `CONTACT.whatsapp = '13235543854'`. Cierra la dependencia
  **D2** y deja **RF05** verificado en sus dos ramas. Requiere **redesplegar**: el contenedor en
  producción sirve la versión sin botón.

### Cambiado
- **Barrido de coherencia documental tras el cutover.** Once documentos seguían describiendo un
  sistema que ya no es el que hay. Lo corregido, por orden de gravedad:
  - **`SECURITY.md` afirmaba «cero dependencias de gestores de paquetes: sin `npm`, sin
    lockfiles»**, y eso hacía semanas que era falso. Sigue siendo cierto de **lo que se publica**
    —`index.html` es autocontenido— pero no del repositorio, que tiene Playwright, jsdom, Stryker,
    Lighthouse y `wrangler`. Ninguna llega al visitante, pero forman parte de la superficie de la
    cadena de suministro, que es justo lo que un documento de seguridad no puede tener mal.
  - **ADR-0006 pasa a `accepted`**, y con ello se registra la amenaza que dejaba pendiente:
    **T18**, el token de despliegue del CI (score 4,8). El alcance de **T9** queda acotado — desde
    el cutover ese tramo en HTTP plano **solo existe en el camino de contingencia**.
  - **`architecture.md`** describía el contenedor tras el túnel como si fuera producción. No se
    sustituye el diagrama, y la razón importa: el contenedor **no es un camino muerto**, el suite
    y el DAST siguen corriéndose contra él en cada PR. Lo que se añade es qué describe hoy.
  - **El apex «no resuelve, responde 530»** seguía escrito en cuatro sitios —`deployment.md`, el
    PRD, el gate 4 y el mapeo OWASP— y con él la idea de que al `preload` de HSTS le faltaba un
    requisito. **Los cuatro se cumplen**; lo que queda es una decisión, no un arreglo.
  - **`e2e-tests.md`** daba por pendientes Lighthouse, DAST y mutación, los tres hechos.
  - **El `README`** ofrecía como «pendiente» confirmar el dominio, el número de WhatsApp y
    diagnosticar el contenedor `unhealthy` — cerrados hace días. Y contaba 61 unitarias donde hay
    **64**.
- **Registrado en `dast.md` un pendiente que no se ve solo**: el escaneo apunta a `/404.html`, que
  en el contenedor devuelve 404 y en el Worker responde **307 hacia `/404`**. Mientras el DAST
  mida el contenedor no cambia nada; queda escrito para que no se descubra tarde.

### Corregido
- **El workflow de despliegue verificaba contra una URL configurada a mano.** Leía
  `vars.URL_PUBLICA`, que ni siquiera existía: con el interruptor activado habría desplegado y
  después verificado contra `http://localhost`. Y aunque existiera, una variable puede decir una
  cosa mientras el despliegue fue a otra — la verificación daría verde sobre algo que no es lo
  recién publicado, que es el patrón que este repositorio lleva semanas desmontando. Ahora la URL
  se **deriva de la salida de `wrangler deploy`** y el job falla si no puede extraerla, en vez de
  verificar a ciegas. Añadido `workers_dev: true` para que esa URL exista siempre, que es lo que
  hace comprobable el paso 1 del cutover antes de tocar ningún DNS. Y `WRANGLER_SEND_METRICS=false`:
  el mismo criterio que llevó a autoalojar las fuentes para no filtrar IPs (ADR-0004).
- **Una medición mía que estuvo a punto de registrarse como hallazgo grave.** Al contar qué pedía
  ZAP, el log de nginx decía «4 peticiones, todas a `/`» — parecía que el escaneo no recorría
  nada. Era falso: `nginx.conf` tiene `access_log off` en assets, `robots.txt` y `sitemap.xml`,
  así que el propio log escondía el tráfico. Repetido contra un contenedor de un solo uso con
  registro completo, salieron las 8 URLs reales. La herramienta de medida formaba parte del
  sistema medido.
- **Dos afirmaciones caducas en el A03 del mapeo OWASP.** Decía «sin gestor de paquetes: cero
  dependencias de npm/pip, por tanto cero riesgo de dependencia transitiva» —falso desde que
  entraron las herramientas de prueba— y que `gitleaks-action` y `semgrep-action` seguían
  anclados por tag, cuando pasaron a SHA. Corregidas ambas: hoy hay dependencias **de
  desarrollo**, ninguna viaja en la imagen, y el riesgo pasó de inexistente a acotado al CI y
  vigilado por el gate SCA.
- **La razón por la que se saltaba el mutation testing había caducado, y el bloqueo técnico que
  se le suponía era falso.** Se había descartado con «lo primero era que existiera algo que
  mutar» —cierto entonces, obsoleto desde que hubo suite— y con la idea de que Stryker no puede
  mutar JavaScript incrustado en HTML. **Sí puede**: trae un `html-parser` que extrae los
  `<script>`, y uno sin `type` ni `src` se trata como JS. Lo que sí costó fueron tres obstáculos
  reales, cada uno con una causa distinta y ninguno deducible del mensaje de error: `node --test`
  emite `spec` y no TAP en Node 24; el script corre **dentro de jsdom**, otro *realm*, donde
  `globalThis` es la ventana y `process` no existe, así que ningún mutante se activaba y la
  cobertura no volvía a Node; y `node --test` usa **un proceso hijo por archivo**. Resueltos con
  `--test-reporter=tap`, un puente de realms en el arnés y `--experimental-test-isolation=none`.
  Los tres primeros intentos daban 0,00 %, que no era un score sino un artefacto.
- **Todas las acciones del CI pasan a runtime node24.** El job de secretos avisaba de que
  `actions/checkout@v4` y `gitleaks/gitleaks-action@v2` apuntan a Node 20 y se estaban forzando
  sobre Node 24. No es cosmético: GitHub **retira Node 20 de los runners el 2026-09-16** y a
  partir de ahí esas acciones dejan de funcionar. Actualizadas `checkout` v4→v6, `setup-node`
  v4→v6, `upload-artifact` v4→v7, `download-artifact` v4→v7 y `gitleaks-action` v2→v3.
  Dos comprobaciones que evitaron elegir mal: **`upload-artifact@v5` sigue siendo node20** pese
  a que sus notas de release dicen «supports Node v24.x», y `download-artifact` no llega a
  node24 hasta **v7** —v5 y v6 siguen en node20—, así que un salto «conservador» a v5 no habría
  resuelto nada. El criterio no fue coger la más nueva sino **la major más antigua que ya fuera
  node24 y llevara meses en circulación**: `checkout@v7` y `setup-node@v7` tenían 11 y 17 días.
  `gitleaks-action` v3 es una migración pura de runtime, sin cambios de entradas ni
  comportamiento; `semgrep-action` es de tipo docker y no le afectaba.
  Verificado además que **`GITLEAKS_LICENSE` sigue siendo necesaria**: depende de que el
  propietario sea una organización, no de que el repositorio sea público.
- **Un round trip de más en la cadena crítica: −645 ms de LCP.** En todas las mediciones
  **FCP == LCP**, o sea que la página no pintaba nada hasta tener el CSS, y
  `assets/fonts/fonts.css` —2 KB— era una petición externa render-blocking: con 400 ms de RTT,
  esos 2 KB costaban un viaje completo. Inlinadas sus reglas `@font-face` en `index.html`, que
  es además lo que ADR-0003 prescribe. LCP baja de 2 404/2 673/2 491 a **1 932/1 898/1 765 ms** y
  la puntuación de rendimiento de 94 a 98. Sin esto no había gate posible: con la mediana en
  ~2 510 contra un presupuesto de 2 500, cualquier umbral o bloqueaba merges legítimos o no medía
  nada. Coste declarado: `404.html` sigue enlazando el archivo, así que las reglas viven en dos
  sitios sin build que las sincronice — convertido en error detectable con la unitaria **U2.5**—,
  y esos 2 KB pasan de `immutable` a viajar con cada HTML.
- **`@lhci/cli` habría puesto el gate SCA en rojo.** El envoltorio de Lighthouse para CI arrastra
  **323 paquetes** y **7 vulnerabilidades `high`** (`chrome-launcher → rimraf → glob → minimatch
  → brace-expansion`, más `tmp`) que `npm overrides` no alcanza, porque lhci las fija: npm solo
  ofrece bajar a `@lhci/cli@0.6.1`. Se usa **`lighthouse` a secas**: 115 paquetes y **cero
  vulnerabilidades**. Relajar el gate para acomodar la herramienta habría sido peor que el
  problema que resuelve.
- **El gate de axe miraba por una rendija doble.** Filtraba por etiquetas WCAG y solo fallaba
  ante `serious`/`critical`, y esas dos restricciones juntas escondían las 70 incidencias de
  arriba. Ahora incluye las reglas de buenas prácticas y falla también ante `moderate`; solo se
  informan los `minor`, porque un gate que salta por un aviso menor acaba ignorado.
- **El medidor de cobertura dejó de registrar nada en Windows.** El archivo pasó a tener saltos
  CRLF tras una edición, y el parser de HTML los normaliza a LF antes de compilar el script: el
  fuente medido resultaba **108 caracteres más largo** —uno por línea— que el que V8 registró,
  ningún rango casaba y el informe salía vacío con «no se registró cobertura». Normalizado a LF
  dentro del medidor. `.gitattributes` ya guardaba LF en el repositorio, así que el CI nunca se
  vio afectado; el fallo era solo local, que es donde peor se diagnostica.
- **El atributo `hidden` no ocultaba nada, y las E2E lo encontraron en su primera ejecución.**
  La hoja de estilos no tenía ninguna regla `[hidden]`, y el `display` que el navegador aplica a
  ese atributo lo pisa cualquier regla de autor que fije `display`: `.btn-secondary` usa
  `inline-flex`. Medido en Chromium: con `el.hidden = true`, `getComputedStyle(el).display`
  seguía siendo `flex` y el elemento medía más de 0 px. Consecuencia: **durante todo el tiempo en
  que `CONTACT.whatsapp` estuvo vacío, el botón «Hablar por WhatsApp» se publicaba** con
  `href="#contacto"`, un enlace que salta a la sección donde ya está — el «CTA muerto» que el
  comentario del código dice querer evitar. Lo que lo hacía invisible: la verificación registrada
  era `wa-cta.hidden === true`, una propiedad del DOM que jsdom confirma sin resolver la cascada,
  así que la unitaria U8.1 pasaba y seguirá pasando: es correcta y es insuficiente. Arreglado con
  `[hidden] { display: none !important; }` y vigilado desde dos sitios, E6.4 con cascada real y
  U2.4 sobre la hoja. Registrado como corrección de **T3** en el threat model.
- **El número llegó como `+13235543854` y la prueba U8.3 lo rechazó.** `wa.me` exige formato
  internacional **solo con dígitos**: `https://wa.me/+1323…` no es la forma documentada, o sea
  exactamente el «enlace muerto» que el comentario del código dice querer evitar. Es el primer
  encuentro de ese test con un número real y su primera captura; se diseñó para esto.
- **Los tests de U8 dejaban de probar la rama vacía justo al configurarse el número.** U8.1
  comprobaba «sin número el botón no se publica» solo *si el fuente estaba vacío*, y U8.2
  sustituía el literal `whatsapp: ''`, que dejó de existir. Un test condicionado al estado del
  fuente deja de probar cuando ese estado cambia, que es cuando más falta hace. Reescritos para
  sustituir el valor **en ambos sentidos** con una expresión regular que casa el literal sea cual
  sea su contenido, más un U8.4 nuevo que verifica el estado real del repositorio. 49 pruebas.
- **La cobertura de líneas sube de 94,7 % a 100 %** (76/76) como efecto secundario: las cuatro
  líneas del enlace de WhatsApp ya no dependían de un fixture con el fuente mutado —que el
  medidor descarta— porque ahora se ejercitan sobre el fuente real.

### Seguridad
- **Acciones de terceros ancladas por SHA.** `gitleaks-action` y `semgrep-action` estaban
  fijadas por tag, y un tag lo puede repuntar su dueño en cualquier momento: estas acciones
  ejecutan código en el CI, así que quien controle el tag ejecuta lo que quiera. Es el mismo
  razonamiento que se aplicó a `trivy-action` cuando estaba en `@master`. La política —oficiales
  por tag de major, terceros por SHA— queda escrita en la cabecera del workflow, y con ella se
  cierra la desviación que `unit-tests.md` registraba como pendiente.
- **`Cross-Origin-Embedder-Policy: require-corp`**, detectado como ausente por el escaneo DAST
  (ZAP 90004). El sitio ya emitía COOP y CORP; faltaba el tercero de la tríada. Es seguro aquí
  **precisamente** porque no se carga nada de otro origen (ADR-0004): esa directiva rompería
  cualquier recurso cross-origin sin CORP, y no hay ninguno. Verificado con las E2E de CSP y
  fuentes.
- **HSTS activo**, emitido por Cloudflare como correspondía, y a **12 meses**:
  `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`. Verificado el
  2026-07-31 con `curl -sI` en `www`, `web` y `demo`, y en varias rutas incluida una que devuelve
  404. Se activó primero con `max-age` de 30 días, que contradecía al propio token `preload` —la
  lista de precarga exige un año—, y se corrigió el mismo día. Cierra el ítem 5 de «Lo que falta»
  del gate 4 y la acción pendiente del A04. Sigue siendo correcto no emitirla desde nginx:
  hacerlo detrás de un terminador TLS que no se controla puede dejar el dominio inaccesible si la
  cadena se rompe.
- **`main` protegido y el pipeline por fin obligatorio.** Al hacerse público el repositorio
  desapareció la limitación del plan Free y se configuró la protección de rama: **pull request
  obligatoria, los siete checks en verde y actualizados respecto a `main`, sin force-push, sin
  borrado y con los administradores incluidos**. Cero aprobaciones requeridas, para no bloquear a
  un mantenedor único. Cierra el riesgo **Alto** que `SECURITY.md` arrastraba desde el principio
  —«los gates de seguridad no bloquean el merge»— y convierte el nodo `Merge bloqueado` del
  diagrama del pipeline, que llevaba meses describiendo una intención, en lo que ocurre de
  verdad. `.githooks/pre-push` se conserva como barrera local redundante.
- **Activadas las tres protecciones que un repositorio público trae gratis**, todas desactivadas
  hasta ahora: *secret scanning*, ***push protection* de secretos** —la más valiosa, porque
  rechaza el push que contiene un secreto en vez de avisar cuando ya está publicado— y
  **Dependabot**, que desde la entrada de `jsdom` tiene 46 paquetes que vigilar.
- Badges de CI y versión pasan a **dinámicos**. La nota del README anticipaba este momento y
  dejaba escritos los reemplazos; comprobado que ambos endpoints responden 200 —«AI-DLC Security
  Gates - passing» y «versión: v0.4.0»— cuando mientras el repositorio fue privado devolvían 404.
  El de pruebas sigue estático: no existe endpoint que cuente pruebas.

## [0.4.0] - 2026-07-30

**Cierre del Gate 2 — Implementación**, y la versión en la que el repositorio dejó de creerse a
sí mismo: al medir el sitio publicado resultó que **producción no servía ninguna de las
correcciones de este repositorio** desde hacía dos semanas. Se diagnosticó, se hizo el cutover y
se añadió la comprobación que faltaba para que no vuelva a pasar inadvertido.

De cero pruebas automatizadas a **48 unitarias con cobertura medida** (100 % de funciones del
script inline). Por el camino aparecieron dos casos del mismo patrón —una señal en verde que no
medía nada— que conviene recordar juntos: el healthcheck que **nunca** había dado verde y llevaba
dos semanas en rojo sin lector, y la cobertura incorporada de Node que informaba 100 % midiendo
solo el arnés.

> ⚠️ **Requiere acción al desplegar.** `docker-compose.yml` publica ahora en el **puerto 80** del
> host y no en 8080, porque el ingress del túnel de Cloudflare apunta ahí. Un `docker compose up`
> con la configuración anterior deja el sitio público sin servir. Ver `README.md` §Despliegue.

### Añadido
- **Gate 2 — Implementación: cerrado el 2026-07-30** por decisión del owner, con los cinco
  ítems cumplidos y evidencia ejecutable de cada uno. Se deja escrito el recorrido en vez de
  sustituirlo por un ✅: estuvo abierto por **tres motivos distintos y consecutivos** —faltaba
  pipeline, luego faltaban pruebas, luego faltaba medirlas— y cada uno fue un trabajo aparte.
  Al cerrarlo hubo que revisar el ítem de **SCA**, que estaba marcado ✅ *por ausencia de
  dependencias*: esa justificación caducó al introducir `jsdom`, así que se sustituyó por
  escaneo real. Cerrar el gate sin mirarla habría dejado un ✅ apoyado en un hecho falso.
  Actualizados en consecuencia `README.md` y la sección de estado de
  `docs/03-implementation/repo-history.md`, que todavía afirmaba que el CI no estaba conectado.
  El cierre va acompañado de tres salvedades escritas en el propio gate: los gates **pasan pero
  no bloquean** —sin branch protection un rojo no impide mergear—, la cobertura es del `<script>`
  inline y no dice nada del marcado ni del navegador, y **cerrar Gate 2 no adelanta a Gate 3**.
- **Medición de cobertura del script inline, y el descubrimiento de que la herramienta obvia
  falla en verde.** `node --test --experimental-test-coverage` informaba **100 % de líneas
  midiendo únicamente el arnés**: su reporter solo incluye rutas de archivo, y el JS del sitio
  vive en un `<script>` que jsdom compila bajo la URL del documento. Ni una línea de
  `index.html` entraba en el cálculo. Cerrar el Gate 2 con esa cifra habría dejado documentado
  un 100 % de cobertura sobre el conjunto vacío — el peor modo de fallar que tiene una métrica,
  porque no da error sino un número excelente. Los datos crudos de V8 **sí** registran el script
  inline, así que `tests/cobertura.mjs` los recoge y los traduce a líneas de `index.html`
  (`npm run coverage`). Resultado real: **100 % de funciones (17/17)** y 94,7 % de líneas
  (72/76), esta última una cota inferior porque las pruebas que mutan el fuente quedan fuera del
  recuento. El umbral gatea sobre funciones y se fija en 100, no en el 80 % que pedía el gate:
  estando en 100, bajarlo sería reservar sitio para dejar de probar.
- **Dos huecos reales que encontró esa medición**, con 46 pruebas ya en verde: nadie **pulsaba**
  los botones de idioma —todos los tests llamaban a `setLang()` directamente, así que un botón
  desconectado habría pasado el suite entero— y nadie ejercitaba el respaldo `addListener` para
  navegadores sin la API moderna de media queries. Cerrados con U5.6 y U7.7; el suite pasa de 46
  a **48 pruebas**.
- **46 pruebas unitarias en verde** (`npm test`, ~4 s), implementando el diseño de
  `docs/04-testing/unit-tests.md`. Cargan el `index.html` **real** en jsdom y ejecutan su script
  inline, así que no pueden desviarse del artefacto que se despliega. Cubren los ocho grupos de
  lógica con ramas: paridad de los 130 pares bilingües —el riesgo **R2**, que era la única
  prueba que el repositorio ya reconocía que le faltaba—, contrato JS↔DOM, resolución del
  idioma, efectos de `setLang`, menú móvil con sus cuatro combinaciones de etiqueta accesible,
  RF05, ambas ramas del scroll reveal y el sello del año. Job «Pruebas unitarias» en el CI.
- **El gate SCA deja de ser «N/A por ausencia» y pasa a escanear de verdad.** jsdom trae 46
  paquetes de desarrollo, así que se añade el job `deps` con `npm audit --audit-level=high`
  (hoy: 0 vulnerabilidades). Matiz para leer un rojo futuro: ninguna dependencia viaja en la
  imagen —verificado, la imagen solo contiene los archivos del sitio—, así que un hallazgo sería
  riesgo de la cadena de herramientas del CI, no del sitio publicado.
- **T17 pasa de razonamiento a caso ejecutable.** La prueba U1.5 rompe `id="nav-toggle"` a
  propósito y confirma lo que el threat model deducía leyendo el orden de ejecución: la
  excepción impide que los 15 elementos `.reveal` reciban `.in`, y con `opacity: 0` eso es la
  página en blanco. De paso verifica el propio detector del arnés: un suite en verde cuyo
  mecanismo de detección no funciona es peor que no tener suite.
- `docs/04-testing/unit-tests.md`: **diseño** de las pruebas unitarias, primer documento de la
  fase 04. Arnés `node:test` + `jsdom` cargando el `index.html` real —no una copia, así el test
  no puede desviarse del artefacto que se despliega—, catálogo de ~30 casos sobre las ocho
  unidades con ramas de `index.html:884-992`, trazabilidad a RF05, R2, A05 y los tres bugs de
  `7c7bc78`, y las consecuencias de segundo orden con su coste. Sigue siendo diseño: no hay
  código de test todavía y el Gate 3 no se mueve.
- Corregida en `gate-3-testing.md` la fila «Unit — No aplica: no hay lógica de dominio», que era
  falsa. No hay lógica *de negocio*, que es distinto: hay cinco funciones con ramas, dos
  decisiones con tabla de prioridad y tres degradaciones defensivas sin ninguna prueba.
- Registrada la amenaza **T17** y el riesgo **R4**: una excepción temprana en el script inline
  deja **la página en blanco**. `.reveal` está en `opacity: 0` esperando que el JS le añada
  `.in`, y cinco líneas desreferencian nodos del DOM sin guarda, así que una errata en un `id`
  blanquea el sitio. Quien tenga `prefers-reduced-motion` no lo ve, así que llegaría como un
  reporte contradictorio. Detectado al diseñar las unitarias, no por un incidente.
- **Corregido el estado de T7 en el threat model.** Estaba `✅ Cerrado` con las tres capas de
  ADR-0005, y bajo su lectura literal —«el JS **no se ejecuta**»— el ✅ es correcto. Lo que
  ninguna de las tres capas cubre es la variante «el JS **se ejecuta y lanza** a mitad», de
  idéntico impacto: el `<noscript>` solo actúa con el JS deshabilitado, `prefers-reduced-motion`
  solo alcanza a quien tenga esa preferencia, y **la rama de respaldo sin `IntersectionObserver`
  vive dentro del propio script**, en la línea 978, así que una excepción anterior la deja
  inalcanzable. Es una salvaguarda que comparte destino con el fallo del que protege, y eso no se
  ve leyendo la lista de capas: hay que mirar el orden de ejecución. T7 se queda cerrado con su
  alcance explicitado y la variante pasa a ser T17 (DREAD 5,8), abierta. Anotado en ADR-0005 sin
  modificar la decisión: su análisis **ya nombraba** «error de ejecución» como caso no cubierto
  por `<noscript>` en solitario, y su 4.ª alternativa descartada —`in` por defecto, que el JS
  retire— es robusta por construcción contra T17; se descartó solo por el parpadeo. Lo único
  demasiado fuerte era su conclusión de que un fallo de script dejaba de denegar el contenido.
- Hueco equivalente anotado en el **A10** del mapeo OWASP: su lista cubre condiciones
  excepcionales *externas* al script y no la del script mismo.
- Anotado que **`?lang=EN` sirve español en silencio**: `IDIOMAS.indexOf(q)` distingue
  mayúsculas, así que un enlace compartido en mayúsculas pierde el idioma sin síntoma. Pendiente
  de decisión: aceptarlo y documentarlo, o normalizar con `.toLowerCase()`.
- Badges de gates de seguridad, pruebas y versión en `README.md`. Son **estáticos** por
  necesidad: con el repositorio privado, el proxy de imágenes de GitHub pide los badges sin
  autenticar y todo endpoint dinámico responde 404 o «repo not found» (comprobado contra el
  badge propio de GitHub y dos de shields.io). Las URLs dinámicas equivalentes quedan
  comentadas en el propio README para cuando el repositorio deje de ser privado. El badge de
  pruebas dice **«sin suite»**, que es la verdad: no hay ninguna prueba automatizada.
- `.githooks/pre-push` rechaza los pushes directos a `main`, con su activación por
  `core.hooksPath` documentada en `CONTRIBUTING.md`. Es un sustituto local y parcial: no
  exige los security gates ni alcanza los merges desde la web.

### Cambiado
- **El repositorio deja de tener cero dependencias.** `jsdom` como única `devDependency`
  directa, 46 paquetes con las transitivas. Era el intercambio aprobado: se gasta esa propiedad
  a cambio de cobertura real de la lógica del sitio. `node_modules/` **no estaba en
  `.gitignore`** —se habría commiteado— y ahora sí; `package-lock.json` sí se versiona, porque
  hace reproducible el CI y es lo que escanea el gate de dependencias. `.dockerignore` excluye
  `node_modules/`, `tests/` y los `package*.json`: el `Dockerfile` copia archivos concretos y
  nunca habrían llegado a la imagen, pero sin excluirlos viajarían al daemon en cada
  `docker build`. Verificado que la imagen resultante solo contiene los archivos del sitio.
- El badge de pruebas del README pasa de «sin suite» a «46 unitarias sin E2E». Se queda en
  **ámbar y no en verde** a propósito: la pirámide sigue incompleta y el Gate 3 abierto.
- Tres desviaciones respecto al diseño aprobado, todas registradas en el propio documento con su
  motivo: el job de CI corre **en paralelo** con los de contenedor en vez de antes (los cinco
  duran menos de un minuto; encadenarlos solo añadiría latencia), `actions/setup-node` se ancla
  por tag `@v4` y no por SHA (el repositorio ancla por SHA lo de terceros y por tag las acciones
  oficiales; migrar todo a SHA queda como decisión aparte y **pendiente**), y se añadió el job
  de SCA que el diseño solo mencionaba como consecuencia.
- `docker-compose.yml` publica en el **puerto 80** del host, antes 8080. No es una preferencia:
  el ingress del túnel de Cloudflare apunta a `http://<IP del host>:80`, así que cualquier otro
  puerto deja el sitio público sin servir aunque el contenedor esté sano. Queda escrito al lado
  de la directiva para que no se «limpie» en el futuro. Que el origen sea la IP del host y no la
  del contenedor es lo que permitió recrearlo con compose sin tocar el enrutado.
- **El borde deja de ser un `<TODO>`.** Confirmado con `docker inspect landing-tunnel` y sus
  logs de configuración: es cloudflared en modo token, el *ingress* vive en el panel de
  Cloudflare —no en el repositorio ni en el host—, enruta `www`, `web` y `demo` a
  `http://192.168.1.44:80` con regla final `http_status:404`, y **TLS lo termina Cloudflare**.
  Con eso se cierran tres huecos que arrastraban `<TODO>`: la dependencia D4 de los requisitos,
  la amenaza T9 del threat model y el A04 del mapeo OWASP. HSTS sigue pendiente y solo puede
  activarse en el borde, nunca desde nginx.

### Seguridad
- **Producción redesplegada, y hasta hoy no servía ninguna de las correcciones de este
  repositorio.** El contenedor que publicaba el sitio se creó el 2026-07-14 con `docker run` y
  medido con `curl -sI` no enviaba **ninguna** de las cinco cabeceras de seguridad, exponía
  `Server: nginx/1.27.5` (el gate G7 comprueba precisamente que la versión no se filtre) y
  corría la imagen base con los 36 CVEs corregibles —2 CRITICAL, 34 HIGH— que se cerraron esta
  misma semana. Tampoco tenía el endurecimiento del compose: `ReadonlyRootfs: false`,
  `CapDrop: []`. Los gates G5 y G7 pasaban en verde en cada PR **contra la imagen**, mientras
  el sitio real los fallaba los dos: avalar un artefacto no es avalar lo publicado, y el
  pipeline no distinguía las dos cosas. Tras el cutover con `docker compose up -d --build`,
  verificado: `healthy` por primera vez en la vida del servicio, `read_only=true` y
  `cap_drop=[ALL]` activos en el contenedor que corre, las cinco cabeceras y `404` real en
  local, y las cuatro que Cloudflare propaga más `404` real en `www`, `web` y `demo`.
- El contenedor anterior **no se borró**: al intentar etiquetarlo como punto de rollback su
  imagen ya no existía en el almacén (`docker image inspect` → *No such image*, y
  `docker commit` → *content digest not found*). Llevaba semanas sirviendo desde un montaje
  vivo cuyas capas habían desaparecido: irreconvertible en imagen y única copia de lo
  publicado. Se apartó con `--restart=no`, renombrado a `higerotech-landing-pre-cutover` y
  detenido, y su contenido se extrajo con `docker cp`. Borrar ese contenedor destruye la última
  copia. Refuerza el `<TODO>` del runbook de rollback: no basta con etiquetar por versión, hay
  que empujar las imágenes a un registro, porque una etiqueta local no sobrevive a un
  `docker system prune`.
- `aquasecurity/trivy-action` anclado por SHA de commit (`ed142fd`, v0.36.0) en sus dos usos,
  antes en `@master`. El job que avala las imágenes que se despliegan ejecutaba lo último de
  una rama móvil, por delante incluso de la última release publicada: quien controlase esa
  rama ejecutaba código en el CI. Se ancla por SHA y no por tag porque un tag también lo
  puede repuntar el dueño del repositorio.
- Imagen base actualizada de `nginx:1.27-alpine` (Alpine 3.21.3) a `nginx:1.30-alpine`
  (Alpine 3.24.1). Cierra los 36 CVEs corregibles —34 HIGH y 2 CRITICAL— que el escaneo de
  contenedor reportaba en `openssl`, `libxml2`, `musl` (`CVE-2026-40200`, ejecución arbitraria
  de código), `nghttp2` y `zlib`. Trivy pasa de 36 a 0 con los mismos flags del gate. El pin
  se queda en la línea `1.30` (stable) y no en `stable-alpine`, para recibir los parches
  `1.30.x` sin saltar de línea sola.

### Corregido
- **El healthcheck nunca ha dado verde.** `Dockerfile` y `docker-compose.yml` apuntaban a
  `http://localhost/`: el `/etc/hosts` de la imagen resuelve ese nombre también a `::1`, el
  `wget` de busybox intenta IPv6 antes que IPv4 y `nginx.conf` solo declara `listen 80`. Todos
  los chequeos devolvían `connection refused` —611 seguidos en el contenedor de producción—
  mientras el sitio respondía 200 con normalidad. Es decir: **cualquier** despliegue de esta
  imagen nacía `unhealthy`, y el `unhealthy` que se registró como hallazgo operativo el
  2026-07-29 no era una avería del host sino un defecto de este repositorio. Corregido a
  `127.0.0.1` en los dos sitios y verificado `healthy` en un contenedor construido con el
  arreglo. No se añade `listen [::]:80;` a `nginx.conf`: en un contenedor sin IPv6 esa
  directiva impide que nginx arranque, y cambiar un chequeo mal apuntado por un servicio que
  no levanta es un mal negocio.
- Corregida en consecuencia la afirmación de `gate-5-monitoring.md` y del A09 de
  `owasp-mapping.md` de que «el healthcheck existe y funciona, pero nadie está escuchando».
  Funcionaba no: la única señal automatizada del sistema llevaba en rojo permanente desde que
  el contenedor se creó, el 2026-07-14, y era además un falso positivo. Un monitor externo
  conectado entonces habría alertado de algo que no estaba pasando.
- `deployment.md`: el túnel del borde era un `<TODO>`; es **cloudflared en modo token**, y su
  *ingress* se administra en el panel de Cloudflare, no en el repositorio ni en el host. Queda
  anotado porque condiciona el redespliegue: recrear la landing con `docker compose` la mueve
  de red y de puerto, y si el origen del túnel está fijado a la IP del contenedor en la
  `bridge` por defecto, el sitio público cae con el contenedor sano.
- Registrada en `gate-4-deployment.md` la **deriva entre el compose y producción**: el
  contenedor que corre se creó el 2026-07-14 con `docker run` (sin etiquetas de compose,
  puerto 80 en vez de 8080, `ReadonlyRootfs: false`, `CapDrop: []`). El endurecimiento que la
  tabla de evidencias da por bueno está en el archivo y no en lo que sirve el sitio hoy.
- **Revisión de coherencia de la documentación.** Casi toda se escribió el 2026-07-29, antes de
  que el repositorio existiera en GitHub, y describía un mundo sin CI. Sincronizado con la
  realidad:
  - `gate-2`: el SAST constaba como «no ejecutado, no hay pipeline conectado» y los tres
    bloqueos declarados (Semgrep, Trivy, gitleaks) están hechos. El gate sigue abierto, pero
    **por otro motivo**: falta cobertura, que depende de que exista suite. El `Estado` de la
    cabecera no se toca: cerrarlo es decisión del owner.
  - `gate-4`: «SBOM generado — pendiente» era falso (se genera en cada run), y el ítem de los
    siete gates canónicos ahora detalla que van 5 de 7, con `license` y DAST ausentes.
  - `deployment.md`: decía que Semgrep y Trivy «dependen de que se conecte el repositorio a
    GitHub Actions», ya conectado. Y su diagrama promete `Merge bloqueado`, que **no ocurre**:
    ahora está marcado como intención y no como hecho.
  - `SECURITY.md`: «no contiene ni necesita secretos» dejó de ser cierto al añadir
    `GITLEAKS_LICENSE` como secreto de Actions. Distinguido código de CI, y registrada como
    brecha **alta** que los gates no bloqueen el merge.
  - `README.md`: «falta CI conectado» y «conectar el pipeline» eran obsoletos; «los 7 gates»
    era ambiguo porque hay **dos listas distintas de siete** —las G1–G7 del pipeline, todas en
    verde, y las siete canónicas de AI-DLC, con dos ausentes—. Desambiguado.
  - `repo-history.md`: su grafo describe un repo sin ramas ni merges, que ya no es este.
    Marcado como pendiente de regenerar cuando aterrice la pila de PR.
  - `CONTRIBUTING.md`: escribía `scripts/gitgraph_from_log.py` como si el script estuviera en
    el repositorio; vive en el skill de AI-DLC, como `validate_mermaid.py`.
- El gate de secretos no escaneaba nada, por dos causas encadenadas: `gitleaks-action` exige
  licencia en repos de organización y abortaba con «missing gitleaks license», y una vez
  resuelta moría con «Resource not accessible by integration» porque el bloque global
  `permissions: contents: read` no cubre la API de PRs que el action necesita. El workflow ya
  le pasa `GITLEAKS_LICENSE` y le concede `pull-requests: write` **por job**, dejando los
  otros cuatro sin ese acceso. Gate 2 daba por cubierto un control inexistente desde que se
  documentó; el primer escaneo real no encontró filtraciones.
- Registrado el alcance verdadero del gate: escanea el rango de commits del evento
  (`--log-opts=--no-merges --first-parent`), no el historial. La revisión del pasado se hizo
  aparte con el binario de gitleaks sobre los 9 commits del repo, sin hallazgos.
- Los enlaces de comparación del changelog y `org.opencontainers.image.source` apuntaban a
  `higerotech/website`; el repositorio se publicó como `higerotech/landing`.

### Decidido
- **Dominio confirmado: `higerotech.com`.** El owner lo cerró el 2026-07-30. Coincide con lo
  que ya estaba escrito en `canonical`, `hreflang`, Open Graph, JSON-LD, `robots.txt` y
  `sitemap.xml`, así que no hay contenido que cambiar; deja de figurar como supuesto en
  `charter.md`.
- **Pero confirmarlo no bastó: el apex no resuelve.** `higerotech.com` no tiene registro en DNS
  —la consulta devuelve solo SOA, con la zona en los NS de Cloudflare— ni regla en el ingress
  del túnel; forzando la IP de Cloudflare responde **HTTP 530**, y ninguno de los otros cuatro
  túneles del host lo sirve. El sitio vive en `www.higerotech.com`, `web.higerotech.com` y
  `demo.higerotech.com`. Consecuencia: `canonical`, los tres `hreflang`, `og:url`, las URLs del
  `sitemap.xml` y la línea `Sitemap:` de `robots.txt` apuntan a un host inexistente, y los tres
  hostnames son contenido duplicado sin un canonical válido que los consolide. Registrado como
  dependencia D1b en los requisitos y como fila 9 de «Lo que falta» en el gate 4.

## [0.3.0] - 2026-07-29

Fases 03 y 05 documentadas. Gate 2 y Gate 4 quedan **abiertos** con su razón registrada.

### Añadido
- `docs/03-implementation/repo-history.md`: `gitGraph` y bitácora derivados del historial
  real con `gitgraph_from_log.py`, más la trazabilidad tag ↔ versión ↔ ADR.
- `docs/05-deployment/deployment.md`: `C4Deployment` de la topología, `flowchart` del
  pipeline con su ruta de rollback, `gantt` de cutover, tabla de verificación ejecutada
  contra la imagen construida y runbook de rollback con disparadores.
- `CHANGELOG.md` y `README.md` reescrito como índice de la documentación AI-DLC.

### Corregido
- Documentado que el rollback descrito **no es ejecutable hoy**: `docker-compose.yml` fija
  `image: …:latest` y no se conservan imágenes etiquetadas por versión.

## [0.2.0] - 2026-07-29

Cierre de **Gate 1 — Diseño**.

### Añadido
- `docs/02-design/architecture.md` con las cinco vistas: `C4Container`, `C4Component`,
  `sequenceDiagram` de la primera visita, `stateDiagram-v2` del nodo i18n y
  `erDiagram` + `classDiagram` del modelo de contenido.
- `docs/02-design/threat-model.md`: DFD con cinco fronteras de confianza, STRIDE por
  componente y 16 amenazas priorizadas por DREAD.
- ADR-0002 — cabeceras de seguridad como snippet incluido en cada `location`.
- ADR-0003 — archivo único sin build, con `'unsafe-inline'` como deuda registrada.
- ADR-0004 — autoalojar las fuentes y eliminar toda dependencia de CDN.
- ADR-0005 — la página debe ser legible sin JavaScript.
- Contrato HTTP de rutas, códigos y cabeceras (el sistema no expone API).

### Seguridad
- T4 (`'unsafe-inline'` en la CSP) y T9 (HTTP plano host interno) registrados como
  **riesgos aceptados** con disparador de revisión explícito, no como controles cumplidos.

## [0.1.0] - 2026-07-29

Cierre de **Gate 0 — Requisitos**. Adopción de AI-DLC en variante polyrepo.

### Añadido
- `docs/00-project/charter.md` con `mindmap` de alcance, restricciones, métricas y riesgos.
- `docs/00-project/glossary.md`: lenguaje ubicuo, incluidos los términos del dominio
  venezolano que aparecen en el copy (IGTF, SUDEBAN 001-21, NIC 29/NIIF 13, CRDT).
- `docs/00-project/data-classification.md`: el sistema no trata datos personales; se
  documenta por qué y qué cambiaría al añadir un formulario.
- `docs/01-requirements/landing-corporativa.md`: PRD con `C4Context`, `journey`,
  `requirementDiagram`, DFD, `quadrantChart` DREAD, escenarios de abuso EA01–EA06 y
  requisitos de seguridad RS01–RS07 mapeados a ASVS nivel L1.
- ADR-0001 — adopción de la estructura AI-DLC en variante polyrepo.
- `.ai-dlc/` con los seis checklists de gate, plantillas y mapeo OWASP Top 10:2025 adaptado
  al alcance real, marcando qué **no aplica** y por qué.
- `SECURITY.md`, `CONTRIBUTING.md`, `CODEOWNERS`.
- Pipeline `.github/workflows/security-gates.yml` con siete gates, incluyendo verificación
  de cabeceras en cuatro rutas distintas y comprobación de códigos 404 reales.

## [0.0.2] - 2026-07-29

Correcciones de la revisión previa a la adopción de AI-DLC. Sin cambios de contenido
editorial: el copy y el diseño son los mismos.

### Corregido
- **CTA de WhatsApp muerto.** Apuntaba a `https://wa.me/` sin número. Ahora el `href` se
  compone desde `CONTACT.whatsapp` y el botón queda oculto mientras no esté configurado.
- **El 80 % de la página era invisible sin JavaScript.** Los 15 elementos `.reveal` tenían
  `opacity: 0` y dependían por completo de `IntersectionObserver`. Añadidos `<noscript>`,
  rama de respaldo y regla de `prefers-reduced-motion`.
- **Menú inalcanzable en móvil.** `.nav-links` se ocultaba bajo 980 px sin reemplazo.
  Añadida hamburguesa con `aria-expanded`, cierre con Escape y al pulsar un enlace.
- **Contraste insuficiente.** `--text-dim` daba 3,94:1 sobre `--ink`, por debajo del 4,5:1
  que exige WCAG AA para texto pequeño. Ahora 6,49:1 sobre `--ink` y 4,78:1 sobre
  `--dark-3`, el peor fondo donde se usa.
- **Soft 404.** `try_files … /index.html` devolvía 200 con la landing para cualquier ruta.
  Ahora responde 404 real con página propia.
- `Cache-Control` duplicado en los assets (`expires` y `add_header` emitían ambos).
- Saltos de nivel de encabezado (h2 → h4) en las secciones de arquitectura y valores.
- `assets/icon_calendar.png` pesaba 0 bytes; eliminado.
- Año del pie hardcodeado; ahora se calcula.

### Añadido
- Fuentes **autoalojadas** (Inter y Space Grotesk, SIL OFL 1.1). Se declaran como fuentes
  variables con rango `400 700`: un archivo por familia y subset en vez de cuatro copias
  idénticas. Con `unicode-range`, un visitante ES/EN descarga solo `latin` (~70 KB).
- Open Graph, Twitter Card, `canonical`, `hreflang`, JSON-LD de `ProfessionalService` y
  tarjeta social 1200×630.
- `robots.txt`, `sitemap.xml` y página `404.html` con la identidad del sitio.
- Idioma persistente e indexable: `?lang=en` → `localStorage` → `es`.
- Foco visible para navegación por teclado, `aria-hidden` en los 34 SVG decorativos,
  `aria-pressed` en el selector de idioma y `aria-label` en el botón de menú.

### Seguridad
- **Las cabeceras de seguridad no llegaban a la home ni a los assets.** En nginx,
  `add_header` solo se hereda del nivel superior si el nivel actual no declara ninguna
  propia; como varios `location` añadían su `Cache-Control`, descartaban las cuatro
  cabeceras del bloque `server`. Extraídas a `security-headers.conf` e incluidas
  explícitamente en cada `location`.
- Añadidos `Content-Security-Policy`, `Cross-Origin-Opener-Policy`,
  `Cross-Origin-Resource-Policy` y `server_tokens off`.
- `X-Frame-Options` pasa de `SAMEORIGIN` a `DENY`.
- Eliminada la dependencia de `fonts.googleapis.com`, que bloqueaba el render y exponía la
  IP de cada visitante a un tercero.
- Contenedor endurecido: `read_only`, `cap_drop: ALL`, `no-new-privileges`, límites de CPU
  y memoria, `nginx -t` en tiempo de build.
- `location ~ /\.` deniega rutas ocultas; `.dockerignore` impide que `.git` o `.env`
  lleguen al contexto de build.

## [0.0.1] - 2026-07-14

### Añadido
- Línea base: landing monolítica (`index.html`), assets, `Dockerfile`, `nginx.conf` y
  `docker-compose.yml`. Registrada intacta en el commit `f09c213` antes de cualquier
  corrección, para que diagnóstico y arreglo sean auditables por separado.

[Unreleased]: https://github.com/higerotech/landing/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/higerotech/landing/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/higerotech/landing/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/higerotech/landing/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/higerotech/landing/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/higerotech/landing/releases/tag/v0.1.0
[0.0.2]: https://github.com/higerotech/landing/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/higerotech/landing/releases/tag/v0.0.1
