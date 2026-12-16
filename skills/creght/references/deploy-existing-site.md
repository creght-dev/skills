# Deploying an Existing Local Website to Creght

Use this guide when the user already has a website built locally (Vite + React,
Next.js, Create React App, or plain HTML/CSS/JS) and wants it live on Creght.
Creght is not static hosting for build output: it renders the site's React
source itself. So deploying means porting the **source** into a Creght site,
then pushing and publishing it. Never upload a `dist/`, `build/`, or `.next/`
folder.

## 1. Pre-flight: CLI, Auth, and a Separate Workspace

1. Check the CLI (`creght --version`). If missing, install it:

```bash
npm install -g creght-cli   # or: bun add -g creght-cli
```

2. Check auth (`creght whoami`). If not signed in, run `creght login` and wait
   for the user to finish signing in in their browser.
3. Create a project and record the `<project_id>/<site_id>` it prints:

```bash
creght project create --name="My Site"
```

4. Pull the fresh site into a **separate subdirectory** (e.g. `./creght-site`)
   so the user's original repo stays untouched, unless they explicitly ask to
   convert in place:

```bash
creght pull --site_id=<project_id>/<site_id> --dir=./creght-site
```

   Keep the original repo's notes, screenshots, and build output out of this
   workspace: every file in it is pushed as site source (see `references/cli.md`
   "Ignoring Local-Only Files").

## 2. Convert the Source Stack

Port source modules, not build output. Keep the route root the pulled skeleton
uses (`/pages` or `/page`) and the matching component root. Routes, SSR, and
imports follow `references/site-code.md`.

### Vite + React (+ Tailwind)

- Turn `src/App.tsx` into `/pages/Index.tsx`. If the app has several routes,
  give each its own page file (`/pages/About.tsx` -> `/about`); dynamic routes
  become `/pages/<section>/[slug].tsx` reading `context.params` in
  `getServerSideProps(context)`.
- Move reusable UI into `/components/` and rewrite `@/` aliases to relative
  imports (`../components/Hero`, `./utils`).
- Remove `react-router-dom` (`<BrowserRouter>`, `<Routes>`, `<Link to>`). Use
  native `<a href="/about">` (or `Link` from `talizen` on multilingual sites).
- Merge custom styles from `src/index.css` into root `/index.css` following
  Tailwind v4 conventions (`references/css.md`).
- Replace `import.meta.env.*` with constants; real secrets belong in Func env
  vars (`creght env set`), never in page code.

### Next.js (App Router or Pages Router)

- Map `app/page.tsx` or `pages/index.tsx` to `/pages/Index.tsx`, nested routes
  such as `app/pricing/page.tsx` to `/pages/Pricing.tsx`, and `[slug]` routes
  to `/pages/<section>/[slug].tsx` with `getServerSideProps(context)`.
- Replace `next/link` with `<a href>`, `next/image` with `<img>`, and
  `next/font` with a font `<link>` in `talizen.config.ts` `head` plus Tailwind
  font utilities.
- Remove `next/navigation`, `next/router`, `getStaticProps`, and
  `getStaticPaths`. There is no `layout.tsx`: site-wide `<html>` / `<body>`
  attributes go in `talizen.config.ts`, and a shared header/footer stays a
  component each page imports.
- Keep structured `export const metadata` (see `references/seo.md`).
- API routes (`app/api/*`, `pages/api/*`) become Func code under
  `backend/func/` — read `references/func.md` before writing any. Sign-in
  becomes `talizen/auth` (`references/auth.md`), not a Func.

### Plain HTML / CSS / JS

- Convert the `<body>` markup of `index.html` into JSX in `/pages/Index.tsx`
  (`class` -> `className`, self-close void tags, move DOM scripts into
  `useEffect`). Each extra HTML page becomes its own page file.
- Move `<title>` and `<meta name="description">` into `export const metadata`
  or `talizen.config.ts` `metadata`. Move font and stylesheet `<link>` tags
  into `talizen.config.ts` `head`.
