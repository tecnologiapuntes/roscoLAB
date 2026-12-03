# SEO de ROSCO LAB V3.0.1

## 1. Comprueba la dirección antes de publicar

URL oficial confirmada por el titular y accesible en la web pública:

https://tecnologiapuntes.github.io/roscoLAB/

Si la dirección real es otra, NO envíes el sitemap con esta URL. Sustituye el prefijo anterior por la dirección HTTPS real, con barra final, en `src/shell.html`, `guia-rosco.html`, `sitemap.xml` y `robots.txt`. Ejecuta `python build.py` para regenerar `index.html` (o sustituye el mismo prefijo directamente en `index.html` si no tienes Python). Los enlaces relativos del juego no necesitan cambios. Mantén el mismo origen y no borres los datos locales.

## 2. Publica

Haz una copia de seguridad de tus roscos. Copia los archivos y carpetas del ZIP a la raíz del mismo repositorio de GitHub Pages, haz Commit y Push. No borres archivos de verificación de Google que ya existan. Comprueba que se muestra V3.0.1 y que funcionan:

- https://tecnologiapuntes.github.io/roscoLAB/
- https://tecnologiapuntes.github.io/roscoLAB/sitemap.xml
- https://tecnologiapuntes.github.io/roscoLAB/guia-rosco.html
- https://tecnologiapuntes.github.io/roscoLAB/assets/rosco-lab-social.png

## 3. Google Search Console

1. Abre https://search.google.com/search-console/ y elige Añadir propiedad → Prefijo de URL. Introduce la URL pública completa, con barra final.
2. Verifica la propiedad si Google lo solicita. Para GitHub Pages puedes descargar el archivo HTML de verificación que proporciona Google y subirlo a la raíz del repositorio. Después de desplegar, pulsa Verificar. Si ya tienes una propiedad verificada que cubre esa URL, puedes utilizarla.
3. En Sitemaps, introduce `sitemap.xml` (o la URL completa que corresponda) y pulsa Enviar.
4. Inspecciona la URL principal y la guía pública. Solicita indexación después de comprobar que están accesibles. Supervisa el estado de indexación posteriormente.

El sitemap contiene dos URL reales, no los fragmentos # de la aplicación. Google decide qué indexa y cómo muestra los títulos y descripciones. El sitemap no garantiza indexación ni mejores posiciones.

## 4. robots.txt en GitHub Pages

El robots.txt efectivo se encuentra en la raíz del host: `https://tecnologiapuntes.github.io/robots.txt`, no en `/roscoLAB/robots.txt`. Se incluye una copia informativa en este paquete. Si controlas el sitio raíz, añade a su robots.txt existente esta línea, sin borrar las reglas ni los sitemaps de otros proyectos:

```
Sitemap: https://tecnologiapuntes.github.io/roscoLAB/sitemap.xml
```

Si no dispones de acceso al sitio raíz, basta con enviar el sitemap de ROSCO LAB en Search Console; no es necesario crear otro repositorio para ello.

## 5. Qué se ha añadido

- Título y descripción únicos, URL canónica y meta robots.
- Open Graph y Twitter Card; imagen social PNG 1200 × 630 y favicon PNG 96 × 96.
- JSON-LD WebApplication (gratuita, sin valoraciones inventadas) y WebPage para la guía. No se garantiza un resultado enriquecido.
- Texto de presentación en el HTML inicial y visible también en la aplicación. Guía pública HTML enlazada desde Inicio; ningún apartado nuevo en el menú.
- El HTML autónomo elimina las etiquetas de la web pública y lleva meta noindex si se aloja en un servidor. No incorpora la guía ni depende del favicon externo.
- Sin scripts de analítica ni cambios de almacenamiento o motor de juego.

## 6. Pruebas y límites

Verificados: XML y correspondencia de las dos URL con sus canonical, Open Graph y JSON-LD; existencia de los archivos; sintaxis JavaScript (Node); identidad byte a byte del catálogo, plantillas y edición Andalucía con V3.0; Inicio, creación y biblioteca en Chromium cargando el HTML directamente con almacenamiento simulado; generación de HTML autónomo y ausencia de etiquetas SEO públicas en ese archivo; contenido visible sin JavaScript y guía móvil sin desbordamientos. La URL principal pública se ha comprobado con la V3.0. Queda pendiente comprobar el despliegue de la V3.0.1, la indexación en Google, Search Console y las vistas previas reales de WhatsApp/X. El informe de V3.0 sigue disponible en `PRUEBAS_V3.md`.

Documentación oficial:
- https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap?hl=es
- https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics?hl=es
- https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt?hl=es
