# VirtualR

VirtualR is a responsive landing page concept for a virtual-reality development platform. It presents the platform's features, workflow, pricing tiers, and testimonials in a dark interface with orange accents.

## Features

- Responsive navigation with a mobile menu
- Hero section with looping video previews
- Feature overview and workflow highlights
- Free, Pro, and Enterprise pricing cards
- Customer testimonials and resource links
- Tailwind CSS styling with Lucide icons

This repository contains the front-end landing page. Sign-in, account creation, subscription, and other `#` links are placeholders and are not connected to backend services.

## Tech stack

- React 18
- Vite 5
- Tailwind CSS 3
- Lucide React

## Getting started

Install [Node.js](https://nodejs.org/) and npm, then run:

```bash
npm install
npm run dev
```

Vite prints a local URL in the terminal (typically `http://localhost:5173`). Open it in your browser to view the page.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project structure

```text
.
├── public/                 # Public static assets
├── src/
│   ├── assets/             # Images, profile photos, and video previews
│   ├── components/         # Page sections and navigation
│   ├── constants/          # Navigation, feature, pricing, and testimonial content
│   ├── App.jsx             # Composes the landing page
│   ├── index.css           # Global styles and Tailwind directives
│   └── main.jsx            # React application entry point
├── index.html
├── tailwind.config.js
└── vite.config.js
```

## Build for production

```bash
npm run build
npm run preview
```

The optimized site is generated in `dist/`.
