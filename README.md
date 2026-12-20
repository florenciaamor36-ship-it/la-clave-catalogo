# Tienda SSH — catálogo web y gestión privada

Catálogo adaptable alojado en GitHub Pages con Supabase en un proyecto separado. No usa VPS ni modifica la tienda actual.

## Vidriera pública
- 18 servicios y precios dados por el dueño.
- Búsqueda, filtros, fichas con duración/detalle e imágenes de marca.
- Los botones preparan consultas por WhatsApp; disponibilidad y condiciones se confirman antes del pago.

## Panel preparado
- Añadir/editar servicios, precio, categoría, duración, descripción y orden.
- Cargar una foto JPG/PNG/WebP (máx. 5 MB) por ficha. La lectura de las fotos es pública para mostrarlas en el catálogo; la carga/edición/borrado del bucket queda restringida por RLS al usuario autenticado cuyo email coincide con la cuenta propietaria.
- Registrar consultas manuales y seguir su estado, con datos privados limitados por RLS al propietario.
- El listado público de productos solo devuelve elementos publicados.

## Bloqueo conocido
El proyecto Supabase responde `otp_disabled` al pedir login por email. No se pudo habilitar la configuración Auth con los permisos disponibles. El panel está implementado, pero todavía no se debe considerar operativo ni registrar clientes hasta habilitar Auth y probar un ingreso real.

No hay carrito, cobro, importación de mensajes ni seguimiento automático desde WhatsApp. No cargues contraseñas de plataformas ni datos privados en la tienda pública.

## Logos
Los logos identifican las marcas, no implican afiliación. La mayoría de SVG proviene de Simple Icons (`https://github.com/simple-icons/simple-icons/blob/develop/DISCLAIMER.md`); CapCut, ViX, Disney+ y Flow se basan en archivos de Wikimedia Commons, enlazados en el historial del repo. Max y ChatGPT se muestran como texto.
