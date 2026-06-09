# AGENTS.md — Pete McPherson Portfolio

Reference documentation for AI agents and developers working on this project.

## Project Overview

**Purpose:** A fast, minimal portfolio website for Pete McPherson that educates visitors about his background and projects, with the primary conversion goal of newsletter signups.

**Owner:** Pete McPherson

**Status:** Initial build complete. All user-facing copy uses `[PLACEHOLDER]` markers awaiting real content. Newsletter form is frontend-only (no backend integration).

**Hosting target:** Cloudflare Pages (static deployment)

---

## Tech Stack

| Layer | Choice | Notes |
|-------|--------|-------|
| Framework | Astro 5.x | Static output, zero client JS by default |
| Styling | Tailwind CSS 3.x via `@astrojs/tailwind` | Utility-first, configured in `tailwind.config.mjs` |
| Sitemap | `@astrojs/sitemap` | Auto-generates `sitemap-index.xml` on build |
| Language | TypeScript (strict) | Astro frontmatter and `isActive()` logic in Header |
| Fonts | Fontshare CDN | Khand 700 (headings), Switzer 400 (body) |

### Key Dependencies

```
astro ^5.7.10
@astrojs/tailwind ^6.0.2
@astrojs/sitemap ^3.3.1
tailwindcss ^3.4.17
```

### npm Scripts

| Command | Action |
|---------|--------|
| `npm run dev` | Dev server at http://localhost:4321 |
| `npm run build` | Static output to `dist/` |
| `npm run preview` | Preview production build locally |

---

## Design System

### Aesthetic

Clean, minimal, bold. Generous white space. No clutter.

### Color Palette

| Token | Value | Usage |
|-------|-------|-------|
| White | `#ffffff` | Background |
| Black | `#000000` | Text, borders, buttons |
| Accent (violent red) | `#E10600` | CTAs, active nav, links, highlights |

Tailwind class: `text-accent`, `bg-accent`, `border-accent`, etc. Defined in `tailwind.config.mjs` as `colors.accent`.

Use red **sparingly** — reserve it for CTAs and important highlights (newsletter button, active nav link, project card hovers).

### Typography

| Role | Font | Tailwind class |
|------|------|----------------|
| Headings | Khand, sans-serif | `font-heading` — bold, uppercase |
| Body | Switzer, sans-serif | `font-body` |

Fonts loaded in `BaseLayout.astro` via Fontshare CDN. Base heading styles applied globally in `src/styles/globals.css`.

### Layout

- Max content width: `max-w-content` (56rem / ~896px), centered with `mx-auto`
- Horizontal padding: `px-6 md:px-8`
- Vertical section spacing: `py-16` to `py-28` depending on section
- Mobile-first responsive breakpoints via Tailwind defaults (`sm:`, `md:`)

---

## Project Structure

```
/
├── astro.config.mjs          # Astro config: site URL, integrations, static output
├── tailwind.config.mjs       # Design tokens (accent color, fonts, max-width)
├── tsconfig.json             # TypeScript strict mode
├── package.json
├── README.md                 # Human-facing setup and deployment guide
├── AGENTS.md                 # This file
├── public/
│   ├── favicon.svg           # Placeholder "P" favicon (black bg, red letter)
│   └── robots.txt            # Allows all crawlers; points to sitemap
└── src/
    ├── env.d.ts
    ├── layouts/
    │   └── BaseLayout.astro  # HTML shell: meta, fonts, favicon, title logic
    ├── styles/
    │   └── globals.css       # Tailwind directives + base element styles
    ├── components/
    │   ├── Header.astro      # Site title + nav with active state
    │   ├── Footer.astro      # Copyright with dynamic year
    │   ├── NewsletterForm.astro  # Email capture form (no backend)
    │   └── ProjectCard.astro # Project preview card
    └── pages/
        ├── index.astro       # Home (/)
        ├── about.astro       # About (/about)
        └── projects.astro    # Projects (/projects)
```

Build output: `dist/` (gitignored). Sitemap generated at `dist/sitemap-index.xml`.

---

## Pages

Each page imports `BaseLayout`, `Header`, `Footer`, and `globals.css`. Pages set their own `title` and `description` props for SEO.

