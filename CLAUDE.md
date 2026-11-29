# CLAUDE.md

Website and menu for **Olive & Valor — Mediterranean Grill**, a veteran-owned restaurant owned by John
at 5302 Aachen Dr, Colorado Springs, CO 80902.

## Workflow (owner's standing instruction)

After every change, ship it end-to-end **without asking for confirmation**:

1. Commit the change on the session's working branch.
2. Push the branch.
3. Open a pull request into `main`.
4. Wait for the Vercel preview deployment to report **Ready**, then merge the PR into `main`
   (squash merge). Merging to `main` deploys production on Vercel.

Then report what changed and link the merged PR. Exceptions: stop and ask first if the Vercel
build fails, the PR has a merge conflict that can't be resolved by merging `main` into the branch,
or the change would delete content or overwrite something the owner wrote.

## Project

- Plain static HTML/CSS/JS. No build step, no dependencies.
- `index.html` (home), `menu.html` (online menu), `menu-print.html` (2-page Letter print menu).
- `Olive-and-Valor-Menu.pdf` is generated from `menu-print.html` with Playwright
  (`page.pdf({ width: '8.5in', height: '11in', printBackground: true })`).
  **Regenerate it whenever `menu-print.html` or menu prices/items change.**
- Shared styles in `assets/styles.css`, small JS in `assets/main.js`, logo in `assets/logo.svg`.
- Photos live in `assets/img/` (Pexels, resized to ≤1400px, JPEG q≈78). Add a row to `CREDITS.md`
  for every new photo.
- `vercel.json` enables `cleanUrls` (`/menu` serves `menu.html`). Internal links keep `.html`
  so pages also work when opened from disk.

## Conventions

- **Footer credit** must stay on every page's footer:
  `Designed & developed by Joe Do · joedo0209@gmail.com` (email as a `mailto:` link).
- When a menu item or price changes, update it in **all three** places: `menu.html`,
  `menu-print.html` (then regenerate the PDF), and the featured dishes on `index.html` if listed.
- Brand colors are CSS variables in `assets/styles.css` (`--navy`, `--olive`, `--gold`,
  `--terracotta`, `--cream`). Use the variables; don't hard-code new colors.
- Check layout at desktop (1440px) and mobile (390px) widths with Playwright before
  shipping; there must be no horizontal scroll.
- Don't name a specific branch of military service for John until he confirms it
  (currently "Proud Veteran").

## Placeholders still to replace (see README.md)

Phone `(719) 555-0142`, emails/domain, hours, John's service details, the three **sample
testimonials** on the home page (must be real reviews before launch), program details, and
kitchen-confirmed prices/allergen tags.
