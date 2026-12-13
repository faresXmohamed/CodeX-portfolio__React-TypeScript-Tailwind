# CodeX Portfolio

[Live demo](https://faresxmohamed.github.io/CodeX-portfolio__React-TypeScript-Tailwind/)

My personal portfolio, with project demos, experience, education and a contact section. It's a single-page React site with in-page navigation. The light/dark switch remembers the last setting in your browser.

## Local development

Use Node.js 22.12 or newer on a supported LTS release. From the repo folder:

```sh
npm ci
npm run dev
```

Open the URL printed by Vite.

The sections live in `src/pages/`. `src/components/context/ContextFile.tsx` handles the theme. To check the production build locally, run `npm run build` and then `npm run preview`.
