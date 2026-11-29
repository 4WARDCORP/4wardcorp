# Historial de cambios

Todos los cambios relevantes del sitio se registran aquí, del más reciente al más antiguo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). La versión es la misma que llevan los enlaces `styles.css?v=` y `script.js?v=` de `index.html`: `AAAAMMDD` + una letra por publicación del día.

**Cómo registrar un cambio:**
1. Mientras no se publique, anotarlo en **Sin publicar**.
2. Al publicar, convertir ese bloque en la nueva versión, con la fecha y el commit.
3. Clasificar cada línea en:
   - **Agregado:** algo nuevo.
   - **Cambiado:** algo que ya existía y se modificó.
   - **Corregido:** un error.
   - **Eliminado:** algo que se quitó.
4. Escribir qué cambió desde el punto de vista del visitante y, si aplica, dónde está en el código.

---

## [20261128c] — 2026-11-28 · commit `PENDIENTE`

### Agregado
- **Fondos de Claude, Casos e Impacto** (escena de tarjetas): renders low-key de cristal con acento vino (`img/claude-bg.jpg`, `casos-bg.jpg`, `impacto-bg.jpg`, 1536×1024, ≤ 115 KB, sin metadatos), oscurecidos al 50 %. En celular la imagen va completa a lo ancho, abajo (no hay versión vertical).
- **Insignias de Claude Academy** (sección Claude, bloque Formación): 3 enlaces de verificación (Claude 101, Claude Code, Claude Cowork) que abren `academy.claude.com/verify/…`. Sin imagen, porque las insignias oficiales llevan el logotipo de Claude. En celular, solo el nombre y la flecha, en un renglón.

### Cambiado
- La compactación de las 4 secciones en celular aplica hasta 860 px de alto (antes 800), para que Claude con las insignias quepa en 390×844.

---

## [20261128b] — 2026-11-28 · commit `7a9e4af`

### Agregado
- **Impacto, "Cómo protegemos a los niños":** cuarta viñeta "Cumplimiento: operamos conforme a la legislación mexicana de protección de niñas, niños y adolescentes y de datos personales." (en inglés, "Compliance: …"). Confirmada por 4ward.

---

## [20261128a] — 2026-11-28 · commit `0440419`

### Agregado
- **Sección Claude** (`#claude`, después de IA): "Construido sobre Claude", texto, 3 tarjetas (Consultoría, Implementación, Operación), bloque "Formación" y nota "Claude es una marca de Anthropic, PBC.". El lugar para 3 insignias con enlace está listo en el HTML, oculto con `hidden` hasta tener las imágenes.
- **Sección Casos** (`#casos`): "Claude en producción", 3 clientes (Sistem, Zaresa, Engramex) con etiqueta "Cliente · nombre".
- **Sección Impacto** (`#impacto`, después de Experiencia): "IA para la educación rural", texto y tarjeta "Cómo protegemos a los niños" (supervisión, transparencia, filtros). Sin fotos de niños ni nombre de la escuela.
- **Sección Equipo** (`#equipo`, antes del pie): 5 tarjetas con nombre y puesto, sin foto.
- En la escena de contenido de cada una, un título chico que repite el de la primera pantalla (`.nx-titulo`, como "Desarrollos 4ward" en IA).
- Las 4 secciones usan el motor de Crecimiento (`makeSimpleSequence`, clase `.simple-sequence`): 2 escenas cada una, título sobre blanco y contenido sobre negro, con las tarjetas encendiéndose en ola. Paradas con Av Pág: de 24 a 32. Todo en español y en inglés.

### Cambiado
- **Menú:** 5 + 5 enlaces (se agregan Claude, Casos, Impacto y Equipo). En escritorio cada grupo se pega al logo; píldora de 920 px (720 px entre 769 y 1023 px). En la portada del celular, 5 enlaces girados por lado con letra más chica; el menú vertical ajusta su espaciado al alto de la pantalla.
- **Pie legal:** "Copyright © 2026 4ward corp. All rights reserved." → "Copyright © 2026 4Ward Solutions, S.A. de C.V. Todos los derechos reservados." (en inglés, "All rights reserved.").
- **Consentimiento del formulario:** usa la razón social completa ("4Ward Solutions, S.A. de C.V.").

