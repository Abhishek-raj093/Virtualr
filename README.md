# 🚀 VirtualR

<p align="center">
  <img src="src/assets/Hero.png" alt="VirtualR landing page" />
</p>

<div align="center">
  <img src="https://img.shields.io/badge/-Vite-black?style=for-the-badge&logo=vite&logoColor=FFD62E" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-black?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logo=tailwindcss&logoColor=38B2AC" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-JavaScript-black?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
</div>

<p align="center">
  <img src="src/assets/logo.png" alt="VirtualR logo" width="120" />
</p>

---

## 🌟 Overview

VirtualR is a responsive landing page concept for a virtual reality development platform. Built with React and Vite, it introduces a collection of tools intended to help developers design, build, and collaborate on VR experiences.

The page features a product-focused hero with looping video previews, an overview of platform features, workflow highlights, pricing tiers, customer testimonials, and resource links. Its dark theme, orange accents, and responsive layouts create a consistent presentation across screen sizes.

The experience showcases:

- 🥽 A VR development platform concept and product introduction
- 🧰 Feature highlights, including templates, real-time previews, and collaboration tools
- ⚙️ Workflow content focused on improving development
- 💳 Free, Pro, and Enterprise pricing cards
- 💬 Customer testimonials and resource links
- 📱 Responsive navigation with a mobile menu

> This repository contains the landing-page frontend only. Sign-in, account creation, subscription, and other `#` links are placeholders and are not connected to backend services.

---

## 📑 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Scripts](#scripts)
- [Deployment](#deployment)

---

## ✨ Features

- Responsive navigation with a mobile menu
- Hero section with looping video previews
- VR platform feature overview
- Workflow highlights and coding illustration
- Free, Pro, and Enterprise pricing cards
- Testimonials with profile images
- Responsive layouts styled with Tailwind CSS

---

## 🛠️ Tech Stack

- **React 18** - Component-based UI development
- **Vite 5** - Development server and production bundler
- **Tailwind CSS 3** - Utility-first styling
- **Lucide React** - Interface icons

---

## 📁 Project Structure

```text
Virtualr/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   ├── profile-pictures/
│   │   ├── Hero.png
│   │   ├── code.jpg
│   │   ├── logo.png
│   │   ├── video1.mp4
│   │   └── video2.mp4
│   ├── components/
│   │   ├── FeatureSection.jsx
│   │   ├── Footer.jsx
│   │   ├── HeroSection.jsx
│   │   ├── Navbar.jsx
│   │   ├── Pricing.jsx
│   │   ├── Testimonials.jsx
│   │   └── Workflow.jsx
│   ├── constants/
│   │   └── index.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── tailwind.config.js
├── vite.config.js
└── package.json
```

---

## ⚡ Getting Started

### 📋 Prerequisites

- Node.js and npm

### 🔧 Installation

1. **📥 Clone the repository:**

   ```bash
   git clone <repository-url>
   cd Virtualr
   ```

2. **📦 Install dependencies:**

   ```bash
   npm install
   ```

3. **▶️ Start the development server:**

   ```bash
   npm run dev
   ```

4. **🌐 Open the local app:**

   Visit [http://localhost:5173](http://localhost:5173), or the URL printed by Vite.

No environment variables are required for the current frontend.

---

## 📜 Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

---

## 🚀 Deployment

- **Build command:** `npm run build`
- **Output directory:** `dist`

Deploy the generated `dist` directory with Vercel or any static hosting provider.

---

**VirtualR** - Bring your VR app ideas to life.
