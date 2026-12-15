# Documentación de uso responsable de IA (Plus B)

Durante el desarrollo de esta prueba técnica se utilizó inteligencia artificial únicamente como asistente de consulta y guía conceptual para comprender cómo resolver interacciones sin JavaScript y cómo estructurar estilos reutilizables. Todo el código de `index.html` y `css/styles.css` fue escrito, ensamblado y validado manualmente.

---

## Prompt 1: Guía sobre etiquetas HTML5 semánticas y menú móvil sin JavaScript

- **Objetivo:** Comprender qué etiquetas semánticas son más adecuadas para métricas y tarjetas, y cómo funciona un menú desplegable nativo en HTML sin recurrir a JavaScript.
- **Prompt exacto:**
  > "Actúa como mentor de desarrollo frontend. Estoy construyendo una landing page solo con HTML5 y CSS (cero JavaScript). Explícame con ejemplos cortos y conceptuales: 1) qué etiquetas semánticas convienen para mostrar indicadores numéricos de un panel de control en lugar de usar varios `<div>`, y 2) cómo funciona la combinación de `<details>` y `<summary>` para hacer un menú móvil accesible. Incluye las consideraciones de accesibilidad y validación W3C."
- **Técnica aplicada:** Asignación de rol (mentor) + contexto (landing sin JS) + tarea puntual de explicación + restricciones (accesibilidad y W3C) + formato con ejemplos cortos.
- **Resumen de lo que respondió la IA:** Explicó que `<dl>`, `<dt>` y `<dd>` permiten asociar semánticamente cada etiqueta descriptiva con su valor numérico, y detalló cómo `<details>` maneja de forma nativa el estado abierto/cerrado mediante teclado o clic sin scripts.
- **Qué conservaste o cambiaste y por qué:** Apliqué el patrón de `<dl>` en los 3 indicadores de la vista previa del Hero (`22 °C`, `18 kWh`, `12`) y construí el menú móvil con `<details class="mobile-nav">`, adaptando los nombres de clase en inglés según su función y agregando un ícono SVG propio en el `<summary>`.

---

## Prompt 2: Estrategia para reutilizar variables CSS en zonas claras y oscuras

- **Objetivo:** Entender cómo organizar las variables CSS para no duplicar estilos entre las secciones con fondo oscuro y las tarjetas blancas (Hero y pie de página).
- **Prompt exacto:**
  > "Explícame paso a paso cómo estructurar variables CSS en `:root` para que un mismo conjunto de clases de tarjetas, textos y bordes funcione tanto sobre un fondo oscuro (`#050708`) como dentro de contenedores claros (`#FFFFFF`), sin duplicar reglas CSS. Usa CSS vanilla puro."
- **Técnica aplicada:** Contexto técnico + tarea conceptual paso a paso + restricción de tecnología (CSS vanilla puro).
- **Resumen de lo que respondió la IA:** Sugirió definir primero la paleta base en `:root` y luego crear variables puente contextuales (como `--ctx-bg`, `--ctx-text`, `--ctx-muted` y `--ctx-border`) dentro de dos clases modificadoras (`.theme-dark` y `.theme-light`).
- **Qué conservaste o cambiaste y por qué:** Implementé esta arquitectura de dos capas en `css/styles.css` respetando exactamente los 10 tokens obligatorios de la guía (`--color-bg`, `--color-surface`, `--color-light`, `--color-ink`, `--color-accent`, etc.) y asignando `.theme-light` únicamente a `.hero-card` y `.footer-card`.

---

## Prompt 3: Funcionamiento de `scroll-snap` y anclas internas para carrusel sin JS

- **Objetivo:** Aprender cómo lograr que las tarjetas de historias se deslicen horizontalmente y puedan navegarse desde 4 indicadores circulares sin usar JavaScript.
- **Prompt exacto:**
  > "Necesito guiarme para crear una fila horizontal de tarjetas en CSS que se deslice suavemente en móvil y escritorio sin JavaScript, y que tenga 4 puntos circulares abajo para saltar a cada tarjeta. Explícame qué propiedades de CSS `scroll-snap` y qué atributos HTML necesito conectar."
- **Técnica aplicada:** Contexto de diseño + tarea de explicación técnica + restricción (sin JavaScript, responsive).
- **Resumen de lo que respondió la IA:** Explicó el uso combinado de `overflow-x: auto` y `scroll-snap-type: x mandatory` en el contenedor padre, `scroll-snap-align: start` en cada tarjeta con un `id` único, y enlaces ancla (`href="#story-1"`) acompañados de `scroll-behavior: smooth`.
- **Qué conservaste o cambiaste y por qué:** Apliqué esas propiedades en `.stories-track` y `.story-card`, pero ajusté manualmente el ancho de las columnas (`grid-auto-columns`) en cada media query (`85%` en móvil, `50%`