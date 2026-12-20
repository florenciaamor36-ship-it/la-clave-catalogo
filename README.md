# Tienda SSH — catálogo y panel

Catálogo adaptativo en GitHub Pages, conectado a un proyecto Supabase separado. Sin VPS y sin modificar la tienda principal.

## Catálogo público
- 18 servicios indicados por el dueño; búsqueda, categorías, orden y carrito de consultas por WhatsApp.
- El panel se abre tocando diez veces seguidas el título del catálogo.

## Demo temporal
- Contraseña de demo: `admi1234`, deliberadamente incorporada al código para probar la interfaz y las funciones visuales. **No es un secreto y no sirve para proteger datos**: cualquiera puede inspeccionar el JS público.
- La demo guarda altas/ediciones/fotos en localStorage del navegador donde se abrió. No las sincroniza con Supabase ni con otros dispositivos, y no edita el catálogo publicado para visitantes.
- Modo demo oculta deliberadamente el tab de consultas privadas y no accede a leads. La carga de fotos se convierte a JPEG en el navegador y se almacena localmente. No usar datos reales de clientes ni secretos.
- Para salir de demo, usar “Salir”; el navegador conservará productos de demo hasta borrar sus datos locales.

## Producción (todavía no operativa)
- Existe un flujo de acceso Supabase Auth por contraseña con sesión firmada y las escrituras están pensadas para seguir protegidas por RLS. No poner contraseña en el código o almacenar una clave compartida allí.
- El intento anterior de crear la cuenta administradora quedó pendiente de confirmación por email; por eso la autenticación real aún no está probada. Las escrituras reales y leads permanecen protegidos.
- El bucket de fotos muestra públicamente las imágenes necesarias para el catálogo; escritura únicamente por sesión autenticada autorizada.

El catálogo no cobra pagos ni sincroniza pedidos o conversaciones de WhatsApp.