### Corregido
- **"Cómo trabajamos" (IA, escena 5):** el texto de cada paso se leía pegado a su etiqueta ("TúNos cuentas…") en buscadores, lectores de pantalla y al copiar. Ahora se lee "Tú nos cuentas…" / "4ward: lo mapeamos…" (`.role-txt`, `.sr-only`); en pantalla se ve igual que antes.

---

## [20261127b] — 2026-11-27 · commit `3ece6a0`

### Corregido
- **Celular y tableta (pantallas táctiles), escenas que "parpadean" o se regresan:** en iPhone (Safari y Chrome, vertical y horizontal) la escena cambiaba en cuanto el dedo pasaba la mitad de la pantalla, antes de soltar; si el navegador regresaba a la escena donde estaba, se veía por un momento la escena anterior (por ejemplo, "Diseñamos y ponemos…" aparecía de nuevo estando en "Cómo trabaja la IA"). Ahora, en pantallas táctiles, la escena cambia solo cuando la pantalla queda quieta en su lugar: al llegar exactamente a un freno o, como respaldo, 250 ms después del último movimiento y sin ningún dedo en la pantalla. En computadora no cambia nada. Código: `script.js` §3 (`TACTIL`, `PANTALLA_QUIETA`, `escenaDe()`).

## [20261127a] — 2026-11-27 · commit `df6d9f7`

### Corregido
- **Al regresar hacia arriba (escritorio y celular):** al subir a una sección que se había dejado en su escena inicial (por ejemplo, después de saltar con el menú a Experiencia y subir a IA), la sección aparecía en su escena 0 y "rebobinaba" a toda velocidad todas sus escenas hasta la última. Ahora cada sección que está fuera de la pantalla espera en la escena que le toca —la última si ya se pasó, la 0 si todavía no se llega— y se coloca ahí sin animación; al aparecer ya está en su lugar. Aplica a Dilema, Operaciones, Crecimiento, IA, Experiencia y Ecosistema. Código: `script.js` §3 (`escenaDe()`, `moverTrack()`) y los motores de §4.
- **Pantallas bajas (≤ 620 px de alto: celular en horizontal —que se dibuja como laptop de ~1280×550— y ventanas de escritorio bajas como 1280×580):** el mapa de Operaciones y la maqueta de Ecosistema se cortaban arriba, bajo el menú (visto en iPhone 13 Pro Max en horizontal con las barras de Chrome). Ahora se achican para quedar completos entre el menú y el borde inferior, y en Ecosistema las 4 tarjetas van a los lados de la maqueta, en el espacio negro, con la esquina del botón ↑ libre. Código: `styles.css` §12 (`@media (min-width: 769px) and (max-height: 620px)`: `.eco-stage`, `.ecosistema-sequence .eco-card`, `.c-*`).

## [20261126f] — 2026-11-27 · commit `cd21993`

### Corregido
- **Celular en horizontal (lado corto ≤ 500 px, p. ej. 844×390 o 915×412):** antes recibía el diseño de escritorio a tamaño real y casi todas las escenas quedaban bajo el menú, encimadas o cortadas. Ahora el sitio se dibuja como una laptop de 1280 px de ancho (el acomodo que ya se prueba en 1280×580) y el navegador lo reduce para que quepa completo; al regresar a vertical vuelve al diseño de celular. Código: script en línea del `<head>` (`ajustarVista()` cambia `<meta name="viewport">` y pone la clase `cel-horizontal` en `<html>`); hash nuevo en `.htaccess`.
- **Mapa de Operaciones en tabletas y laptops angostas (769–1279 px):** la tarjeta de Sur salía por la orilla derecha. Ahora va debajo de su punto, pegada a la orilla derecha del mapa. Código: `styles.css` §8 (`.operaciones-sequence .op-spot:nth-child(4) .op-card`).
- **Experiencia (Pilares) en laptops bajas (≤ 700 px de alto, p. ej. 1280×580) y en celular horizontal:** las etiquetas "Alianza · …" de los dos cuadros de arriba quedaban bajo el menú; el bloque baja 64 px. Código: `styles.css` §11.
- **iPhone:** `text-size-adjust: 100%` en `html` para que Safari no agrande el texto al girar el teléfono.

