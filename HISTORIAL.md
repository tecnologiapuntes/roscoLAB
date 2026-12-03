# ROSCO LAB V3.0.1 · SEO

Sitemap, metadatos, imagen social, favicon, contenido HTML visible, guía pública y documentación de Search Console. El motor y el almacenamiento no se modifican.

# ROSCO LAB V2.20 · Configuraciones rápidas y prompts mejorados

- Desplegable opcional **Configuraciones rápidas** en Crear con IA, Importar preguntas y en la creación manual de un rosco vacío. Seis opciones: Repaso rápido (10), Rosco clásico (27), Rosco simplificado (23 sin K, W, X, Ñ), Concurso por equipos (54), Dificultad progresiva (81), Concurso completo (162). Se conservan el selector de letras, niveles, bancos y los valores predeterminados.
- Las configuraciones rápidas no modifican roscos que ya contienen preguntas. En los asistentes con preguntas aceptadas se mantiene la protección de configuración. Antes de cambiar una configuración con una importación pendiente se solicita confirmación.
- Prompts externos reforzados: adaptación por etapa, dificultad progresiva, conceptos relevantes, claridad, ausencia de huecos y respuestas reveladas, planificación de letras difíciles, variedad y revisión previa. Se mantiene el formato de intercambio y el destino exacto de cada pregunta. Se recomienda generar por bancos a partir de más de 54 preguntas, sin imponerlo.
- Las reglas de calidad se incorporan a generación general, mejora individual, reparación, correcciones del verificador y generación desde conceptos. No se modifica la IA local experimental ni el motor de importación.
- Pruebas en Chromium con HTML cargado directamente y almacenamiento simulado: seis configuraciones, edición de letras, alcance por banco, prompts por etapa, JSON y texto, importación de Excel avanzado, protección de preguntas, verificador y adaptación móvil. No se han enviado los prompts a servicios externos: su calidad final depende de la IA y requiere revisión docente.
- Actualización: sustituir index.html, README.md, src/app.js y src/style.css. Conservar plantillas/ y los datos del navegador. No se modifican los juegos, el PDI, la impresión ni la edición 4D Andalucía.

# ROSCO LAB V2.19 · Verificador avanzado de calidad

- En el editor, pulsa **Revisar calidad** (también disponible en Más opciones → Verificar preguntas). Selecciona banco actual o rosco completo y filtra errores o avisos.
- Detecta preguntas incompletas, respuestas incompatibles, alternativas inválidas, respuestas repetidas dentro del banco y entre bancos de un mismo nivel, enunciados idénticos dentro del nivel, pistas largas (>180 caracteres o >30 palabras), solución literal y posibles huecos. En los duplicados señala las apariciones posteriores a la primera.
- Las comprobaciones son locales y orientativas: no verifican exactitud académica, similitud semántica ni dificultad real. Los avisos no bloquean el juego.
- Edita cualquier letra directamente o marca las preguntas que quieras corregir, abre la ayuda de IA externa, copia las instrucciones y pega la respuesta. Los cambios se previsualizan y solo se aplican tras confirmación. Las correcciones sin mejora o con nuevas incidencias detectadas se rechazan. Al cambiar una respuesta se retira su imagen anterior.
- Sin cambios en motor de juego, importación, modalidades, impresión ni almacenamiento. No requiere claves API.

# ROSCO LAB V2.18 · Crear rosco unificado

- Un único acceso Crear rosco: manual, IA externa/local e importación sin IA.
- Importación independiente con las mismas plantillas, validación y guardado acumulativo.
- Rutas #crear-rosco, #crear-con-ia e #importar-preguntas; se conservan las antiguas rutas.
- El acceso rápido al último trabajo de importación se guarda por separado del de IA.
- Sin cambios en motor de juego o impresión.

## V2.16 · Crear y mejorar preguntas individuales

- En el editor, tanto por letras como en la tabla, pulsa **Mejorar pregunta con IA** (o **Crear pregunta con IA** si falta pregunta o respuesta).
- Elige simplificar, acortar, aumentar dificultad, reformular, cambiar pregunta y respuesta o buscar respuestas que empiecen por la letra. Solicita 3 o 5 propuestas.
- Copia el prompt, úsalo en una IA externa y pega todas sus propuestas. Revisa y selecciona una; no se cambia nada hasta pulsar Aplicar. Se conserva el resto del rosco y se autoguarda.
- Se comprueban letra, banco/nivel si se indican, duplicados, huecos, respuesta incluida y conservación de la solución según el objetivo. La revisión académica sigue siendo responsabilidad docente.
- Si se conserva el concepto, se conservan imagen y detalles compatibles. Si cambia el concepto, se retiran imagen y alternativas anteriores y se usan solo los nuevos detalles aportados.
- Configuración inicial de Crear con IA más compacta; no se eliminan campos, selección de letras, generación por bancos ni las dos opciones de generación.
- Motor de juego, impresión y almacenamiento sin cambios.

