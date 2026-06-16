# Social Links Profile - Frontend Mentor

Proyecto de práctica basado en el desafío **Social Links Profile** de Frontend Mentor.

El objetivo principal fue construir una tarjeta de perfil social usando **HTML** y **CSS**, aplicando conceptos como modelo de caja, Flexbox, tipografía, espaciados, bordes redondeados y alineación de elementos.

## Vista general

El proyecto muestra una tarjeta centrada en la pantalla con:

- Imagen de avatar.
- Nombre del perfil.
- Ubicación.
- Descripción corta.
- Enlaces sociales en forma de botones.

## Tecnologías utilizadas

- HTML5
- CSS3
- Flexbox
- Google Fonts: Inter
- Diseño centrado con `min-height: 100vh`

## Características principales

- Tarjeta centrada vertical y horizontalmente.
- Fondo oscuro para toda la página.
- Contenedor principal con color oscuro, padding y bordes redondeados.
- Avatar circular.
- Textos alineados al centro.
- Botones de enlaces con ancho completo.
- Separación vertical entre enlaces usando `gap`.
- Uso de `box-sizing: border-box` para controlar mejor las medidas.

## Estructura del proyecto

```text
proyecto/
│
├── index.html
├── style.css
└── assets/
    └── images/
        ├── avatar-jessica.jpeg
        └── favicon-32x32.png
```

## Cómo ejecutar el proyecto

1. Descarga o clona este repositorio.
2. Abre la carpeta en Visual Studio Code.
3. Abre el archivo `index.html` en el navegador.
4. También puedes usar la extensión **Live Server** para visualizar el proyecto.

## Estructura HTML

El HTML está organizado con un `main` principal que contiene dos secciones:

- `.contenido`: contiene el avatar, nombre, ubicación y descripción.
- `.enlaces`: contiene los enlaces sociales.

## Estilos principales

El proyecto usa la fuente **Inter** importada desde Google Fonts.

El contenedor principal usa:

```css
.conteiner {
  width: 384px;
  padding: 40px;
  border-radius: 15px;
}
```

Los enlaces usan:

```css
.enlaces {
  display: flex;
  flex-direction: column;
  gap: 16px;
  width: 100%;
}
```

Cada enlace ocupa todo el ancho interno disponible:

```css
.enlaces a {
  width: 100%;
  height: 45px;
}
```

## Aprendizajes aplicados

Durante este proyecto practiqué:

- Cómo centrar una tarjeta con Flexbox.
- Cómo alinear elementos en columna.
- Cómo crear una imagen circular con `border-radius`.
- Cómo usar `padding` correctamente dentro de una tarjeta.
- Cómo evitar que los botones se salgan del contenedor usando `width: 100%`.
- Cómo usar `gap` para separar enlaces verticalmente.
- Cómo aplicar una fuente externa desde Google Fonts.

## Posibles mejoras futuras

- Agregar estados `hover` a los enlaces.
- Hacer la tarjeta responsive para pantallas pequeñas.
- Cambiar rutas absolutas por rutas relativas para evitar errores al subir a GitHub Pages.
- Mejorar el texto alternativo de imágenes decorativas.
- Agregar una captura del proyecto terminado al README.

## Nota sobre GitHub Pages

En el archivo HTML, la imagen del avatar usa esta ruta:

```html
<img class="avatar" src="/assets/images/avatar-jessica.jpeg" alt="esto es una imagen de avatar">
```

Para GitHub Pages, normalmente es mejor usar ruta relativa:

```html
<img class="avatar" src="assets/images/avatar-jessica.jpeg" alt="Avatar de Jessica Randall">
```

Esto ayuda a evitar que las imágenes se rompan cuando el sitio se publica dentro de un repositorio.

## Autor

Proyecto desarrollado por **Jorge Salgado** como práctica de HTML y CSS.

## Créditos

Desafío original de [Frontend Mentor](https://www.frontendmentor.io/).
