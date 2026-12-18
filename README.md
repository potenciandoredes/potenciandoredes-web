# Potenciando tus redes sociales — Agencia creativa de marketing digital

Sitio estático (varias páginas HTML) para publicar en GitHub Pages con el dominio **potenciandoredes.com**.

## Archivos
- `index.html`: el sitio completo en una sola página (servicios, cómo trabajamos, sobre mí, preguntas y contacto).
- `planes.html`: página aparte con los planes, el aviso de Cyber Month y los precios; se llega con el botón "Conocé nuestros planes".
- `portfolio.html` y carpeta `portfolio/`: recorrido profesional, herramientas, feed corporativo y stories.
- `links/index.html`: página de links (Instagram, mail y LinkedIn) a la que apunta el QR: potenciandoredes.com/links
- `og-image.png`: imagen que se muestra al compartir el link en WhatsApp, LinkedIn y redes.
- `CNAME`: indica el dominio personalizado. No lo borres.
- `.nojekyll`: evita que GitHub procese el sitio con Jekyll.
- `robots.txt` y `sitemap.xml`: ayudan a que Google encuentre el sitio.

## Pasos para publicarlo
1. Crear un repositorio público en GitHub (por ejemplo `potenciandoredes`) y subir estos archivos a la raíz.
2. Settings > Pages > Deploy from a branch > rama `main` y carpeta `/ (root)`.
3. En "Custom domain" escribir `potenciandoredes.com` y guardar.
4. En el panel del dominio, cargar 4 registros A en `@` (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153), 4 AAAA en `@` (2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153) y un CNAME `www` hacia `TU-USUARIO.github.io`.
5. No borrar los registros MX ni TXT (son los del correo).
6. Cuando GitHub confirme el dominio, tildar "Enforce HTTPS".
