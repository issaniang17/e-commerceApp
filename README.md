# E-commerce App

A responsive e-commerce storefront built with React and TypeScript. The application showcases premium electronics, including headphones, smartwatches, displays and phones, with category filtering, product search, product detail pages and a checkout interface.

## Features

- Responsive home page with featured products and articles
- Shop catalog with category routes:
  - All products
  - Headphones
  - Displays
  - Watches
  - Phones
- Product search with live result suggestions
- Dynamic product detail pages
- Related products, testimonials, warranty and delivery information
- Quantity-based checkout modal
- Country selection in the checkout form
- About, blog, FAQ and contact pages
- Responsive desktop and mobile navigation

## Tech stack

- React 19
- TypeScript 6
- Vite 8
- React Router 7
- Tailwind CSS 4 with the Vite plugin
- Lucide React and React Icons
- ESLint

## Project structure

```text
src/
├── assets/       Product and interface images, grouped by category
├── components/   Reusable UI, cards, navigation, footer and product lists
├── constante/    Product catalog and page content shared by the application
├── pages/        Home, shop, product detail and informational pages
├── types/        TypeScript interfaces for application data
├── App.tsx       Application routes and page layout
├── main.tsx      React application entry point
└── index.css     Global application styles

public/           Public SVG assets
```

## Application routes

| Route | Page |
| --- | --- |
| `/` | Home |
| `/shop` | Complete product catalog |
| `/shop/headphones` | Headphones |
| `/shop/displays` | Displays |
| `/shop/watches` | Watches |
| `/shop/phones` | Phones |
| `/shop/:productDetails` | Product details |
| `/about` | About |
| `/blog` | Blog |
| `/faq` | FAQ |
| `/contact` | Contact |

## Getting started

### Prerequisites

- Node.js
- npm

### Installation

```bash
git clone https://github.com/issaniang17/e-commerceApp.git
cd e-commerceApp
npm install
```

### Development

```bash
npm run dev
```

Open the local URL printed by Vite in your browser.

### Production build

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

### Lint

```bash
npm run lint
```

## External service

The checkout country selector loads country names from:

```text
https://countries.dev/countries?fields=name
```

An internet connection is required for this request.

## Notes

- Product information and catalog content are stored locally in `src/constante/constante.tsx`.
- Checkout submission is currently handled by a client-side form and does not send an order to a backend.
- The blog route is registered, but the page currently uses a placeholder component.
