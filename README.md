# Perfil Personal - Victor Daniel Sosa López

##  Objetivo del proyecto

Desarrollar una página web de presentación personal (portafolio/currículum digital)
utilizando Bootstrap 5, aplicando HTML5 semántico, diseño responsive y
personalización mediante CSS propio, sin depender de plantillas prediseñadas.

##  Cómo ejecutar la página

1. Clonar este repositorio:
```bash
   git clone https://github.com/Dansosa18/perfil-personal-bootstrap.git
```
2. Abrir la carpeta en VS Code.
3. Instalar la extensión **Live Server** (si no la tienes).
4. Click derecho sobre `index.html` → **"Open with Live Server"**.
5. La página se abrirá automáticamente en el navegador.

> También puede abrirse directamente haciendo doble clic en `index.html`,
> ya que el proyecto no depende de un servidor backend.

##  Componentes de Bootstrap utilizados

- **Navbar** responsive con menú colapsable (hamburguesa) en pantallas pequeñas.
- **Grid system** (`container`, `row`, `col`) para estructurar todas las secciones.
- **Badges / Rounded Pills** para mostrar habilidades técnicas.
- **List Group** para mostrar cualidades de forma de trabajo.
- **Cards** para mostrar proyectos y pasatiempos.
- **Utilidades de Bootstrap** (`bg-light`, `shadow-sm`, `d-flex`, `gap-4`, `sticky-top`, etc.)
- **Bootstrap Icons** para redes sociales y elementos visuales del footer.

##  Personalización mediante CSS (`style.css`)

- Tamaño de la foto de perfil controlado y ajustado con **media queries**
  para verse proporcional en 320px, 768px y 1280px.
- Espaciado vertical de las secciones ajustado con media queries para
  evitar espacios excesivos en pantallas grandes.
- Footer con **fondo degradado** (gradient) para diferenciarlo del resto del sitio.
- **Animación en hover** sobre los íconos de redes sociales (elevación + cambio de color).
- Ningún estilo utiliza `!important`; todas las personalizaciones sobrescriben
  a Bootstrap aprovechando el orden de carga de los archivos CSS.

##  Principales decisiones de diseño

- Se usó **HTML5 semántico** (`header`, `section`, `footer`) en vez de `div` genéricos.
- Cada sección tiene un `id` único conectado a los enlaces del navbar para
  navegación por anclas.
- Se priorizó la accesibilidad con atributos `alt` descriptivos en imágenes
  y `aria-label` en botones e íconos sin texto visible.
- Las imágenes de las tarjetas de proyectos usan un servicio de placeholder
  temporal (`placehold.co`) mientras se agregan capturas reales.
- El contenido combina proyectos técnicos reales (Tradux, DSLang) con
  intereses personales, para reflejar una identidad auténtica y no solo
  un currículum genérico.

##  Responsive

Verificado sin scroll horizontal en:
- 320px (móvil)
- 768px (tablet)
- 1280px (escritorio)

Capturas disponibles en la carpeta `capturas/`.

##  Autor

**Victor Daniel Sosa López**
Estudiante en proceso de convertirse en Ingeniero en Sistemas.

- GitHub: [Dansosa18](https://github.com/Dansosa18)
- Instagram: [dan_sosa1](https://www.instagram.com/dan_sosa1)
- Correo: fh22910@gmail.com