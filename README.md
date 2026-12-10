# Catálogo Barcelona

Web de catálogo móvil de opciones de alquiler en Barcelona.

**Site:** https://ralcaraz6.github.io/catalog-barcelona/

## Qué es

Una web estática (un solo `index.html`, sin dependencias ni build) pensada para móvil:

- Filtros por zona y tipo.
- Una tarjeta por opción con galería deslizable (hueco para muchas fotos), datos públicos
  del operador y enlace a su web oficial.
- Botón "Me interesa" por tarjeta: selección local en el navegador. La barra inferior
  copia la selección al portapapeles para que el visitante la envíe por WhatsApp.
  No envía nada a ningún servidor.
- Mensaje permanente: sin comisiones ocultas.

## Estado

Las opciones publicadas son operadores reales con datos públicos verificables (con la URL
de origen en cada ficha), marcadas "A confirmar": no son inventario confirmado ni ofertas.
Disponibilidad y precio se confirman con el operador cuando alguien muestra interés.

Las fotos de las tarjetas son ilustrativas de Unsplash (licencia libre), marcadas en la propia
imagen como "Fotos ilustrativas · no son del alojamiento". Sustituirlas por fotos reales solo
con permiso verificado del operador.

Pendiente para publicar más:

1. Fotos reales de cada opción: requieren permiso del operador.
2. Precios reales verificados (La Fabrica &Co publica "desde 1.724 €/mes" en su web).
3. Número de WhatsApp de contacto, si se quiere botón directo (aprobación del propietario).

## Cómo añadir opciones

Editar el array `OPCIONES` en `index.html` con el mismo formato. Cada opción necesita
datos públicos verificables; marcar con el badge "A confirmar" hasta tener inventario
confirmado por escrito.

## Despliegue

GitHub Pages, rama `main`, carpeta raíz. Cada commit a `main` republica la web.
