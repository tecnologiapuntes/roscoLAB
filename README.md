# ROSCO LAB V3.0.1 · Tecnología Insti

Actualización de SEO de la V3.0 (versión de consolidación de la V2.23). Web estática para preparar y jugar a roscos educativos. No requiere cuenta ni clave API propia. La generación mediante servicios externos es opcional y está sujeta a sus condiciones.

## Publicar o actualizar

1. Antes de actualizar, abre la web que ya utilizas y entra en Biblioteca → Mis roscos → Copia de seguridad de todos mis roscos. Guarda el JSON.
2. Extrae el ZIP completo y copia su contenido (no el directorio contenedor) a la raíz del mismo repositorio y rama de GitHub Pages. Sobrescribe archivos existentes. Conserva las carpetas `assets/`, `andalucia/`, `plantillas/`, `src/`.
3. En GitHub Desktop, haz Commit y Push. Cuando GitHub Pages termine el despliegue, abre la misma dirección y pulsa Ctrl + F5. Comprueba V3.0.1 en el pie.
4. Comprueba Biblioteca → Mis roscos. No borres los datos del navegador. La actualización conserva las claves de almacenamiento existentes. Si cambias de navegador, perfil, origen o equipo, recupera el JSON desde la biblioteca.

## Crear un rosco

- Crear rosco → Crear manualmente: escribe preguntas letra a letra o en tabla. Configura curso, materia, letras, niveles y bancos.
- Crear rosco → Crear con IA: copia las instrucciones, abre tu IA habitual, adjunta el material allí si procede y pega las preguntas de vuelta. Para roscos grandes conviene generar banco por banco. Generación local experimental: depende de Chrome y del documento; no garantiza completar todas las letras.
- Crear rosco → Importar preguntas: pega o abre archivos .xlsx, .docx, CSV, TXT o JSON estructurados. También glosarios. No utiliza IA. Las plantillas están en `plantillas/` y en la guía desplegable de la web. No se admiten .xls, .doc, Office protegido ni imágenes incrustadas en Office.
- Configuraciones rápidas opcionales. Puedes modificar letras, niveles y bancos antes de importar. Distribución automática entre bancos sin IA, máximo 1.000 filas; no estima dificultad. Combinar roscos crea una copia independiente.
- Editor: revisar calidad, mejorar preguntas con IA externa, guardar hasta 20 reservas por letra/nivel/banco, imágenes opcionales. El verificador es estructural, no garantiza exactitud académica.

## Jugar, imprimir y compartir

Seis modalidades, vista clásica o concurso cuando corresponda, temas, PDI, sorteo, cronómetros y resultados. Se necesitan al menos dos preguntas válidas en un banco para una partida normal. Las letras no válidas pueden omitirse sin borrarlas. No se recuperan partidas tras cerrar o recargar completamente la web.

Imprimir / Solucionario: ficha, rosco para colorear, tarjetas de seis diseños (preguntas o presentador), solucionario. Vista previa y A4; guarda PDF desde el navegador.

Excel / Word exportan las preguntas principales con nivel, banco, letra, tipo, pregunta, respuesta, alternativas, explicación y fuente. Para reimportar configura las mismas letras, niveles y bancos. Los nombres de niveles/bancos no se restauran automáticamente; la validación puede rechazar filas. Para conservar imágenes, reservas y configuración, usa JSON. HTML autónomo permite jugar sin conexión, con recursos incrustados. Copia de seguridad global: roscos activos, no papelera ni preferencias.

## Privacidad y requisitos

Los roscos y sus imágenes se almacenan en localStorage e IndexedDB del navegador. La lectura Office es local. PDF.js se carga desde CDN para el lector PDF experimental, que necesita Internet y texto seleccionable (sin OCR). No envíes datos personales del alumnado a servicios externos de IA. No borres el almacenamiento sin hacer copia.

## Código y documentación

`index.html` está compilado y listo para publicar, sin instalación. Para reconstruir, ejecuta `python build.py` en la raíz. El código está en `src/`. La edición 4D original está en `andalucia/`. El historial de versiones anteriores se conserva en `HISTORIAL.md`. Consulta `PRUEBAS_V3.md` para el alcance real de la revisión.

## Posicionamiento en buscadores y redes

Consulta `SEO_GOOGLE.md` para comprobar la URL de publicación, enviar el sitemap en Search Console y configurar el robots.txt efectivo del dominio. La guía pública `guia-rosco.html` se puede consultar sin JavaScript. Esta versión no instala analíticas ni seguimiento.
