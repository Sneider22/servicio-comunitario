<div align="center">

# Escuela para el Emprendimiento María Auxiliadora

Plataforma educativa para mostrar los cursos, horarios y canales de contacto de la escuela. Proyecto de Servicio Comunitario del 7.º semestre, 2024.

![React](https://img.shields.io/badge/React_18-0D233A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-0D233A?style=for-the-badge&logo=vite&logoColor=A78BFA)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_3-0D233A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![Vercel](https://img.shields.io/badge/Vercel-0D233A?style=for-the-badge&logo=vercel&logoColor=white)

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

[![GitHub](https://img.shields.io/badge/GitHub-Sneider22-0D233A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sneider22)
[![GitHub](https://img.shields.io/badge/GitHub-rmaneiro28-0D233A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rmaneiro28)
