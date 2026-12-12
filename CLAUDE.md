# Henkel Electric Website

## Project overview
- Marketing site for Henkel Electric, Inc., a family-run electrical contractor in Lake County, IL
  (established 1975, incorporated 1979).
- Audience: homeowners and facilities managers, prospective clients
- Pages: About Us (home), Residential, Commercial, Contact Us.

## Tech stack & commands
- Plain HTML, CSS and vanilla JavaScript. No framework, no build step, no package manager.
- Fonts: Barlow and Barlow Condensed, self-hosted in `assets/fonts/` (see Assets).
- Hosted on Vercel (henkelelectric.vercel.app), deployed from `main` on GitHub
  (ThomasAHirsch/HenkelElectricWebsite). The `gh-pages` branch is an old copy.
- Don't add frameworks, libraries or npm dependencies without approval.

## Repo structure
```
index.html            About Us (home page)
residential.html      Residential services
commercial.html       Commercial services
contact.html          Contact Us form + info card
assets/
  css/styles.css      All site styles (one file)
  js/contact.js       Contact form handler (sends through Web3Forms; see below)
  js/nav.js           Mobile menu toggle
  fonts/              Self-hosted Barlow + Barlow Condensed (.woff2) and their LICENSE.txt
  images/             logo.svg, ABC member badge, site photos (*-web.jpg)
design/
  Henkel Electric Website Design.html   Exported design mockup (reference only)
CLAUDE.md, README.md
```

### Pages
- Each page is a complete, standalone HTML file. There's no build step or templating.
- The header (`.site-header`), footer (`.site-footer`) and CTA band are copied into all four
  pages. Change one, change all four, and keep them identical.
- Each page has its own inline SVG icon sprite (`<svg class="sprite">` with `<symbol id="i-…">`)
  holding only the icons that page uses. Icons are referenced with `<use href="#i-bolt">` etc.
  To use a new icon on a page, add its `<symbol>` to that page's sprite.
- Every page loads `assets/js/nav.js` (mobile menu toggle); contact.html also loads `assets/js/contact.js`.

### CSS (`assets/css/styles.css`)
- Design tokens are CSS variables in `:root` (navy, amber, red, text and surface colors, font
  stacks). Use the variables; don't hard-code hex values.
- The file is organized in labeled sections: Icons, Type, Buttons, Placeholders, Header,
  Home (hero, trust bar, about, services, split, service area, reviews), Shared (CTA band, footer),
  Residential, Project galleries, Commercial, Contact, Reduced motion.
  Put new rules in the matching section.
- Responsive: the "Responsive" section (before Reduced motion) holds two media queries.
  Below 1100px the header collapses to logo + call + menu button; below 760px every section
  stacks into the phone layout. Add mobile overrides for a component there.

### Assets
- Fonts are self-hosted via `@font-face` in styles.css. Don't add a Google Fonts link.
  Keep `assets/fonts/LICENSE.txt` with the font files.
- `assets/images/logo.svg` is the official logo and the favicon. Don't edit or redraw it.
- `ABCMemberBadge-white.png` has transparent margins that `.abc-badge` trims with negative
  margins. Keep that rule if the badge is resized.
- Photos: commit web-sized copies named `*-web.jpg` (1600px wide for landscape, 1000–1200px
  for portrait, roughly 150–400 KB). Full-size originals (`.jpeg`) stay out of git
  (see .gitignore) and are kept outside the repo.
- Gallery photos use `<img class="tile__img">` inside `.tile`, cropped with `object-fit: cover`.
  To show more of a photo, change the grid row height, not the image.

### Placeholders
- Content that still needs real material is marked with the `.ph-tag` class and bracketed
  text like [Reviewer name]. Keep using that pattern for new placeholders.
- Exception: the owner chose to remove the gallery caption placeholders on Residential and
  Commercial. Add captions there only when real titles and towns are provided.
- The contact form sends through Web3Forms (`contact.js`, `fetch` to api.web3forms.com),
  which emails henkelelectric@sbcglobal.net. It needs `WEB3FORMS_ACCESS_KEY` set in contact.js.

### design/
- `design/Henkel Electric Website Design.html` is a large (~2 MB) self-contained export of the
  mockups. Use it as the visual reference. Don't edit it or copy code from it into the site.
  
## Business facts (source of truth; don't change without the owner's OK)
- Phone: 847-838-3870 (always a tel: link)
- Email: henkelelectric@sbcglobal.net
- Address: 717 Charles Dr, Antioch, IL 60002
- Service area: Lake, Cook, McHenry and DuPage Counties, Illinois
- Motto: "No job or project is too big or too small."
- Credentials: Licensed · Insured · Bonded; ABC Member
- Google Place ID: ChIJEzAxLSCBD4gRhKKWK-dv_lE (used in the review links on index.html)
- Service lists: residential in residential.html (`.res-list`), commercial in commercial.html
  (`.com-list`), specialized services in index.html (`.svc-grid`)

## Content rules
- Never invent services, certifications, guarantees, awards, hours, prices,
  24/7/emergency service, or customer reviews.
- Anything we don't have yet stays a clearly labeled placeholder, like [Reviewer name].
- Voice: friendly, plain-spoken, local family business. Not corporate.
- Say "50+ years," not a fixed count that goes out of date.

## Design system
- Colors: navy #0A1A3F, amber #F5A623, red #D62B35, off-white #F3F5F9, white
- Red is only for action buttons (Get a Quote, Submit Request, Call Now).
- Amber text only on dark backgrounds. On light backgrounds, use an amber highlighter bar
  behind navy text, because amber text on white fails contrast.
- Type: Barlow Condensed 700–800 uppercase for headings; Barlow for body text.
- Logo: assets/images/logo.svg. Don't recolor or redraw it.
- Motifs: lightning bolt and orbit ring. Use them sparingly.
- Shared components: header, footer, CTA band, buttons, cards, section headers.
  Reuse these; don't create one-off versions.

## Mobile & accessibility
- Design for phones first. The tap-to-call button stays visible in the mobile header.
- Touch targets at least 44px; text contrast at least 4.5:1; real <button>/<a>/<label> elements.
- Visible amber focus ring on form inputs.

## Placeholders still open
- Google rating/reviews (index.html): currently typed in by hand. Plan on hold: a Vercel
  function (`api/reviews.js`) calling Places API (New) Place Details with the key in a Vercel
  env var `GOOGLE_PLACES_API_KEY`, plus `assets/js/reviews.js` to fill in the existing cards.
- Live Google Map (index.html Service Area and contact.html mini-map): still the hand-drawn
  SVG maps. On hold until there's a Maps Embed API key.
- Project gallery captions (titles and towns).
- Official ABC badge.

## Working agreements for Claude
- Ask before adding dependencies or changing business facts.
- There's no lint or build step. Before saying a change is done, check it in a browser at
  desktop and phone widths (headless Edge screenshots work; lazy-loaded images can come out
  blank in them, so confirm image loading separately).
- Keep diffs small; don't reformat files you didn't otherwise change.