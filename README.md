# Alif Haider

Personal portfolio and blog built with Astro.

## Development

Start the dev server in background mode:

```
astro dev --background
```

Manage it with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Commands

| Command            | Action                                                             |
| :----------------- | :----------------------------------------------------------------- |
| `bun install`      | Installs dependencies                                              |
| `bun dev`          | Starts local dev server at `localhost:4321`                        |
| `bun build`        | Build your production site to `./dist/`                            |
| `bun preview`      | Preview your build locally                                         |
| `bun check`        | Type-check with `astro check`                                      |
| `bun format`       | Fix lint issues, sort imports, and format everything with Prettier |
| `bun format:check` | Verify formatting and linting without writing (used by CI)         |
| `bun lint`         | Lint only, no writes                                               |

Formatting runs Biome first (import sorting and lint autofixes) and then Prettier (whitespace and quotes), so `bun format` is the only command you need before committing.

## Continuous integration

`.github/workflows/ci.yml` runs on every push to `main` and every pull request:

1. `bun run format:check` — Prettier and Biome must be clean.
2. `bun run check` — `astro check` must report no errors.
3. `bun run build` — the site must build.
4. On `main` only, the built output is deployed to Vercel with the Vercel CLI.

Add these repository secrets before the deploy job can run: `VERCEL_TOKEN`, `VERCEL_ORG_ID`, and `VERCEL_PROJECT_ID` (grab the IDs with `bunx vercel link` locally, or from the Vercel project settings). If Vercel's own Git integration is still enabled for this repo, disable it in the Vercel dashboard so deployments do not run twice.

## Structure

- `src/pages/index.astro` — portfolio home (two-column editorial layout)
- `src/pages/blog/index.astro` — blog journal
- `src/pages/blog/[slug].astro` — individual notes
- `src/components/blog/TableOfContents.astro` — sticky "On this page" side navigation
- `src/content/blog/*.mdx` — blog posts (content collection)
- `src/styles/global.css` — design tokens, themes, and layout styles
- `src/components/ThemeToggle.astro` — dark/light mode toggle

Blog post frontmatter fields: `title`, `description`, `date`, `tags`, `readTime`, `stack`, and the optional `project` / `projectHref` pair.

## Notes

- Theme (light/dark) is stored in `localStorage` and set before paint to avoid flashes.
- Fonts: Inter + Newsreader via Fontsource.
- Social links and project hrefs live in `src/pages/index.astro` and `src/components/sections/WorkSection.astro`.
