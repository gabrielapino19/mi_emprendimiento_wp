# Plan de continuidad · Etapa 2 de mi sitio

**Emprendimiento:** Elysa  
**Sitio de la etapa 1:** https://elysa.free.nf/  
**Fecha:** 25 de noviembre de 2026

## 1. Qué quedó fuera de la etapa 1 y por qué (3 pts)

En la primera etapa se priorizó contar con un sitio informativo operativo en producción, con identidad visual coherente (tema Prespa Wellness), páginas esenciales (Inicio, Nosotros, Servicios, Blog, Contacto), tres artículos publicados y un formulario de contacto funcional. Las siguientes funcionalidades planificadas en [`decisiones.md`](decisiones.md) quedaron para la etapa 2:

| Funcionalidad | Por qué quedó fuera (tiempo, recursos, costo, conocimientos) | Qué aporta a mi emprendimiento |
|---|---|---|
| **Tienda online de productos** (catálogo con precios y compra directa de preparados de Flores de Bach y complementos de bienestar) | **Tiempo y recursos:** el plazo de 3 semanas de la etapa 1 estuvo enfocado en la estructura base del sitio, y el hosting gratuito InfinityFree presenta límites de almacenamiento y rendimiento que no son adecuados para operar un e-commerce estable. | Permite vender de forma directa y ordenada preparados florales personalizados y productos holísticos sin depender exclusivamente de coordinación manual. |
| **Carrito de compras y pasarela de pago** (Webpay / Transbank o Mercado Pago) | **Costo, recursos y conocimientos:** requiere cuenta comercial formal, configuración de credenciales API, comisiones por transacción, pruebas en ambiente *sandbox* y un servidor con certificado SSL estable y permanente. | Automatiza el cobro con tarjetas de débito y crédito las 24 horas, entrega mayor confianza al comprador y reduce la gestión manual de transferencias. |
| **Sistema de reservas de citas online** (calendario interactivo con elección de horario y confirmación automática para sesiones de Reiki, Tameana, Tarot terapéutico y Péndulo Hebreo) | **Tiempo y recursos técnicos:** configurar disponibilidad por terapeuta/servicio, duración de sesiones, bloqueos de agenda y correos transaccionales confiables requiere mayor tiempo de pruebas y un servidor sin bloqueos en el envío de correos. | Facilita que los consultantes reserven su hora directamente según disponibilidad real, evitando cruces de horario y agilizando la atención. |
| **Cuestionario interactivo de orientación emocional** (test guiado para recomendar terapias o preparados florales según necesidad) | **Tiempo y conocimientos:** implementar lógica condicional entre preguntas, resultados personalizados e integración con el formulario o catálogo exige configuración avanzada y validación de contenidos. | Educa al visitante, ofrece una experiencia cercana y personalizada desde el primer ingreso y orienta mejor cada consulta o compra. |
| **Sección de testimonios interactivos** (muro de reseñas y valoraciones de consultantes) | **Tiempo y recursos:** la etapa 1 se centró en lanzar el sitio; recopilar, moderar y publicar reseñas reales de consultantes requiere un período previo de funcionamiento y atención de clientes. | Aporta prueba social y credibilidad, ayudando a nuevas personas interesadas en el autocuidado a confiar en las terapias de Elysa. |

## 2. Recursos que necesito (2 pts)

