# KISS COMPANY — Informe de Diseño Visual

## Identidad y Concepto General

**KISS COMPANY** es un movimiento de danza urbana con base en Barcelona y Madrid. La identidad visual representa **"un beso, tres colores, un movimiento"** — una pila cromática donde tres crews (Blukis, Redkis, Greenkis) convergen en un solo movimiento bajo el logo KISS.

El diseño es **bold, neon, cinematográfico**. No es una web común de crews; es una experiencia. Labios flotantes con efecto neón (grano + ruido + luz), profundidad real en 3D, tipografía gigante que invade pantalla, y movimiento constante.

---

## Paleta de Colores

### Colores Principales

| Nombre | Hex | Uso |
|--------|-----|-----|
| **--ink** | #060806 | Fondo principal (negro verde oscuro) |
| **--paper** | #F2F5EC | Texto principal (blanco cálido) |
| **--acid** | #C6FF3A | Marca KISS, líneas, accents (amarillo neón) |
| **--acid-hi** | #E6FF8C | Versión clara del acid |
| **--acid-deep** | #4E6E10 | Sombra verde del acid |

### Colores de Crews

| Crew | Color Primario | Hex | Uso |
|------|----------------|-----|-----|
| **Blukis** | Azul | #3B74FF | Labios, bordes, nombres, neón |
| **Redkis** | Rojo | #FF3A4E | Labios, bordes, nombres, neón |
| **Greenkis** | Cian/Turquesa | #00E8D8 | Labios, bordes, nombres, neón (distinto del verde #25E38C del logo) |

### Colores Secundarios

- **--line** `rgba(242,245,236,.14)` — Bordes sutiles
- **--muted** `#9BA692` — Texto secundario
- **--muted2** `#7E8877` — Texto terciario, más oscuro

---

## Tipografía

| Uso | Font | Peso | Notas |
|-----|------|------|-------|
| Títulos gigantes (H1, H2, secciones) | Anton | 400 | Condensada, uppercase, lettering geométrico |
| Body text, párrafos | Space Grotesk | 400-700 | Humanista, legible en todos los tamaños |
| Etiquetas, navegación, meta | Space Mono | 400-700 | Monoespaciada para "datos" |
| Firma del director | Permanent Marker | 400 | Cursiva juguetona, rotada -3deg |

---

## Sistema de Efectos

### 1. Labios Neón + Ruido

Los labios (marca visual central) tienen:
- **Grano procedural**: SVG turbulence que cambia cada ~500ms, animación `grain` en 3 frames
- **Halo neón por color**: `drop-shadow` en múltiples capas (5px, 20px, 52px) con colores saturados
- **Animación de parpadeo**: `buzz` que simula tubo neón: 41-43% de opacidad baja; 74-76% baja aún más; efecto de pestañeo
- **Duración variable**: cada color tiene su propia duración de buzz (5.5s a 7.1s) para no sincronizar

### 2. Profundidad 3D Real

- **Hero**: Logo y labios con `translateZ`, sombras proyectadas, halo trasero flotante
- **Perspectiva global**: `perspective: 1300px` en secciones clave
- **Parallax de fotos**: hover tilt 3D con `rotateX/rotateY` siguiendo el mouse
- **Scroll horizontal fijado**: sección Historia con riel que se desplaza mientras se scrollea verticalmente

### 3. Animaciones de Entrada

- **Split reveal**: títulos palabra por palabra que suben desde `translateY(102%)`
- **Fade + slide**: bloques que entran con `opacity 0 → 1` y `transform translateY(38px) → 0`
- **Cortina de imagen**: fotos se revelan con máscara que desaparece en `1.15s`
- **Logo float**: animación `logoFloat` 7s ease-in-out que hace flotar suavemente el logo del hero

### 4. Interactividad

- **Hover 3D en cards**: `perspective(1100px)`, `rotateX/Y` respondiendo a la posición del mouse
- **Hover de imágenes**: `scale(1.07)` suave en 1.2s
- **Estrellas titilantes**: `spark` con `twinkle` 3.4s que varía scale y opacity
- **Cintas de marquee**: dos pistas moviéndose en direcciones opuestas, velocidad vinculada al scroll

### 5. Grano y Atmósfera

- **Ruido SVG global**: aplicado como overlay en `body::before`, opacidad `.06`, `mix-blend-mode: overlay`
- **Viñeta radial**: `body::after` con gradiente radial que oscurece los bordes
- **Resplandor del hero**: `hero-glow` con gradiente radial cian en el centro

---

## Estructura de Secciones

### 1. INTRO (Pantalla Completa)

- Logo KISS estampado, gira y escala de entrada
- Etiqueta "UN BESO · TRES CREWS"
- Solo aparece 1 vez por sesión (`sessionStorage`)
- Efecto de sello con neón ácido

### 2. NAV (Fixed)

- Logo KISS mini con filtro de neón
- Links a las secciones (Crews, Historia, Dirección, Galería)
- CTA "SEGUINOS" en acid-btn
- Blur y saturación al scroll (`nav.scrolled`)

