# Floripa · Guía de viaje (PWA)

Proyecto preparado para publicar en Vercel desde GitHub.

## Publicar
1. Descomprimí el ZIP.
2. En GitHub, creá un repositorio nuevo (por ejemplo `floripa-pwa`).
3. Subí **el contenido** de esta carpeta a la raíz del repositorio: `index.html`, `manifest.webmanifest`, `service-worker.js`, `vercel.json` y `icons/`.
4. En Vercel: **Add New → Project**, importá ese repositorio.
5. Dejá Framework Preset en **Other**, Build Command vacío y Output Directory `.` (o el valor predeterminado si Vercel lo detecta como sitio estático).
6. Tocá **Deploy**. Vercel te dará una URL HTTPS.
7. Abrí esa URL en el celular. En Android, Chrome → menú → **Instalar aplicación** / **Agregar a pantalla principal**. En iPhone, Safari → **Compartir** → **Agregar a pantalla de inicio**.

## Qué incluye
- La guía original `floripa_guia_v4.html`, convertida en `index.html`.
- Manifest e íconos para instalación.
- Service worker con caché básica de la aplicación y fallback de navegación.
- Configuración de cabeceras para Vercel.

## Límites importantes de esta primera versión
- El mapa Leaflet, los mosaicos, las fotos, las fuentes externas y las consultas a Open-Meteo necesitan internet; no se garantiza su uso sin conexión.
- La agenda y favoritas siguen guardándose en el almacenamiento local del navegador. No se sincronizan entre dispositivos.
- Esta versión **todavía no incluye el asistente de IA** ni una API/backend. Eso se agrega en una segunda etapa, sin exponer claves secretas en el HTML.
- Los datos, distancias, horarios, imágenes y accesos de la guía son orientativos; verificá condiciones y disponibilidad antes de viajar.

## Actualizaciones
Cada vez que subas cambios al repositorio, Vercel volverá a desplegar el sitio. El service worker se actualiza al detectar la nueva versión.
