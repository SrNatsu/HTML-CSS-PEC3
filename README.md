# 🎵 Good Vibrations - PEC 3: HTML Y CSS

Este repositorio contiene el sitio web **Good Vibrations**, desarrollado como entrega para la PEC 3 de la asignatura HTML y CSS de la UOC.

El proyecto consiste en la maquetación de un sitio web *responsive* de cuatro páginas dedicado a la música y los estados de ánimo, aplicando técnicas avanzadas de maquetación (Flexbox y Grid), metodología *Mobile First* y buenas prácticas de accesibilidad.

## 📁 Estructura del proyecto

El sitio web está organizado en cuatro archivos HTML, una hoja de estilos y una carpeta de imágenes:

```text
good-vibrations/
├── css/
│   └── estilos.css
├── img/
│   ├── favicon.png
│   ├── logo.webp
│   ├── logo-white.webp
│   ├── instagram.svg
│   ├── youtube.svg
│   ├── icon-play.svg
│   ├── about.jpg
│   ├── bg-home.jpg
│   └── magazine-*.jpg
├── index.html
├── categorias.html
├── revista.html
└── articulo.html
```

## 🛠️ Decisiones técnicas y de marcado (HTML)

Se ha utilizado HTML semántico para estructurar el contenido, priorizando la accesibilidad y la claridad del código.

### 1. Estructura global

* **Navegación:** Se ha utilizado la etiqueta ```<nav>``` para los menús principales y secundarios. El menú de la cabecera indica la página activa mediante la clase ```.active```.
  
* **Contenido principal:** Todo el contenido relevante se encuentra dentro de ```<main>```.

* **Artículos y secciones:** Uso intensivo de ```<article>``` para las tarjetas de canciones y noticias, y ```<section>``` para agrupar bloques temáticos.

* **Multimedia:** Uso de ```<figure>``` y ```<figcaption>``` para asociar semánticamente las imágenes con sus créditos de autoría.

### 2. Formularios

* Se han configurado los formularios con los atributos ```action``` y ```method``` requeridos.
  
* Se utilizan tipos de *input* específicos y atributos de validación para mejorar la experiencia de usuario en dispositivos móviles.

## 🎨 Decisiones de diseño (CSS)

El diseño sigue la estategia ***Mobile First:*** los estilos están pensados para móviles y se adaptan a pantallas más grandes mediante *Media Queries*.

### 1. Maquetación

* **Modelo de caja:** Se ha aplicado ```box-sizing: border-box``` universalmente mediante un *reset* CSS para facilitar el cálculo de medidas.

* **Flexbox y Grid:** Se utilizan combinados para las rejillas de artículos, la alineación del menú y la distribución de elementos en el pie de página.

### 2. Tipografía

Se utiliza la familia tipográfica **Poppins** en diversos pesos (400, 700) para jerarquizar la información, tal como se especifica en las instrucciones de diseño.

### 3. Paleta de colores (Variables CSS)

Se han definido variables CSS en ```root``` para mantener la consistencia con la guía de estilo:

* **```--primary-color```:** rgb(46, 29, 14) (Casi negro - Texto principal)
* **```--secondary-color```:** rgb(255, 87, 34) (Naranja - Acción)
* **```--hover-color```:** rgb(255, 138, 80) (Naranja sutil - Interacción)
* **```--accent-color```:** rgb(142 36 170) (Morado - Detalles)
* **```--bg-color```:** rgb(244, 244, 244) (Gris claro - Fondos)
* **```--white```:** rgb(255, 255, 255)

### 4. Efectos visuales

* **Degradados:** Se han creado fondos con ```linear-gradient``` de 135 grados combinando los colores corporativos en secciones destacadas como "Música que conecta contigo".
  
* **Emojis:** Los iconos de las categorías se han insertado mediante CSS usando pseudoelementos ```::before``` y la propiedad ```content```, manteniendo el HTML limpio.

* **Interacción:**
  * Los campos de formulario muestran una sombra blanca suave (```box-shadow```) al recibir el foco.
  * Los enlaces del menú muestran una línea inferior naranja animada o posicionada al estar activos.
  * Cursores personalizados para las abreviaturas ```<abbr>```.

## 📜 Fuentes y propiedad intelectual

Este proyecto tiene fines educativos para la asignatura de HTML y CSS de la UOC.

* **Imágenes:** Proporcionadas en el material docente o de libre uso (Unsplash/Flaticon).
* **Fuentes:** Google Fonts (Poppins).

## ✅ Validación

El código HTML y CSS ha sido verificado utilizando las herramientas del W3C para asegurar su validez y accesibilidad:

* [W3C Markup Validation Service](https://validator.w3.org/)
* [W3C CSS Validation Service](https://jigsaw.w3.org/css-validator/)