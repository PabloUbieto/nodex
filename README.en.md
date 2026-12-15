# NODEX

[Versión en español](README.md)

Web mockup of **NODEX**, a fictional online store of tech and desk accessories. First-term project for Web Interface Design (DIW), 2nd year of DAW, Centro San Valero.

**Authors:** Pablo Ubieto Foncillas and Álvaro López Martínez

## 0.1 The company and the goal of the site

NODEX is a fictional online store that sells tech and desk accessories, such as laptop stands, wireless chargers, keyboards, speakers and cables. Its idea is to offer products with a clean and simple design to build a comfortable and tidy workspace.

The goal of the site is to let users discover the catalog from the home page and check each product in detail. The website aims to convey a modern, clear and easy-to-use image, both on mobile and on desktop.

## 0.2 Pages of the site

| Page | File | Type | Purpose |
|---|---|---|---|
| Homepage | `index.html` | Navigation page | Introduces the store, the categories and the featured products, and leads the user to the product page. |
| Product | `product.html` | Content page | Shows detailed information about the products: image, description, price and related products. |

## 1. Style guide

The full guide is in [`docs/NODEX_GuiaDeEstilo.pdf`](docs/NODEX_GuiaDeEstilo.pdf).

- **Colors:** Midnight `#101B28`, Porcelain `#F4F6F8`, Electric Cyan `#43D7DF`, Titanium `#9AA8B5` and White `#FFFFFF`.
- **Typography:** Arial for headings and Calibri for body text and buttons.
- **Icons:** line icons, 24×24 px, 2 px stroke and a single color.
- **Logo:** positive version on light backgrounds and negative version on Midnight.

## 2. Figma prototype

Mobile and desktop wireframes with a component library:
https://www.figma.com/design/hIVS55D3vWGUrP68e62CyR

## 3. Implementation

- Semantic HTML organized in blocks (`header`, `main`, `section`, `footer`).
- Styles written with **Sass** and **BEM** naming (for example `product__name` and `button--outline`).
- **Mobile First** design: base styles are the mobile ones and are extended with `@media (min-width: 768px)`.
- The store functionality is not implemented, only the mockup.

### Project structure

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

### How to compile the styles

Styles are written in `scss/` and compiled to `css/main.css` with the Live Sass Compiler extension for VS Code.

## Note

The product images were generated with AI and are used for academic purposes only.