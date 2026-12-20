# www.texttile.blog

Follow [WORKFLOW.md](WORKFLOW.md) in this repository.

Static product site for Texttile (read `texttile-blog/texttile/AGENTS.md`
before making product claims).

## What the page promises

- **One design system with the app:** Everything under `assets/` is copied
  verbatim from the app; never restyle it here. Page-only styles go in
  `front.css` and its six tokens in `theme-front.css`.
- **No build step or server:** Pages work directly from disk without a
  webserver; Tailwind runs from the browser build in `<head>`. Hosting section
  uses `mailto:klaus@texttile.blog`.
- **Zero browser storage:** PostHog runs on `persistence: 'memory'` (no cookie,
  no localStorage, no consent banner; counts visits, not people).

## Hit every surface

- **All three pages:** Style changes apply to `index.html`, `privacy.html` and
  `imprint.html`. Judge phone first, desktop second.
- **Analytics and privacy:** Tracked links use `data-track="<name>"`; keep
  `privacy.html` in sync in the same commit.
- **Terminology:** Use **entry**, **admin area**, **reader**, **admin**,
  **tile**, **gallery**.
- **Animations:** Only the gallery mockup animates, stopping for
  `prefers-reduced-motion`.
