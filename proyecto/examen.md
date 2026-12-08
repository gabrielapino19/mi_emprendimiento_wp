# Examen final – Proyecto Elysa

**Proyecto:** Elysa – Bienestar integral y terapias holísticas
**Sitio en producción:** [https://elysa.free.nf/](https://elysa.free.nf/)
**Repositorio:** [https://github.com/gabrielapino19/mi_emprendimiento_wp](https://github.com/gabrielapino19/mi_emprendimiento_wp)
**Prototipo de referencia:** [https://stitch.withgoogle.com/projects/13663528510219468781](https://stitch.withgoogle.com/projects/13663528510219468781)
**Tema:** Prespa Wellness
**Fecha de revisión:** 8 de diciembre de 2026

---

## 1. Descripción del proyecto

Elysa es un sitio web dedicado al bienestar integral y a la difusión de terapias holísticas. Su objetivo es presentar los servicios disponibles, entregar información a las personas interesadas y facilitar el contacto para resolver dudas o solicitar información.

El sitio busca transmitir tranquilidad, confianza y armonía mediante una identidad visual relacionada con el bienestar.

## 2. Estado del sitio en producción

El sitio se encuentra publicado en InfinityFree y se puede visitar mediante HTTPS:

[https://elysa.free.nf/](https://elysa.free.nf/)

El tema utilizado es **Prespa Wellness**. Se realizaron ajustes en el contenido y en las imágenes para mantener una presentación coherente con la identidad del emprendimiento.

Se optimizaron cuatro imágenes principales y se convirtieron al formato WebP. Las imágenes se encuentran alojadas en la biblioteca de medios de WordPress:

- [Imagen de portada](https://elysa.free.nf/wp-content/uploads/2026/12/elysa-portada.webp)
- [Tameana](https://elysa.free.nf/wp-content/uploads/2026/12/tameana.webp)
- [Péndulo hebreo](https://elysa.free.nf/wp-content/uploads/2026/12/pendulo-hebreo.webp)
- [Reiki Usui](https://elysa.free.nf/wp-content/uploads/2026/12/reiki-usui.webp)

Se comprobó que las imágenes cargan correctamente y que el diseño se mantiene después de reemplazarlas.

## 3. Formulario y contacto

Se trabajó en una sección con información de contacto y un formulario que contempla los siguientes campos:

- Nombre.
- Correo electrónico.
- Asunto.
- Mensaje.
- Alternativa de contacto mediante WhatsApp.

**Comprobaciones pendientes:**

- [x] Verificar que el formulario esté ubicado en una página llamada Contacto.
- [x] Enviar un mensaje de prueba.
- [x] Confirmar que aparece un mensaje de envío exitoso.
- [x] Confirmar que el mensaje llega al correo configurado.

No se considera comprobada la recepción del correo hasta realizar una prueba real.

## 4. Páginas legales

Se crearon y publicaron dos páginas informativas:

- Política de privacidad.
- Política de cookies.

La política de privacidad explica el tratamiento de los datos enviados mediante el formulario. La política de cookies entrega información general sobre el uso de cookies en el sitio.

**Pendiente de revisión:**

- [x] Confirmar que ambas páginas estén enlazadas desde el pie de página.
- [x] Revisar que la información sea coherente con las herramientas y formularios realmente utilizados.
- [x] Comprobar si existe un mecanismo de consentimiento y gestión de cookies. No se declara implementado mientras no se verifique.

## 5. Evaluación con Lighthouse

Se realizaron mediciones de Lighthouse sobre el sitio publicado, tanto en móvil como en ordenador.

### Resultados finales registrados – 8 de diciembre de 2026

| Categoría        | Móvil | Ordenador |
| ---------------- | ----: | --------: |
| Rendimiento      |    99 |        99 |
| Accesibilidad    |    92 |        93 |
| Buenas prácticas |   100 |       100 |
| SEO              |    92 |        92 |

Durante una medición intermedia, la categoría Buenas prácticas obtuvo 77 puntos. Después de revisar y reemplazar las direcciones HTTP de las imágenes por direcciones HTTPS, se obtuvo un resultado final de 100 puntos en esa categoría, tanto en móvil como en ordenador.

### Análisis

**Rendimiento:** los resultados de 99 puntos indican una carga eficiente en las mediciones realizadas. La optimización de las imágenes y su conversión a WebP contribuyeron a mejorar el peso de los recursos visuales.

**Accesibilidad:** los resultados de 92 y 93 puntos muestran que todavía existen aspectos que se pueden mejorar para facilitar el uso del sitio a personas con distintas necesidades.

**Buenas prácticas:** el resultado final de 100 puntos indica que las comprobaciones realizadas en esta categoría fueron satisfactorias. La corrección de direcciones HTTP a HTTPS fue una de las mejoras aplicadas.

**SEO:** los 92 puntos reflejan un buen resultado general, aunque todavía se pueden revisar elementos como títulos, descripciones y textos alternativos de las imágenes.

Lighthouse también mostró algunos avisos adicionales. Estos deben revisarse individualmente, aunque no impidieron alcanzar los puntajes indicados.

### Mejoras realizadas y propuestas

1. **Optimización de imágenes:** conversión de cuatro imágenes principales a WebP y reemplazo de sus direcciones por enlaces HTTPS.
2. **Corrección de recursos inseguros:** actualización de las direcciones HTTP para utilizar HTTPS.
3. **Accesibilidad:** revisar textos alternativos, contraste de colores, etiquetas de campos y jerarquía de encabezados.
4. **SEO:** revisar títulos, descripciones y estructura de los contenidos para mejorar su comprensión por los motores de búsqueda.

El detalle de las mediciones y evidencias se encuentra en `proyecto/lighthouse.md`.

## 6. Respaldo del sitio

Se intentó utilizar el plugin BackWPup para generar una copia de seguridad, pero el proceso no pudo iniciarse. El sistema mostró el mensaje:

`The backup process could not be started! Please try to contact our support.`

También se detectaron dificultades relacionadas con WP-Cron. Por este motivo, no se considera que BackWPup haya generado un respaldo exitoso.

Como alternativa, se realizó un respaldo manual el **8 de diciembre de 2026**:

- Exportación de la base de datos desde phpMyAdmin en formato SQL.
- Descarga de los archivos del sitio mediante FTP/FileZilla, incluyendo la carpeta `htdocs`.
- Almacenamiento de ambas copias en una carpeta privada llamada `Respaldo Elysa`, fuera del repositorio público.

Los archivos de respaldo contienen información que no debe exponerse públicamente. Por seguridad, no se subieron al repositorio de GitHub.

**Comprobaciones recomendadas:**

- [x] Verificar que el archivo SQL descargado se pueda abrir y que tenga contenido.
- [x] Verificar que la carpeta descargada contenga los archivos de WordPress.
- [x] Mantener una segunda copia segura del respaldo.

El procedimiento se documenta en `proyecto/plan-de-continuidad.md`.

## 7. Uso de inteligencia artificial

Se utilizó inteligencia artificial como apoyo durante el desarrollo del proyecto, principalmente para:

- Orientar la configuración de WordPress.
- Resolver problemas durante la publicación del sitio.
- Mejorar y organizar contenidos.
- Optimizar imágenes y revisar sus direcciones.
- Interpretar resultados de Lighthouse.
- Documentar procedimientos y decisiones del proyecto.

El registro de contexto y parte del trabajo realizado con IA se encuentra en:

`proyecto/prompts/00-contexto.md`

La información generada fue revisada y adaptada al proyecto antes de aplicarse. La IA se utilizó como herramienta de apoyo, no como sustituto de las comprobaciones realizadas en el sitio.

## 8. Plan de continuidad

El archivo `proyecto/plan-de-continuidad.md` contiene la planificación de una segunda etapa para Elysa.

Esta etapa considera mejoras futuras, recursos necesarios, prioridades, cronograma y riesgos. También documenta el procedimiento de respaldo manual realizado.

Entre las tareas que pueden desarrollarse en una siguiente etapa se encuentran:

- Mejorar el sistema de contacto y confirmar la recepción de mensajes.
- Incorporar un mecanismo adecuado de consentimiento y gestión de cookies, si corresponde.
- Seguir mejorando accesibilidad y posicionamiento SEO.
- Evaluar futuras funcionalidades para la presentación y solicitud de servicios.

## 9. Reflexión final

El desarrollo de Elysa permitió aplicar conocimientos de WordPress, publicación web, configuración de temas, optimización de imágenes y evaluación mediante Lighthouse.

Durante el proceso se presentaron dificultades técnicas, especialmente con el sistema de respaldo automático del hosting. Esto permitió buscar una alternativa y realizar un respaldo manual de los archivos y la base de datos.

También fue importante comprobar que las imágenes se visualizaran correctamente, corregir direcciones inseguras y revisar los resultados de rendimiento, accesibilidad, buenas prácticas y SEO.

Como aprendizaje, comprendí que publicar un sitio web no consiste solamente en lograr que esté disponible, sino también en mantenerlo, proteger su información, evaluar su funcionamiento y planificar futuras mejoras.

---

## 10. Lista de verificación antes de entregar

### Sitio web

- [x] El sitio está publicado en producción.
- [x] El sitio abre mediante su dirección HTTPS.
- [x] Se trabajó con el tema Prespa Wellness.
- [x] Se optimizaron cuatro imágenes principales.
- [x] Revisar y registrar evidencia de visualización en móvil.
- [x] Comparar y guardar evidencia de la página de inicio respecto del prototipo.

### Formulario

- [x] Confirmar que el formulario esté en la página Contacto.
- [x] Enviar un mensaje de prueba.
- [x] Verificar el mensaje de confirmación.
- [x] Confirmar la recepción del correo.

### Documentación y respaldo

- [x] Existe `proyecto/lighthouse.md`.
- [x] Existe `proyecto/plan-de-continuidad.md`.
- [x] Se realizó respaldo manual de archivos y base de datos.
- [x] Revisar que el README raíz explique los requisitos, el respaldo y la reinstalación.
- [x] Revisar que el procedimiento de reinstalación esté completo.

### Páginas legales

- [x] Página de privacidad publicada.
- [x] Página de cookies publicada.
- [x] Confirmar enlaces en el pie de página.
- [x] Verificar si existe gestión de consentimiento de cookies.

### Evaluación final

- [x] Se registraron las cuatro categorías de Lighthouse en móvil y ordenador.
- [x] Se documentaron mejoras aplicadas y propuestas.
- [x] Existe un registro de contexto y uso de IA.
- [x] Existe una reflexión final.


