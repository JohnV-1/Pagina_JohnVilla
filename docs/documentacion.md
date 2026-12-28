# Página web — John Villa

Documento del proyecto · Portafolio personal

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 22/12/2026 | Primera versión: descripción, objetivo, requerimientos y flujo del sitio. |
| 0.2 | 22/12/2026 | Se agrega público objetivo, sitio bilingüe, pie de página, correo como red y CV en PDF. |
| 0.3 | 22/12/2026 | El documento pasa de Word a Markdown. |

## Índice

1. [Descripción general](#1-descripción-general)
2. [Objetivo](#2-objetivo)
3. [Público objetivo](#3-público-objetivo)
4. [Requerimientos](#4-requerimientos)
5. [Flujo del sitio](#5-flujo-del-sitio)
6. [Descripción de cada página](#6-descripción-de-cada-página)

---

## 1. Descripción general

Una página web donde pueda mostrar los proyectos en los que he trabajado y datos sobre mí. Cualquier persona que la visite tendrá acceso a mis redes (GitHub, LinkedIn, Instagram y correo electrónico) y podrá descargar mi CV en PDF desde la página. El sitio estará disponible en español e inglés.

## 2. Objetivo

Que cualquier persona que visite la página entienda quién soy y qué proyectos he hecho, así como los detalles específicos de cada uno, y que tenga acceso a mis redes sociales y a mi CV.

## 3. Público objetivo

La página está dirigida principalmente a las siguientes personas:

- **Reclutadores y áreas de recursos humanos:** buscan saber rápidamente quién soy, qué sé hacer y acceder a mi CV.
- **Líderes técnicos y empresas de tecnología:** buscan revisar mis proyectos, las tecnologías que uso y mi código en GitHub.
- **Compañeros, profesores y posibles colaboradores:** buscan conocer mi trabajo y una forma de contactarme.
- **Visitantes que no hablan español:** buscan la misma información en inglés.

## 4. Requerimientos

### 4.1 Funcionales

- Mostrar los proyectos y sus detalles.
- Incluir enlaces a mis redes: GitHub, LinkedIn, Instagram y correo electrónico.
- Permitir ver el CV en la página y descargarlo en formato PDF.
- Mostrar todo el contenido en español e inglés, con un selector para cambiar de idioma.
- Incluir en todas las páginas un pie de página con todas mis redes y mi correo.

### 4.2 No funcionales

- Diseño responsive (se adapta a celular, tableta y computadora).
- Carga rápida.
- Accesible y con buen contraste.
- Compatible con los navegadores principales.

### 4.3 Fuera de alcance

- Registro de usuarios.
- Inicio de sesión (login).
- Base de datos.
- Backend.

## 5. Flujo del sitio

```mermaid
flowchart LR
    Home((Home))
    Home --> Sobre[Sobre mí]
    Home --> CV[CV]
    Home --> Proyecto["Descripción de proyecto (una página por proyecto)"]
    Home -.-> Redes(["Redes: GitHub · LinkedIn · Instagram · Correo"])
```

*Figura 1. Mapa del sitio. La línea punteada indica enlaces externos.*

## 6. Descripción de cada página

### 6.1 Home

Página principal del sitio. Deberá mostrar:

- Breve descripción sobre mí.
- Foto mía.
- Botones de enlace a mis redes (GitHub, LinkedIn, Instagram y correo).
- Botón para descargar mi CV en PDF.
- Botón para ver mi CV sin necesidad de descargarlo.
- Proyectos en los que he trabajado, con una breve descripción.

### 6.2 Sobre mí

- Foto mía.
- Descripción detallada sobre mí: biografía, fotos, etc.

### 6.3 CV

- Visualización de mi CV.
- Botón para descargar mi CV en PDF.

### 6.4 Descripción de proyecto

Cada proyecto tendrá su propia página de descripción, con lo siguiente:

- Descripción detallada del proyecto.
- Fotos del proyecto.
- Descripción de las tecnologías usadas.
- Qué problema resuelve.
- Enlace al proyecto en GitHub.
- Botón para descargar la documentación del proyecto.

### 6.5 Pie de página (en todas las páginas)

- Enlaces a todas mis redes: GitHub, LinkedIn e Instagram.
- Mi correo electrónico.
## 7. Contenido
Los textos de cada página, en español e inglés, están en [contenido_es.md](./contenido_es.md).
## 8.Diseño Figma
https://www.figma.com/proto/qaTbLrXZfizYnchbOcPYAc/Pagina-Web_01?node-id=0-1&t=qUjD4UQoUdW1V8y9-1
