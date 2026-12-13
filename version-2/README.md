# Mi primera página HTML - Versión 2.0

Segunda versión del clon de la página inicial de Mercado Libre, hecha solo con HTML5 y CSS, sin JavaScript.

Para verla, abrir `index.html` en el navegador.

## Contenido

- `index.html`: estructura de la página.
- `styles.css`: estilos.
- `capturas/`: vista en escritorio, en celular y con el menú abierto.
- `version-ia/`: versión hecha con otra herramienta, para la comparación.

## Qué cambió respecto a la versión 1.0

- Se usan etiquetas semánticas de HTML5: `header`, `nav`, `main`, `section`, `article` y `footer`.
- Los estilos se sacaron del HTML a un archivo `styles.css`. Ya no se usan etiquetas obsoletas como `font` o `center`, ni atributos de color.
- La maquetación se hace con Flexbox y Grid, y los colores se definen una sola vez con variables CSS.
- La página es responsive, con cortes en 1024, 768 y 480 px. En celular las tarjetas pasan a dos columnas y el menú se esconde.
- El carrusel y el menú de celular funcionan sin JavaScript:
  - **Carrusel:** usa tres `input type="radio"` y el selector `:checked`. Al marcar un punto, las diapositivas se desplazan con `transform`.
  - **Menú de celular:** usa un `input type="checkbox"` con un `label`. Cuando el checkbox está marcado, se muestra la barra de navegación.
- El campo de correo del final usa la validación propia del navegador (`type="email"` y `required`).

## Comparación con la versión hecha con IA

La versión de comparación se hizo con v0 (v0.app). Se le pidió la página de inicio de una tienda en línea latinoamericana con una marca inventada, "MercaTodo", en español y con colores amarillo y azul.

| | Versión 2.0 | Versión v0 (`version-ia/`) |
|---|---|---|
| Archivos | `index.html` y `styles.css` por separado | Un solo `index.html` con el CSS y el JavaScript dentro |
| Usa JavaScript | No | Sí: carrusel automático, tarjetas de producto, favoritos y mensajes emergentes |
| Iconos | Formas hechas con CSS | Librería Lucide |
| Imágenes | Bloques de color con el nombre de la categoría | Imágenes generadas para el carrusel |
| Carrusel | Cambia con los puntos (radio y `:checked`) | Cambia solo, con flechas, pausa y deslizamiento en celular |
| Responsive | 3 cortes: 1024, 768 y 480 px | 8 cortes, entre 960 y 420 px |
| Accesibilidad | Etiquetas `label`, `aria-label` y foco visible | Además, enlace para saltar al contenido y avisos con `aria-live` |
| Tamaño | 432 líneas en total | 497 líneas, pero unos 140 KB por las imágenes incrustadas |

### Diferencias

- La versión de v0 se parece más a la página real: muestra precios en cuotas, calificaciones, botón de favoritos y la cuenta regresiva de las ofertas. Para varias de estas cosas usa JavaScript.
- La versión 2.0 cumple la regla de la tarea de no usar JavaScript. Por eso el carrusel no avanza solo y las tarjetas están escritas directamente en el HTML.
- v0 pone todo en un solo archivo. Así es fácil de compartir, pero es más difícil de leer y de mantener que tener el HTML y el CSS separados.
- Al exportar la página de v0 en un solo archivo no se incluyen las fotos de los productos, que son archivos aparte (`img/*.png`). Por eso esas tarjetas se ven sin imagen.

### Ventajas

- **Versión 2.0:** no depende de ninguna librería ni de JavaScript, carga rápido y cada parte del código se puede explicar línea por línea.
- **Versión v0:** se hizo en pocos minutos, tiene más detalles visuales y más interacción, y trae buenas prácticas de accesibilidad.

## Repositorio

```bash
git clone https://github.com/juanmolineros-08/elect_desarrollo_app_web.git
```
