# ROSCO LAB V3.0 · Informe de revisión

Base: V2.23 WEB COMPLETA. Revisión de consolidación, no rediseño ni cambio de esquema de almacenamiento.

## Cambios realizados

- V3.0 en pie de página, ayuda y asistente de IA.
- HTML autónomo: se ocultan los accesos a crear, duplicar e importar que no están disponibles en ese modo. Se eliminan diálogos transitorios al exportar. Se conserva el acceso a juego e impresión.
- Se limpia el selector de archivos JSON después de procesarlo y se ignora la selección vacía.
- Al recuperar una copia global se vuelve a leer la colección antes de guardarla, para reducir el riesgo de sobrescribir cambios de otra pestaña. No es sincronización entre pestañas ni protección completa frente a escrituras simultáneas.
- Se retiran manejadores de formulario de la vista anterior al navegar. Las vistas vuelven a instalar los propios.
- Corregida la pista J (Julio) del banco A de Electricidad y circuitos, que revelaba la solución. Edición original 4D Andalucía intacta (comparación byte a byte).
- README consolidado; se conserva el historial de versiones. Ayuda actualizada para impresión y copias de seguridad.

## Pruebas ejecutadas

Chromium, cargando directamente el HTML, con localStorage simulado. Algunas pruebas llaman a funciones internas mediante instrumentación exclusiva del ensayo; la instrumentación no está en la web distribuida. Las seis modalidades se iniciaron y se ejercitaron respuestas, paso y finalización; no constituyen una prueba exhaustiva de todas las reglas, cronómetros y transiciones. Los formatos Office se leyeron con openpyxl/python-docx y con el lector interno. Las vistas de impresión se abrieron en ventanas de Chromium; no se imprimieron físicamente.

| Prueba | Resultado | Detalle |
|---|---|---|
| Portada y versión | OK | True |
| Creación manual y recuperación | OK | creación y guardado simulado |
| Asistente IA externa y local (interfaz) | OK | prompt y dos métodos |
| Importación sin IA | OK | pantalla independiente |
| Glosarios y distribución | OK | 3/3 |
| Combinación de roscos | OK | 20 preguntas |
| Calidad y reservas | OK | avisos y reserva |
| Excel y Word: generación y lectura | OK | 216 preguntas en ambos formatos; lectura con openpyxl/python-docx |
| Juego: solo | OK | inicio, respuesta, fallo, pasar, resultado |
| Juego: duel | OK | inicio, respuesta, fallo, pasar, resultado |
| Juego: survival | OK | inicio, respuesta, fallo, pasar, resultado |
| Juego: training | OK | inicio, respuesta, fallo, pasar, resultado |
| Juego: express | OK | inicio, respuesta, fallo, pasar, resultado |
| Juego: retry | OK | inicio, respuesta, fallo, pasar, resultado |
| Selector de impresión | OK | 6 diseños y presentador |
| HTML autónomo | OK | HTML generado, abierto y sin controles inoperantes |
| Móvil: creación e importación | OK | 390×844 |
| Errores JavaScript durante pruebas | OK | True |
| Lectura excel-basico.xlsx | OK | 3 filas reconocidas |
| Lectura excel-avanzado.xlsx | OK | 4 filas reconocidas |
| Lectura word-tabla.docx | OK | 3 filas reconocidas |
| Lectura word-numerado.docx | OK | 3 filas reconocidas |
| Lectura preguntas.csv | OK | 3 filas reconocidas |
| Lectura preguntas.txt | OK | 3 filas reconocidas |
| Lectura glosario.txt | OK | 10 filas reconocidas |
| Relectura de exportación Office | OK | 216 filas reconocidas en cada formato |
| JSON: imágenes incrustadas y reservas | OK | imagen incrustada en principal y reserva |
| Vista previa de impresión: worksheet | OK | El navegador repartirá las preguntas en las páginas necesarias. |
| Vista previa de impresión: wheel | OK | Una hoja A4 con el rosco y las respuestas. |
| Vista previa de impresión: cards | OK | 6 tarjetas por A4 · 2 hojas. Se ha aumentado el tamaño de las tarjetas para mantener la legibilidad. |
| Vista previa de impresión: answers | OK | El navegador repartirá las preguntas en las páginas necesarias. |
| Errores JavaScript en pruebas adicionales | OK | True |

## Comprobaciones pendientes y límites

- Publicación real en GitHub Pages, botones Atrás/Adelante en la dirección publicada y persistencia real al cerrar o recargar. El entorno bloquea navegación a direcciones locales; no se ha probado IndexedDB real. La prueba de imágenes cubre datos incrustados en JSON principal y reserva, no la recuperación desde IndexedDB.
- Generación real con servicios de IA externos, Gemini Nano y lectura PDF mediante CDN. Revisión académica de preguntas y fuentes.
- Cronómetros y sonidos en partidas completas, PDI física, impresión física, Microsoft Office y otros navegadores.
- Antes de actualizar, descargar copia de seguridad global desde Biblioteca → Mis roscos. Mantener la misma dirección y los datos del navegador. La copia global incluye los roscos activos, no la papelera ni preferencias.

La V3.0 es una candidata de publicación con las pruebas indicadas, no una garantía de ausencia de errores.