### Home — `src/pages/index.astro` → `/`

**Sections:**
1. **Hero** — Welcome label, name heading, tagline, primary `NewsletterForm` CTA
2. **Intro ("What I Do")** — Brief placeholder paragraphs + "View Projects" button linking to `/projects`

**SEO title:** `Pete McPherson` (special case in BaseLayout — Home page omits suffix)

### About — `src/pages/about.astro` → `/about`

**Sections:**
1. Page heading + intro paragraph
2. **The Story** — Two-column grid: text + dashed photo placeholder
3. **Background** — Three timeline items with red left border (`border-l-4 border-accent`)
4. **NewsletterForm** at bottom

**SEO title:** `About | Pete McPherson`

### Projects — `src/pages/projects.astro` → `/projects`

**Sections:**
1. Page heading + intro paragraph
2. **Project grid** — 2-column responsive grid of `ProjectCard` components
3. **NewsletterForm** at bottom with custom heading/subtext props

**Project data:** Defined inline as a `projects` array in the page frontmatter. Add/edit/remove entries there.

**SEO title:** `Projects | Pete McPherson`

---

## Components

### BaseLayout.astro

**Props:**
- `title: string` — Page name (e.g. `"Home"`, `"About"`, `"Projects"`)
- `description: string` — Meta description for SEO

**Behavior:** Renders `<html>`, loads Fontshare fonts and favicon, sets `<title>` with pattern `"{title} | Pete McPherson"` except Home which is just `"Pete McPherson"`.

### Header.astro

**No props.** Reads `Astro.url.pathname` to highlight the active nav link.

**Nav links:** Home (`/`), About (`/about`), Projects (`/projects`)

**Active state:** Red text + underline (`text-accent underline decoration-2 underline-offset-4`) + `aria-current="page"`.

### Footer.astro

**No props.** Renders `© {year} Pete McPherson. All rights reserved.` with `new Date().getFullYear()`.

### NewsletterForm.astro

**Props (all optional):**
- `heading` — Default: `"Join the Newsletter"`
- `subtext` — Default: placeholder copy about weekly insights

**Form behavior:**
- `action="#"` / `method="post"` — placeholder only, no backend
- Email input: `required`, `type="email"`, `autocomplete="email"`
- Accessible: `aria-labelledby`, `aria-label`, `sr-only` label for email field
- Submit button: red background (`bg-accent`), hover turns black

**To wire up a backend:** Change `action` to the newsletter provider endpoint (ConvertKit, Mailchimp, Buttondown, etc.) and add any required hidden fields or switch to a client-side integration. Keep the existing styling.

### ProjectCard.astro

**Props:**
- `title: string` — Project name
- `description: string` — Short summary
- `href?: string` — Link target (default: `"#"`)

**Styling:** Black border card, hover border turns accent red. "Learn More →" link in accent color.

---

## Content Conventions

### Placeholder Markers

All temporary copy is prefixed with `[PLACEHOLDER]`. Search the codebase:

```
grep -r "\[PLACEHOLDER\]" src/
```

Replace these with real content before launch. Do not remove the marker convention when adding new placeholder sections — keep it consistent so Pete can find editable content easily.

### Pre-Launch Checklist

1. Replace all `[PLACEHOLDER]` text across `src/pages/` and `src/components/`
2. Update `site` in `astro.config.mjs` to the real production domain
3. Update sitemap URL in `public/robots.txt` to match
4. Replace `public/favicon.svg` with final favicon
5. Add real photo to About page (replace dashed placeholder `div`)
6. Update project entries in `src/pages/projects.astro` with real titles, descriptions, and `href` values
7. Connect `NewsletterForm` to a real email service

---

## SEO & Static Assets

### Per-Page Meta

Each page passes `title` and `description` to `BaseLayout`. Descriptions are written for search snippets — update them when page content changes.

### Sitemap

`@astrojs/sitemap` integration in `astro.config.mjs` requires the `site` field to be set. Generates:
- `dist/sitemap-index.xml`
- `dist/sitemap-0.xml`

### robots.txt

Located at `public/robots.txt`. Currently allows all bots and references `https://petemcpherson.com/sitemap-index.xml`. Update domain before deploy.

