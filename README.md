
# UI_Cards

CCBY mgea, 14/12/2026 Usando VibeCoding (GeminiAI)


##### Guía Maestra de Estilos UI/UX, para crear tu tarjeta de presentación 

Un catálogo técnico, histórico y visual para **identificar, diseñar e implementar**  Tarjetas de Perfil (**Profile Cards**) explorando las tendencias visuales de la web. 

Repositorios actual: https://github.com/mgea/UI_StyleCards

Repositorio relacionado (ProfileCard-launcher) https://github.com/mgea/UI_profileCard

### Estilos de diseño UI 

Cada corriente visual posee "firmas digitales" únicas que la diferencian. A continuación se presentan los criterios clave para identificar y construir un Profile Card bajo cada estilo:



| **Era / Estilo**             | **Hito Histórico** | **Firma Visual**                                             | **Impacto en Profile Cards**                         |
| ---------------------------- | ------------------ | ------------------------------------------------------------ | ---------------------------------------------------- |
| **Estilo Suizo**             | ~2010 (En Web)     | Sistemas de rejilla (*grids*), tipografía sans-serif limpia, asimetría. | Estructura legible y jerarquía de datos.             |
| **Skeuomorphism**            | 2007 – 2012        | Imitación de texturas reales (cuero, metal, papel).          | Enseño al usuario a pulsar botones digitales.        |
| **Flat Design**              | 2012 – 2015        | Ruptura total. Colores planos, sin degradados ni sombras.    | Carga ultra rápida y auge del *Responsive Design*.   |
| **Material Design**          | 2014 – Pres.       | Capas de "papel digital", sombras físicas, animaciones fluidas. | Introdujo tarjetas con elevación por capas.          |
| **Neumorphism**              | 2019 – 2020        | Extrusión de superficies con sombras gemelas suaves.         | Tendencia corta por bajo contraste de accesibilidad. |
| **Glassmorphism**            | 2020 – 2021        | Traslucidez esmerilada (`backdrop-filter: blur`), bordes brillantes. | Tarjetas flotantes sobre fondos de color o vídeo.    |
| **Neo-Brutalismo**           | 2021 – 2022        | Sombras sólidas de bloque, bordes negros gruesos, paleta neón. | Tarjetas disruptivas e informales para creadores.    |
| **Bento Grid / SaaS**        | 2022 – Pres.       | Celdas modulares redondeadas, alta densidad de información, dark mode. | Estándar actual para portafolios y dashboards B2B.   |
| SaaS Moderno / Clean Tech UI |                    |                                                              |                                                      |

## 





#### A. SaaS Moderno / Clean Tech UI

- **Identificación:** Apariencia limpia, funcional, con fondo neutro (Slate/Zinc), badges de estado con pulso verde (*"Available for work"*), botones con gradiente sutil y sombras suaves de elevación.
- **Aplicación en Profile Card:**
  - **Tipografía:** Sans-serif geométrica (`Inter`, `Plus Jakarta Sans`).
  - **Estructura:** Avatar cuadrado con `border-radius: 12px` - `16px`, métricas clave en cuadrícula, selector de pestañas (Overview / Activity / Skills).
  - **Efectos:** Borde fino semitransparente (`border: 1px solid rgba(255, 255, 255, 0.1)`), compatibilidad nativa con Modo Claro / Oscuro.

### B. Claymorphism (Plastilina 3D)

- **Identificación:** Sensación táctil de "objeto inflado" o de plastilina digital suave.
- **Aplicación en Profile Card:**
  - **Geometría:** Esquinas ultra-redondeadas (`border-radius: 2rem` a `2.5rem`).
  - **Iluminación:** Doble sombra externa (para dar elevación) + doble sombra interna `inset` (para dar volumen 3D).
  - **Paleta:** Tonos pastel relajantes (Rosa chicle, Violeta, Menta, Azul cielo).
  - **Interacción:** Efecto de "compresión o rebote" al hacer clic (`transform: scale(0.95)`).

### C. Neo-Brutalismo (Neo-Brutalism)

