# Floripa · Tu viaje (PWA)

## Publicar en Vercel
1. Descomprimí este ZIP.
2. Subí **el contenido** de esta carpeta a la raíz del repositorio GitHub.
3. En Vercel importá el repositorio con Framework Preset **Other**, Build Command vacío y Output Directory `.`.
4. Deploy. Abrí la URL HTTPS en el celular e instalá la PWA desde el menú del navegador.

## Cambios incluidos
- Navegación por pantallas: Inicio, Playas, Trilhas, Comer, Pronóstico, Agenda y Explorar.
- Conversor BRL → USD con cotización automática.
- Voucher de vuelo guardado localmente en el dispositivo mediante IndexedDB.
- Mapa general y mapa de restaurantes con Leaflet + CARTO, sin API key.
- Trilhas con fotografías externas del recorrido o del paisaje de llegada.
- Restaurantes ordenados por distancia, con barrio, tipo de cocina y rango de precio orientativo.
- Pronóstico de clima y oleaje por playas/destinos. La temperatura media orientativa y el acceso a balneabilidad oficial quedan en las fichas de playa.
- Agenda compacta en columnas.

## A tener en cuenta
- Fotos, mapas, cotización y pronósticos requieren conexión a internet. Las imágenes de restaurantes son ilustrativas; el enlace de cada local abre su ubicación y fotos publicadas.
- Los rangos de precios son orientativos, no precios verificados en tiempo real.
- El voucher se guarda solo en el navegador/dispositivo donde lo cargues; no se sincroniza ni se sube a un servidor.
- La agenda y favoritos también son locales.
- El mapa no requiere API key: usa mosaicos públicos de CARTO/OpenStreetMap.
- El asistente de IA todavía no está integrado.