# ROSCO LAB V1.4 · Tecnología Insti

Web estática para crear y jugar a roscos de cualquier materia. Sin cuentas ni claves de servicios de IA. Conserva la colección local `roscolab.v1.collection` y la edición original 4D Andalucía.

## Publicación
Sube el contenido del ZIP al mismo repositorio y rama de GitHub Pages de la V1.1, sin cambiar la dirección para conservar Mis roscos en el mismo navegador. `index.html` está compilado y no necesita instalación. Para editar el código fuente usa `src/app.js`, `src/style.css`, `src/shell.html` y ejecuta `python build.py` para reconstruir `index.html`. Los archivos del directorio `andalucia/` son los originales.

## Primera prueba
1. Abre la portada y pulsa **Crear desde PDF** o **Crear con IA**.
2. Elige PDF, Word (.docx), Texto (.txt o apuntes pegados) o Tema. Selecciona el archivo y pulsa Leer documento. El máximo es 10 MB; para PDF se admiten hasta 250 páginas. Puedes indicar las páginas después de leerlo, por ejemplo `1-3, 5`.
3. Para probar sin dependencias externas, selecciona Texto, abre el archivo `ejemplo-electricidad.txt` o pega su contenido y pulsa «10 letras». Elige un nivel y un banco.
4. Selecciona Extracción de definiciones · sin IA y pulsa Generar borrador. Se muestran las letras completas y las pendientes. Puedes probar alternativas o conservar las letras completas comunes a todos los bancos.
5. Pulsa Abrir en editor y revisar. Corrige enunciados, respuestas, explicaciones y fuentes. Guarda el rosco y juega.

## Métodos disponibles
- Automático: usa la IA local si ya está disponible; si no, recurre al extractor. Si la IA local falla, intenta el extractor cuando hay material.
- Extracción de conceptos: solo propone definiciones explícitas reconocibles del material. No genera frases con huecos. No es IA generativa; no garantiza que todas las letras queden cubiertas, que todas las frases sean buenas preguntas, ni que la dificultad quede calibrada. Revisa las propuestas. En el extractor no se inventan textos de referencia.
- IA local de Chrome: utiliza `LanguageModel` (Gemini Nano), si el navegador/dispositivo lo permite. Pulsa Comprobar IA local; si indica que necesita descargar el modelo, selecciona expresamente IA local y pulsa Generar. Lee primero el documento para que el navegador pueda iniciar la descarga tras el clic. Se recomienda HTTPS (GitHub Pages) y Chrome de escritorio actualizado. Para material de más de 16.000 caracteres, selecciona menos páginas. El resultado y las fuentes necesitan revisión. Documentación: https://developer.chrome.com/docs/ai/prompt-api
- ChatGPT, Gemini o Claude: genera el prompt, adjunta el documento en la IA externa y devuelve el JSON a Rosco LAB mediante el importador. Sujeto a los límites de tu propia cuenta. No hay claves API en la web.

## Dependencias y límites
El lector PDF usa PDF.js 4.10.38 cargado desde CDN (cdnjs o jsDelivr); necesita Internet y acceso a uno de ellos. El contenido del archivo se procesa localmente; no se envía a esos CDN. Solo PDF con texto seleccionable; no incluye OCR. Word se lee localmente mediante ZIP/XML y DecompressionStream. No se analiza el contenido de imágenes. Los juegos exportados en HTML siguen siendo autónomos. Mis roscos se guarda en el almacenamiento local del navegador; exporta JSON para hacer copias de seguridad.

## Pruebas
Sintaxis JavaScript validada. Chromium: generación desde texto y DOCX, revisión de las respuestas, apertura en editor, guardado en memoria de la sesión y vista Mis roscos; IA local probada con modelo simulado. No se verificó el lector PDF real ni Gemini Nano real debido al bloqueo de Internet/navegación y falta de modelo en el entorno de pruebas. No se ha publicado en GitHub Pages.

## Cambios V1.3
Se elimina la generación de huecos del extractor. Las definiciones deben estar completas y comenzar con una categoría conceptual reconocible; el filtro es deliberadamente conservador y puede omitir definiciones válidas. La IA local y el asistente externo reciben instrucciones estilo Pasapalabra. El generador local rechaza pistas con huecos y algunos fragmentos incompletos; no garantiza la corrección semántica. Los juegos previos no se modifican.

