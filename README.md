# NODEX

[English version](README.en.md)

Maqueta web de **NODEX**, una tienda online ficticia de accesorios tecnológicos y de escritorio. Trabajo del primer trimestre de Diseño de Interfaces Web (DIW), 2º DAW, Centro San Valero.

**Autores:** Pablo Ubieto Foncillas y Álvaro López Martínez

## 0.1 La empresa y el objetivo del sitio

NODEX es una tienda online ficticia que vende accesorios tecnológicos y de escritorio, como soportes para portátil, cargadores inalámbricos, teclados, altavoces y cables. Su propuesta es ofrecer productos de diseño limpio y sencillo para montar un espacio de trabajo cómodo y ordenado.

El objetivo del sitio es que el usuario pueda descubrir el catálogo desde la página de inicio y consultar con detalle cada producto. La web busca transmitir una imagen moderna, clara y fácil de usar, tanto en móvil como en ordenador.

## 0.2 Páginas del sitio

| Página | Archivo | Tipo | Función |
|---|---|---|---|
| Homepage | `index.html` | Página de navegación | Presenta la tienda, las categorías y los productos destacados, y lleva al usuario a la ficha de producto. |
| Producto | `product.html` | Página de contenido | Muestra la información detallada de los productos: imagen, descripción, precio y productos relacionados. |

## 1. Guía de estilo

La guía completa está en [`docs/NODEX_GuiaDeEstilo.pdf`](docs/NODEX_GuiaDeEstilo.pdf).

- **Colores:** Midnight `#101B28`, Porcelain `#F4F6F8`, Electric Cyan `#43D7DF`, Titanium `#9AA8B5` y White `#FFFFFF`.
- **Tipografías:** Arial para los títulos y Calibri para el texto y los botones.
- **Iconos:** de línea, 24×24 px, trazo de 2 px y un solo color.
- **Logo:** versión positiva sobre fondos claros y versión negativa sobre Midnight.

## 2. Prototipo en Figma

Wireframes de móvil y escritorio con una librería de componentes:
https://www.figma.com/design/hIVS55D3vWGUrP68e62CyR

## 3. Implementación

- HTML semántico organizado por bloques (`header`, `main`, `section`, `footer`).
- Estilos con **Sass** y nomenclatura **BEM** (por ejemplo `product__name` y `button--outline`).
- Diseño **Mobile First**: los estilos base son los de móvil y se amplían con `@media (min-width: 768px)`.
- No se implementa la funcionalidad de la tienda, solo la maqueta.

### Estructura del proyecto

```
nodex/
├── index.html
├── product.html
├── css/
│   └── main.css
├── scss/
│   ├── main.scss
│   ├── base/
│   ├── layout/
│   ├── components/
│   └── pages/
├── assets/
│   ├── branding/
│   ├── icons/
│   └── img/products/
└── docs/
    └── NODEX_GuiaDeEstilo.pdf
```

### Cómo compilar los estilos

Los estilos se escriben en `scss/` y se compilan a `css/main.css` con la extensión Live Sass Compiler de VS Code.

## Nota

Las imágenes de producto han sido generadas con IA y se usan solo con fines académicos.