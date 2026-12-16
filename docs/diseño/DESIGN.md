---
name: "Senderos del Sur — Sistema de Diseño"
description: "Sistema de diseño natural, cálido y fiable para el club de senderismo Senderos del Sur, optimizado para legibilidad WCAG AA y soporte de tema claro y oscuro."
---

## Overview

**Senderos del Sur** es un club de senderismo fundado en 2009 para socios de 30 a 65 años y familias que buscan disfrutar de la montaña en grupo con seguridad y cercanía. El sistema visual transmite **confianza, calidez y arraigo natural**, evitando estridencias o adornos innecesarios.

El estilo combina una estructura clara y ordenada de inspiración editorial/moderna con fondos claros cálidos muy limpios (blanco piedra `#FAF9F6` y arena neutra `#F2F0EC`), un verde bosque profundo como color principal y acentos en tonos tierra terracota. Las esquinas suavemente redondeadas y las sombras sutiles aportan cercanía y jerarquía táctil sin recargar la lectura.

## Colors

La paleta parte de un **verde bosque** profundo (`primary`) para las acciones principales, la marca y los elementos de confianza, combinado con un **tono tierra terracota** (`secondary`) para acentos, fechas destacadas y llamadas de atención secundarias, sobre **fondos claros cálidos y sobrios** (`surface` en blanco piedra `#FAF9F6`). Incluye un modo oscuro deliberado en tono pizarra bosque profundo y verdes suaves para el conmutador de tema en la cabecera.

- **Primary (Verde bosque):** Identidad del club, botones principales, enlaces activos y cifras clave.
- **Secondary (Tierra / Terracota):** Acentos cálidos, iconos de ruta y etiquetas de énfasis.
- **Surface (Blanco piedra / Pizarra bosque):** Fondos de página y tarjetas con separación tonal limpia y profesional.
- **Dificultad (Fácil / Moderada / Difícil):** Roles semánticos de alto contraste que siempre acompañan a una etiqueta textual e icono, nunca solo color.

```yaml
colors:
  light:
    primary: "#05371F"
    on-primary: "#FFFFFF"
    primary-container: "#214E34"
    on-primary-container: "#FFFFFF"
    secondary: "#914B25"
    on-secondary: "#FFFFFF"
    secondary-container: "#F7DFD2"
    on-secondary-container: "#552000"
    tertiary: "#4E2027"
    on-tertiary: "#FFFFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    background: "#FAF9F6"
    on-background: "#181A17"
    surface: "#FAF9F6"
    surface-dim: "#DBD7CF"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F0EC"
    surface-container: "#EAE7E1"
    surface-container-high: "#E3DFD8"
    surface-container-highest: "#DBD7CF"
    on-surface: "#181A17"
    surface-variant: "#DDE5DC"
    on-surface-variant: "#3E463F"
    outline: "#6B726C"
    outline-variant: "#C6CDC7"
    difficulty-easy-bg: "#E3F2E7"
    difficulty-easy-text: "#05371F"
    difficulty-moderate-bg: "#FBE8DB"
    difficulty-moderate-text: "#6E310D"
    difficulty-hard-bg: "#FCE4E5"
    difficulty-hard-text: "#68191F"
  dark:
    primary: "#A1D2AF"
    on-primary: "#073820"
    primary-container: "#214E34"
    on-primary-container: "#EBF3EA"
    secondary: "#FFB692"
    on-secondary: "#552000"
    secondary-container: "#773711"
    on-secondary-container: "#FFEDE6"
    tertiary: "#FCB4BA"
    on-tertiary: "#502228"
    error: "#FFB4AB"
    on-error: "#690005"
    background: "#111412"
    on-background: "#E6E8E4"
    surface: "#111412"
    surface-dim: "#111412"
    surface-bright: "#343B36"
    surface-container-lowest: "#0C0F0D"
    surface-container-low: "#171B18"
    surface-container: "#1E231F"
    surface-container-high: "#262C27"
    surface-container-highest: "#2F3630"
    on-surface: "#E6E8E4"
    surface-variant: "#3E463F"
    on-surface-variant: "#C1C9C0"
    outline: "#8B938B"
    outline-variant: "#3E463F"
    difficulty-easy-bg: "#1B3D27"
    difficulty-easy-text: "#A1D2AF"
    difficulty-moderate-bg: "#4A2611"
    difficulty-moderate-text: "#FFB692"
    difficulty-hard-bg: "#4D1E24"
    difficulty-hard-text: "#FCB4BA"
```

