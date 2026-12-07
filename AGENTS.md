# Agent Guide for `duccd9.github.io`

This repository powers [duccd9.github.io](https://duccd9.github.io/), the personal
homepage of Duc Dinh Chu. It is a single static page (`index.html` +
`stylesheet.css` + `images/`) adapted from
[Jon Barron's template](https://github.com/jonbarron/jonbarron.github.io) and
served by GitHub Pages from the `main` branch.

## Core Principles

1.  **Keep it simple and readable**: plain HTML, CSS, and minimal vanilla JS. No
    build bundlers, CSS frameworks, or inlined base64 blobs.
2.  **Single source of truth (`stylesheet.css`)**: `stylesheet.css` defines all
    `@font-face` rules (`Lato`, `font-display: block`), the shared CSS custom
    properties (`:root` colors & font stack), and antialiased font rendering.
3.  **Only real content**: every claim on the page must come from the owner:
    their CV, their published papers, or what they state directly. Never invent
    roles, numbers, or descriptions; mark missing information with an HTML
    comment `<!-- TODO: ... -->` instead.
4.  **Privacy**: `assets/` holds private source material (the original photo and
    the CV source, which contains a phone number). It is git-ignored: never
    commit it, and never put the phone number on the site.

## Page Structure (`index.html`)

Header (bio, links, round photo) → News → Experience → Publications →
Honors & Awards → footer.

*   **Experience** lists each company as an `.exp-company` block: the company
    name as a plain-text `h3`, then one `.exp-role` line per role (title
    left, dates right). The owner chose to show no project descriptions
    under the roles.
*   **News and Honors & Awards** are `.news` bullet lists whose items open with
    a bold date: `[Mon. YYYY]` in News, the year only in Honors & Awards.
*   **Company links**: in the bio, in News items about joining a company, and
    in Experience role lines, each company name links to its official site,
    parent included ("Green SM (Vingroup)" links both; VinSOC is written
    alone, without "(Vingroup)"): Green SM
    `https://www.greensm.com/`, VinSOC `https://vinsoc.ai/en`, Vingroup
    `https://vingroup.net/`, FPT Smart Cloud `https://fptsmartcloud.com/`,
    VinBigData `https://vinbigdata.com/`. Elsewhere (the company headings in
    Experience, awards, bullets) names stay plain text. Add a link only after
    checking it is the company's official site.
*   **Links open in a new tab** through the single `<base target="_blank">`
    in `<head>` (browsers treat it as `noopener`): don't add `target`/`rel` to
    individual links. An in-page anchor (`href="#..."`), if one is ever
    added, needs `target="_self"`.
*   **Publication rows** use `.paper` with a 160×160 thumbnail; the `.two`
    overlay image appears on hover (or on tap, via the script at the end of the
    page). Thumbnails are hand-written SVGs in `images/` built from the papers'
    own figures and numbers. SVGs loaded through `<img>` cannot use the page's
    web fonts, so they use `Helvetica, Arial, sans-serif`.
*   **Favicon**: `images/favicon.png` (180×180) is the owner's laptop icon
    (`assets/favicon.png`) on a white rounded tile, so it stays visible on
    dark tab bars; it serves as both `icon` and `apple-touch-icon`.
*   Update the "Last updated" date in the footer whenever the content changes.
    The "5 years of experience" figure in the bio and the meta descriptions
    (stated by the owner in Dec. 2026) goes stale over time: revisit it then too.

## Color Policy

*   `#000000` (`--text`): all primary content and metadata (prose, headings,
    roles, dates, authors, venues).
*   `#555555` (`--text-muted`): **chrome only**: `/` link separators and the
    footer.
*   `#1772d0` (`--accent`) / `#f09228` (`--accent-hover`): **clickable links
    only**.
*   `#ffffd0` (`--highlight-bg`): highlighted (award-winning) paper rows.
*   `#e4e4e0` (`--border`): hairlines, e.g. the ring around the round photo.
*   Homepage-only accent: award text `#d40000` / `#c64848`.

## Typography Policy

*   `32px` title (`h1`), `22px` section headings (`h2`), `18px` company names
    in Experience (`h3`), **`14px` body** with Lato's default `normal` (~1.20)
    line-height, and `13px` footer.
*   The Lato files served by Google Fonts cover Latin text but not Vietnamese
    tone marks (e.g. "ứ"). Keep page text in English without diacritics, or add
    a Vietnamese-capable font before using them.