Pruebas adicionales V1.3: sintaxis JS y Chromium con el HTML cargado en memoria; el texto de ejemplo produjo 10 definiciones válidas de 27 letras seleccionadas, dejando 17 pendientes, sin aceptar las frases problemáticas reproducidas de la captura. Un modelo local simulado devolvió una definición y tres pistas inválidas (dos huecos y una frase truncada): solo se aceptó la definición. No se verificó una ejecución real de Gemini Nano ni del lector PDF en esta revisión.

## Cambios V1.4
- Prioridad estricta a respuestas que empiezan por la letra; las alternativas no desplazan estas respuestas.
- IA local: peticiones en lotes pequeños, segundo intento de iniciales y alternativa final. Se conservan las respuestas válidas.
- Extracción: reconoce más definiciones explícitas y algunos saltos de línea de PDF; no inventa conceptos ausentes.
- El resultado indica cuántas letras quedan pendientes. El documento sigue siendo la referencia si está activada la opción de limitar al material.
- La generación puede tardar más con IA local por las peticiones adicionales.

Pruebas V1.4: Chromium con HTML cargado en memoria, ejemplo de electricidad de diez definiciones (10 de 27 letras, todas de inicio), apertura del editor sin errores y modelo local simulado con respuesta de tipo contiene rechazada y recuperación posterior de A. No se ha probado Gemini Nano real ni el PDF del usuario.

