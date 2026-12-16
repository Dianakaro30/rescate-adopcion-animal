# Actividad 5 — Librería de componentes UI

Sistema de Control de Rescate y Adopción Animal. CSS3 puro, sin dependencias externas.
Abra `index.html` en el navegador. Los botones del catálogo son muestras visuales, no realizan operaciones sobre casos reales.

Para reutilizar la hoja, agregue un enlace `link rel="stylesheet"` a `style.css` en el `head` de su HTML.

| Clase | Uso |
|---|---|
| `.btn .btn-primario` | Acción principal |
| `.btn .btn-secundario` | Acción secundaria |
| `.btn .btn-peligro` | Acción de peligro |
| `.campo`, `.control` | Etiqueta y campo de entrada/select/textarea |
| `.tarjeta` | Contenedor de información |
| `.etiqueta .urgencia-alta`, `.urgencia-media`, `.urgencia-baja` | Prioridad del caso |

Ejemplo: `<button class="btn btn-primario" type="button">Registrar</button>`.
Cambie las variables de `:root` para modificar la paleta global. Use Tab para comprobar el foco y reduzca la ventana para revisar el comportamiento móvil.