## [20261126e] — 2026-11-26 · commit `310be66`

### Corregido
- **Pie de página (escritorio y celular, en `/` y `/en/`):** al llegar al final ya no se asoma arriba del pie un pedazo cortado de la última escena de Ecosistema (la maqueta). El pie ocupa ahora la pantalla completa y su contenido se centra bajo el menú; en laptops bajas (1280×580, Windows al 150 %) los datos de contacto se compactan para que el título no quede bajo el menú. Código: `styles.css` §6 (`.content-wrapper`, `.content-wrapper::after`: 100 pantallas-% + `--extra`) y §13 (`.footer-reveal`). El recorrido sigue en 24 paradas.

## [20261126d] — 2026-11-26 · commit `762ee61`

### Cambiado
- **Menú (escritorio y celular, en `/` y `/en/`):** al elegir una sección, la pantalla se funde a negro, salta directo a esa sección y vuelve a aparecer, igual que el botón ↑. Antes hacía un desplazamiento suave que recorría a toda velocidad todas las escenas intermedias. Código: nueva función `saltarA(top)` en `script.js` §6 (`volverInicio()` ahora es `saltarA(0)`); los enlaces del §7 la usan. Mientras dura un salto se ignoran clics repetidos.

## [20261126c] — 2026-11-26 · commit `5d7877a` (primera publicación en Hostinger)

### Agregado
- **Versión en inglés** (`en/index.html`): todo el sitio en inglés de EE. UU., con los textos interpretados para un público ejecutivo (no traducidos palabra por palabra). Mismo diseño, escenas, imágenes, `styles.css` y `script.js` que la página en español.
- **Resumen del aviso de privacidad en inglés** (`en/privacy-notice.html`). Aclara que el aviso válido es el español y enlaza a él.
- **Selector de idioma ES / EN:** en escritorio, arriba a la derecha (en la portada, bajo la fila de enlaces; con el menú arriba, a su altura; entre 769 y 1199 px solo en la portada). En celular, en la portada y dentro del menú vertical. También en el pie de página.
- **Aviso de idioma:** si el navegador del visitante está en el otro idioma y todavía no ha elegido, aparece en la portada "View this site in English?" (o "¿Ver este sitio en español?" en la versión en inglés). No cambia de página por su cuenta; si el visitante baja sin contestar, el aviso se quita.
- **Preferencia de idioma:** la elección se guarda en el navegador (`localStorage`); en las siguientes visitas el sitio abre en ese idioma.
- **Descripción para buscadores** (`meta description`) en las dos páginas.
- **Publicación en Hostinger** con el dominio `4wardcorp.com`. `www.4wardcorp.com` redirige a `https://4wardcorp.com` (`.htaccess`).
- **Etiquetas para buscadores:** `canonical` y `hreflang` (español, inglés y predeterminada) en las dos páginas.
- **Formulario en inglés:** etiquetas, mensajes del navegador y de `enviar.php` en inglés. Campo oculto `idioma`. El correo para 4ward sigue en español: el asunto dice "Contacto web (EN) – Empresa" y el cuerpo agrega "Idioma del sitio".

### Cambiado
- **Dilema, Retención de Conocimiento:** "4ward garantiza cero rotación" pasa a "4ward mantiene una rotación mínima".
- **Experiencia, Conectividad:** "Flexi WAN" pasa a "FLEXI WAN", como en Ecosistema.
- **Ecosistema, tarjeta de SICE:** "monitorización algorítmica y autónoma" pasa a "monitoreo algorítmico y autónomo", como en el resto del sitio.
- **Aviso de privacidad:** la sección 9 dice que el sitio guarda en el navegador el idioma elegido (no se envía a nadie). Fecha de actualización: 26 de noviembre de 2026. Enlace al resumen en inglés.
- **Menú del celular:** la píldora abierta crece de 440 a 484 px para el renglón ES / EN.
- Código: `script.js` lee el idioma de `<html lang>` (constante `LANG`) y la sección 7 solo intercepta enlaces a `#…`; nueva sección 9 (idioma). `styles.css`: `.lang-switch`, `.lang-switch-m` (§4) y sección 16 `.lang-aviso`. `enviar.php`: `$EN` y `t()`.

