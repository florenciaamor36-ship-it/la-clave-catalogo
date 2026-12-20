# Tienda SSH — catálogo web y gestión privada

Catálogo adaptable alojado en GitHub Pages, con datos del catálogo almacenados en un proyecto Supabase separado. No utiliza VPS y no modifica la web principal.

## Funciones en la web pública
- 18 servicios, precios facilitados por el dueño, duración, categorías y logos identificativos.
- Búsqueda, filtros y consulta por WhatsApp.
- Los productos publicados se leen de Supabase; hay un fallback local si la API no responde.

## Panel privado preparado (autenticación pendiente)
- Edición/publicación de productos.
- Registro manual, estado y seguimiento de consultas.
- Tablas `catalog_products` y `catalog_leads` con RLS; los visitantes solo pueden leer productos publicados, y no pueden leer consultas. Las modificaciones privadas están limitadas por política al correo propietario `florenciaamor36@gmail.com`.
- **Bloqueo actual:** el proyecto Supabase responde `otp_disabled` para el login por email. No se pudo cambiar la configuración de Auth con los permisos disponibles. El panel informa el bloqueo y todavía no se debe considerar operativo; hace falta habilitar autenticación por email en la configuración del proyecto y luego probar un inicio de sesión completo.

No hay carrito, cobro integrado, importación de conversaciones ni seguimiento automático de WhatsApp. Las consultas se registran manualmente en el panel cuando el acceso esté habilitado. No pongas contraseñas de servicios ni datos personales en el catálogo público. Precios/disponibilidad deben confirmarse.

## Marcas y logos
Logos identificativos embebidos localmente. La mayoría de iconos proviene de Simple Icons; consultar `https://github.com/simple-icons/simple-icons/blob/develop/DISCLAIMER.md`. CapCut, ViX, Disney+ y Flow provienen de Wikimedia Commons: `https://commons.wikimedia.org/wiki/File:Capcut-icon.svg`, `https://commons.wikimedia.org/wiki/File:ViX_Logo.svg`, `https://commons.wikimedia.org/wiki/File:Disney%2B_Original_Logo.svg` y `https://commons.wikimedia.org/wiki/File:Flow_logo_2021.svg`. No implica afiliación. Max y ChatGPT aparecen como texto, no como logotipos.
