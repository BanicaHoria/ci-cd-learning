# ci-cd-learning

Minimal Vite project created for learning GitHub Actions, CI, and CD with a
simple GitHub Pages deployment flow.

## Local Development

Install dependencies:

```bash
npm install
```

Start the local development server:

```bash
npm run dev
```

Preview a production build locally:

```bash
npm run preview
```

## Build

Create the production build:

```bash
npm run build
```

The project is intended to be published through GitHub Pages. The GitHub
Actions workflow in `.github/workflows/deploy.yml` is intentionally incomplete
and contains only TODO comments so it can be filled in manually while learning.
