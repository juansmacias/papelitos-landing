# Landing de Papelitos

Página estática: solo HTML5 y CSS, sin JavaScript. Se sube tal cual a cualquier hosting estático.

Archivos: index.html (con el CSS en línea), fonts/ (Bagel Fat One y Nunito, subconjunto latino, autoalojadas),
og-image.png (1200x630 para compartir), icon-192.png, robots.txt y sitemap.xml.

## Cambiar antes de publicar (buscar y reemplazar)

- https://jugar.papelitos.example.com/  -> URL real del juego (todos los botones)
- https://papelitos.example.com/        -> dominio de la landing (canonical, og, JSON-LD, robots, sitemap)
- https://www.linkedin.com/in/TU-PERFIL -> LinkedIn
- https://wa.me/57XXXXXXXXXX            -> WhatsApp (57 + número, sin espacios)

## Notas

- Paralaje y apariciones con animaciones ligadas al scroll de CSS (Chrome, Edge, Safari 26). En navegadores sin soporte
  la página se ve completa, sin el paralaje.
- Con "reducir movimiento" activado en el sistema, todas las animaciones se apagan.
- Sirve con compresión (gzip o brotli) y caché larga para fonts/ y og-image.png.