### Corregido
- **Celular, botón ↑:** ya no tapa texto. Se deja libre su esquina en el último renglón de la lista de Ecosistema y de Operaciones, la frase final del diagrama de IA ("La IA se encarga de lo repetitivo…"), el texto de la última tarjeta de Desarrollos y el botón "Platiquemos de tu proceso" de Proceso.
- **Celular, Ecosistema:** la maqueta se limita al 93 % de su tamaño para que las etiquetas de las orillas no se salgan de la pantalla (en inglés, a 360 px, "VISTA ALEGRE" se cortaba 5 px).

## [20261126b] — 2026-11-26 · commit `8f22c0c`

### Cambiado
- **IA, escenas 4 y 5:** el mismo encendido escalonado de los seis frentes (pulso vino de 2 s; cada elemento empieza 0.5 s después del anterior).
  - **Desarrollos 4ward:** las 3 tarjetas empiezan apagadas y se encienden una tras otra. El número (01, 02, 03) se cambia por un ícono de línea: documento con lupa (licitaciones), carrito (proveedores) y cajas (inventarios). En celular el ícono va al lado del título.
  - **Nuestro proceso es simple:** los 3 pasos se encienden en orden; el número de cada paso brilla y una línea vino recorre su borde inferior. Los números se quedan porque marcan la secuencia. El acomodo no cambia.
  - Código: clase nueva `.ia-case-ico` (sustituye a `.ia-case-num`); encendido con `data-scene="4"` y `data-scene="5"` en `#ia`. Las demás escenas y secciones no cambian (comparadas escena por escena contra 20261126a en 5 tamaños).

## [20261126a] — 2026-11-26 · commit `b1554af`

### Cambiado
- **IA** pasa de 11 escenas a 6. Los seis frentes, que ocupaban una pantalla cada uno, ahora están juntos en una sola: 6 tarjetas (3 × 2) con su imagen, un ícono de línea y 3 viñetas cada una (antes 4 o 5). El recorrido completo del sitio baja de 29 a 24 paradas.
  - Las tarjetas empiezan apagadas y se encienden una tras otra con un pulso de luz vino (2 s cada una; la siguiente empieza 0.5 s después).
  - Ya no llevan "01 / 06": el orden no importa.
  - Celular: una columna con el título y la primera viñeta de cada frente.
  - Viñetas que se quitan: flujos de aprobación, búsqueda de proveedores, alertas de desviación, señales de riesgo en contratos, estados de cuenta, hallazgos en frases cortas, filtrado por catálogo, alertas con fechas, búsqueda en archivos documentales y mesa de ayuda interna.
  - Código: clases nuevas `.ia-frentes`, `.ia-frentes-bg`, `.ia-frentes-grid`, `.ia-frente`, `.ia-frente-ico`; `script.js` escribe `data-scene` en `#ia`; se quitan `.ia-scene-num`, `.ia-scene-title` y `.ia-scene-list` del HTML. Las demás escenas y secciones no cambian (comparadas contra 20261125i).

## [20261125i] — 2026-11-25 · commit `02a47b1`

### Corregido
- **Celular, Ecosistema:** en pantallas donde la maqueta se reduce para caber (por ejemplo iPhone en Chrome), las rutas de luz no llegaban a sus puntos y parecían apuntar todas hacia SICE (desvío de 35 a 107 px). `drawRoutes()` y `drawLines()` medían el lienzo ya reducido y la reducción se aplicaba dos veces; ahora usan su tamaño de diseño. Verificado: cada ruta termina en su punto (error ≤ 2 px) en 7 tamaños de escritorio y celular, en Operaciones y Ecosistema.

## [20261125h] — 2026-11-25 · commit `f9c121f`

