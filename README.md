# KISS COMPANY — Movimiento de Danza Urbana

Sitio web premium para KISS Company, movimiento de danza urbana con base en Barcelona y Madrid.

## 🎬 Descripción

Plataforma visual de tres crews: **Blukis** (Barcelona, azul), **Redkis** (Madrid, rojo), **Greenkis** (Madrid, cian).

Diseño bold, cinematográfico y neon con efectos 3D, animaciones fluidas y experiencia inmersiva.

## ✨ Características

- **Diseño Premium**: Logo integrado, tipografía Anton + Space Grotesk
- **3D Real**: Perspectiva, parallax, translateZ, sombras proyectadas
- **Efectos Neon**: Labios luminosos con grano procedural y buzz animado
- **Galería Dinámica**: 6 fotos en mosaico con parallax y tilt 3D
- **Animaciones**: Split reveal, fade+slide, cortina de imagen, marquee reactivo
- **Responsive**: Desktop, tablet, mobile optimizado
- **Accesibilidad**: WCAG AA, prefers-reduced-motion, alt text completo

## 🎨 Paleta de Colores

| Nombre | Hex | Uso |
|--------|-----|-----|
| **Ink** | #060806 | Fondo principal |
| **Paper** | #F2F5EC | Texto principal |
| **Acid** | #C6FF3A | Marca KISS, accents |
| **Blukis** | #3B74FF | Crew azul |
| **Redkis** | #FF3A4E | Crew roja |
| **Greenkis** | #00E8D8 | Crew cian |

## 📁 Estructura

```
kiss/
├── index.html           # Página principal (1100+ líneas)
├── INFORME_DISEÑO.md    # Documentación visual completa
├── README.md            # Este archivo
└── assets/
    ├── kiss-logo.png
    ├── lips-*.png       # Labios por crew
    ├── blukis-crew.jpg  # Foto tarjeta Blukis
    ├── hhi-backdrop.jpg
    ├── were-in.jpg
    ├── semis.jpg
    ├── stage.jpg
    ├── blukis-team.jpg
    └── blukis-final.jpg
```

## 🚀 Cómo Usar

1. **Abrir localmente**:
   ```bash
   # Con Python
   cd kiss
   python -m http.server 8000
   # Abre: http://localhost:8000
   ```

2. **Subir a GitHub Pages**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: KISS COMPANY website"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/kiss-company.git
   git push -u origin main
   ```
   Luego en GitHub: Settings → Pages → selecciona `main` branch

3. **Desplegar en Netlify**:
   - Ve a netlify.com
   - Arrastra la carpeta `/kiss`
   - ¡Listo! Te da URL pública en 30 segundos

## 📋 Secciones

1. **Intro** - Pantalla completa animada (sesión única)
2. **Nav** - Navegación fija con logo mini
3. **Hero** - Logo KISS a pantalla completa + CTA
4. **Marquee** - Dos cintas rotadas reactivas al scroll
5. **Manifiesto** - Identidad visual con pride gradient
6. **Crews** - 3 tarjetas (Blukis con foto, Redkis/Greenkis placeholders)
7. **Historia** - Timeline horizontal fijado: Arizona 2024, Phoenix 2026, Next Chapter 2027
8. **Dirección** - Foto director Nicolás Mayola + bio
9. **Galería** - 6 fotos mosaico con parallax
10. **Cierre** - "Sé parte del movimiento" + CTAs
11. **Footer** - Nav, contacto, bases

## 🎯 Tecnologías

- **HTML5** puro (sin framework)
- **CSS3**: Grid, Flexbox, Perspective, CSS Variables, Animations
- **JavaScript vanilla**: Scroll reactivo, IntersectionObserver, RAF para parallax
- **SVG procedural**: Ruido animado en labios

## 📐 Tipografía

- **Anton** - Títulos gigantes, uppercase
- **Space Grotesk** - Body text, readable
- **Space Mono** - Meta, etiquetas, monoespaciada
- **Permanent Marker** - Firma director, handwriting

## ♿ Accesibilidad

- Contraste WCAG AA en todos los textos
- `prefers-reduced-motion` desactiva animaciones
- Alt text completo en todas las imágenes
- Focus visible con outline acid
- Semántica HTML correcta

## 📊 Performance

- Imágenes base64 incrustadas (SVG noise + JPG fotos)
- CSS y JS sin dependencias externas
- Lazy loading en galería
- `will-change` en elementos animados
- ~44kb total (sin comprensión)

## 📝 Documentación

Ver [INFORME_DISEÑO.md](INFORME_DISEÑO.md) para:
- Identidad visual completa
- Sistema de efectos detallado
- Estructura de cada sección
- Responsive behavior
- Notas de performance

## 👥 Créditos

**KISS COMPANY**
- **Director**: Nicolás Mayola (@mayola._)
- **Crews**: Blukis (Barcelona), Redkis (Madrid), Greenkis (Madrid)
- **Diseño & Desarrollo**: Premium Urban Dance Web Platform

## 📄 Licencia

Propiedad de KISS COMPANY © 2026

---

**"Un beso. Tres crews. Un movimiento."**

Move different. Be remembered.