- **Identificación:** Alta energía visual, estética desenfadada y de alto contraste inspirada en Gumroad o Figma.
- **Aplicación en Profile Card:**
  - **Bordes y Sombras:** Bordes negros gruesos (`border: 3px solid #000`) y sombras sólidas sin difuminado (*hard offset shadow*: `box-shadow: 5px 5px 0px #000`).
  - **Color:** Fondos neón/pastel saturados (Lima, Magenta, Cyan, Amarillo eléctrico).
  - **Detalles:** Marquee animado con texto en bucle, tipografías marcadas (`Space Grotesk`, `JetBrains Mono`).

### D. Retro Synthwave / Cyberpunk

- **Identificación:** Inspiración ochentera, cultura gamer/arcade y estética de ciencia ficción retro.
- **Aplicación en Profile Card:**
  - **Fondo:** Cuadrícula 3D perspectiva animada mediante `<canvas>` en tonos violeta y magenta.
  - **Efectos:** Capa overlay de líneas de escaneo CRT (*scanlines*), luces neón intensas con `drop-shadow`.
  - **Audios/Detalles:** Sello VHS animado con hora en tiempo real, efectos de sonido synth en botones.

### E. Minimalista Suizo (Swiss Typography)

- **Identificación:** Rigor matemático, cuadrícula limpia, máximo espacio negativo y protagonismo absoluto de la tipografía.
- **Aplicación en Profile Card:**
  - **Jerarquía:** Contrastes extremos de tamaño de fuente. Sin sombras decorativas ni degradados.
  - **Diseño:** Alineación asimétrica precisa, bordes finos de separación de 1px.

## 2. Cronología e Historia de las Tendencias de Diseño UI

El diseño de interfaces ha evolucionado respondiendo a cambios tecnológicos, desde la enseñanza táctil en pantallas móviles hasta la abstracción moderna:

```
[1950s / 2010] Swiss Design Grid
       │
[2007 - 2012] Skeuomorphism (Cuero, Cristal, Botones 3D)
       │
[2012 - 2015] Flat Design (Simplificación radical, cero sombras)
       │
[2014 - Pres] Material Design (Google) & Web Brutalism
       │
[2019 - 2020] Neumorphism (Soft UI - Efímero por problemas de accesibilidad)
       │
[2020 - 2021] Glassmorphism (macOS Big Sur, traslucidez y blur)
       │
[2021 - 2022] Neo-Brutalismo & Claymorphism
       │
[2022 - Pres] Bento Grid Layouts & SaaS Modern UI (Standard actual)
```

|      |      |      |      |
| ---- | ---- | ---- | ---- |
|      |      |      |      |
|      |      |      |      |
|      |      |      |      |
|      |      |      |      |
|      |      |      |      |
|      |      |      |      |
|      |      |      |      |
|      |      |      |      |

## 3. ⚙️ Arquitectura SPA y Funcionamiento con Fichas JSON

Para visualizar y comparar todos los estilos sin recargar el navegador, el proyecto implementa un patrón **Decoupled Data & Dynamic Render Engine** mediante una **Single Page Application (SPA)**.

```
┌─────────────────────────────────────────────────────────────────┐
│                      index.html (Cascarón SPA)                  │
│  ┌───────────────────────┐   ┌───────────────────────────────┐  │
│  │  Sidebar de Estilos   │   │     Dynamic Viewer Container  │  │
│  │  - SaaS Clean         │   │  ┌──────────────────────────┐ │  │
│  │  - Claymorphic 3D     │──►│  │ Target Profile Card UI   │ │  │
│  │  - Neo-Brutalismo     │   │  │ (Inyectada dinámicamente)│ │  │
│  │  - Retro Synthwave    │   │  └──────────────────────────┘ │  │
│  └───────────────────────┘   └───────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                               ▲
                               │ Petición Fetch
                      ┌─────────────────┐
                      │  archivos .json │
                      └─────────────────┘
```

### ¿Cómo funciona el flujo de datos?

