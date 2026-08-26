# Mi Primer Sitio Web

Proyecto personal desarrollado con HTML, SCSS y Bootstrap, con diseño responsive mobile-first usando CSS Grid, Flexbox, Media Queries y animaciones con Animate.css.

## Autora
Florencia Francos

## Tecnologías utilizadas
- HTML5
- SCSS (arquitectura con partials, mixins, variables)
- Bootstrap 5.3.8
- Animate.css
- Git / GitHub

## Estructura del proyecto
├── index.html
├── styles.css
├── scss/
│ ├── main.scss
│ ├── base/
│ ├── components/
│ ├── layout/
│ └── utilities/
├── imagenes/
│ ├── imagen.nena.jpg
│ ├── logo.png
└── pages/
├── sobre-mi.html
├── contacto.html
└── proyectos.html


## Páginas responsive completas
- `index.html`
- `pages/proyectos.html`
- `pages/sobre-mi.html`
- `pages/contacto.html`

## Características del diseño
- **Mobile-first**: el layout base (sin media queries) se apila al 100% del ancho.
- **CSS Grid con `grid-template-areas`**: usado en la sección de proyectos (`.proyectos`) para organizar la introducción y la lista de proyectos.
- **Diseño fluido**: uso de la unidad `fr` en las columnas de grid, sin anchos fijos en `px`.
- **Escalera responsiva** con media queries (tablet y desktop) mediante mixins de SCSS.
- **Espaciado** consistente con `gap` en todos los contenedores de grid y flex.

## SCSS avanzado
- **Arquitectura de partials**: organización en `base/`, `components/`, `layout/` y `utilities/`, importados desde `main.scss`.
- **Mixins con parámetros**: usados para los breakpoints responsive (`tabletUp`, `desktopUp`).
- **Variables**: colores, tipografías y otros valores reutilizables centralizados en `utilities/variables`.

## Animaciones
- **Animate.css**: animaciones de entrada (`fadeIn`, `fadeInUp`, `fadeInDown`, `fadeInLeft`, `fadeInRight`) aplicadas a títulos, listas y tarjetas de proyectos.
- **Efecto 3D personalizado**: tarjetas con `perspective`, `rotateX` y `rotateY` en hover.

## Bootstrap
- **Menú hamburguesa**: menú responsive adaptado a mobile y tablet.
- **Carrusel de imágenes** en la home.
- **Cards de imágenes** en la página de proyectos.

## Cómo verlo
Abrí `index.html` en el navegador, o usá la extensión **Live Server** en VS Code para verlo con recarga automática.

Si querés modificar los estilos, corré el compilador de SCSS en modo watch:
```bash
npx sass --watch scss/main.scss:styles.css
```
