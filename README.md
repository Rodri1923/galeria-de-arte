# 🎨 Art Gallery — María Elida Ultra

🌍 **[English](README.md) · [Español](README.es.md)**

> Art gallery website built with React and Vite to showcase original paintings, deployed to production on GitHub Pages.

🔗 **Live demo:** https://rodri1923.github.io/galeria-de-arte/

<p align="center"><img src="docs/screenshot-home.jpg" alt="Gallery home" width="48%"> <img src="docs/screenshot-gallery.jpg" alt="Artworks section" width="48%"></p>

## 📋 Overview
A frontend project focused on a clean separation between content, data, and presentation, so the site can be updated and maintained over time without touching component code. Built with strict TypeScript typing throughout.

## 🚀 Features
- Responsive gallery with image carousel (Embla Carousel)
- Lazy loading for non-critical images
- Content, data, and layout kept in separate, swappable files
- Category filtering (marinas, taperas, bodegones, etc.)

## 🧱 Tech Stack
- React 19
- TypeScript
- Vite
- Tailwind CSS
- Embla Carousel

## 📁 Project Structure
```
public/
  artworks/   → gallery images
  site/       → layout images (hero, sections)
src/
  components/ → UI (Hero, Gallery, etc.)
  content/    → site layout configuration (siteContent.ts)
  data/       → artwork data (artworks.ts)
  types/      → TypeScript types
```

## 🧠 Architecture
The project separates **content**, **data**, and **presentation**:
- `src/content/siteContent.ts` — structural layout images (hero, sections). No artwork data.
- `src/data/artworks.ts` — gallery data source: images, categories, order, metadata.
- `public/` — all images live here; the app references public paths, not imports.

## ▶️ Getting Started
```bash
npm install
npm run dev
```

### Build
```bash
npm run build
```

### Adding a new artwork
1. Add the image to `public/artworks/`.
2. Add an entry to `src/data/artworks.ts` with its metadata (title, category, dimensions, etc.).

> Note: the project uses `import.meta.env.BASE_URL` because GitHub Pages serves the site from the `/galeria-de-arte/` subpath.

## 👤 Author
**Rodrigo Navone**
[GitHub](https://github.com/Rodri1923) · [LinkedIn](https://www.linkedin.com/in/rodrigonavone)
