# 28 Días de Hierro

Web estática. No necesita instalar ni compilar nada.

| Dirección | Archivo | Qué es |
|---|---|---|
| `/` | `index.html` | Landing en inglés, con precios en dólares (el ebook está en español y la página lo aclara) |
| `/es` | `es.html` | La misma landing en español, con precio según el país |
| `/recluta` | `recluta.html` | Versión que empieza con el test |
| `/recluta/oferta` | `recluta/oferta.html` | La misma, directo en la oferta |

## Subirla a Vercel
1. En Vercel: **Add New > Project** e importar este repositorio.
2. Framework: **Other**. Dejar vacíos el comando de build y la carpeta de salida.
3. **Deploy**.

Si se conecta al proyecto que ya existe, la portada actual (`/`) se reemplaza por la landing nueva en inglés.

## Para editar
- **Precios y links de pago (Whop):** buscar `PRECIOS` y `CHECKOUT`. Hay que cambiarlos en los cuatro HTML.
- **Píxel de Meta:** en `recluta.html` y `recluta/oferta.html`, poner el ID en `const PIXEL=''`. `index.html` y `es.html` todavía no lo tienen.
- **Titular según el anuncio:** agregar al link `?a=edad`, `lunes`, `gimnasio`, `trabajo`, `vuelta`, `constancia` o `comida`.
- **Fotos de la landing:** están en `img/l`. Hay que subir la carpeta completa, no solo el HTML.
- **Reseñas:** en `index.html` y `es.html` están ocultas hasta confirmar que son de compradores reales. Para mostrarlas, buscar `id="resenas" hidden` y borrar `hidden`.

Después de publicar, abrir los botones de pago y comprobar que cada uno lleve al producto correcto.
