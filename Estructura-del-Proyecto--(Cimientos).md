# 📂 Estructura del Proyecto - PokéCard Hub

Para mantener un entorno de desarrollo profesional y escalable, utilizamos una arquitectura basada en **Vite**. Esta estructura permite que cada entrenador trabaje en su área asignada sin interferir con los archivos de los demás.

---

## 🏗️ Árbol de Directorios Principal

```text
pokemon-tcg-hub/
├── .github/                # CI/CD y automatización (Cintia 🏛️)
├── public/                 # Archivos estáticos puros (no procesados)
│   ├── favicon.ico         # Favicon principal (Red 🧢)
│   ├── robots.txt          # Instrucciones para buscadores
│   └── site.webmanifest    # Configuración PWA / Android
├── src/                    # CÓDIGO FUENTE (Donde sucede la magia)
│   ├── index.html          # Página de aterrizaje principal
│   ├── assets/             # Recursos multimedia
│   │   ├── fonts/          # Tipografías Montserrat/Chakra (Lillie 👒)
│   │   ├── icons/          # Iconos SVG personalizados
│   │   └── img/            # Imágenes optimizadas (WebP)
│   ├── js/                 # Lógica de programación
│   │   ├── api/            # Fetch a TCG API (Gary 🏎️)
│   │   ├── components/     # Lógica de modales y sliders
│   │   ├── main.js         # Punto de entrada JS
│   │   └── utils.js        # Helpers de filtrado y orden
│   ├── scss/               # Estilos modulares (Sass)
│   │   ├── abstracts/      # _variables.scss, _mixins.scss (Brock 🪨)
│   │   ├── components/     # _cards.scss, _buttons.scss, _nav.scss
│   │   ├── layout/         # _grid.scss, _footer.scss, _sidebar.scss
│   │   └── main.scss       # Importador maestro de estilos
│   └── views/              # Vistas y fragmentos HTML
│       ├── layouts/        # Plantilla maestra (master.html)
│       ├── pages/          # Páginas específicas (cartas, comunidad, etc.)
│       └── partials/       # Bloques reutilizables (navbar, footer)
├── package.json            # Dependencias (Bootstrap, Vite, Sass)
└── vite.config.js          # Configuración del Bundler