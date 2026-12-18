# Spike Tauri: cuánto se ahorra de verdad en disco y RAM

**Fecha:** 2026-12-18
**Resultado:** el disco baja mucho. **La RAM no baja nada.**

## Cómo se midió

Dos programas que hacen exactamente lo mismo, para que la comparación sea justa:

- **Spike Tauri** (`D:\SandBox\yuki-tauri-spike`): Rust 1.100, Tauri 2.13.1,
  wry 0.58.2, WebView2. Una ventana de 1400×900 con dos webviews hijas,
  `web.whatsapp.com` y `mail.google.com`, cada una con su
  `profile_identifier` distinto.
- **Espejo Electron**: el mismo Electron 35 que usa Yuki, una `BrowserWindow`
  con dos `WebContentsView`, las mismas dos URLs, cada una con su
  `persist:` propio.

Las dos con perfil limpio y sin sesión iniciada, medidas 50 segundos después de
arrancar, sumando el árbol completo de procesos.

## RAM

| | Procesos | Working set | Memoria privada |
|---|---|---|---|
| Electron (Yuki) | 7 | 894 MB | 561 MB |
| Tauri + WebView2 | 11 | 922 MB | 583 MB |

**No hay ahorro. Tauri salió un 3 % peor y con cuatro procesos más.**

Y tiene su lógica: lo que gasta la memoria es Chromium renderizando Gmail y
WhatsApp, y Chromium está en los dos lados. Electron trae el suyo; Tauri usa el
de Edge. Cambia de quién es, no cuánto consume.

## Disco

| | |
|---|---|
| Yuki instalado | 287,6 MB |
| Instalador de Yuki (NSIS) | 82,8 MB |
| Paquete de la Store (.appx) | 120,1 MB |
| **Spike Tauri (ejecutable)** | **8,4 MB** |

Ahí el ahorro es real: **34 veces menos en disco y una descarga 9 veces más
chica**.

Con un asterisco: el runtime de WebView2 ocupa 1.144 MB en este equipo. No lo
pagamos nosotros —viene con Windows y lo comparte con Edge— pero desde el punto
de vista del disco del usuario no desaparece nada, solo deja de ser nuestro.

## De yapa, lo que apareció mientras corría

- **El aislamiento de sesiones funciona.** `profile_identifier` hace lo que
  promete: cada webview con su `localStorage` y su sesión.
- **Los permisos funcionan:** `on_permission_request` recibe las peticiones y
  se pueden conceder o denegar desde el host.
- **Los scripts inyectados viven en el mundo de la página, no aislados como el
  preload de Electron.** La sonda avisaba al host por `fetch` a `127.0.0.1`:
  Gmail la dejó pasar y **WhatsApp no** (su CSP). En Electron eso no pasa
  porque el preload corre en un mundo aparte, fuera del alcance del CSP del
  sitio. No es un detalle menor: media Yuki se apoya en el preload.
- Confirmado leyendo el código de los crates: wry **no tiene nada de corrector
  ortográfico** (cero coincidencias de «spell» en todo `wry-0.58.2/src`), y
  Tauri **no expone** `with_new_window_req_handler`, que es el equivalente del
  `setWindowOpenHandler` sobre el que está construido el clic al navegador de
  la 0.4.6.

## Conclusión

Si el objetivo era bajar la RAM, **Tauri no sirve**: el gasto es de Chromium y
Chromium sigue ahí. Si el objetivo fuera solo que la descarga pese 9 MB en vez
de 83 MB, se consigue — pero a cambio de reescribir `src/main` entero en Rust,
perder el preload aislado, perder el corrector y tener que parchear Tauri para
recuperar el manejo de enlaces.

No compensa.

El camino para bajar la RAM de Yuki no es cambiar de framework: es dejar de
tener varias instancias de Chromium abiertas a la vez (descargar las apps que
no se usan, suspender pestañas en segundo plano). Eso se hace en Electron, hoy,
sin reescribir nada.
