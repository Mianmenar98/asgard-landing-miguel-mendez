Asgard Home — Landing Page

Nombre completo: [Miguel Angel Mendez Arrieta]

Clan: [Ubuntu]

Cohorte: [8]

Repositorio en GitHub:  https://github.com/Mianmenar98/asgard-landing-miguel-mendez

Capturas de pantalla y validación

Vista móvil (375 px)

Vista escritorio (1440 px)

Validación HTML5 (W3C)

Decisiones técnicas

Uso de HTML5 semántico en lugar de contenedores <div> genéricos:
Estructuré el documento utilizando etiquetas con significado propio (<header>, <nav>, <main>, <section>, <article>, <aside> y <footer>). Por ejemplo, en las secciones Nosotros e Historias empleé <article> porque cada tarjeta funciona como una unidad independiente con título y enlace propio; en el panel de vista previa del Hero utilicé <dl>, <dt> y <dd> para asociar semánticamente cada indicador numérico (22 °C, 18 kWh, 12) con su etiqueta descriptiva, y en los planes agrupé el selector de facturación dentro de un <fieldset> con <legend> para garantizar accesibilidad con lectores de pantalla.

Reutilización de estilos entre zonas claras y oscuras mediante variables contextuales:
En :root definí los 10 tokens obligatorios del sistema de diseño (--color-bg, --color-surface, --color-light, --color-ink, --color-accent, entre otros). Para evitar duplicar selectores CSS en las tarjetas blancas del Hero y del pie de página, implementé variables puente contextuales (--ctx-bg, --ctx-text, --ctx-muted, --ctx-border) dentro de dos clases temáticas (.theme-dark en el body y .theme-light en .hero-card y .footer-card), permitiendo que los componentes adapten su contraste automáticamente.

Interactividad 100 % sin JavaScript (menú móvil, carrusel y selector de planes):

Menú móvil: Se implementó de forma nativa con <details> y <summary>, logrando apertura y cierre accesible por clic o teclado sin scripts, y ocultándolo en escritorio mediante media queries.

Carrusel de historias: Se resolvió combinando overflow-x: auto y scroll-snap-type: x mandatory con 4 enlaces ancla (#story-1 a #story-4) y scroll-behavior: smooth.

Selector Mensual / Anual: En la sección de planes se utilizaron dos <input type="radio"> hermanos ocultos visualmente y las variantes peer/monthly y peer-checked/yearly: de Tailwind CSS para alternar los precios en pesos colombianos puro con CSS.

Plus realizados

Plus A — Tailwind CSS v3 por CDN (#pricing): Sección de planes maquetada exclusivamente con clases de Tailwind CSS v3 (3.4.17), extendiendo los colores y radios del sistema de diseño en tailwind.config y desactivando preflight: false para no alterar el CSS vanilla.

Plus B — Documentación de uso responsable de IA (PROMPTS.md): Registro detallado de las consultas conceptuales realizadas, ajustes aplicados manualmente y revisión crítica.

Declaración de uso de IA

¿Se usó IA?: Sí, exclusivamente como herramienta de consulta conceptual para entender cómo aplicar patrones de HTML5 y CSS sin JavaScript (como <details>/<summary>, variables contextuales, scroll-snap y peer en Tailwind v3).

Documentación: El registro completo de las consultas realizadas, los ajustes aplicados y la revisión crítica se encuentra en PROMPTS.md.

Retos encontrados y cómo se resolvieron

Marcador nativo del menú móvil en navegadores WebKit: Al usar <details> y <summary>, list-style: none ocultaba la flecha en Firefox, pero en Chrome y Safari seguía visible. Se resolvió añadiendo .mobile-nav-toggle::-webkit-details-marker { display: none; } en css/styles.css.

Aislamiento de estilos al integrar Tailwind CSS v3: Al cargar Tailwind desde CDN, su reset por defecto modificaba los márgenes y estilos de tipografía del CSS vanilla. Se solucionó configurando corePlugins: { preflight: false } dentro de tailwind.config.

Diferenciación de estados con dos botones de radio en Tailwind: Al alternar entre los precios mensuales y anuales con dos radios hermanos, un peer genérico generaba conflicto de estado; se resolvió utilizando peers nombrados (peer/monthly y peer/yearly).