1. **Esquema JSON Único (Master Schema):** Todas las tarjetas de perfil utilizan la misma estructura de datos desacoplada en formato `.json`:

   ```
   {
     "id": "modern-saas-card",
     "nombre": "Kiara Sinha // Modern SaaS Profile",
     "categoria": "SaaS / Modern UI",
     "destacado": true,
     "img": "https://images.unsplash.com/...",
     "features": [
       "Badges de estado interactivos",
       "Navegación por pestañas",
       "Métricas de rendimiento"
     ],
     "url-demo": "https://codepen.io/...",
     "url-ref": "https://www.awwwards.com/..."
   }
   ```

2. **Carga y Limpieza Dinámica (Render Engine):** Al cambiar de estilo desde la interfaz de la SPA, el motor de JavaScript realiza los siguientes pasos:

   - **Cleanup:** Elimina efectos activos del estilo anterior (animaciones en `<canvas>`, sintetizadores de audio o listeners CRT).
   - **Fetch Data:** Solicita la ficha JSON correspondiente al estilo seleccionado.
   - **DOM Injection:** Inyecta la estructura HTML junto con los scoped CSS o utilidades Tailwind correspondientes.
   - **Re-binding:** Vuelve a vincular microinteracciones (iconos Lucide, modales, alertas Toast).







#### Prompt: 





> Diseña un profile-card minimalista con fondo blanco, tipografía sans-serif refinada, amplio espacio negativo, una retícula ordenada, pocos elementos visuales y botones discretos. Prioriza la legibilidad, la claridad y una experiencia de usuario intuitiva. Evita las sombras excesivas, los adornos y la saturación visual con la siguiente información https://codepen.io/kiaraelix/pen/NPxMEMd 

This layout features:

- **Refined Swiss-inspired Minimalist Aesthetics**: Ultra-clean white canvas, generous negative space, precise grid alignment, and delicate typography.
- **Subtle Interactions**: Smooth hover effects on buttons and skills without harsh shadows or distracting gradients.
- **Minimalist Theme Toggle**: Clean light/dark mode switch integrated seamlessly into the layout.
- **Responsive Layout**: Adapts gracefully across desktop, tablet, and mobile displays.



>  Modern SAAS. Rediseña profile card para estilo SaaS moderna, Utiliza componentes coherentes, responsive design y estados interactivos claros.

I will now generate the profile card redesigned with a clean, modern SaaS design system.

### Included Features:

- **SaaS Design Tokens**: Slate/Zinc neutral color palette with vibrant Indigo (`#4F46E5`) primary accents, subtle border rings, and clean depth shadows.
- **Header & Status Banner**: Subtle SVG background grid pattern, interactive availability badge (Available for hire / Busy toggle), and quick link action with visual copy feedback.
- **Interactive Metric Dashboard**: SaaS-style stat cards complete with growth indicators (`+14%`, `Top 1%`).
- **Tab Navigation System**: Switch between **Overview**, **Skills & Stack**, and **Activity Stream** views smoothly within the single component.
- **Skill Matrix with Proficiency Indicators**: Grouped tags with visual mastery bars and crisp badges.
- **Action Toolbar & Social Links**: Primary "Contact" modal opener, "Book Call" button, and subtle social link triggers.
- **Light / Dark SaaS Theme Toggle**: Seamless mode switching built right into the interface.



> rediseña paara un estilo orgánica y natural con tonos tierra, verdes apagados y crema, formas curvas, texturas sutiles y fotografía auténtica. Combina tipografía cálida con una composición fluida y espacios generosos. Transmite sostenibilidad, bienestar y confianza sin caer en clichés visuales. 



I will now generate a redesign of Kiara Sinha's profile card centered around an **organic, natural, and sustainable design language**. Key Design Elements:

