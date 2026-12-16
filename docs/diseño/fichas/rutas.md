# Ficha: Rutas (rutas.html)
 
## Capturas
- 02-rutas-desktop.png, 02-rutas-movil.png, 02-rutas-vacio-desktop.png
 
## Datos
Array RUTAS exportado desde js/datos/rutas.js. Cada ruta:
- id (string), nombre (string), zona (string)
- distanciaKm (number), desnivelM (number), duracionH (number)
- dificultad: 'facil' | 'moderada' | 'dificil'
- imagen (ruta relativa), alt (texto alternativo)
- proximaSalida (fecha ISO, p. ej. "2027-03-14")
 
## Comportamiento
- Las tarjetas se generan desde los datos con createElement o usando Template en el HTML
  (nunca con innerHTML a partir de datos).
- El buscador filtra por nombre y zona mientras se escribe, sin
  distinguir mayúsculas ni tildes.
- El buscador y el selector se combinan (condición Y).
- El contador "N rutas" se actualiza con cada filtro.
- Sin resultados: estado vacío con un botón "Quitar filtros".
- Al pulsar una tarjeta se abre <dialog> con el detalle
  (showModal); se cierra con un botón o con Escape.
 
## Accesibilidad
- Contador dentro de un aria-live="polite".
- Cada tarjeta es un <article> con un <button> para abrir el detalle.
- Al cerrar el diálogo, el foco vuelve a la tarjeta que lo abrió.
