# La Clave Argentina — catálogo digital (MVP)

Demo pública mobile-first, servida como sitio estático. No modifica ni comparte código con la tienda principal.

## Incluido en esta primera prueba
- Catálogo de ejemplo con búsqueda y filtros por categoría.
- Enlaces de consulta por WhatsApp.
- Diseño adaptable a celular y escritorio.

## Aún no incluido
- Productos, fotos, precios ni stock reales.
- Inicio de sesión, panel privado, edición de productos o seguimiento de clientes.
- Carrito, pagos, inventario o persistencia de consultas.

La demo estática no debe recibir datos privados. Para el panel multiusuario se necesita backend autenticado y un esquema de permisos; no se deben poner secretos en el repositorio.

## Editar la demo
Los productos de ejemplo y sus categorías se encuentran al principio del bloque `<script>` de `index.html`. Reemplazar antes de presentar como catálogo real. El número de WhatsApp también aparece en los enlaces `wa.me`.

## Publicación
GitHub Pages desde `main` / raíz (`/`). No requiere un servidor propio para esta demo.