### 3. HERO (100vh)

- Logo oficial KISS a pantalla completa (hasta 1000px de ancho max)
- Flotación suave continua
- Labios de 3 crews en profundidad (verde/azul/rojo atrás, cian al frente)
- Subtítulo "Un beso. Tres crews: Blukis, Redkis y Greenkis"
- CTA buttons: acid (primario), ghost (secundario)
- Glow radial verde en el fondo

### 4. MARQUEE (2 cintas)

- Cinta 1 (fondo acid): "Danza urbana · Sé parte · Barcelona · Madrid"
- Cinta 2 (fondo ink): "Blukis · Redkis · Greenkis · Un beso"
- Ambas rotadas leve (-2.4deg, 1.9deg)
- Velocidad vinculada al scroll del usuario

### 5. MANIFIESTO

- Título: "UN BESO. TRES COLORES. UN MOVIMIENTO."
- Párrafo: "KISS empezó con una crew..."
- Labios grandes (trio) flotando al fondo derecha con neón turquesa
- Barra de pride gradient en top
- Fondo degradado oscuro

### 6. CREWS (3 tarjetas)

- **Blukis** (azul): foto de 4 integrantes en blanco/negro, labios azul neón, descripción
- **Redkis** (rojo): sin foto aún, labios rojo neón, placeholder "Foto por llegar"
- **Greenkis** (cian): sin foto aún, labios cian neón, placeholder "Foto por llegar"

Cada tarjeta:
- Border color por crew al hover
- Halo radial de color al hover
- Labios con grano neón + buzz
- Descripción: "La crew [color]..."
- Meta: "Coreografía · [names]" o "Nueva crew · 2026"

### 7. HISTORIA (Scroll Horizontal Fijado)

- Intro panel: "De Barcelona al Mundial"
- 3 milestones: 2024 (Arizona), 2026 (Phoenix Semis), 2027 (Próximo capítulo)
- Escena fijada mientras se scrollea verticalmente; el riel se desplaza horizontalmente
- Cada milestone con año gigante + título + descripción + flag (ubicación)

### 8. DIRECCIÓN

- Foto del director (Mayola) con parallax 3D on hover
- Nombre en Permanent Marker (handwriting), rotado -3deg, color acid
- Rol: "Director de KISS · Coreógrafo · @mayola._"
- Quote: "Dirijo KISS junto a mis amigos..."

### 9. GALERÍA

- Grid 6 columnas con variable spans (mosaico desigual)
- 5 fotos de ensayos, escenario, viajes
- Cada foto con hover zoom y tilt 3D
- Animación de balanceo suave (`sway` 6-9s) incluso sin hover

### 10. CIERRE / JOIN

- Título: "SÉ PARTE DEL MOVIMIENTO."
- Subtítulo: "Seguí a KISS, viví el camino con Blukis..."
- Labios gigantes semitransparentes al fondo (opacity .06) con neón turquesa
- CTAs: Instagram, WhatsApp, Email
- Barra de pride gradient en top

### 11. FOOTER

- Logo + descripción breve
- Navegación por secciones
- Contacto: Instagram, WhatsApp, Email
- Bases: Barcelona (Blukis), Madrid (2 crews)
- Copyright

---

## Responsive & Mobile

- **Desktop** (980px+): Todas las características 3D, parallax, cintas en ángulo
- **Tablet** (768-980px): Layout parcialmente apilado
- **Mobile** (< 768px): 
  - Grid de crews: 1 columna
  - Historia: stack vertical (sin scroll horizontal fijado)
  - Galería: 2 columnas en vez de 6
  - Hero: logo más pequeño pero visible
  - Nav: menú hamburguesa con overlay

---

## Accesibilidad

- `prefers-reduced-motion`: Desactiva animaciones, mantiene funcionalidad
- Alt text en todas las imágenes
- Contraste WCAG AA en textos
- Focus visible con outline acid

---

## Performance & Optimización

- Imágenes: base64 incrustadas (SVG procedural para ruido, JPG/PNG para fotos)
- Animaciones: CSS y JavaScript RAF, sin librerías externas
- Lazy loading en fotos de galería
- `will-change` en elementos animados
- Grano procedural: SVG noise regenerado cada 500ms en CPU (no canvas pesado)

---

## Resumen Visual

| Aspecto | Descripción |
|---------|------------|
| **Paleta** | Negro verde + amarillo neón acid + azul/rojo/cian RGB brillantes |
| **Tipografía** | Anton (gigante, impactante) + Space Grotesk (readable) + Space Mono (meta) |
| **Movimiento** | Constante: scroll reactivo, hover 3D, parpadeo neón, labios flotantes |
| **Profundidad** | 3D real con perspective, parallax, translateZ, sombras proyectadas |
| **Estilo** | Cinematográfico, futurista, club nocturno, identidad urbana fuerte |
| **Público** | 15-35 años, danza urbana, generación digital nativa |