- **Natural Color Palette**: Warm cream/alabaster canvas (`#FDFBF7`), soft terracottas/ochres (`#C87D55`, `#D99B6A`), sage & deep forest greens (`#4A5D4E`, `#2C3A2E`), and warm stone tones.
- **Fluid & Organic Geometry**: Custom SVG blob contours, asymmetrical rounded corners (`rounded-3xl` with varied radii), and soft organic borders.
- **Warm Editorial Typography**: Google Font **Fraunces** (a warm, expressive variable serif for headlines) paired with **Plus Jakarta Sans** for body text.
- **Subtle Natural Textures**: Noise-overlay canvas texture giving a tactile paper/linen feel.
- **Authentic & Sustainable Visual Elements**:
  - Bio-inspired impact metrics (*100% Eco-focused Projects*, *Carbon Offset Verified*).
  - Subtle leaf/nature SVG icons and hand-crafted feel badge indicators.
  - Interactive "Leaf Flow" micro-interaction on skill badges.
- **Thoughtful Interactive States**: Gentle elevation transitions, custom modal dialog for inquiries, and a dark mode that shifts gracefully into night-forest charcoal (`#1C221E`).









> Diseñar una SPA para crear Una tarjeta de presentacion (profile card) con diferentes estilos usando vibe-coding - crear una card con una imagen instantanea de cada estilo con caracterísicas fundamentales del estilo (en español) y un botón para abrir ejemplo, añadir como primera la tarjeta demo de codepen https://codepen.io/kiaraelix/pen/NPxMEMd, cada estilo y contenido se podrá leer de un fichero json (profile-card.json) donde se incluirá: nombre del estilo, img: URL de la imagen de muestra, features: lista variable de características de ese estilo, url-demo: enlace al ejemplo de profile card, y url-ref: enlace a un recurso característico de ese estilo, ejemplo de Awwwards, p.e. . En la cabecera debe aparece el logo de asignatura: Creatividad e Innovación Audiovisual , en el footer aparecerá Vibe Coding: Profile card
>
> - Creatividad e Innovación Audiovisual
> - Grado en Comunicación Audiovisual, Facultad de Comunicación y Documentación
> - Universidad de Granada
> - VC 1.0 CCBY Miguel Gea
>
> con los posibles enlaces a cada contenido 



He diseñado y programado la SPA requerida incorporando todas las especificaciones solicitadas:

