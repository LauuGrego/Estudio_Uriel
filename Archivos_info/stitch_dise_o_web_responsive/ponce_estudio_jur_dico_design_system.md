---
name: "Ponce Estudio Jurídico — Modern Legal Experience"
description: "Identidad visual Black & Gold minimalista y centrada en las personas para Ponce Estudio Jurídico, especialista en Derecho Laboral y Riesgos del Trabajo."
---

## Overview

Ponce Estudio Jurídico combina **Corporate Minimalista + Human-Centered Design** para transmitir confianza, profesionalismo, cercanía y modernidad sin caer en clichés jurídicos antiguos ni en estéticas genéricas de startup. El usuario —trabajadores que atraviesan un accidente laboral, enfermedad profesional, despido o duda sobre sus derechos— debe reconocer su problema de inmediato y encontrar un camino directo hacia la consulta por WhatsApp.

La experiencia adopta una estética **Black & Gold** de alto contraste sobre fondos oscuros (`#0B0B0B` y `#1F1F1F`) con acentos en dorado elegante (`#D4AF37`) reservados estrictamente para jerarquía visual, iconografía y detalles clave, manteniendo amplios espacios de descanso para que la lectura resulte ligera tanto en desktop como en celulares.

## Colors

La paleta distribuye aproximadamente un 60% de negro profundo y tonos oscuros, 25% de superficies grises oscuras, 10% de dorado y 5% de blanco cálido, utilizando el verde oficial de WhatsApp exclusivamente para los accesos directos de conversación.

- **Negro profundo (`#0B0B0B`)**: Fondo principal de header, hero y footer.
- **Gris oscuro (`#1F1F1F`)**: Superficie de tarjetas disparadoras y contenedores elevados.
- **Dorado elegante (`#D4AF37`)**: Iconos, subrayados de acento y palabras destacadas. Nunca se aplica de forma masiva.
- **Bronce dorado (`#B89032`)**: Variación para profundidad, estados hover y bordes sutiles.
- **Blanco cálido (`#F5F3ED`)**: Tipografía principal de alto contraste sobre fondos oscuros.
- **Gris suave (`#4A4A4A`)**: Elementos secundarios, divisores y detalles neutros.

```yaml
colors:
  negro-profundo: "#0B0B0B"
  gris-oscuro: "#1F1F1F"
  gris-suave: "#4A4A4A"
  dorado-elegante: "#D4AF37"
  bronce-dorado: "#B89032"
  blanco-calido: "#F5F3ED"
  surface: "#0B0B0B"
  on-surface: "#F5F3ED"
  surface-container: "#1F1F1F"
  on-surface-container: "#F5F3ED"
  surface-elevated: "#262626"
  on-surface-elevated: "#F5F3ED"
  on-surface-muted: "#C8C6C5"
  primary: "#D4AF37"
  on-primary: "#0B0B0B"
  secondary: "#B89032"
  on-secondary: "#0B0B0B"
  outline: "#303030"
  outline-gold: "#574500"
  whatsapp: "#25D366"
  on-whatsapp: "#0B0B0B"
```

## Typography

Se combinan dos familias tipográficas de Google Fonts: **Manrope** para encabezados (moderna, geométrica y profesional) e **Inter** para subtítulos, botones, datos institucionales y textos secundarios (funcional y de excelente legibilidad en pantallas móviles).

Icons: Lucide

```yaml
typography:
  display-lg:
    fontFamily: "Manrope"
    fontSize: 52px
    fontWeight: 600
    lineHeight: 60px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Manrope"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Manrope"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Manrope"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Manrope"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Manrope"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.5px
```

## Layout & Spacing

El diseño es **mobile-first** con prioridad absoluta al teléfono celular y adaptación progresiva a desktop mediante CSS Grid y Flexbox:

- **Ancho máximo del contenedor**: `1200px` en desktop, con ancho de lectura de `680px` para bloques de texto.
- **Header institucional**: Altura aproximada de `80px` en desktop, compacto en móvil.
- **Grilla de tarjetas disparadoras**: `2 × 2` en desktop, apilada (`1 por fila`) en móvil.
- **Ubicación y contacto**: Dos columnas en desktop (datos + botón a Google Maps a la izquierda, mapa integrado a la derecha) y apilada en móvil.
- **WhatsApp**: Botón flotante discreto en desktop y barra inferior fija (`Consultar por WhatsApp`) en móvil que respeta áreas seguras sin tapar contenido.
- **Espaciado**: Entre `80px` y `100px` entre secciones en desktop; `20px` a `24px` de padding lateral en móvil.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 80px
  page-margin: 24px
```

## Elevation & Depth

La jerarquía visual se construye mediante **capas tonales** (`#0B0B0B` como base y `#1F1F1F` para tarjetas) combinadas con **bordes dorados sutiles** (`outline` / `outline-gold`) y sombras suaves difusas. En estado hover, las tarjetas se elevan ligeramente e intensifican su borde hacia bronce dorado (`#B89032`), sin brillos neón ni desenfoques excesivos.

## Shapes

Geometría limpia y profesional con esquinas redondeadas consistentes:

- **Tarjetas**: `16px` (`rounded-lg`).
- **Botones**: `12px` (`rounded-md`).
- **Chips o acentos menores**: `8px` (`rounded-sm`) o `9999px` (`rounded-full`) para el botón flotante.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Se utilizan únicamente cuatro tipos de animación discreta (`200ms–300ms`), respetando `prefers-reduced-motion`:

1. **Fade-in suave** para títulos y secciones al cargar.
2. **Elevación sutil de tarjetas** al pasar el cursor (`translateY(-2px)`), acompañado de desplazamiento sutil del icono y de la flecha hacia arriba y a la derecha.
3. **Transiciones de color** en botones y bordes.
4. **Entrada sutil al hacer scroll** sin animaciones pesadas que perjudiquen la experiencia móvil.

```yaml
motion:
  state-change:
    duration: 200ms
    delay: 0ms
    timingFunction: ease-out
  card-hover:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tono de voz**: Cercano, profesional, claro y humano en español rioplatense (*"¿Qué problema laboral estás atravesando?"*, *"Te asesoramos y acompañamos..."*, *"Tenés dudas sobre tu indemnización"*). Sin tecnicismos innecesarios ni promesas exageradas.
- **Lo que NO se incluye**: Sin secciones extensas de «Quiénes somos», sin listados de 20 servicios, sin formularios de contacto (la conversión es directa por WhatsApp), sin blog, sin FAQ interminables, sin carruseles automáticos y sin estadísticas o testimonios inventados.
- **Fotografía**: Espacios de trabajo jurídico reales con luz natural y calidez humana; nunca martillos de juez, columnas romanas, apretones de manos genéricos ni abogados posando con brazos cruzados.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
