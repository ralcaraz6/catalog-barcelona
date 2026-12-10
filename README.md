# Catálogo Barcelona

Primera versión (v1) del catálogo móvil de oportunidades de alquiler en Barcelona.

**Site:** https://ralcaraz6.github.io/catalog-barcelona/

## Qué es

Una web estática (un solo `index.html`, sin dependencias ni build) pensada para móvil:

- Filtros por zona, tipo (habitación / piso / coliving) y precio máximo.
- Una tarjeta por oportunidad con galería de fotos amplia (deslizable), rango de precios y chips de características.
- Botón "Me interesa" por tarjeta que abre WhatsApp con un mensaje ya redactado.
- Mensaje permanente: sin comisiones ocultas.

## Estado: demo

El catálogo real está **vacío a propósito**. Las tarjetas visibles son datos de ejemplo,
marcadas como "Vista previa del diseño". Ninguna es una oferta real.

Para publicar una oportunidad real hace falta:

1. Confirmación del operador de que la oferta está disponible.
2. Precios/rangos confirmados por escrito.
3. Fotos con permiso de publicación.
4. Número de WhatsApp de contacto aprobado para aparecer en la web.

## Cómo añadir inventario

Editar el array `OPORTUNIDADES` en `index.html` (ahora vacío) con el mismo formato
que el array `DEMO`, y poner el número en `CONTACT_WHATSAPP` (formato internacional
sin "+"). Quitar la sección `catalogo-demo` cuando haya inventario real.

## Despliegue

GitHub Pages, rama `main`, carpeta raíz. Cada push a `main` republica la web.
