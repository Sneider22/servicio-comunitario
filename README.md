<div align="center">

# Escuela para el Emprendimiento María Auxiliadora

Plataforma educativa para mostrar los cursos, horarios y canales de contacto de la escuela. Proyecto de Servicio Comunitario del 7.º semestre, 2024.

![React](docs/badges/react-18.svg)
![Vite](docs/badges/vite.svg)
![Tailwind CSS](docs/badges/tailwind-css-3.svg)
![Vercel](docs/badges/vercel.svg)

</div>

## Acerca del proyecto

Interfaz moderna, ligera y modular para el catálogo de cursos de una institución educativa, con el detalle de cada curso, sus horarios y los datos de contacto. Está pensada para adaptarse con facilidad a otras instituciones o proyectos de formación.

## Funcionalidades

- Catálogo de cursos con una página de detalle para cada uno y su horario.
- Secciones de Quiénes somos, Testimonios, Preguntas frecuentes y Contacto.
- Componentes reutilizables (encabezado, pie de página, contenido principal y horario) y página de error 404.
- Desplazamiento al inicio en cada cambio de página.

## Tecnologías

| Tecnología | Uso |
|---|---|
| React 18 (JSX) | Construcción de la interfaz por componentes |
| React Router | Navegación entre páginas |
| Vite | Entorno de desarrollo y compilación |
| Tailwind CSS y PostCSS | Estilos y diseño adaptable |
| ESLint | Revisión del código |
| Vercel | Despliegue |

## Estructura del proyecto

```
servicio-comunitario/
├── src/
│   ├── assets/       Imágenes y recursos
│   ├── components/   Header, Footer, Main y Horario
│   ├── hooks/        ScrollToTop
│   ├── pages/        Home, Courses, DetalleCurso, QuienesSomos,
│   │                 Testimonios, FAQ, Contacto y 404
│   ├── App.jsx       Rutas de la aplicación
│   └── main.jsx      Punto de entrada
├── index.html
├── package.json
├── tailwind.config.js
└── vite.config.js
```

## Autores

Desarrollado por **Sneider Araque** y **Rúbel Maneiro**.

[![GitHub](docs/badges/github-sneider22.svg)](https://github.com/Sneider22)
[![GitHub](docs/badges/github-rmaneiro28.svg)](https://github.com/rmaneiro28)