### Cambiado
- **Celular, Ecosistema:** los nombres de SICE, Vista Alegre, NUCTECH y ENTELAR van al lado de su punto, hacia afuera de la maqueta (antes todos iban arriba del punto y se juntaban alrededor del cubo de IA). Solo CSS de celular; en escritorio esos nombres no se muestran porque están las tarjetas.

## [20261125g] — 2026-11-25 · commit `a9eb1cc`

### Corregido
- **Celular, Operaciones y Ecosistema:** el mapa (o la maqueta) y la lista se acomodan como un solo bloque centrado en la pantalla. En pantallas altas ya no queda una franja negra vacía entre la imagen y la lista, y en Ecosistema la lista ya no se encima con el fondo de la maqueta; si no cabe todo, la maqueta se reduce lo justo. Nueva función `fitMobile()` en `script.js` y atributo `data-contenido` en cada lienzo. En escritorio no cambia nada (comparado escena por escena contra 20261125f).

## [20261125f] — 2026-11-25 · commit `72139dc`

### Cambiado
- **Ecosistema** pasa de 6 escenas a 2: el título y la maqueta con todo a la vista, igual que Operaciones. El recorrido completo del sitio baja de 33 a 29 paradas.
  - Desde el cubo central (Capa de IA) salen rutas con puntos de luz hacia SICE, Vista Alegre, NUCTECH (puerto y tren) y ENTELAR; van sobre las líneas vino propias de la maqueta.
  - "Capa de IA" deja de ser una tarjeta: ahora es una etiqueta destacada sobre el cubo, con su frase y un brillo que late.
  - Las 4 tarjetas aparecen una tras otra (SICE, Vista Alegre, NUCTECH y ENTELAR), cada una con su línea, y ya no llevan "01 / 04" (conservan el sector). Foco general fijo.
  - En celular, nombres sobre la maqueta y una lista con versiones cortas de los textos.
  - Código: Ecosistema usa `.op-hub`, `.op-routes`, `.op-list` y la nueva `.eco-ia-label`; se quita la tarjeta `.eco-card-ia`. Las demás secciones no cambian (comparadas escena por escena contra 20261125e en 5 tamaños).

## [20261125e] — 2026-11-25 · commit `1c8cc8c`

### Cambiado
- **Operaciones** pasa de 5 escenas a 2: el título y el mapa con las 4 regiones a la vista. Antes había que avanzar una pantalla por región; el recorrido completo del sitio baja de 36 a 33 paradas.
  - Desde Centro salen rutas hacia Norte, Bajío y Sur, con puntos de luz que viajan por ellas (la misma animación del diagrama "Cómo trabaja la IA en tu día a día"). Centro tiene un punto un poco más grande.
  - Las 4 tarjetas aparecen una tras otra (Centro, Norte, Bajío y Sur) con desvanecido y deslizamiento corto. Son más compactas y ya no llevan "01 / 04".
  - El foco de luz ya no sigue a una región: es un foco general que oscurece las orillas.
  - En celular, los nombres van sobre el mapa y las 4 frases en una lista debajo.
  - Código: `drawRoutes()` en `makeSpotSequence` (`script.js`); clases nuevas `.op-routes`, `.op-route`, `.op-hub`, `.op-side-b` y `.op-list`. Las demás secciones no cambian (comparadas escena por escena contra 20261125d en 5 tamaños).

## [20261125d] — 2026-11-25 · commit `ab359de`

Revisión de seguridad (diagnóstico del 25-nov-2026). Lo visible del sitio no cambia: se comparó contra 20261125c el estilo computado de cada elemento y una captura en las 36 paradas (1440×900, 1280×720, 1462×663, 390×844 y 375×667) y los estados del menú y del formulario.