### Favicon

`public/favicon.svg` — simple black square with red "P". Referenced in `BaseLayout.astro`.

---

## Configuration Reference

### astro.config.mjs

```js
site: 'https://petemcpherson.com'  // REQUIRED for sitemap; update before deploy
integrations: [tailwind(), sitemap()]
output: 'static'                     // No SSR; Cloudflare Pages serves static files
```

### tailwind.config.mjs

Custom tokens:
- `colors.accent` → `#E10600`
- `fontFamily.heading` → Khand
- `fontFamily.body` → Switzer
- `maxWidth.content` → `56rem`

Content paths scan all files under `src/`.

---

## Development Guidelines

### Principles

1. **Minimal scope** — This is a small static site. Avoid adding frameworks, client JS, or dependencies unless clearly needed.
2. **Zero JS by default** — Astro ships no client JavaScript. Do not add `<script>` tags or islands unless a feature requires interactivity.
3. **Match existing patterns** — New pages should use `BaseLayout` + `Header` + `Footer` + import `globals.css`. New sections should follow the spacing and typography conventions.
4. **Accessibility** — Use semantic HTML, `aria-*` attributes, focus-visible styles (defined in globals.css), and screen-reader labels on form fields.
5. **Mobile responsive** — Test at mobile widths. Use `flex-col` → `sm:flex-row` patterns already established in NewsletterForm.

### Adding a New Page

1. Create `src/pages/{name}.astro`
2. Import `BaseLayout`, `Header`, `Footer`, `globals.css`
3. Pass unique `title` and `description` to `BaseLayout`
4. Add nav link to `Header.astro` `navLinks` array
5. Rebuild — Astro file-based routing handles the rest; sitemap updates automatically

### Adding a New Project

Edit the `projects` array in `src/pages/projects.astro`:

```ts
const projects = [
  {
    title: 'Project Name',
    description: 'Short description.',
    // href is passed to ProjectCard; add when ready
  },
];
```

Pass `href` to `ProjectCard` when a real URL exists.

### Changing the Accent Color

Edit `colors.accent` in `tailwind.config.mjs`. Also update `public/favicon.svg` if the red "P" should match.

---

## Deployment (Cloudflare Pages)

### Build Settings

| Setting | Value |
|---------|-------|
| Framework preset | Astro |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Node.js version | 18+ |

### Git-Based Deploy (Recommended)

Push to GitHub/GitLab/Bitbucket → connect repo in Cloudflare dashboard → auto-deploys on push.

### CLI Deploy (Alternative)

```bash
npm run build
npx wrangler pages deploy dist --project-name=pete-mcpherson-portfolio
```

No `wrangler.toml` is required for basic static hosting.

---

## Common Agent Tasks

| Task | Where to Edit |
|------|---------------|
| Update hero copy | `src/pages/index.astro` |
| Change about story | `src/pages/about.astro` |
| Add/remove projects | `src/pages/projects.astro` (projects array) |
| Newsletter form copy | `src/components/NewsletterForm.astro` or per-page props |
| Nav links | `src/components/Header.astro` (navLinks array) |
| Site-wide fonts/colors | `tailwind.config.mjs`, `src/styles/globals.css` |
| SEO titles/descriptions | Each page's `BaseLayout` props |
| Production domain | `astro.config.mjs` + `public/robots.txt` |
| Connect newsletter backend | `src/components/NewsletterForm.astro` (form action/fields) |

---

## What NOT to Do

- Do not add a backend, API routes, or database — this is a static site unless explicitly requested
- Do not remove `[PLACEHOLDER]` markers until real content replaces them
- Do not add heavy JS frameworks (React, Vue islands) without a clear need
- Do not commit `node_modules/`, `dist/`, or `.astro/` (already in `.gitignore`)
- Do not change the `site` URL in `astro.config.mjs` to a placeholder — keep the intended production domain or update both config and robots.txt together

---

## Build Verification

After changes, confirm the site builds cleanly:

```bash
npm run build
```

Expected output: 3 pages (`/`, `/about`, `/projects`), sitemap generated, no errors. Output in `dist/`.
