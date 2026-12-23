# Portafolio web — John Villa

Sitio web personal de portafolio, disponible en español e inglés.

>  **Estado:** en etapa de diseño.

---

## Descripción general

Una página web donde pueda mostrar los proyectos en los que he trabajado y datos sobre mí. Cualquier persona que la visite tendrá acceso a mis redes (GitHub, LinkedIn, Instagram y correo electrónico) y podrá descargar mi CV en PDF desde la página. El sitio estará disponible en español e inglés.

## Objetivo

Que cualquier persona que visite la página entienda quién soy y qué proyectos he hecho, así como los detalles específicos de cada uno, y que tenga acceso a mis redes sociales y a mi CV.

## Flujo del sitio

```mermaid
flowchart LR
    Home((Home))
    Home --> Sobre[Sobre mí]
    Home --> CV[CV]
    Home --> Proyecto["Descripción de proyecto (una página por proyecto)"]
    Home -.-> Redes(["Redes: GitHub · LinkedIn · Instagram · Correo"])
```

| Página | Contenido principal |
|---|---|
| **Home** | Breve descripción sobre mí, foto, enlaces a redes, botones para ver y descargar el CV y lista de proyectos |
| **Sobre mí** | Foto y descripción detallada (biografía, fotos, etc.) |
| **CV** | Visualización del CV y botón para descargarlo en PDF |
| **Descripción de proyecto** | Descripción detallada, fotos, tecnologías, problema que resuelve, enlace a GitHub y documentación |
| **Pie de página** (en todas) | Enlaces a todas mis redes y mi correo |

La línea punteada indica **enlaces externos**: las redes abren fuera del sitio.

## Estructura del proyecto

> Estructura propuesta. Se ajustará cuando se definan las tecnologías.

```
portafolio/
├── docs/                         # documentación del proyecto
│   ├── PROYECTO.md               # documento del proyecto
│   └── img/                      # capturas del diseño y diagramas
├── public/                       # archivos que se sirven tal cual
│   ├── cv/
│   │   ├── cv-john-villa-es.pdf
│   │   └── cv-john-villa-en.pdf
│   ├── docs-proyectos/           # documentación descargable de cada proyecto
│   └── favicon.svg
├── .gitignore
├── LICENSE
├── package.json
└── README.md
```

## Documentación

El documento completo del proyecto (público objetivo, requerimientos y descripción de cada página) está en [`docs/PROYECTO.md`](./docs/PROYECTO.md).

