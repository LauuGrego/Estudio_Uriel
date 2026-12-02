# Guía de Prompts para el Desarrollo: Estudio Jurídico Dr. Uriel Ponce

Este documento recopila los prompts estructurados paso a paso para ejecutar el desarrollo de la presencia digital del estudio jurídico laboral del Dr. Uriel Ponce en Entre Ríos, cubriendo desde la redacción estratégica y el código frontend Jamstack, hasta la configuración de canales y el diseño de piezas gráficas.

---

## Índice de Prompts

1. [Prompt 1: Redacción de Contenidos y Mensajes (Copywriting de Conversión)](#prompt-1-redacci%C3%B3n-de-contenidos-y-mensajes-copywriting-de-conversi%C3%B3n)
2. [Prompt 2: Desarrollo Frontend Jamstack (HTML5 + Tailwind CSS + Vanilla JS)](#prompt-2-desarrollo-frontend-jamstack-html5--tailwind-css--vanilla-js)
3. [Prompt 3: Configuración de Canales y WhatsApp Business](#prompt-3-configuraci%C3%B3n-de-canales-y-whatsapp-business)
4. [Prompt 4: Generación de Piezas Gráficas para Redes Sociales (4 Flyers)](#prompt-4-generaci%C3%B3n-de-piezas-gr%C3%A1ficas-para-redes-sociales-4-flyers)

---

## Prompt 1: Redacción de Contenidos y Mensajes (Copywriting de Conversión)

**Uso recomendado:** Pegar en ChatGPT, Claude o Gemini para redactar los textos finales antes de integrarlos al código.

```
Actúa como un redactor publicitario senior (Copywriter) especializado en servicios legales y páginas de aterrizaje de alta conversión (Direct Response).

Tu objetivo es redactar todos los textos para la landing page y los mensajes de contacto del "Estudio Jurídico Dr. Uriel Ponce", ubicado en Entre Ríos, Argentina.

### CONTEXTO DEL CLIENTE Y AUDIENCIA:
- Profesional: Dr. Uriel Ponce, abogado especialista en Derecho Laboral y Riesgos del Trabajo (ART).
- Público objetivo: Trabajadores operativos, peones rurales, empleados de comercio y operarios de fábricas que acaban de sufrir un accidente laboral, tienen una enfermedad profesional o fueron despedidos.
- Canal de llegada: Teléfono celular. Buscan asistencia urgente, clara y directa.
- Tono: Empático, seguro, transparente, profesional y 100% desprovisto de tecnicismos legales innecesarios o palabras complejas.

### ENTREGABLES REQUERIDOS:

1. Cabecera y Hero Section:
   - Titular principal (H1): Directo a la necesidad del trabajador (máximo 12 palabras).
   - Subtítulo o bajada: 2 líneas explicando que el contacto es inmediato y confidencial por WhatsApp.
   - 3 viñetas de confianza rápida (ej. "Atención en toda la provincia de Entre Ríos", "Sin formularios complejos", "Consulta directa con el abogado").

2. Las 4 Tarjetas de Acción (Disparadores de Conversión):
   Para cada una de las 4 situaciones, define:
   - Título de la tarjeta (en formato de pregunta empática).
   - Bajada explicativa (1 frase corta).
   - Texto del botón (Llamado a la acción claro).
   - Mensaje de WhatsApp predeterminado que se abrirá en el celular del cliente.

   Casos:
   * Caso A: Accidente de trabajo / Trámite ante ART.
   * Caso B: Enfermedad profesional o secuelas laborales.
   * Caso C: Despido, indemnización o trabajo no registrado.
   * Caso D: Consulta laboral general o dudas sobre derechos.

3. Datos de Respaldo y Pie de Página:
   - Bloque de presentación profesional breve del Dr. Uriel Ponce (máximo 3 líneas destacando matrícula y especialidad).
   - Estructuración de datos útiles: dirección física del estudio en Entre Ríos, horarios de atención y advertencia legal estándar.

```

---

## Prompt 2: Desarrollo Frontend Jamstack (HTML5 + Tailwind CSS + Vanilla JS)

**Uso recomendado:** Pegar en Cursor, Claude 3.5 Sonnet, v0 o ChatGPT para generar el archivo de código final.

```
Actúa como un Desarrollador Frontend Senior y Arquitecto Web especializado en desarrollo Jamstack y landing pages de ultra alto rendimiento (Core Web Vitals 95+).

Tu misión es programar el código completo en un único archivo `index.html` autoconforme, listo para producción y despliegue inmediato en Cloudflare Pages o Vercel, para la landing page del "Estudio Jurídico Dr. Uriel Ponce" (Derecho Laboral y ART en Entre Ríos, Argentina).

### 1. REQUERIMIENTOS DE ARQUITECTURA Y RENDIMIENTO:
- Enfoque: Jamstack estático (Zero-Backend, cero bases de datos, sin WordPress).
- Meta de carga: Menor a 1.5 segundos en conexiones móviles 3G/4G.
- Stack:
  * HTML5 semántico accesible (etiquetas header, main, section, footer, roles ARIA).
  * Tailwind CSS cargado vía CDN oficial.
  * JavaScript Vanilla (ES6+) liviano (&lt;15 KB) para ruteo de WhatsApp y analítica.
  * Íconos: SVG limpios y optimizados (estilo Lucide o Heroicons).

### 2. CONFIGURACIÓN CENTRALIZADA EN JS:
Al inicio del script, incluye un objeto de configuración para modificar teléfonos y mensajes sin tocar el maquetado HTML:

```javascript
const CONFIG = {
  lawyerName: "Dr. Uriel Ponce",
  firmName: "Estudio Jurídico Ponce &amp; Asoc.",
  specialty: "Especialista en Derecho Laboral y Riesgos del Trabajo (ART)",
  province: "Entre Ríos, Argentina",
  phoneDisplay: "(03442) 15-XXXXXX",
  phoneRaw: "5493442XXXXXX", // Formato internacional sin '+' ni espacios
  googleMapsUrl: "https://maps.google.com/?q=Estudio+Juridico+Uriel+Ponce",
  messages: {
    accident: "Hola Dr. Ponce, me comunico porque sufrí un accidente laboral y necesito asesoramiento con la ART.",
    disease: "Hola Dr. Ponce, quería consultar por una enfermedad laboral o secuela de mi trabajo.",
    layoff: "Hola Dr. Ponce, me despidieron y necesito asesoramiento para calcular mi indemnización.",
    general: "Hola Dr. Ponce, quisiera hacerle una consulta legal sobre mi situación laboral."
  }
};

```

### 3\. DISEÑO Y SISTEMA VISUAL (MOBILE-FIRST):

* Paleta:  
  * Primario: Azul marino profundo (`#0F172A` / `#1E293B`) para transmitir autoridad y seriedad legal.
  * Fondo: Blanco puro (`#FFFFFF`) y fondo alternado en gris suave (`#F8FAFC`).
  * Acento de prestigio: Ocre / Dorado sutil (`#C5A059`) para sellos o insignias de matrícula.
  * Acento de acción: Verde WhatsApp oficial (`#25D366` hover `#1EBE5D`) para los botones de consulta.
* Tipografía: Inter / System Sans-serif, con contrastes nítidos y fuentes grandes aptas para lectura bajo luz solar en celulares.

### 4\. COMPONENTES Y ESTRUCTURA OBLIGATORIA:

1. Header / Topbar:  
  * Logotipo tipográfico institucional con subtítulo de especialidad y matrícula.
  * Botón directo de llamada telefónica de emergencia (`tel:+549...`).
2. Hero Section:  
  * Título H1 enfocado en el problema: "¿Tuviste un accidente de trabajo o te despidieron en Entre Ríos?"
  * Párrafo de apoyo y badge: "Atención legal inmediata en toda la provincia de Entre Ríos".
3. Módulo Central (Tarjetas Disparadoras - Grid 1 col en móvil, 2 cols en desktop):  
  * Tarjeta 1: Accidente laboral / ART.
  * Tarjeta 2: Enfermedad profesional.
  * Tarjeta 3: Despido e indemnización.
  * Tarjeta 4: Consulta general.
  * Cada tarjeta debe tener un botón con ícono de WhatsApp que ejecute la apertura del chat con el texto predeterminado correspondiente.
4. Sección de Ubicación y Footer:  
  * Dirección física real del estudio en Entre Ríos con botón para abrir en Google Maps.
  * Contenedor para Código QR descargable o escaneable.
  * Botón flotante persistente de WhatsApp en el ángulo inferior derecho con efecto de atención sutil.

### 5\. SEO LOCAL Y METADATOS:

Incluye en el ``:

* Metatags de Open Graph completos (og:title, og:description, og:type, og:image) para que al compartir el enlace por WhatsApp se genere una vista previa profesional.
* Meta title y meta description enfocados en Entre Ríos y accidentes de trabajo.