### Agregado
- `.htaccess` para Hostinger: siempre HTTPS, HSTS, política de contenido (CSP: solo archivos del propio sitio), protección contra mostrar el sitio dentro de otra página, `Referrer-Policy`, `Permissions-Policy`, sin `X-Powered-By`, sin listado de carpetas y bloqueo de `.md`, `.yml`, archivos ocultos y `.git`. GitHub Pages lo ignora (DOCUMENTACION.md §14).
- Tipografía Space Grotesk alojada en el sitio (`fonts/`, pesos 400 y 700, latino y latino extendido, licencia en `fonts/OFL.txt`), con precarga en `index.html`.
- Formulario: límite de envíos por conexión (3 cada 10 min y 10 cada 24 h). Solo se guarda un código irreversible de la IP, fuera de la carpeta pública, y se borra a las 24 h.
- Formulario: se rechazan envíos que vengan de otro sitio (`Origin`) y mensajes con más de 2 enlaces.

### Cambiado
- Formulario: el filtro anti-robots mide en el navegador cuánto tiempo estuvo abierto el formulario (campo `tiempo`, antes `t0` con la hora del equipo). Ya no depende del reloj del visitante y el servidor lo exige.
- `enviar.php`: nombre, asunto y remitente van siempre codificados; el correo del visitante debe tener un formato común (sin comillas ni comas); el mensaje se envía en *quoted-printable* (líneas cortas); solo se aceptan campos de texto; nunca se muestran errores de PHP.
- Aviso de privacidad (sección 9 y fecha): el sitio ya no carga archivos de terceros.

### Corregido
- Un visitante con el reloj de su equipo adelantado veía "Gracias." pero su mensaje se descartaba.
- Un nombre con comas podía agregar direcciones a "Responder a" del correo recibido.

### Eliminado
- Carga de Google Fonts en `styles.css` y `aviso-de-privacidad.html`.
- Metadatos (autoría, fechas y programa de edición) de `d2`, `h1`–`h3`, `p1`, `p2`, `p4`, `logo.png`, `logoc.png` e `icon.png`. Sin recomprimir: los píxeles y el perfil de color son idénticos.

## [20261125c] — 2026-11-25 · commit `b8a073e`

### Corregido
- IA, escena "Nuestro proceso es simple": en pantallas de escritorio muy bajas (700 px de alto o menos, como una laptop con la escala de Windows al 150 %), el botón del formulario quedaba cortado a la mitad. Ahora, en esas pantallas, los textos y espacios del bloque se ajustan al alto y el botón cabe completo (`@media (min-width: 769px) and (max-height: 700px)` de la sección IA en `styles.css`). Error anterior a la reorganización.

## [20261125b] — 2026-11-25 · commit `8048b1d`

Limpieza y organización del código. **El sitio se ve y se comporta igual**: se comparó contra la versión anterior el estilo computado de cada elemento y una captura en las 36 paradas, en 10 tamaños de pantalla, más los estados del menú y del formulario.

### Cambiado
- `styles.css` reordenado por sección, en el orden de la página:
  - índice al inicio;
  - cada sección con sus `@media` al final, siempre en el mismo orden;
  - IA dividida por escenas.
- `script.js` dividido en bloques numerados, con índice al inicio. La última escena de Experiencia es ahora la constante `PILARES_ULTIMA_ESCENA`.
- Los comentarios que contaban la historia del cambio ("antes…", "variante B elegida…") ahora explican para qué sirve cada parte.
- `.footer-contact a` pasa a `.footer-info.footer-contact a` para conservar el mismo resultado con el nuevo orden.

### Eliminado
- **CSS sin uso:**
  - Clases sin elementos en la página: `.section-white`, `.parallax-*`, `.card-text`, `.ecosystem-extended-text`, `.footer-links`, `.reveal-up`, `.ia-section`, `.over-sticky`, `.push-up`, `.responsive-seq-img`, `.op-side-b`, `.op-side-bl` y `.brand-logo`.
  - La regla `.is-scrolled .morph-container`, que no podía aplicarse a ningún elemento.
  - `@keyframes scroll`.
- **JS sin efecto:** el parallax y el `IntersectionObserver` de `.reveal-up`.
- **HTML:** el `<div class="mouse">` vacío de la portada.

## Documentación — 2026-11-25 (el sitio no cambia; la versión sigue en `20261125a`)

### Agregado
- Documentación del repositorio:
  - `README.md`: qué es el sitio, cómo probarlo, cómo publicarlo y las reglas que no se deben romper.
  - `DOCUMENTACION.md`: referencia técnica y diccionario de clases, variables y funciones.
  - `CAMBIOS.md`: este historial.