## Typography

Se utiliza una familia sans-serif humanista de alta legibilidad (**Source Sans 3**) para todo el texto funcional, metadatos y botones, combinada con **Libre Franklin** en pesos altos (700 y 800) para titulares rotundos y cifras destacadas. **Source Code Pro** queda reservada para códigos o datos técnicos si fueran necesarios.

Todos los tamaños superan ampliamente los mínimos de legibilidad para un público de 30 a 65 años y soportan zoom del 200% sin solapamientos.

```yaml
typography:
  display-lg:
    fontFamily: "Libre Franklin"
    fontSize: 52px
    fontWeight: 800
    lineHeight: 60px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Libre Franklin"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Libre Franklin"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Libre Franklin"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Libre Franklin"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Libre Franklin"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Source Sans 3"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Source Sans 3"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Source Sans 3"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Source Sans 3"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Source Sans 3"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.15px
  label-sm:
    fontFamily: "Source Sans 3"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

El diseño de escritorio (1440 px de ancho) emplea una **rejilla centrada de ancho máximo 1280 px** con márgenes laterales generosos (`64px` en escritorio, `24px` en móvil) y una escala base de **8 px** (con paso medio de 4 px).

Las secciones alternan entre anchura completa (portada panorámica, pie de página) y bloques contenidos en rejilla de 12 columnas con canal de `24px` (`gutter-lg`), manteniendo amplio aire vertical (`64px`–`80px` entre bloques principales) para facilitar el escaneo rápido en menos de 5 segundos.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 64px
```

## Elevation & Depth

La jerarquía visual se apoya en **capas tonales suaves** (`surface` → `surface-container-lowest` en tarjetas) combinadas con **sombras ambientales muy sutiles** (`0 4px 20px rgba(30, 27, 21, 0.06)` en reposo y `0 10px 28px rgba(30, 27, 21, 0.10)` al pasar el cursor). Se evitan bordes gruesos o sombras duras; los contornos sutiles (`outline-variant`) solo refuerzan la separación en modo oscuro o en elementos interactivos.

## Shapes

Esquinas suavemente redondeadas que evocan naturalidad y cercanía: `8px` para botones y campos, `16px` para tarjetas de ruta y bloques destacados, y `9999px` (píldora) para etiquetas de dificultad.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Las transiciones son sobrias, rápidas y orgánicas. Los cambios de estado en botones y enlaces responden en `150ms` con desaceleración suave, y la elevación de tarjetas al pasar el cursor ocurre en `200ms`. Solo se animan `transform`, `opacity` y `color`, respetando siempre `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  card-hover:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tono de voz:** Cercano, claro, práctico y fiable. Habla de tú o en primera persona del plural ("Caminamos juntos", "Apúntate a la salida"), evitando tecnicismos innecesarios o lenguaje comercial agresivo.
- **Idioma y capitalización:** Todo el contenido en español con mayúscula inicial de oración (sentence case) en titulares, botones y etiquetas.
- **Objetivos táctiles y accesibilidad:** Todos los botones, enlaces de navegación y controles interactivos tienen un área mínima de `44px` de alto/ancho. La dificultad de cada ruta se expresa siempre con texto explícito ("Fácil", "Moderada", "Difícil") acompañado de un icono, nunca solo con color.
- **Formatos:** Distancias en `km`, desniveles en `m` con separador de miles en punto (`1.100 m`), y fechas completas en español (`14 de marzo`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