1. **Cabecera Institucional:** Incluye el logo de la asignatura **Creatividad e Innovación Audiovisual** e información institucional con enlaces oficial a la Facultad y Universidad de Granada.
2. **Primera Tarjeta Demo Destacada:** Ubicada con prioridad en la primera posición la demo de CodePen ([`NPxMEMd`](https://codepen.io/kiaraelix/pen/NPxMEMd)) con sus características orgánicas y botones de acción.
3. **Catálogo Dinámico e Interactivo:** Cada tarjeta del catálogo incluye su imagen de muestra instantánea, lista variable de características fundamentales, botón para abrir ejemplo demo y enlace de referencia a Awwwards.
4. **Soporte `profile-card.json` en tiempo real:** Dispone de un gestor JSON donde puedes editar, restablecer, aplicar en vivo o exportar el fichero JSON.
5. **Footer Institucional Obligatorio:** Incluye exactamente todos los elementos requeridos:
   - *Vibe Coding: Profile card*
   - *Creatividad e Innovación Audiovisual*
   - *Grado en Comunicación Audiovisual, Facultad de Comunicación y Documentación*
   - *Universidad de Granada*
   - *VC 1.0 CCBY Miguel Gea* Con enlaces funcionales para cada sección.



> crea un ejemplo de ficha en json

He creado el archivo `profile-card.json` que sigue la estructura requerida por el catálogo SPA:

- **`id`**: Identificador único de la ficha.
- **`nombre`**: Nombre descriptivo del estilo visual.
- **`categoria`**: Categoría temática para filtros.
- **`destacado`**: Buleano (`true`/`false`) para indicar si se muestra en el módulo superior destacado.
- **`img`**: URL de la imagen de vista previa.
- **`features`**: Array con las características o especificaciones clave del estilo.
- **`url-demo`**: Enlace al ejemplo interactivo de la ficha.
- **`url-ref`**: Enlace de referencia (por ejemplo, Awwwards o documentación de diseño).



> modificar ligeramente para que la ficha se pueda cargar desde ficheros directamente con drag&drop para procesamiento de Datos (JSON). Al iniciar, la aplicación intenta realizar una lectura automática (fetch) de este fichero "autoload.json". Arquitectura y Tecnologías
>
> La plataforma está construida bajo una arquitectura SPA (Single Page Application) cliente utilizando únicamente tecnologías web nativas, sin necesidad de compilación o dependencias de build tools (Node.js/npm):
>
> - HTML5: Estructura semántica de la interfaz y contenedores flexibles para la inyección del DOM.
> - CSS3 & Tailwind CSS (v3 CDN): Sistema de diseño basado en principios de Flat Design Minimalista. Utiliza clases de utilidad para la distribución responsiva (flexbox, grid) y tipografía personalizada.
> - JavaScript (Vanilla ES6+): Gestión completa de la lógica de negocio, manipulación del DOM, parsing de JSON, lector de archivos locales y eventos de la interfaz (Drag & Drop, cambio de vistas, modales).
>
> Componentes Clave y Estilos Relevantes
>
> - Tipografías: Integración de Space Grotesk (para títulos y encabezados de estética geométrica) y Plus Jakarta Sans (para texto de lectura).
> - Iconografía: Integración de FontAwesome 6 con lógica automática en JS para mapear nombres de plataformas (ej. "Twitter", "Instagram", "GitHub") a sus respectivos iconos vectoriales.
> - Incrustación Responsiva de Experiencias: Implementación de la función makeResponsiveEmbed(), la cual analiza el código HTML inyectado en la clave embed de la experiencia (por ejemplo, módulos interactivodes de H5P, vídeos o iFrames externos) y normaliza sus propiedades CSS para garantizar un comportamiento completamente responsive mediante la propiedad CSS clamp().
> - Identificación de Estructura:
> - Dimensiones estandarizadas para elementos circulares de avatar y RRSS ($80 \times 80\text{ px}$).
> - Paleta de color basada en tonos crema, beis y terracota (#D96B43). Header con características similares a https://mgea.github.io/TSBuilder/ 

I will update the **Vibe Coding Profile Cards** SPA to integrate your requested features.

### Key Enhancements Included:

1. **Direct Drag & Drop File Loader Zone**: A designated area (and full-screen drop capability) allowing users to drag and drop JSON files directly into the web application for instant data parsing and UI updates.
2. **Automatic File Load (`autoload.json`)**: On startup (`DOMContentLoaded`), the application performs an automatic `fetch('autoload.json')` call. If present, it populates the SPA with this data; otherwise, it falls back seamlessly to internal defaults.
3. **Refinement of Design System**:
   - Header inspired by `[https://mgea.github.io/TSBuilder/](https://mgea.github.io/TSBuilder/)` with institutional/brand identity.
   - Organic color palette featuring soft cream, beige, and terracotta accents (`#D96B43`).
   - Integrated **FontAwesome 6** with dynamic icon mapping for social media and platforms (Twitter, Instagram, GitHub, CodePen, LinkedIn, YouTube, etc.).
   - Standardized avatar and social button sizing ($80 \times 80\text{ px}$).
4. **`makeResponsiveEmbed()` Helper**: An embedded processor that sanitizes and normalizes external HTML embed strings (such as H5P, YouTube, or iFrames) using modern CSS `clamp()` and responsive ratios.

Key Summary of Changes:

- **Full Drag & Drop Integration**: Added both a banner drop area and full-screen drop listener for `.json` files.
- **Autoload Logic**: Integrated `attemptAutoloadJson()` using standard `fetch('autoload.json')` on initialization.
- **FontAwesome 6 Icon Mapping**: `getSocialIconClass()` maps platform names directly to FontAwesome brand icons (e.g., Twitter/X, Instagram, GitHub, LinkedIn).
- **Embedded Container Normalizer**: `makeResponsiveEmbed()` processes raw HTML embed strings and resizes `iframe` and `embed` elements dynamically using CSS `clamp()`.
