# Tienda SSH — catálogo web y gestión privada

Web adaptable alojada en GitHub Pages, con catálogo público alimentado por Supabase y botones de consulta a WhatsApp. El proyecto está separado de la tienda existente y no utiliza VPS.

## Funciones
- Catálogo público: 18 servicios, precios, duración, categorías, búsqueda y consulta a WhatsApp.
- Panel de administración: enviar acceso por correo a la cuenta propietaria; editar, publicar/ocultar servicios; registrar y seguir consultas manuales.
- Datos de consultas protegidos con RLS y limitados a la cuenta propietaria. Los visitantes públicos solo pueden leer productos publicados.
- Sin carrito, cobro, importación de conversaciones de WhatsApp o seguimiento automático.

## Seguridad y operación
El catálogo es público y no debe contener datos personales ni secretos. Las consultas del negocio se registran manualmente en el panel. No usar ni distribuir contraseñas de servicios en el catálogo. Los precios y la disponibilidad son informativos y deben confirmarse.

Proyecto Supabase `la-clave-catalogo` independiente. Antes de declarar el panel listo para producción hay que verificar en navegador el login por correo y los permisos de edición; la API de Auth puede requerir permitir la URL de GitHub Pages en la configuración de redirect URLs del proyecto.

## Logos y marcas
Los SVG de Netflix, Gemini, Prime Video, Paramount+, YouTube, YouTube Music, Spotify, Apple TV, Crunchyroll, Canva, TIDAL y Picsart provienen de Simple Icons; consultar `https://github.com/simple-icons/simple-icons/blob/develop/DISCLAIMER.md`. CapCut, ViX, Disney+ y Flow proceden de Wikimedia Commons: `https://commons.wikimedia.org/wiki/File:Capcut-icon.svg`, `https://commons.wikimedia.org/wiki/File:ViX_Logo.svg`, `https://commons.wikimedia.org/wiki/File:Disney%2B_Original_Logo.svg` y `https://commons.wikimedia.org/wiki/File:Flow_logo_2021.svg`. No implica afiliación; Max y ChatGPT se muestran solo como texto porque no se verificó una marca de icono apropiada para esos nombres en este conjunto.
