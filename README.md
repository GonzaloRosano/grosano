<div align="center">

<img src="docs/banner.png" alt="grosano" width="100%">

[**grosano.vercel.app**](https://grosano.vercel.app)

[English](README.md) · [Español](README.es.md)

</div>

![Screenshot](https://raw.githubusercontent.com/GonzaloRosano/grosano/main/docs/screenshot.webp)

---

## About

A bilingual (English / Spanish) portfolio built to be simple to maintain. No backend and no database: it is a **static export** of Next.js, deployed on Vercel on every push to `main`.

## Features

- Floating navbar with scroll-spy: a top pill on desktop and a bottom bar on mobile
- Curated project cards with screenshots, plus a detail page per public project that renders its README
- `/cv` page and downloadable PDF in English and Spanish, always printed in the light theme
- Light and dark theme, English and Spanish, both persisted in `localStorage` and applied before first paint
- Entrance animation with GSAP, smooth scroll with Lenis, magnetic hover on contact links
- Respects `prefers-reduced-motion`
- SEO: Open Graph image, `robots.txt` and `sitemap.xml` generated at build time

## Stack

| Category | Technology |
|---|---|
| Framework | [Next.js](https://nextjs.org) 16, static export (`output: "export"`) |
| UI | React 19, TypeScript |
| Styling | Tailwind CSS v4 + `@tailwindcss/typography` |
| Animation | [GSAP](https://gsap.com) and [Lenis](https://lenis.darkroom.engineering) |
| Markdown | `react-markdown`, `remark-gfm`, `rehype-raw`, `github-markdown-css` |
| Icons | [Phosphor Icons](https://phosphoricons.com) |

## Development

```bash
npm install
npm run dev     # http://localhost:3000
npm run lint
npm run build   # static export in out/
```

## Content

| What | Where |
|---|---|
| Projects, summaries and tech stack | `src/data/content.ts` (every text has `en` and `es`) |
| Project screenshots | `public/projects/` |
| README shown on each project page | fetched at build time from the project repo, cleaned by `src/lib/readme.ts` |
| CV page | `src/app/cv/page.tsx` |
| CV PDFs | `public/cv-gonzalo-rosano.pdf` and `public/cv-gonzalo-rosano-en.pdf` |

To add a project, add an entry to `PROJECTS` in `src/data/content.ts` and, if it has a screenshot, drop the image in `public/projects/`.

## Deploy

Pushing to `main` triggers a Vercel build. The site is a plain static export, so it can be served from any static host.

## License

[MIT](LICENSE) © Gonzalo Rosano
