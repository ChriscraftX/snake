# Snake

Juego clásico de Snake en un único archivo HTML, sin dependencias ni build, instalable como aplicación (PWA).

## Jugar

- **Online:** https://chriscraftx.github.io/snake/
- **Local:** abre `snake.html` en el navegador.

## Instalar como app

Abre la web y usa la opción de instalar del navegador (o el botón **⤓ Instalar app** que aparece en la página):

- **Android / Chrome / Edge:** menú `⋮` → *Instalar aplicación* (o el botón de la barra de direcciones).
- **iPhone / iPad (Safari):** botón *Compartir* → *Añadir a pantalla de inicio*.
- **Escritorio (Chrome / Edge / Brave):** icono de instalar en la barra de direcciones.

Queda con su propio icono, se abre en ventana independiente (sin barra de direcciones) y funciona **sin conexión**.

## Controles

| Tecla | Acción |
| --- | --- |
| `←` `↑` `↓` `→` / `W` `A` `S` `D` | Mover |
| `Espacio` | Iniciar / pausar / reintentar |
| `Enter` | Iniciar / reintentar |
| `R` | Reiniciar |

En móvil:

| Gesto | Acción |
| --- | --- |
| Deslizar sobre el tablero | Mover |
| Tocar el tablero | Iniciar / pausar / reintentar |
| Botones del D-pad | Mover (botón central: iniciar / pausar) |

## Detalles

- Grid de 20×20 celdas, canvas escalado a la pantalla (nítido en HiDPI).
- La velocidad aumenta cada 10 puntos (hasta un mínimo).
- El récord se guarda en `localStorage`.
- Pausa automática al cambiar de pestaña o salir de la app.
- Bloquea el giro de 180° y encola los cambios de dirección.
- Responsive: se adapta a móvil vertical y horizontal, con safe-area de iOS.
- Vibración breve al comer en dispositivos que la soportan.
- PWA: instalable y funciona offline mediante service worker.

## Estructura

- `snake.html` — el juego completo (HTML + CSS + JS).
- `index.html` — redirección al juego para que la raíz del sitio funcione en GitHub Pages.
- `manifest.json` — datos de la app (nombre, iconos, modo ventana).
- `sw.js` — service worker: cachea el juego para uso sin conexión.
- `icons/` — iconos de la app (normal y maskable).
- `apple-touch-icon.png` — icono para iOS.
