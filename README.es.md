# 🎨 Galería de Arte — María Elida Ultra

🌍 **[English](README.md) · [Español](README.es.md)**

> Sitio web de galería de arte construido con React y Vite para exhibir obras pictóricas originales, desplegado en producción en GitHub Pages.

🔗 **Demo en vivo:** https://rodri1923.github.io/galeria-de-arte/

<p align="center"><img src="docs/screenshot-home.jpg" alt="Portada de la galería" width="48%"> <img src="docs/screenshot-gallery.jpg" alt="Sección de obras" width="48%"></p>

## 📋 Descripción
Proyecto frontend enfocado en separar claramente contenido, datos y presentación, para poder actualizar y mantener el sitio en el tiempo sin tocar el código de los componentes. Construido con tipado estricto de TypeScript.

## 🚀 Funcionalidades
- Galería responsive con carrusel de imágenes (Embla Carousel)
- Lazy loading para imágenes no críticas
- Contenido, datos y layout separados en archivos independientes e intercambiables
- Filtrado por categorías (marinas, taperas, bodegones, etc.)

## 🧱 Stack técnico
- React 19
- TypeScript
- Vite
- Tailwind CSS
- Embla Carousel

## 📁 Estructura del proyecto
```
public/
  artworks/   → imágenes de obras
  site/       → imágenes de layout (hero, secciones)
src/
  components/ → UI (Hero, Gallery, etc.)
  content/    → configuración visual del sitio (siteContent.ts)
  data/       → datos de las obras (artworks.ts)
  types/      → tipado TypeScript
```

## 🧠 Arquitectura
El proyecto separa **contenido**, **datos** y **presentación**:
- `src/content/siteContent.ts` — imágenes estructurales del layout (hero, secciones). No contiene obras.
- `src/data/artworks.ts` — fuente de datos de la galería: imágenes, categorías, orden, metadata.
- `public/` — todas las imágenes viven acá; la app referencia rutas públicas, no usa imports.

## ▶️ Cómo ejecutar
```bash
npm install
npm run dev
```

### Build
```bash
npm run build
```

### Cómo agregar una nueva obra
1. Subir la imagen a `public/artworks/`.
2. Agregar una entrada en `src/data/artworks.ts` con su metadata (título, categoría, dimensiones, etc.).

> Nota: el proyecto usa `import.meta.env.BASE_URL` porque GitHub Pages sirve el sitio desde el subpath `/galeria-de-arte/`.

## 👤 Autor
**Rodrigo Navone**
[GitHub](https://github.com/Rodri1923) · [LinkedIn](https://www.linkedin.com/in/rodrigonavone)
