# Ficha: Inicio (index.html)

## Capturas
- 01-inicio-desktop.png, 01-inicio-movil.png

## Secciones (de arriba abajo)
1. Cabecera común (logotipo, navegación y botón de tema).
2. Portada: foto panorámica, distintivo de la próxima salida, h1
   "Caminamos juntos desde 2009", subtítulo y botón "Ver próxima salida".
3. Próximas salidas: 3 tarjetas.
4. Sobre el club: texto breve y 3 cifras destacadas.
5. Pie común: contacto, redes y aviso legal.

## Datos
- Rutas: array RUTAS exportado desde js/datos/rutas.js (campos en
  rutas.md).
- Cifras fijas del club: 180 socios y 52 salidas al año.
- Número de rutas: se calcula con RUTAS.length (no se escribe a mano).
- Contacto: info@senderosdelsur.example · Redes: @senderosdelsur

## Comportamiento
- Próximas salidas: rutas con proximaSalida igual o posterior a hoy,
  ordenadas por fecha ascendente; se muestran las 3 primeras.
  - Si hay menos de 3, se muestran las que haya.
  - Si no hay ninguna: "No hay salidas programadas por ahora." con un
    enlace a rutas.html.
- El distintivo de la portada muestra la salida más cercana:
  "Próxima salida: domingo, 14 de marzo · Sierra de la Pedriza".
- Fechas en formato largo en español con toLocaleDateString('es-ES',
  { weekday: 'long', day: 'numeric', month: 'long' }).
- Las fechas ISO se convierten a fecha local con
  new Date(`${proximaSalida}T00:00:00`): new Date('2027-03-14') la
  interpreta en UTC y en algunos husos horarios mostraría el día anterior.
- Cada tarjeta enlaza a inscripcion.html con el texto
  "Apuntarse a esta salida".
- El botón "Ver próxima salida" lleva a rutas.html.

## Accesibilidad
- Un único h1 (el titular de la portada). "Próximas salidas" y
  "Sobre el club" son h2; el nombre de cada ruta, h3.
- El texto sobre la foto de portada cumple contraste AA gracias a una
  capa oscura semitransparente sobre la imagen.
- La foto de portada lleva alt descriptivo; las fotos de las tarjetas,
  el campo alt de cada ruta.
- Los enlaces "Apuntarse a esta salida" se distinguen para un lector de
  pantalla: el nombre de la ruta se añade como texto solo para lectores
  (clase .visually-hidden), por ejemplo "Apuntarse a esta salida:
  Sierra de la Pedriza".
- Las cifras del club se marcan con una lista de definiciones
  (<dl>, <dt>, <dd>).