- `_config.yml`: evita que GitHub Pages publique la documentación como páginas del sitio.
- `.editorconfig`: formato común de los archivos.
- `.gitignore`: evita subir archivos del sistema y configuraciones privadas.

## [20261125a] — 2026-11-25 · commit `67a239b`

### Agregado
- Regreso al inicio desde tres lugares:
  - el logo del menú, en escritorio;
  - "Inicio" en el menú del celular;
  - un botón flotante ↑ abajo a la derecha (`.btn-subir`).
- Los tres usan `volverInicio()`: fundido a negro, salto a la portada y fundido de regreso.

### Corregido
- En celular, el menú encogido ya no bloquea los toques en la esquina inferior derecha (`.is-shrunk .nav-links { pointer-events: none }`).

## [20261124e] — 2026-11-24 · commit `209a053`

### Cambiado
- "Desarrollos 4ward" y "Nuestro proceso es simple" pasan a ser las escenas 9 y 10 de la sección IA, con la misma transición que las demás. Se elimina la sección aparte `#ia-casos`.

## [20261124d] — 2026-11-24 · commit `18e7274`

### Corregido
- En celular, cuando el navegador esconde sus barras, la última escena de cada sección llega hasta abajo con su propio fondo (variable `--extra`). Antes se veía una franja de la sección siguiente.

## [20261124c] — 2026-11-24 · commit `52844db`

### Cambiado
- Todas las escenas se miden con el alto visible real de la pantalla (variable `--vh`) en lugar de `vh`.

### Corregido
- En iPhone con las barras de Chrome visibles, la portada se ve completa.
- El cambio de IA 03/06 a 04/06 ya se anima.

## [20261124b] — 2026-11-24 · commit `9374250`

### Agregado
- Formulario de contacto "Platiquemos de tu proceso" (botón en Proceso y en el pie), con `enviar.php` para Hostinger y respaldo `mailto:` en GitHub Pages.
- Página `aviso-de-privacidad.html` y aviso simplificado dentro del formulario.

### Cambiado
- Fotos nuevas: c1, c2, c3, d1, d3 y d4.
- Correo de contacto corregido a `rvertti@4wardcorp.com`.

### Corregido
- Portada en laptops con pantalla baja: el logo ya no tapa "Haz scroll para continuar".

## [20261124a] — 2026-11-24 · commit `579f3fe`

### Agregado
- Versión en los enlaces de CSS y JS (`?v=`) para que los navegadores no usen archivos viejos.

### Corregido
- "4WARD SOLUTIONS" ya no se parte en 2 líneas en Edge/Windows (tamaño en `cqw`).

## Antes del control de versiones — 2026-11-24

Rediseño del sitio original, en orden cronológico. Commits `4df0e38` a `1a1a923`.

- Sección **Experiencia** (antes "Pilares") con las 4 alianzas, y nueva sección **IA Aplicada**: encabezado, 6 frentes, Desarrollos 4ward y Proceso.
- IA convertida en escenas fijas, como el resto del sitio.
- **Ecosistema:** maqueta pentagonal de cristal con cada alianza señalada en su zona y etiquetas en vino.
- **Operaciones:** mapa de cristal con las 4 regiones señaladas en su punto.
- **Crecimiento:** portada blanca y 3 tarjetas que entran escalonadas; ajustes para celular chico y grande.
- Menú: lleva al inicio exacto de cada sección. Las tarjetas de Operaciones quedan al lado de su punto.
- Experiencia: un cuadro completo por movimiento. Nueva foto de Seguridad (p3).
- Pie de página con contacto real y legible; ícono y título de la pestaña.
- IA: escena "Cómo trabaja la IA en tu día a día". En Dilema, el cambio de escena ocurre a mitad del movimiento.
- Escenas calculadas con la altura real de cada parada.

## Sitio original — 2026-08-27 a 2026-09-05

Primera versión, subida manualmente a GitHub. Se conserva en la rama `respaldo-original` (commit `395ea74`).
