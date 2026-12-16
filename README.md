# Floripa · PWA personal

Guía de viaje para Florianópolis, optimizada para celular y desplegable en Vercel.

## Publicar / actualizar

1. Subí el contenido de esta carpeta a la raíz del repositorio GitHub `floripa-pwa`.
2. Confirmá los cambios con **Commit changes**.
3. Vercel detecta el commit y vuelve a desplegar el sitio.

Configuración Vercel: Framework Preset `Other`, Build Command vacío, Output Directory `.` y Root Directory `/`.

## Funciones

- Secciones independientes: Inicio, Playas, Trilhas, Comer, Agenda y Explorar.
- Mapas Leaflet con mosaicos de OpenStreetMap, sin API key; requieren conexión.
- Conversor BRL → USD con cotización consultada en Frankfurter (sin API key).
- Acceso rápido a la dirección del alojamiento.
- Vuelos: resumen de tramos y almacenamiento local del voucher en IndexedDB del dispositivo.
- Fotos con imágenes alternativas si falla la fuente original.
- Agenda y favoritos guardados localmente en cada dispositivo.

## Privacidad del voucher

No subas el PDF del pasaje a un repositorio público. El voucher contiene nombres y datos de identificación/reserva. Descargalo en el teléfono y cargalo desde **Vuelos / voucher → Guardar voucher en este teléfono**. El archivo queda en el almacenamiento local del navegador y no se envía a GitHub ni a Vercel. Si borrás los datos del navegador, puede perderse.

## Límites

- Los mapas, fotos y conversión de moneda necesitan internet.
- Las fotos remotas pueden cambiar o dejar de estar disponibles; hay imágenes alternativas.
- La agenda, favoritos y voucher se guardan por dispositivo; no se sincronizan entre teléfonos.
- El conversor usa una cotización de referencia, no una cotización bancaria ni de tarjeta.


### Mapa actualizado
La app usa MapLibre GL JS con el estilo Positron de OpenFreeMap (`https://tiles.openfreemap.org/styles/positron`) a través del adaptador oficial MapLibre GL Leaflet. No usa `tile.openstreetmap.org`, CARTO ni una API key. Se requiere conexión a internet. Atribución cartográfica incluida por el estilo.
