# ¿Pasar Yuki a Rust? — segunda evaluación

**Fecha:** 2026-12-17 (la primera fue el 2026-11-26)
**Veredicto:** todavía no. Pero por primera vez hay un camino real, y conviene
volver a mirarlo cuando Tauri 3 salga estable.

## Qué cambió en tres semanas

**Tauri 2.13 (28-nov-2026) resolvió el bloqueo número uno.** Añadió
`profile_identifier` en `WebviewBuilder` y `WebviewWindowBuilder`: cada webview
puede tener su propia sesión aislada, que en Windows se traduce a un *named
profile* de WebView2 (abajo, `with_profile_name` de wry 0.56). Exige WebView2
Runtime 101 o mayor; los más viejos ignoran la opción. Eso es el equivalente de
los `persist:` de Electron, que es **toda** la arquitectura de Yuki: cada app
con su propia sesión. En noviembre esto no existía y por sí solo descartaba la
idea.

**Tauri 3 sigue en alfa y sin fecha.** El hito 3.0 iba por ~47 % el 14 de
diciembre, y el último tag es `3.0.0-alpha.6` del 6 de noviembre. La novedad
gorda de la 3 es `tauri-runtime-cef`: empotrar Chromium de verdad (CEF) en vez
de usar el WebView del sistema.

## Por qué sigue siendo que no

### 1. Las notificaciones de WhatsApp y Gmail

WebView2 solo deja al programa anfitrión interceptar las notificaciones
*no persistentes*, las del constructor `new Notification()`. Las que usan
WhatsApp Web y Gmail son las **persistentes**, las de
`ServiceWorkerRegistration.showNotification()`: WebView2 las pinta con su
propia interfaz y no se las pasa a la aplicación.

Para Yuki eso no es un detalle: media razón de ser de Yuki es que te llega el
aviso y al pulsarlo se abre la app correcta. Con WebView2 el aviso sale, pero
Yuki no se entera del clic.

### 2. Varias vistas en una ventana sigue siendo `unstable`

Toda la pantalla de Yuki es una ventana con una `WebContentsView` por app.
En Tauri 2 eso es la API multiwebview, que sigue detrás de la bandera
`unstable` de Cargo y a la que todavía le entran arreglos de foco en Windows en
la 2.13. Construir el producto entero sobre una API que los propios autores no
dan por cerrada es cambiar un problema conocido por uno desconocido.

### 3. CEF resuelve lo anterior, pero trae un problema peor

Con `tauri-runtime-cef` tendríamos Chromium completo y por tanto las
notificaciones y el resto. Dos pegas:

- Es alfa, dentro de una versión mayor alfa.
- En Windows los procesos de render corren **sin sandbox**: Tauri no consigue
  crear el broker del sandbox de Chromium desde la M138. Para una aplicación
  que guarda las sesiones iniciadas de Gmail y WhatsApp del usuario, eso no se
  acepta.

Y además, si volvemos a empaquetar Chromium, desaparece la razón de hacer el
cambio: el instalador vuelve a pesar lo mismo.

### 4. Electrobun no es Rust y tiene el mismo techo

Va por la 2.x y Windows x64 ya es oficial (ARM64 en beta), así que ha madurado.
Pero está escrito en TypeScript sobre Zig, usa igualmente el WebView del
sistema —o sea, el mismo WebView2 con los mismos límites— y un proyecto real
reporta que no puede reparentar una vista viva entre plataformas, que es justo
el modelo de pestañas de Yuki.

## Lo que costaría

Hoy Yuki son unas 7.000 líneas: 2.674 en `src/main`, 2.725 en el renderer, 552
en los preloads, 175 compartidas y 884 de traducciones. El renderer y los JSON
de idiomas se reaprovechan casi enteros. Lo que no se reaprovecha **nada** es
`src/main`, que es justo donde está todo lo difícil: 29 usos de `session`, 28
de `dialog`, 15 de `BrowserWindow`, 9 de `autoUpdater`, 7 de `safeStorage`, 6
de `WebContentsView`, más la bandeja, el menú contextual con el corrector, los
permisos por sitio y el bloqueo con PIN.

A eso hay que sumarle lo que no es código: el empaquetado NSIS multiidioma, el
`.appx` de la Microsoft Store y la cadena de auto-actualización con
`electron-updater`, que ya está funcionando y probada con usuarios reales.

## Lo que gana el usuario

Instalador y disco: mucho. Un Tauri sobre WebView2 baja de unos 120 MB a unos
pocos, porque el motor ya viene con Windows. Memoria: poco o nada; sigue siendo
Chromium corriendo, solo que el de Edge y compartido.

O sea: el premio real es el tamaño de la descarga. No es poco, pero no es lo
que la gente nos está pidiendo.

## Lo que no pude verificar

Lo digo porque pesa en la decisión y no quiero presentarlo como cerrado:

- Si WebView2 deja elegir el idioma del corrector ortográfico. Acabamos de
  arreglar eso en la 0.4.8 y no encontré documentación que lo confirme ni lo
  niegue.
- Cómo se manejan los permisos de cámara y micrófono por sitio desde wry.
- Si el empaquetado MSIX para la Store está resuelto en Tauri.

## Cuándo volver a mirarlo

Dos señales, cualquiera de las dos:

1. **Tauri 3 estable con CEF y con sandbox en Windows.** Ahí desaparecen a la
   vez el problema de las notificaciones y el de la API inestable.
2. **WebView2 expone las notificaciones persistentes** (hay una petición
   abierta en WebView2Feedback). Con eso, Tauri 2 sobre WebView2 pasa a ser
   viable de verdad y el premio del tamaño se cobra entero.

Mientras tanto, el trabajo que de verdad mueve la aguja en Yuki es lo de
siempre: que el `.appx` llegue a la Store y que los usuarios nos cuenten qué
les falta.

## Fuentes

- Hito 3.0 de Tauri: https://github.com/tauri-apps/tauri/milestone/5
- CEF en Tauri 3: https://v3.tauri.app/develop/cef/
- `profile_identifier` (PR #16054): https://github.com/tauri-apps/tauri/pull/16054
- Multiwebview `unstable`: https://v2.tauri.app/reference/javascript/api/namespacewebview/
- Notificaciones persistentes en WebView2: https://github.com/MicrosoftEdge/WebView2Feedback/issues/5800
- Electrobun: https://github.com/blackboardsh/electrobun