- Put custom CSS rules in root `/index.css`.
- Only when the user wants a single self-contained HTML file kept as is (a
  deck, a poster), put it under `public/` instead; it is then outside routing
  and SEO (see `references/site-code.md` "Public Static Files").

## 3. Fix the Most Common Deployment Traps

1. **Local images and media (`public/`, `./assets/`)**: do not import local
   binaries. Upload each referenced image, video, or model and use the
   returned CDN URL:

```bash
creght upload --site_id=<project_id>/<site_id> --file=./public/hero.jpg --json
```

   Read `file_url` from the JSON output and use that absolute URL. Small
   files such as `favicon.ico` or an SVG logo may stay in `public/` if they
   fit `creght runtime limits` (`public_file_max_bytes`).

2. **Third-party packages**: run `creght runtime packages` first. `react`,
   `react-dom`, `talizen`, and many others (`three`, `gsap`, `motion`, …) are
   built in — import them with no config entry. Add only what the lookup lacks
   to `talizen.config.ts` `importMap.imports`:

```ts
export default {
  importMap: {
    imports: {
      "lucide-react": "https://esm.sh/lucide-react",
    },
  },
}
```

   A project-added package is not available during SSR. Statically importing
   it anywhere in a page drops that page to client-only rendering (no SSR, no
   SEO) while lint still passes. Load such packages only in the browser: put
   the code that uses them in its own module and `await import()` it inside
   `useEffect`. See `references/site-code.md` "SSR Availability".

3. **Browser-only code**: keep `window`, `document`, `navigator`,
   `localStorage`, `ResizeObserver`, and WebGL/Canvas setup out of module
   scope and render; run them in `useEffect` or event handlers.
4. **Forms**: a contact, inquiry, or signup form that posted to a third-party
   service or `mailto:` must become a Creght form (`references/forms.md`) so
   submissions land where the site owner manages them.
5. **Filenames and canvas files**: avoid file names that differ only by
   letter case, and never generate `*.canvas.tsx` files.

## 4. Push, Verify, and Publish

1. Check what will be uploaded, then push:

```bash
creght diff --dir=./creght-site
creght push --dir=./creght-site
```

   The `diff` create list must contain site files only.

2. Get the addresses with `creght url --site_id=<project_id>/<site_id>`. It
   prints three lines: `Preview` (e.g. `https://<site_id>.preview.creght.cn/`),
   `Live` (with the version it serves), and `Editor`. Check every converted
   route on the **Preview** URL (desktop and mobile). The preview serves the
   push immediately; a stale or broken page is a bug, not lag — re-open it with
   `?dev` and read `references/error-handling.md`.
3. **Hand the user the Preview URL to review**, copied from `creght url`. Before
   the first publish the Live URL still serves the empty starter version (or a
   404), so never give the Live URL as the address to check — the user will see
   a blank or missing page and think the deploy failed.
4. Publish only because the user asked to deploy or go live. A request to
   "deploy this site" that also asks to confirm first means: send the Preview
   URL, wait for the confirmation, then publish. If the user only asked to
   convert or preview, stop at the Preview URL and say production is unchanged.

```bash
creght publish --site_id=<project_id>/<site_id>
```

5. After publishing, open the Live URL once to confirm it now serves the new
   version, then return both addresses to the user, copied from `publish` /
   `creght url` output rather than assembled by hand:
   - **Live URL**, e.g. `https://<site_id>.site.creght.cn/`
   - **Editor URL**, the `Editor` line of `creght url`

   The free plan serves the site on that `*.site.creght.cn` address. Binding
   the user's own domain (`creght domain`, `references/cli.md` "Custom
   Domains") and removing the Creght badge need a paid plan; say so instead of
   promising a custom domain.

## 5. Optional Post-Deploy Upgrades

If the original site has hardcoded blog posts, product lists, or case studies,
offer to move them into `talizen/cms` (`references/cms.md`) so the user can
edit content in the editor after launch. If it had a fake or third-party
backend, offer Func and JSON tables (`references/func.md`).
