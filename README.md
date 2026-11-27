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

## Detalles

- Grid de 20×20 celdas, canvas con soporte HiDPI.
- La velocidad aumenta cada 10 puntos (hasta un mínimo).
- El récord se guarda en `localStorage`.
- Pausa automática al cambiar de pestaña.
- Bloquea el giro de 180° y encola los cambios de dirección.

## Estructura

- `snake.html` — el juego completo (HTML + CSS + JS).
- `index.html` — redirección al juego para que la raíz del sitio funcione en GitHub Pages.
