# Elysa · Sitio web WordPress

Sitio web desarrollado para el emprendimiento **Elysa**, enfocado en bienestar integral y terapias holísticas. Proyecto correspondiente a la Evaluación 03 de Sitios Web y Landing Pages (MKA1203, DUOC).

- **Sitio en producción:** https://elysa.free.nf/
- **Prototipo en Stitch:** https://stitch.withgoogle.com/projects/13663528510219468781
- **Repositorio del proyecto:** https://github.com/gabrielapino19/mi_emprendimiento_wp
- **Repositorio del Parcial 02:** https://github.com/gabrielapino19/mi-emprendimiento
- **Tema utilizado:** Prespa Wellness
- **Autora:** Gabriela Pino

---

## 1. Contexto del proyecto

Elysa es un emprendimiento dedicado al bienestar integral, que ofrece terapias holísticas y productos personalizados para el equilibrio emocional y energético.

Está dirigido a personas interesadas en el autocuidado, el autoconocimiento y las alternativas complementarias para su bienestar.

El sitio web busca facilitar el acceso a información sobre los servicios y productos de Elysa, permitiendo que las personas conozcan la propuesta del emprendimiento, exploren sus opciones y puedan realizar consultas mediante los canales de contacto.

### Objetivos del sitio

- Presentar la identidad y propuesta de Elysa.
- Informar sobre las terapias y servicios disponibles.
- Entregar contenido relacionado con el bienestar integral.
- Facilitar la comunicación con personas interesadas.
- Transmitir confianza mediante una presentación visual clara y coherente.

---

## 2. Requisitos del proyecto

Para ejecutar el sitio se necesita:

| Elemento | Requisito o configuración |
|---|---|
| CMS | WordPress |
| Tema | Prespa Wellness |
| Tipo de tema | Tema clásico compatible con Gutenberg |
| Hosting | Servidor compatible con WordPress |
| PHP | Versión compatible con la versión de WordPress y el tema instalados |
| Base de datos | MySQL o MariaDB compatible con WordPress |
| Protocolo | HTTPS recomendado |
| Acceso a archivos | FTP o administrador de archivos del hosting |
| Acceso a base de datos | phpMyAdmin o herramienta equivalente |

Se recomienda utilizar versiones de PHP y de base de datos que estén soportadas por la versión de WordPress instalada y por el proveedor de hosting.

### Tema

El tema utilizado es **Prespa Wellness**, descargado desde WordPress.org.

Ficha oficial: https://wordpress.org/themes/prespa-wellness/

El tema se utiliza como base visual del sitio y fue adaptado al contenido y a la identidad del emprendimiento.

---

## 3. Estructura y contenido

El sitio contempla las siguientes secciones:

- **Inicio:** presentación del emprendimiento y bienvenida.
- **Nosotros:** información sobre Elysa, su propósito y valores.
- **Servicios:** presentación de las terapias y alternativas de bienestar.
- **Blog:** publicaciones informativas relacionadas con el bienestar y el autocuidado.
- **Contacto:** formulario y canales de comunicación.

También se publicaron páginas informativas de privacidad y cookies.

### Imágenes optimizadas

Se optimizaron cuatro imágenes principales y se convirtieron al formato WebP para reducir su peso y favorecer la carga del sitio.

- Portada: `elysa-portada.webp`
- Tameana: `tameana.webp`
- Péndulo hebreo: `pendulo-hebreo.webp`
- Reiki Usui: `reiki-usui.webp`

Las imágenes están alojadas en la biblioteca de medios de WordPress y utilizan direcciones HTTPS.

---

## 4. Formulario de contacto

El sitio incluye un formulario de contacto con los siguientes campos:

- Nombre.
- Correo electrónico.
- Asunto.
- Mensaje.

También se dispone de WhatsApp como alternativa de comunicación.

Se realizó una prueba de envío para comprobar el funcionamiento del formulario, la confirmación de envío y la recepción del mensaje en el correo configurado.