| Funcionalidad | Plugin o herramienta | Gratis o de pago | Costo aproximado | Qué tendría que aprender |
|---|---|---|---|---|
| **Tienda online y carrito de compras** | **WooCommerce** | Gratis (núcleo open source; extensiones avanzadas de pago) | \$0 CLP base (extensiones opcionales desde ~\$30.000 - \$60.000 CLP/año) | Creación de productos simples y variables (por ejemplo, frascos o preparados de Flores de Bach), gestión de stock, zonas de envío y manejo de pedidos. |
| **Pasarela de pago en Chile** | **Mercado Pago para WooCommerce** o **Webpay Plus (Transbank)** | Gratis el plugin; de pago la comisión por venta | Plugin \$0; comisión aprox. 2,95% a 3,49% + IVA por transacción | Registro de comercio, obtención de credenciales API (*Access Token / Public Key* o código de comercio), pruebas en modo *sandbox* y políticas de devolución. |
| **Sistema de reservas de citas online** | **Amelia** (Lite o Pro) / **Easy Appointments** | Freemium (versión básica gratuita; versión Pro de pago) | \$0 en versión gratuita; aprox. USD \$49 - \$89/año (~\$45.000 - \$85.000 CLP/año) en versión Pro | Configuración de servicios y duraciones, horarios de atención, recordatorios automáticos por correo y sincronización con Google Calendar. |
| **Cuestionario interactivo** | **Quiz and Survey Master (QSM)** o **WPForms** (con lógica condicional) | Freemium (QSM base gratis; WPForms Pro de pago para lógica condicional) | \$0 con QSM base; WPForms Pro desde ~USD \$49,50/año el primer año | Diseño de árboles de decisión (lógica condicional) para conectar respuestas del usuario con la terapia o preparado floral recomendado. |
| **Sección de testimonios interactivos** | **Site Reviews** o **Strong Testimonials** | Gratis (Freemium) | \$0 CLP en versión gratuita | Moderación de reseñas antes de publicar, inserción mediante bloques o *shortcodes* en Prespa Wellness y control anti-spam. |

