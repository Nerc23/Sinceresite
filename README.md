# Sinceresite
A product website

# Sincere & Co. Website

A responsive product website for **Sincere & Co.**, a handmade bath and body business offering soaps, scented candles, diffusers, body butters, bath bombs, and shower gels.

The site presents the brand story, product collections, bestsellers, contact information, newsletter signup, and a simple order drawer. Orders can be sent to the configured WhatsApp number with a pre-filled product summary.


## Features

- Six product collections: soaps, candles, diffusers, body butters, bath bombs, and shower gels
- Product cards with descriptions, sizes, prices, quantity controls, and bestseller labels
- Collection-specific pages using hash-based navigation
- Shopping order drawer with quantity updates and an automatically calculated subtotal
- Pre-filled WhatsApp order messages
- Home, brand story, and contact pages
- Newsletter signup stored locally in the browser
- Contact form that opens a pre-filled email draft in the user's mail application
- Responsive navigation and layouts for desktop and mobile
- Automatic dark-mode support, plus CSS theme overrides
- Accessible controls, labels, and keyboard navigation
- Locally hosted SVG and JPG image assets

## Technology

- HTML5
- CSS3
- JavaScript
- [React 18](https://react.dev/) loaded through a CDN
- [ReactDOM 18](https://react.dev/) loaded through a CDN
- Google Fonts: Fraunces and Karla

This is a dependency-free, static single-page application. There is no build process and no backend; the browser loads the React libraries and application script directly.

## Project Structure

```text
Sinceresite/
├── index.html        # Page shell, metadata, CDNs, and React mount point
├── styles.css        # Complete responsive design and theme styles
├── script.js         # React components, catalog data, navigation, and orders
├── LICENSE           # MIT License
├── README.md         # Project documentation
└── img/
    ├── collections/  # Collection images
    ├── headers/      # Collection header artwork
    ├── products/     # Product artwork
    ├── hero.svg      # Homepage illustration
    ├── story.svg     # Brand story illustration
    └── logo.svg      # Sincere & Co. logo
