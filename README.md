# Tienda SSH — catálogo ampliado

Catálogo web independiente publicado en GitHub Pages y conectado a Supabase; sin VPS y sin tocar la tienda principal.

- Selector frontal: **Servicios / Productos físicos**.
- Productos destacados, búsqueda, filtros, orden y consulta/pedido por WhatsApp.
- Cada tarjeta abre su ficha grande, con galería desplazable de hasta cinco fotos, descripción completa, precio y detalles; emojis preservados.
- Editor separado por tipo. Producto físico: variantes/talles/colores, stock y entrega. Servicio: duración/disponibilidad y condiciones.
- Fotos reducidas y convertidas a WebP en el navegador antes de guardarse.
- Nombre de tienda y título personalizables, con 20 temas de color.

## Modo demo
Acceso oculto con diez toques en el título y clave de prueba `admi1234`. Esa clave está intencionalmente visible en el código público. Productos, galerías y temas se guardan en el almacenamiento local del navegador donde se editan; no se sincronizan a otros celulares ni cambian el catálogo remoto. Las consultas privadas se ocultan en demo. No cargar información real ni datos de clientes.

## Base de datos
La migración `catalog_physical_featured_gallery_themes` añade a `catalog_products` los campos `catalog_type`, `featured`, `image_urls` (JSONB, máximo cinco por aplicación), `long_description` y `physical_details`, y crea `catalog_settings` con RLS. Se probó la lectura pública del esquema; no se probó todavía ninguna carga real de fotos o escritura admin.

El login productivo sigue requiriendo finalizar la confirmación de la cuenta administradora en Supabase. El acceso de demo no sustituye esa seguridad ni protege datos. Las escrituras productivas, el bucket y sincronización del panel solo deben usarse después de validar Auth y RLS de punta a punta.


Actualización móvil: acciones del panel en botones anchos apilados en pantallas pequeñas. La apariencia (claro/oscuro) se elige por separado del tema de color.