**Servidor:** Para la etapa 2 ya no es viable mantener el sitio en un hosting gratuito como InfinityFree debido a sus límites de peticiones por hora (errores 429/500), restricciones de envío de correo PHP y falta de garantías de disponibilidad para pagos y reservas. Se necesitaría contratar un **hosting compartido profesional o VPS administrado con dominio propio** (por ejemplo, `.cl` en NIC Chile + proveedor como Hostinger, EcoHosting o SiteGround, con un costo aproximado de \$30.000 a \$70.000 CLP/año más ~\$10.000 CLP/año del dominio):
- **Espacio en disco:** mínimo **10 GB a 20 GB SSD/NVMe** para alojar imágenes del catálogo, biblioteca de medios y copias de seguridad periódicas de BackWPup.
- **PHP:** versión **8.1 o 8.2+** para asegurar compatibilidad, velocidad y seguridad con WordPress 6.7+, WooCommerce y pasarelas de pago.
- **Base de datos:** **MySQL 8.0 o MariaDB 10.4+** sin límites estrictos de conexiones simultáneas.
- **Certificado SSL:** **HTTPS obligatorio y activo** (Let's Encrypt incluido) para cifrar datos personales en formularios, reservas y procesos de pago.
- **Correo corporativo y SMTP:** cuentas propias (ej. `contacto@elysa.cl`) y envío SMTP autenticado para garantizar la entrega de confirmaciones de citas y compras.

## 3. Priorización y cronograma (2 pts)

Planificación estimada en un horizonte de **3 meses (12 semanas)** una vez finalizada la etapa 1:

| Prioridad | Qué hago | Cuándo (mes o semana) | Resultado esperado |
|---|---|---|---|
| **1** | **Contratar dominio propio + hosting profesional, activar SSL y configurar SMTP; migrar el sitio usando el respaldo de BackWPup.** | Mes 1 · Semanas 1 y 2 | Sitio de Elysa operando en dominio propio con HTTPS estable, mejor velocidad de carga y sin errores 429/500 ni bloqueos de correo. |
| **2** | **Instalar, configurar y probar el sistema de reservas de citas online** para Reiki, Tameana, Tarot terapéutico y Péndulo Hebreo. | Mes 1 · Semanas 3 y 4 | Calendario operativo en la web donde los consultantes reservan su sesión y reciben confirmación automática por correo. |
| **3** | **Implementar la sección de testimonios interactivos** e incorporar las primeras reseñas de consultantes en Inicio y Servicios. | Mes 2 · Semanas 5 y 6 | Muro de valoraciones visible y moderado que refuerza la confianza de nuevos visitantes. |
| **4** | **Instalar WooCommerce, cargar catálogo de productos e integrar pasarela de pago (Mercado Pago / Webpay)** con pruebas en *sandbox*. | Mes 2 y 3 · Semanas 7 a 10 | Tienda online operativa con carrito de compras y pagos en línea validados para preparados florales y productos de bienestar. |
| **5** | **Crear e integrar el cuestionario interactivo de orientación emocional** conectado a los servicios y productos de la tienda. | Mes 3 · Semanas 11 y 12 | Herramienta interactiva publicada que guía al usuario hacia la terapia o preparado floral más acorde a su necesidad. |

```mermaid
gantt
    dateFormat YYYY-MM-DD
    title Plan de continuidad · Etapa 2 de Elysa (12 semanas)
    section Infraestructura
    Dominio propio, hosting pago, SSL y migración :2026-12-01, 14d
    section Agendamiento y Confianza
    Sistema de reservas de citas online           :2026-12-15, 14d
    Sección de testimonios interactivos           :2026-12-29, 14d
    section Comercio Electrónico
    Catálogo WooCommerce y pasarela de pago       :2027-01-12, 28d
    section Experiencia Guiada
    Cuestionario interactivo de orientación       :2027-02-09, 14d
```

## 4. Riesgos y mitigación (1 pt)

| Riesgo | Qué haría | Cuándo se activa |
|---|---|---|
| **Los plugins de pago (reservas Pro) o las comisiones superan el presupuesto inicial** | Iniciar con versiones gratuitas funcionales (*Easy Appointments* / *Amelia Lite*, *WooCommerce* base y *QSM* gratis) y habilitar pago por transferencia bancaria sin comisión mientras crece el volumen de ventas. | Al cotizar licencias en el Mes 1 o si los costos fijos superan el presupuesto definido antes de instalar cada plugin. |
| **Errores o pérdida de información durante la migración desde InfinityFree al nuevo hosting** | Generar previamente un respaldo completo con BackWPup (base de datos + `wp-content`) y validar primero la restauración en Local WP antes de modificar los DNS hacia el nuevo servidor. | Antes de iniciar la migración en la Semana 1 o si la importación en el nuevo servidor arroja errores. |
| **Los correos de confirmación de reservas o compras no llegan al cliente o caen en spam** | Configurar WP Mail SMTP con el correo corporativo del nuevo hosting (registros SPF/DKIM) y probar el flujo completo; mantener un botón directo a WhatsApp en la página de Contacto y confirmación. | Si durante las pruebas de reservas o WooCommerce el correo de notificación no llega en menos de 5 minutos. |
| **Incompatibilidad visual o caída de rendimiento al sumar WooCommerce y reservas sobre Prespa Wellness** | Probar cada plugin nuevo en entorno de pruebas (*staging* o Local WP) uno a la vez, activar caché de página, comprimir imágenes a WebP y evaluar un tema compatible con WooCommerce si hubiera conflictos graves. | Si tras activar un plugin nuevo se rompe el diseño móvil, aparece un error fatal o el rendimiento en Lighthouse cae drásticamente. |

## Respaldo manual de Elysa – 8 de diciembre de 2026

Debido a que BackWPup no pudo iniciar el proceso de respaldo y se detectaron problemas con WP-Cron, se realizó un respaldo manual del sitio.

Se exportó la base de datos desde phpMyAdmin en formato SQL y se descargaron los archivos del sitio desde el servidor mediante FTP utilizando FileZilla.

Ambas copias se almacenaron en una carpeta privada del computador, fuera del repositorio público de GitHub.

**Resultado:** respaldo manual de la base de datos y los archivos de WordPress completado.
