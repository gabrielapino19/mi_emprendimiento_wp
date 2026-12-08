# Análisis de rendimiento con Lighthouse

**Sitio analizado:** https://elysa.free.nf/  
**Herramienta:** Google PageSpeed Insights (Lighthouse)  
**Dispositivo:** móvil  
**Fecha del análisis:** 25 de noviembre de 2026

## 1. Resultados (1 pt)

| Categoría | Puntaje en móvil (0 a 100) | Referencia en ordenador |
|---|---|---|
| Rendimiento | **98** | 99 |
| Accesibilidad | **87** | 87 |
| Buenas prácticas | **100** | 100 |
| SEO | **91** | 91 |

**Métricas clave observadas en móvil (Rendimiento):**
- **First Contentful Paint (FCP):** 1,3 s
- **Renderizado del mayor elemento con contenido (LCP):** 1,3 s
- **Total Blocking Time (TBT):** 0 ms
- **Cambios de diseño acumulados (CLS):** 0
- **Speed Index (SI):** 3,8 s *(única métrica en rango medio/ámbar)*

**Evidencia:**
- Informe en móvil: [PageSpeed Insights · Móvil (`https://elysa.free.nf/`)](https://pagespeed.web.dev/analysis/https-elysa-free-nf/qqb7w0lqhe6x5iky5vfx21?form_factor=mobile)
- Informe complementario en escritorio: [PageSpeed Insights · Ordenador (`https://elysa.free.nf/`)](https://pagespeed.web.dev/analysis/https-elysa-free-nf/qqb7w0lqhe6x5iky5vfx21?form_factor=desktop)

## 2. Análisis (1 pt)

- **Qué significan mis puntajes:**
  - **Rendimiento (98/100 en móvil):** mide la velocidad de carga, respuesta e interactividad visual en una conexión móvil simulada. Con `FCP` y `LCP` en `1,3 s`, `0 ms` de bloqueo (`TBT`) y `0` en cambios de diseño acumulados (`CLS`), el sitio carga muy rápido y de forma estable; únicamente el *Speed Index* (`3,8 s`) aparece en rango medio por la velocidad de respuesta del servidor gratuito.
  - **Accesibilidad (87/100):** evalúa qué tan utilizable es la web para todas las personas, incluyendo usuarios con lectores de pantalla o baja visión (contraste de colores, textos alternativos en imágenes, jerarquía de encabezados y etiquetas). Es un buen puntaje base, pero constituye el principal ámbito de mejora.
  - **Buenas prácticas (100/100):** verifica el cumplimiento de estándares técnicos modernos de seguridad, ausencia de errores en consola y correcta entrega de recursos. El sitio cumple con todas las verificaciones técnicas evaluadas.
  - **SEO (91/100):** mide qué tan bien estructurada está la página para ser comprendida e indexada por buscadores como Google. Muestra una optimización técnica sólida con margen para pequeños ajustes de metadatos o enlaces.
- **Mi mejor categoría y por qué:** **Buenas prácticas (100/100)** y **Rendimiento (98/100 en móvil / 99/100 en escritorio)**, lo que refleja una experiencia de navegación rápida, estable (`CLS = 0`) y un adecuado cumplimiento de las verificaciones técnicas gracias a una portada liviana y limpia con el tema Prespa Wellness.
- **Mi categoría más débil y por qué:** **Accesibilidad (87/100)**, convirtiéndose en el principal ámbito de mejora identificado. En diseños minimalistas de tonos suaves es habitual encontrar elementos con contraste insuficiente, atributos `alt` faltantes o saltos en la jerarquía de encabezados que conviene corregir para lograr una navegación más inclusiva.
- **Problemas que encontré en el informe:** aunque el desempeño técnico general es muy sólido, la herramienta muestra oportunidades de mejora en **Accesibilidad (87)**, detalles menores en **SEO (91)** y un **Speed Index de 3,8 s** en versión móvil (influenciado por los límites de tiempo de respuesta del hosting gratuito InfinityFree).

### Conclusión del análisis Lighthouse

De acuerdo con la evaluación realizada mediante Google PageSpeed Insights (Lighthouse) tanto en **móvil** como en **escritorio**, el sitio web obtuvo resultados muy favorables en la mayoría de las categorías analizadas. Destaca especialmente el **rendimiento** (**98 puntos en móvil** y **99 en escritorio**) y las **prácticas recomendadas (100 puntos)**, lo que refleja una experiencia de navegación rápida, sin bloqueos (`TBT = 0 ms`) ni saltos visuales (`CLS = 0`) y con un adecuado cumplimiento de las verificaciones técnicas.

Por otra parte, la categoría **SEO** alcanzó **91 puntos**, evidenciando un buen nivel de optimización técnica para facilitar la comprensión del sitio por parte de los motores de búsqueda. Sin embargo, la **accesibilidad** obtuvo **87 puntos**, convirtiéndose en el principal ámbito de mejora identificado junto con el **Speed Index de 3,8 s** en móvil (asociado a los límites del servidor gratuito InfinityFree), por lo que se recomienda revisar los elementos específicos señalados por Lighthouse para facilitar una navegación más inclusiva.

En conclusión, el sitio presenta un desempeño técnico sólido. Se recomienda mantener las condiciones de rendimiento y buenas prácticas alcanzadas, junto con implementar mejoras progresivas en accesibilidad, SEO y velocidad de respuesta del servidor en la Etapa 2, con el propósito de fortalecer la experiencia del usuario y la calidad general del sitio web.

## 3. Mejoras (1 pt)

| Mejora | Qué problema resuelve | ¿Aplicada o propuesta? | Resultado (si la aplicaste) |
|---|---|---|---|
| **Revisar contraste de colores, textos alternativos (`alt`) y jerarquía de encabezados** | Atiende los puntos pendientes de **Accesibilidad (87/100)** para mejorar la legibilidad de textos suaves sobre fondos claros y facilitar la navegación mediante lectores de pantalla. | Propuesta | Pendiente de aplicar en los bloques de WordPress y CSS adicional del tema Prespa Wellness. |
| **Completar y ajustar meta descripciones, títulos y atributos SEO en Yoast SEO** | Permite llevar la categoría **SEO (91/100)** hacia un puntaje cercano a 100, optimizando cómo se indexa y muestra Elysa en buscadores. | Propuesta | Revisión pendiente página por página en el panel de Yoast SEO. |
| **Optimizar imágenes a WebP y migrar a hosting pago con caché en Etapa 2** | Reduce el **Speed Index en móvil (3,8 s)** y mejora el tiempo de respuesta inicial del servidor más allá de los límites de InfinityFree. | Propuesta | Planificada como Prioridad 1 en [`plan-de-continuidad.md`](plan-de-continuidad.md). |

> No se evalúa que saques un puntaje alto, sino que entiendas qué mide Lighthouse y qué harías para mejorar. Reconoce los límites del hosting gratuito si influyen en tu resultado.
>
> 
## Nueva medición después de optimizar imágenes

**Fecha:** 8 de diciembre de 2026  
**Sitio evaluado:** https://elysa.free.nf/  
**Herramienta:** Google PageSpeed Insights / Lighthouse

### Resultados en móvil

| Categoría | Puntuación |
|---|---:|
| Rendimiento | 99 |
| Accesibilidad | 92 |
| Buenas prácticas | 77 |
| SEO | 92 |

### Resultados en ordenador

| Categoría | Puntuación |
|---|---:|
| Rendimiento | 99 |
| Accesibilidad | 93 |
| Buenas prácticas | 77 |
| SEO | 92 |

### Cambios realizados

Se optimizaron las cuatro imágenes principales del sitio y se convirtieron al formato WebP. Posteriormente, se subieron a la Biblioteca de medios de WordPress y se reemplazaron las direcciones externas por las nuevas direcciones alojadas en el propio sitio.

Se verificó que las imágenes cargaran correctamente y que el diseño de la página se mantuviera después de actualizar.

### Análisis

Los resultados muestran un rendimiento de 99 puntos tanto en móvil como en ordenador. La accesibilidad alcanzó 92 puntos en móvil y 93 en ordenador. El SEO obtuvo 92 puntos en ambos dispositivos.

La categoría de buenas prácticas obtuvo 77 puntos, por lo que requiere una revisión de los diagnósticos de Lighthouse para identificar los problemas concretos y determinar las correcciones necesarias.


### Correcciones realizadas

Se verificó el funcionamiento del sitio mediante HTTPS y se actualizaron las cuatro imágenes principales para utilizar direcciones seguras.

Después de estos cambios se realizó una nueva evaluación con Google PageSpeed Insights. La categoría Buenas prácticas alcanzó 100 puntos tanto en móvil como en ordenador.

Aunque algunos diagnósticos de seguridad todavía muestran advertencias, estos ya no afectan la puntuación de esta categoría. Se deja constancia de los resultados obtenidos y de las mejoras realizadas.

### Evidencias

- Captura de Lighthouse en móvil con 100 puntos en Buenas prácticas.
- <img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2cf0b207-2b24-4e0d-9e23-11eaa2efce09" />

- Captura de Lighthouse en ordenador con 100 puntos en Buenas prácticas.
- <img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f97a8fa7-7c73-4226-b178-18c7aa8fafe4" />