---

## 5. Respaldo del sitio

El respaldo permite conservar los archivos y la información de WordPress para recuperar el sitio ante errores, cambios de hosting o problemas técnicos.

### Intento de respaldo automático

Se intentó utilizar el plugin BackWPup para generar una copia de seguridad. Sin embargo, el proceso no pudo iniciarse y mostró el siguiente mensaje:

`The backup process could not be started! Please try to contact our support.`

También se presentaron dificultades relacionadas con WP-Cron. Por este motivo, no se considera que BackWPup haya generado un respaldo exitoso.

### Procedimiento de respaldo manual utilizado

El 8 de diciembre de 2026 se realizó una copia manual del sitio mediante dos procedimientos:

**A. Respaldo de la base de datos**

1. Ingresar al panel de control del hosting.
2. Abrir phpMyAdmin.
3. Seleccionar la base de datos correspondiente a WordPress.
4. Elegir la opción Exportar.
5. Utilizar el método de exportación rápida y el formato SQL.
6. Descargar el archivo `.sql`.
7. Guardarlo en una ubicación privada y segura.

**B. Respaldo de los archivos**

1. Abrir FileZilla o un cliente FTP equivalente.
2. Conectarse al servidor utilizando las credenciales FTP.
3. Ubicar la carpeta `htdocs`, donde se encuentran los archivos del sitio.
4. Descargar la carpeta completa al computador.
5. Comprobar que la descarga haya finalizado correctamente.

**C. Almacenamiento**

Ambas copias se guardaron juntas en una carpeta privada denominada `Respaldo Elysa`, fuera del repositorio público de GitHub.

Por seguridad, los archivos SQL, las credenciales y el archivo `wp-config.php` no deben publicarse en el repositorio.

### Recomendaciones para futuros respaldos

- Realizar respaldos antes de actualizar WordPress, temas o plugins.
- Mantener una copia de la base de datos y otra de los archivos.
- Guardar una segunda copia en una ubicación segura.
- Comprobar periódicamente que los archivos descargados estén completos.
- Realizar una prueba de restauración antes de depender de un respaldo para recuperar el sitio.

---

## 6. Cómo reinstalar el sitio en otro servidor

Para trasladar Elysa a otro hosting se necesitan los archivos descargados y la exportación de la base de datos.

### Paso 1. Preparar el nuevo servidor

1. Contratar o habilitar un hosting compatible con WordPress.
2. Crear una base de datos MySQL o MariaDB.
3. Registrar el nombre de la base de datos, usuario, contraseña y servidor.
4. Habilitar PHP y HTTPS.

### Paso 2. Restaurar los archivos

1. Conectarse al nuevo servidor mediante FTP o el administrador de archivos.
2. Abrir la carpeta pública del sitio.
3. Subir los archivos incluidos en el respaldo de `htdocs`.
4. Comprobar que los archivos de WordPress estén ubicados correctamente.

### Paso 3. Restaurar la base de datos

1. Abrir phpMyAdmin en el nuevo hosting.
2. Seleccionar la base de datos creada.
3. Ingresar a la opción Importar.
4. Seleccionar el archivo `.sql` del respaldo.
5. Ejecutar la importación.
6. Comprobar que las tablas se hayan cargado correctamente.

### Paso 4. Configurar WordPress

1. Revisar el archivo `wp-config.php`.
2. Actualizar los datos de conexión a la nueva base de datos:
   - Nombre de la base de datos.
   - Usuario.
   - Contraseña.
   - Servidor.
3. Revisar la dirección del sitio si cambia el dominio.
4. Actualizar las referencias de URL de forma segura, utilizando una herramienta compatible con WordPress.
5. Verificar que el certificado HTTPS esté activo.

**Importante:** nunca publicar el archivo `wp-config.php`, porque contiene información sensible de conexión.

### Paso 5. Revisar el sitio restaurado

Una vez realizada la migración:

- Ingresar al panel de administración de WordPress.
- Revisar que el tema Prespa Wellness esté activo.
- Comprobar que las páginas y entradas estén disponibles.
- Revisar las imágenes de la biblioteca de medios.
- Verificar los menús y enlaces.
- Comprobar los enlaces permanentes en Ajustes.
- Probar el formulario de contacto.
- Revisar la visualización en computador y celular.
- Confirmar que el sitio funcione mediante HTTPS.

---

## 7. Evaluación de rendimiento con Lighthouse

Se utilizó Lighthouse para evaluar el sitio publicado en móvil y ordenador.

### Resultados finales registrados – 8 de diciembre de 2026

| Categoría | Móvil | Ordenador |
|---|---:|---:|
| Rendimiento | 99 | 99 |
| Accesibilidad | 92 | 93 |
| Buenas prácticas | 100 | 100 |
| SEO | 92 | 92 |

### Mejoras realizadas

1. Conversión de cuatro imágenes principales a formato WebP.
2. Actualización de direcciones HTTP a HTTPS.
3. Revisión de la carga de imágenes y recursos visuales.
4. Análisis de accesibilidad y SEO para identificar oportunidades de mejora.

El análisis detallado se encuentra en:

`proyecto/lighthouse.md`

---

## 8. Plan de continuidad

La segunda etapa del proyecto considera futuras mejoras para ampliar las funcionalidades de Elysa.

Entre las funcionalidades planificadas se encuentran:

- Evaluar la incorporación de una tienda mediante WooCommerce.
- Incorporar un sistema de reservas para terapias.
- Evaluar una pasarela de pago.
- Mejorar la presentación de testimonios.
- Continuar optimizando accesibilidad y SEO.
- Evaluar mejoras de hosting y seguridad.

La planificación incluye recursos necesarios, prioridades, cronograma y riesgos.

Documento:

`proyecto/plan-de-continuidad.md`

---

## 9. Organización del proyecto

Los documentos de planificación, decisiones y evidencias se encuentran organizados dentro de la carpeta `proyecto/`.

Documentos principales:

| Archivo | Contenido |
|---|---|
| `proyecto/examen.md` | Documentación general y lista de verificación del examen final |
| `proyecto/lighthouse.md` | Resultados y análisis de Lighthouse |
| `proyecto/plan-de-continuidad.md` | Planificación de la segunda etapa y respaldo |
| `proyecto/reflexion-final.md` | Reflexión sobre el desarrollo del proyecto |
| `proyecto/prompts/00-contexto.md` | Registro de contexto y apoyo de inteligencia artificial |

---

## 10. Uso de inteligencia artificial

Se utilizaron herramientas de inteligencia artificial como apoyo durante el desarrollo del proyecto.

Se emplearon para:

- Orientar la configuración de WordPress.
- Resolver problemas técnicos durante la publicación.
- Organizar y mejorar los contenidos.
- Apoyar la optimización de imágenes.
- Interpretar los resultados de Lighthouse.
- Documentar procedimientos y decisiones.
- Preparar la documentación final del proyecto.

Las respuestas y propuestas fueron revisadas y adaptadas antes de aplicarlas al sitio.

El registro de contexto se encuentra en:

`proyecto/prompts/00-contexto.md`

---

## 11. Estado final del proyecto

Elysa se encuentra publicado en producción mediante InfinityFree y cuenta con el tema Prespa Wellness, páginas informativas, contenido, formulario de contacto y recursos visuales optimizados.

Se realizó una evaluación con Lighthouse y se documentaron las mejoras aplicadas. Además, se efectuó un respaldo manual de los archivos y de la base de datos, debido a que el respaldo automático mediante BackWPup no pudo completarse.

La documentación del proyecto registra el proceso de desarrollo, las decisiones tomadas, las evidencias, el análisis de rendimiento y las propuestas para una segunda etapa.

**Sitio publicado:** https://elysa.free.nf/

**Repositorio:** https://github.com/gabrielapino19/mi_emprendimiento_wp
