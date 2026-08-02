# Mapa de Establecimientos Educacionales

Sitio web para que los apoderados encuentren fácilmente los establecimientos
educacionales más cercanos a su hogar en las comunas de **La Pintana, El
Bosque, San Bernardo y Calera de Tango**.

Permite ingresar una dirección, ver un mapa con los 116 establecimientos
(escuelas, liceos, jardines y salas cuna), y obtener una lista ordenada por
distancia con tiempo estimado caminando y en auto.

## Datos

- Nómina de establecimientos, RBD y comuna: fuente interna.
- Coordenadas de escuelas y liceos: [Directorio Oficial de Establecimientos
  Educacionales (Mineduc)](https://datosabiertos.mineduc.cl/).
- Coordenadas de jardines y salas cuna: catastro de Jardines Infantiles JUNJI
  ([Geoportal Chile](https://geoportal.cl/)).
- Direcciones de referencia: geocodificación inversa vía OpenStreetMap
  Nominatim (pueden diferir levemente de la dirección oficial).

Tres jardines sin coordenada oficial (por ser establecimientos nuevos) quedan
marcados como ubicación aproximada, pendientes de verificación.

## Estado

Prototipo en desarrollo. Las distancias mostradas son en línea recta
(no isócronas ni rutas reales todavía).

## Stack

Sitio estático (HTML/CSS/JS), sin backend. Usa
[Leaflet](https://leafletjs.com/) + [OpenStreetMap](https://www.openstreetmap.org/)
para el mapa y [Nominatim](https://nominatim.org/) para geocodificar
direcciones.
