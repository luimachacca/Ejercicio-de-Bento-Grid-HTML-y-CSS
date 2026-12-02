# 🧩 Ejercicio de Bento Grid | HTML y CSS

<p align="center">
  <img src="./preview.png" alt="Captura del resultado del ejercicio Bento Grid" width="1000">
</p>

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=FFFFFF&style=for-the-badge" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=FFFFFF&style=for-the-badge" alt="CSS3">
  <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=FFFFFF&style=for-the-badge" alt="Git">
</div>

<br>

<p align="center">
  🎯 Una cuadrícula de tarjetas adaptable, creada como ejercicio de HTML y CSS.
</p>

## 🎯 Sobre el proyecto

Este ejercicio consiste en construir una interfaz tipo **bento grid** a partir de un diseño de [Frontend Mentor](https://www.frontendmentor.io). Las tarjetas presentan contenido visual sobre herramientas para redes sociales.

El objetivo es adaptar la distribución a diferentes pantallas y aproximarse al diseño de referencia. Es una página estática: no requiere JavaScript ni ofrece funcionalidades reales de gestión de redes sociales.

## ⚙️ Características

* `01` 🧩 Cuadrícula de tarjetas con diferentes tamaños y estilos.
* `02` 📱 Diseño adaptable a pantallas de escritorio y móviles.
* `03` 🎨 Colores, espacios y otros valores compartidos mediante variables CSS.
* `04` 🖼️ Ilustraciones y tipografía incluidas en el proyecto.
* `05` 🧱 Estilos organizados por componentes.

## 🛠️ ¿Cómo resolví el reto?

Primero estructuré el contenido con HTML, usando elementos como `main` y `article` para organizar las tarjetas. Después apliqué estilos compartidos y variantes para distinguir cada una.

En escritorio utilicé **CSS Grid** y áreas de cuadrícula para distribuir las tarjetas. En pantallas pequeñas cambié la disposición a una columna con **Flexbox** y ajusté tamaños y espacios mediante media queries.

## 🧱 Metodologías utilizadas

* **BEM:** las clases describen bloques, elementos y modificadores. Por ejemplo, `card` es un bloque, `card__title` es uno de sus elementos y `card--hero` es una variante.
* **Atomic Design:** la organización de los estilos se inspira en esta metodología. Las tarjetas están en `components/molecules` y la cuadrícula que las reúne en `components/organisms`; los estilos generales y las variables se mantienen por separado.

## 📚 ¿Qué aprendí?

* A organizar una composición en dos dimensiones con CSS Grid y `grid-template-areas`.
* A adaptar una interfaz a distintos tamaños de pantalla con media queries y Flexbox.
* A nombrar clases con BEM y separar estilos siguiendo una organización inspirada en Atomic Design.
* A reutilizar valores de diseño con variables CSS.

## 🧠 Tecnologías utilizadas

```text
HTML5 → Estructura y contenido de la página
CSS3  → Diseño, cuadrícula y adaptación a diferentes pantallas
Git   → Control de versiones
```

## 📂 Estructura del proyecto

```text
bento-grid/
├── assets/
│   ├── fonts/
│   └── images/
├── src/
│   ├── components/
│   │   ├── molecules/card/
│   │   └── organisms/bento-grid/
│   ├── pages/
│   └── styles/
├── .gitignore
├── index.html
├── preview.png
└── README.md
```

## 🚀 Demo

La demo se añadirá aquí cuando el proyecto se publique en GitHub Pages.

## 🙌 Créditos

Reto y diseño de referencia de [Frontend Mentor](https://www.frontendmentor.io).

## 👨‍💻 Autor

<div align="center">
  <a href="https://github.com/luimachacca">
    <img src="https://img.shields.io/badge/GitHub-luimachacca-181717?logo=github&logoColor=FFFFFF&style=for-the-badge" alt="GitHub de luimachacca">
  </a>
</div>