## Cambios V1.5 — IA externa recomendada
- Crear con IA abre por defecto el asistente externo. ChatPDF y Smallpdf anuncian uso inicial sin cuenta para PDF, sujeto a límites; ChatGPT, Gemini y Claude son alternativas. Estos enlaces no realizan cargas ni llamadas automáticas. Adjunta el documento en el servicio elegido y copia el prompt de Rosco LAB.
- Formato recomendado: tabla de texto delimitada por `|`, con columnas Nivel, Banco, Letra, Tipo, Pregunta, Respuesta, Explicación y Fuente. También se aceptan tablas Markdown, CSV/TSV de una fila por pregunta, JSON parcial o completo en el esquema Rosco LAB y tablas sencillas Letra/Pregunta/Respuesta para un único banco. No se interpreta cualquier texto libre ni CSV multilínea. Selecciona antes los niveles y bancos correctos. Para recuperar un JSON completo con sus metadatos usa la importación habitual de Mis roscos.
- La vista previa indica preguntas aceptadas, rechazadas y pendientes; calcula el tipo a partir de la respuesta, favorece iniciales, rechaza huecos y duplicados dentro de cada banco. No valida semánticamente los hechos ni la correspondencia con el PDF.
- En el editor, Completar / mejorar con IA construye un prompt para las letras pendientes. Opcionalmente busca alternativas de inicio para las respuestas de tipo Contiene. La aplicación de nuevas filas conserva las preguntas válidas no seleccionadas. Las preguntas deben revisarse y guardarse.
- El extractor y Gemini Nano permanecen en la pestaña experimental. WebLLM se ha estudiado como alternativa (https://webllm.mlc.ai/); requiere WebGPU y descarga de modelos y no se integra en esta versión. Sin API, sin servidor nuevo y sin registro obligatorio en Rosco LAB.
- Prueba rápida: en Crear con IA, elige 10 letras, un nivel y un banco. Abre `ejemplo-importacion-electricidad.txt` en el paso 3; comprueba las preguntas y abre el editor.
- Pruebas: JavaScript validado y Chromium con HTML cargado en memoria. Tabla Markdown, rechazo de huecos, corrección del tipo, reparación CSV no destructiva, JSON parcial con dos niveles y dos bancos, guardado en sesión. El entorno bloqueó navegación a archivos locales; no se ha probado la publicación, la persistencia real, las respuestas reales de servicios externos ni los modelos locales. Los servicios externos pueden cambiar sus condiciones. No compartas datos personales del alumnado.

## V1.6 — Instrucciones más sencillas
- Opción 1: IA externa recomendada, copia de instrucciones, elección de plataforma, envío del documento y pegado de preguntas guiados en tres pasos. Formato avanzado y vista del prompt plegables.
- Opción 2: generación en esta web, experimental, con indicaciones propias.
- Se conserva el generador y el importador de V1.5, así como los datos locales y el juego de Andalucía.


## V1.7 — Guardado y juego de roscos incompletos
- Se mantiene la clave de almacenamiento local existente. Los roscos personales aparecen también en Biblioteca, solo en el mismo navegador y origen.
- Se puede jugar con al menos dos preguntas válidas del banco seleccionado. Las demás letras se omiten temporalmente sin borrar datos. En duelo se usan las letras válidas comunes a los dos bancos.
- La configuración informa de las letras omitidas antes de empezar. El HTML autónomo aplica el mismo comportamiento.
- Guardar confirma el éxito únicamente si el almacenamiento local acepta la escritura.


## V1.8 — Interfaz de juego más visual para PDI

- Nueva pantalla de juego con botones grandes para **Correcto**, **Incorrecto** y **Pasapalabra**.
- Campo de respuesta escrita opcional, manteniendo la corrección automática cuando se pulsa **Comprobar**.
- Barra superior más clara para PDI: modo presentador, pantalla completa, reiniciar, pausar y finalizar.
- Pistas ocultas de momento, tal como se pidió.
- Se mantiene **Ver solución** y **Deshacer** como acciones auxiliares.


## V1.9 — Guardado más claro y ajuste automático de pantalla

- Las tarjetas de los roscos muestran ahora **preguntas completas / preguntas totales**, para no confundir los huecos con contenido realmente rellenado.
- En el editor se muestra un resumen por **nivel** y por **banco** con las preguntas completas de cada uno.
- Al guardar, Rosco LAB indica cuántas preguntas completas tiene el rosco y avisa si hay niveles sin contenido completo.
- La pantalla de juego se ajusta mejor de forma automática a distintos tamaños de monitor, pantalla o PDI.

## V2.0 — Selector de temas y modo PDI adaptable

- Ocho temas visuales con vista previa interactiva, independientes del color de cada materia. Tema inicial: **01 · Azul eléctrico**. La preferencia se guarda en `roscolab.v2.palette` sin alterar los roscos almacenados (`roscolab.v1.collection`).
- Selector disponible en cabecera, configuración de partida y durante el juego. El cronómetro se suspende mientras se elige el tema; se conserva la respuesta escrita y el progreso.
- El modo presentador se ofrece activado inicialmente en pantallas horizontales de escritorio y se puede desactivar antes o durante la partida. Oculta la cabecera y el pie, aprovecha el espacio de pantalla y conserva el acceso a pantalla completa, tema, reiniciar, pausa y finalizar.
- El rosco se dimensiona según el espacio real disponible. Se mantienen los botones Correcto, Incorrecto y Pasapalabra y la respuesta escrita opcional. En pantallas verticales se usa una disposición apilada con desplazamiento; las preguntas excepcionalmente largas pueden desplazarse dentro del panel.
- Se retiran las opciones de pistas y de respuesta exclusiva de la configuración, pues la entrada escrita y los botones manuales están disponibles a la vez.
- Se sincronizan los cronómetros visibles y se conserva el modo presentador al deshacer. Reiniciar restaura la partida con la misma configuración.
- Se conserva el generador y el almacenamiento de V1.9; la edición original de Andalucía no cambia.
- Pruebas con Chromium en resoluciones 800×600, 1024×600, 1366×768, 1920×1080, 2560×1440 y 390×844. Almacenamiento simulado por restricciones del entorno; quedan pendientes la publicación real y una prueba física de PDI.


## V2.1 — Temas luminosos y corrección de importación

- Azul eléctrico LIGHT predeterminado; siete temas claros y el Azul eléctrico oscuro original. Se retiran los demás temas oscuros y no se incluye rojo coral.
- El importador admite números y etiquetas de niveles y bancos, tablas Markdown, barras escapadas y finales de línea con barra inversa. No asigna ubicaciones ambiguas sin información suficiente.
- El prompt recomienda texto plano con ocho columnas y numeración explícita. La plantilla JSON incluye todos los niveles y bancos configurados.
- La vista previa muestra las preguntas completas por nivel y banco, y los errores de ubicación se explican sin mostrar NaN.
- Prueba de navegador con 104 filas sintéticas, dos niveles y dos bancos: 104 aceptadas, cuatro letras pendientes; recuperación del banco del segundo nivel con almacenamiento simulado.
- Conserva la clave de almacenamiento de roscos personales y el modo PDI de V2.0. El texto exacto de la incidencia y el despliegue real quedan pendientes de prueba.

## V2.3 — Turnos y selección curricular

Reconstruida a partir de V2.1 (los archivos de V2.2/V2.3 del otro chat no estaban disponibles).
- Duelo: azul eléctrico y naranja, marcador activo, borde y letras de turno; cartel opcional de 1,5 s y cuenta atrás opcional de 3 s, sin consumir tiempo de juego. Sonidos de acierto, fallo, pase, turno, últimos segundos y final.
- Curso antes de materia en el editor y el asistente IA. Listado dependiente del curso, orden alfabético y opción personalizada. Conserva denominaciones antiguas al editar. Bachillerato agrupa las modalidades por curso.
- Referencias curriculares: Órdenes de 30 de mayo de 2023, BOJA 104 de 2/6/2023: Infantil https://www.juntadeandalucia.es/boja/2023/104/38 ; Primaria https://www.juntadeandalucia.es/boja/2023/104/39 ; ESO https://www.juntadeandalucia.es/boja/2023/104/36 ; Bachillerato https://www.juntadeandalucia.es/boja/2023/104/37 . Se incluyen también opciones educativas y personalizadas; no constituye una certificación de la oferta de cada centro.
- Prueba Chromium con contenido HTML cargado directamente: selección, prompt, nombres personalizados, cambio de turno, cuenta atrás, cronómetro y deshacer. Pendiente prueba de sonido audible, GitHub Pages y PDI física.


## V2.4 — Modalidades de juego

- Asistente de nueva partida en cuatro pasos: modalidad, contenidos, equipos/bancos y opciones.
- Individual/cooperativo y duelo conservan las reglas anteriores. Supervivencia permite una persona/clase o dos equipos, de 1 a 10 vidas; cada fallo resta una y pasar no resta.
- Entrenamiento sin tiempo, con corrección y explicación si el banco la incluye. Rosco exprés sortea 5, 10 o 15 preguntas de un banco válido sin modificarlo.
- Segunda oportunidad repite los errores (no las pendientes) de la última partida del rosco durante la sesión abierta. En duelo se puede elegir el equipo. También aparece en resultados.
- Se conservan las claves de almacenamiento y la edición histórica de Andalucía.
- Pruebas Chromium sobre HTML cargado en memoria con almacenamiento simulado; no se ha probado la publicación real ni una PDI física.


## V2.5 — Vista concurso

- En el paso 4 de la configuración de un duelo (también Supervivencia por equipos), se puede elegir Vista clásica o Vista concurso.
- Dos roscos simultáneos, colores de equipo independientes, cronómetros y marcadores, una pregunta compartida del equipo activo.
- Cambiar de vista durante el juego conserva tiempos, respuestas, turno y texto escrito. Vista clásica predeterminada.
- Diseño adaptable y disponible también en el HTML autónomo.

## V2.6 — Editor híbrido sencillo

- Vista Por letras predeterminada, con semáforo y navegación anterior/siguiente; Tabla completa disponible como segunda vista.
- Pregunta, respuesta y tipo visibles; alternativas, explicación y fuente opcionales en un desplegable de detalles.
- Progreso por nivel y banco, filtro de pendientes y preguntas por revisar. Los indicadores no verifican la exactitud académica.
- Autoguardado local tras editar; botón Guardar rosco conservado. Guardado de todos los niveles y bancos en la clave de almacenamiento previa.
- Solucionario visible junto a Guardar rosco, Completar con IA y Jugar. Más opciones contiene verificación, duplicación de banco/nivel, exportaciones, Mis roscos y Nuevo.
- Papelera recuperable y copia global JSON de los roscos activos en Mis roscos. Al importar una copia se añaden duplicados independientes sin sustituir los existentes. La copia no incluye la papelera.
- Historial de versiones y búsqueda/reemplazo avanzado aplazados para mantener el editor simple.

## V2.7 — Imágenes en las preguntas

- En el editor, en cada letra se puede abrir **Añadir imagen (opcional)**. Formato recomendado: horizontal 16:9 o 4:3, por ejemplo 1600 × 900 o 1200 × 900 px. También admite vertical y cuadrado.
- JPG, PNG y WebP de hasta 10 MB. Se conserva la proporción y se reduce el lado mayor a 1920 px si es necesario. Se conserva PNG si su peso lo permite; las fotografías y los PNG grandes se optimizan en WebP.
- Los archivos se almacenan en IndexedDB y las preguntas guardan referencias en la colección original. Exportar JSON, la copia de seguridad global de roscos y el HTML autónomo incluye las imágenes incrustadas. El tamaño de las exportaciones aumenta con el número de imágenes. No depende de servicios externos.
- Vista clásica: imagen encima de la pregunta. Vista concurso: imagen a la izquierda de la pregunta. Contenedores dimensionados según pantalla, `object-fit: contain`, sin recortar ni deformar. Ampliación a pantalla completa con pausa temporal del reloj; Escape o Cerrar vuelve al juego.
- El editor permite sustituir o retirar una imagen. Los archivos retirados pueden permanecer en IndexedDB para no romper las copias de bancos, la papelera o referencias compartidas. Las copias de seguridad exportan únicamente los recursos de los roscos activos. No se incluyen imágenes en el solucionario impreso de esta versión.
- No se incluyen todavía audio ni fórmulas. La generación con IA sigue siendo textual; las imágenes se añaden manualmente.
- Se mantiene la clave original de almacenamiento local. Las imágenes pertenecen al origen web y al navegador: exporta JSON/copia global para moverlas a otro equipo.

## V2.8 — Asistente IA por bancos
- Se conservan las instrucciones de copia y pega y la generación local experimental.
- Generación completa o por banco, con numeración explícita y prompt de letras pendientes.
- Ajustes opcionales de estilo, longitud, dificultad e idioma para la IA externa.
- Importación acumulativa con revisión previa. Al aceptar se guarda en Mis roscos; los datos válidos se conservan.
- El asistente recuerda el rosco en curso en el mismo navegador. «Crear otro rosco» inicia un proyecto diferente sin borrar el anterior.
- La configuración estructural queda bloqueada mientras se acumulan preguntas; puede modificarse desde el editor. No se envía material a ningún servicio desde esta opción.


## V2.9 · Confirmación de guardado manual

Al pulsar Guardar rosco, después de confirmar el almacenamiento local, se abre una ventana con Jugar ahora, Ir a Mis roscos, Ir a la Biblioteca y Continuar editando. El autoguardado no abre la ventana. Jugar ahora queda desactivado si no existe un banco con al menos dos preguntas válidas. Cerrar con X o Escape conserva el editor. No se cambia el formato de los datos guardados.


## V2.10 — Navegación con direcciones propias

- Rutas con `#` para Inicio, Biblioteca, Crear con IA, Mis roscos, Editor, Ayuda, configuración, partida y resultados.
- Atrás y Adelante mediante historial del navegador, compatible con GitHub Pages sin rutas de servidor.
- La edición y configuración incluyen el identificador del rosco; los personales solo se recuperan en el navegador donde se guardaron.
- Confirmación al salir de una partida activa; al volver en la misma pestaña se conserva la partida en pausa, si no se ha iniciado otra. Al recargar no se recupera la partida: se vuelve a configuración.
- Se mantienen las protecciones de guardado y las confirmaciones ante preguntas pegadas sin aceptar. Los pasos internos del asistente conservan sus propios botones.


## V2.11 — Crear un nuevo rosco sin bloqueo

- Crear con IA abre una configuración nueva por defecto.
- Botones superiores Crear nuevo rosco y Continuar último rosco (si existe).
- Continuar restaura el último trabajo aceptado; su estructura queda protegida.
- Crear otro no elimina los roscos guardados; solo descarta contenido no aceptado previa confirmación.
- Se conserva el mismo almacenamiento local y la edición de roscos anteriores desde Mis roscos.


## V2.12 — Biblioteca unificada y ayuda actualizada
- Un único acceso en el menú: Biblioteca, con las pestañas Todos los roscos y Mis roscos.
- La ruta antigua #mis-roscos se redirige a #biblioteca/mis-roscos. Se conservan las claves de almacenamiento.
- Papelera y copias de seguridad en la pestaña Mis roscos.
- Centro de ayuda renovado con guías desplegables y accesos rápidos.
- La confirmación de guardado enlaza directamente a la pestaña Mis roscos de Biblioteca.

## V2.13 — Sorteo inicial y resultados visuales
- Paso Equipos: elegir equipo 1, equipo 2 o sorteo (por defecto). Sorteo de 3 segundos, con nombres personalizados y ambos cronómetros detenidos; a continuación se aplican el cartel y la cuenta atrás configurados.
- Resultados con rosco final por participante, aciertos, errores, pendientes, porcentaje, tiempo empleado en partidas cronometradas y vidas en Supervivencia. Empate si ambos tienen los mismos aciertos, como antes.
- Celebración visual breve para un equipo ganador o rosco individual completo; sonido de final según configuración, respeto a reducción de movimiento.
- Repetir partida conserva preguntas y opciones, reinicia puntuaciones y tiempo y vuelve a sortear si estaba elegido. Segunda oportunidad permite jugar directamente los errores de un equipo, sin tiempo. Repaso detallado plegado por defecto; impresión y deshacer final en Más opciones.
- Sin cambios en almacenamiento de roscos, IA, editor ni recursos históricos de Andalucía. Los imprimibles se reservan para V2.14.

## V2.14 · ROSCO LAB en papel

- Acceso «Imprimir / Solucionario» en el editor y en la configuración de partida, y botón «Imprimir» en las tarjetas de la biblioteca.
- Ficha A4 de preguntas sin respuestas, rosco para colorear con hoja de respuestas, tarjetas recortables y solucionario docente con imágenes, alternativas, explicaciones y fuentes.
- Selección de nivel y banco; el solucionario permite imprimir todos los niveles y bancos. Se omiten preguntas no válidas y se informa de ello antes de generar la vista previa.
- Tarjetas de 9, 6 o 4 por A4, solo preguntas o preguntas y respuestas para el presentador, en la misma cara. Si no caben, se aumenta el tamaño automáticamente; si tampoco caben en tamaño grande, se muestra un aviso y se bloquea la impresión desde el botón de la vista previa.
- Blanco y negro opcional; nombre y fecha en las fichas y roscos. Imágenes proporcionadas, sin recortes. Vista previa en una nueva pestaña/ventana con impresión del navegador o Guardar como PDF. Si el navegador bloquea las ventanas emergentes, hay que permitirlas.
- El rosco para colorear es una hoja de respuestas para una actividad dirigida oralmente; no incluye preguntas ni imágenes. El formato a doble cara se reserva para una futura versión.
- Pruebas en Chromium con HTML cargado directamente: cuatro formatos, las tres densidades, solucionario de 216 preguntas, imagen incrustada, aumento de tamaño para preguntas extensas, acceso desde biblioteca y editor. Las pruebas no incluyen impresión física ni recuperación real de imágenes desde IndexedDB publicado en GitHub Pages.


## V2.14.1 — Corrección del selector de impresión

- Los botones de radio de las cuatro tarjetas de impresión tienen dimensiones propias y no heredan el ancho de los campos de texto.
- Distribución estable a dos columnas y una columna en pantallas estrechas.
- Sin cambios en los formatos de impresión, el juego ni el almacenamiento.


## V2.15.1 — Tarjetas rediseñadas y vista previa
Seis diseños diferenciados según las propuestas originales: Concurso televisivo, Minimalista educativo, Juego de mesa, Tecnología moderna, Tarjeta clásica y Aula creativa. El selector muestra una tarjeta del banco elegido y actualiza el estilo, el tamaño, el modo presentador y el blanco y negro. La vista previa y la impresión comparten plantilla y estilos; la impresión ajusta el tamaño si el contenido no cabe. Las tarjetas conservan líneas de corte, imágenes y metadatos.

## V2.17 — Importación flexible y listas de conceptos
- Paso 3 de Crear con IA: permite pegar celdas de Excel, tablas de Word y pares de preguntas/respuestas, así como abrir XLSX, DOCX, CSV, TSV, TXT, MD y JSON (hasta 10 MB por archivo). Para XLSX con varias hojas se elige una cada vez. La lectura se hace en el navegador; no se envían archivos a servidores.
- Cabeceras Pregunta/Respuesta, Letra/Pregunta/Respuesta o Concepto/Definición. Se reconocen también preguntas numeradas o etiquetadas seguidas de Respuesta: …; las columnas con nivel/banco mantienen sus destinos. Las preguntas sin letra se asignan primero a iniciales disponibles, y luego a letras contenidas compatibles. Revisar la propuesta antes de aceptar. Las preguntas válidas anteriores no se sustituyen.
- Con varios bancos, se puede elegir el destino en el mismo paso 3, sincronizado con el selector del paso 2. Si el material no indica su destino y hay varios bancos, el usuario debe elegirlo.
- Paso 2: Crear desde un listado de conceptos prepara un prompt para una IA externa con los conceptos introducidos y las letras pendientes de un banco, sin API. Los resultados se importan en el paso 3 como antes.
- Limitaciones: no se admiten .xls/.doc antiguos, documentos protegidos ni imágenes incrustadas en Office; las fórmulas sin valor almacenado no se importan. Los documentos sin preguntas y respuestas estructuradas deben utilizar el método de generación con IA. Las validaciones no garantizan la exactitud académica.
- Pruebas en Chromium con HTML cargado directamente y almacenamiento simulado: XLSX de dos hojas, DOCX con tabla y lista numerada, pegado de celdas, CSV con comillas, tablas y JSON de IA, selección de banco, importación acumulativa y conservación de preguntas válidas. Pendiente comprobar la publicación y el uso con documentos reales de otros docentes.

## V2.17.1 · Guía de importación y plantillas

Guía desplegable en el paso 3 y en Ayuda. Siete archivos de ejemplo en `plantillas/`: dos Excel, dos Word, TXT, CSV y listado de conceptos. Conservar la carpeta `plantillas/` junto a `index.html` al actualizar o publicar. Las plantillas son editables, contienen preguntas de ejemplo y se descargan sin servicios externos. La guía explica los bancos, la asignación de letras y las limitaciones. El motor de importación y de juego se conserva.

## V2.21 — Distribución automática e importación de glosarios

- Crear rosco → Importar preguntas: elegir Preguntas y respuestas o Glosario (conceptos y definiciones). Glosario admite una entrada por línea con dos puntos o guion separado por espacios; también tablas con Concepto y Definición y dos columnas en ese orden. No genera definiciones nuevas. Añadida `plantillas/glosario.txt` y su guía.
- Casilla opcional Distribuir automáticamente entre todos los bancos. Utiliza los niveles, bancos y letras configurados; respeta los destinos expresos y rellena únicamente plazas vacías. Asignación por flujo de coste mínimo: primero maximiza las plazas compatibles y después el número de iniciales; el orden de bancos es un criterio de desempate. No estima la dificultad académica. Una respuesta normalizada se usa una sola vez por importación automática; sin destino explícito tampoco se repite una respuesta guardada. Para repetir intencionadamente respuestas en varios bancos, utilizar la importación normal con destino explícito.
- Vista previa con cifras de Empieza por, Contiene, sin asignar y letras libres. Las filas no asignadas y líneas de glosario no reconocidas pueden descargarse como CSV de revisión, también después de aceptar. Las reglas de validación existentes siguen aplicándose (por ejemplo, pueden rechazar definiciones muy breves o con la respuesta incluida). Máximo de 1.000 filas en modo automático.
- Pruebas en Chromium con HTML cargado directamente y almacenamiento simulado: distribución de un conjunto con duplicado y línea sin definición, optimización de dos letras que requieren reasignación, importación de la plantilla de glosario, importación normal de Excel avanzado, importación acumulativa sin duplicar la respuesta anterior, acceso al editor y comprobación de desbordamiento horizontal en móvil. Pendiente comprobar almacenamiento y descargas en GitHub Pages.
- Sin cambios en el juego, los temas, la IA, los materiales imprimibles ni el sistema de almacenamiento. Copiar también `plantillas/glosario.txt` al actualizar.


## V2.22 · Combinar roscos y reservas

- Biblioteca o Crear rosco → Combinar roscos: elige dos o más roscos, las letras y hasta cuatro bancos de un nivel de repaso. Reutiliza preguntas válidas de los originales, asignando letras compatibles, priorizando iniciales y evitando duplicados. Los originales permanecen intactos. Revisa la combinación antes de guardarla. Las preguntas sobrantes se pueden descargar en CSV (texto). Máximo 1.000 preguntas de origen por operación.
- Editor → Reservas (n): hasta 20 alternativas por letra, nivel y banco. Añade manualmente, activa o elimina una reserva. Activar intercambia la principal con la reserva si la principal es válida.
- Mejorar pregunta con IA: guarda todas las propuestas válidas como reservas sin cambiar la principal, o aplica una y conserva las restantes (opcional). Si se alcanza el límite, las propuestas que excedan la capacidad no se guardan.
- Las reservas se incluyen en el JSON editable y las copias de seguridad; las imágenes de las reservas se exportan como las principales. Solo se juega e imprime con las preguntas principales.
- La combinación no estima dificultad ni asegura que los temas estén representados por igual; revisa el resultado.


## V2.23 · Exportar preguntas a Excel y Word

- Biblioteca → Excel / Word; editor → Más opciones → Exportar a Excel / Word. Selecciona rosco completo, nivel o banco. Los documentos se generan localmente en el navegador, sin IA ni bibliotecas externas.
- Excel (.xlsx): una hoja editable con encabezado fijo, filtros y nueve columnas. Word (.docx): tabla editable en A4 horizontal, encabezado repetido por página. Se exportan nivel, banco, letra, tipo, pregunta, respuesta, alternativas, explicación y fuente.
- Se omiten las plazas vacías y, por defecto, las preguntas a medio redactar (puedes incluir estas últimas). Se conserva la numeración original. Para reimportar, configura las mismas letras, niveles y bancos; usa Rosco completo como destino si importas varios bancos, sin distribución automática. El importador mantiene su validación habitual y puede recalcular el tipo. Los nombres de nivel y banco no se restauran automáticamente. Los saltos de línea y tabulaciones se normalizan a espacios.
- Imágenes, reservas y configuración completa: utiliza JSON o una copia de seguridad, no Office.
- Pruebas en Chromium con HTML cargado directamente y almacenamiento simulado: descarga real de ambos formatos, integridad ZIP, lectura con el importador existente de 216 filas de Andalucía y 20 filas de Electricidad (19 aceptadas; una rechazada por contener la respuesta en la pista), selección de banco, acceso desde biblioteca y editor, adaptación a móvil y sintaxis JS. Word de ejemplo renderizado y revisado en dos páginas. Pendiente comprobar Microsoft Office y GitHub Pages.
- Sin cambios en motor de juego, importador, reservas, generación IA ni materiales imprimibles.
