# Landing de Papelitos

Página estática: solo HTML5 y CSS, sin JavaScript. Se sube tal cual a cualquier hosting estático.

Archivos: index.html (con el CSS en línea), fonts/ (Bagel Fat One y Nunito, subconjunto latino, autoalojadas),
og-image.png (1200x630 para compartir), icon-192.png, robots.txt y sitemap.xml.

## Cambiar antes de publicar (buscar y reemplazar)

- URL del juego: ya puesta, https://papelitos.tail5f8075.ts.net/ (todos los botones)
- Dominio de la landing: ya cambiado a https://papelitos.estudiomatsu.com/ (archivo CNAME incluido)
- https://www.linkedin.com/in/TU-PERFIL -> LinkedIn
- https://wa.me/57XXXXXXXXXX            -> WhatsApp (57 + número, sin espacios)

## Notas

- Paralaje y apariciones con animaciones ligadas al scroll de CSS (Chrome, Edge, Safari 26). En navegadores sin soporte
  la página se ve completa, sin el paralaje.
- Con "reducir movimiento" activado en el sistema, todas las animaciones se apagan.
- Sirve con compresión (gzip o brotli) y caché larga para fonts/ y og-image.png.
