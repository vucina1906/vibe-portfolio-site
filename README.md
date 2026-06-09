# Pete McPherson Portfolio

A fast, minimal portfolio website built with [Astro](https://astro.build) and [Tailwind CSS](https://tailwindcss.com). Designed for static deployment on [Cloudflare Pages](https://pages.cloudflare.com).

## Features

- Three pages: Home, About, Projects
- Newsletter signup form (frontend only — no backend yet)
- Clean black/white/red design with Fontshare typography
- SEO meta tags, sitemap, and robots.txt
- Zero JavaScript by default (Astro static output)

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- npm (included with Node.js)

## Local Setup

1. Clone or download this repository.

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:4321](http://localhost:4321) in your browser.

## Build

Generate the static site into the `dist/` folder:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Deploy to Cloudflare Pages

### Option A: Connect a Git Repository (recommended)

1. Push this project to GitHub, GitLab, or Bitbucket.
2. Log in to the [Cloudflare dashboard](https://dash.cloudflare.com/) and go to **Workers & Pages**.
3. Click **Create application** → **Pages** → **Connect to Git**.
4. Select your repository.
5. Configure the build settings:

   | Setting            | Value           |
   | ------------------ | --------------- |
   | Framework preset   | Astro           |
   | Build command      | `npm run build` |
   | Build output dir   | `dist`          |
   | Node.js version    | 18 or later     |

6. Click **Save and Deploy**.

Cloudflare will rebuild and deploy automatically on every push to your default branch.

### Option B: Direct Upload (Wrangler CLI)

1. Install Wrangler globally:

   ```bash
   npm install -g wrangler
   ```

2. Build the site:

   ```bash
   npm run build
   ```

3. Deploy:

   ```bash
   npx wrangler pages deploy dist --project-name=pete-mcpherson-portfolio
   ```

## Customization

All placeholder content is marked with `[PLACEHOLDER]` throughout the source files. Key files to edit:

| File | Purpose |
| ---- | ------- |
| `src/pages/index.astro` | Home page hero and intro |
| `src/pages/about.astro` | About page story and background |
| `src/pages/projects.astro` | Project list data |
| `src/components/NewsletterForm.astro` | Newsletter signup form |
| `astro.config.mjs` | Site URL (update `site` before deploying) |
| `tailwind.config.mjs` | Accent color and fonts |

**Important:** Update the `site` value in `astro.config.mjs` and the sitemap URL in `public/robots.txt` to your actual domain before going live.

## Project Structure

```
src/
  pages/
    index.astro        # Home page
    about.astro        # About page
    projects.astro     # Projects page
  components/
    Header.astro       # Site header with navigation
    Footer.astro       # Site footer
    NewsletterForm.astro
    ProjectCard.astro
  layouts/
    BaseLayout.astro   # Shared HTML shell
  styles/
    globals.css        # Tailwind base styles
public/
  favicon.svg
  robots.txt
```

## License

All rights reserved — Pete McPherson.
