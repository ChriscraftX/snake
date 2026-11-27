# Snake

Juego clásico de Snake en un único archivo HTML, sin dependencias ni build.

## Jugar

- **Online:** https://chriscraftx.github.io/snake/
- **Local:** abre `snake.html` en el navegador.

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

## Estructura

- `snake.html` — el juego completo (HTML + CSS + JS).
- `index.html` — redirección al juego para que la raíz del sitio funcione en GitHub Pages.
