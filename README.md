# Portfolio — sanju.runs-at.dev

Personal portfolio for **Lohith Sanju P** — full-stack developer, AI/data engineer, and AWS Student Builder Group Leader at VVIT Bengaluru.

**Live site:** https://sanju.runs-at.dev/

## What's on the page

| Section | Contents |
|---------|----------|
| **Home** | Name, typewriter role line, CTAs, portrait panel, live terminal block |
| **About** | Background, AWS SBG Leader callout, `profile.json` panel, stats, live GitHub strip |
| **Experience** | Timeline — AWS SBG Leader (AWS, volunteer, Nov 2026–present), Data Analytics Intern (Thiranex, Dec 2026–present), OSS Contributor (SWOC S7, Dec 2026–present), Full Stack Intern (Skyforger, Feb–Apr 2026) |
| **Skills** | Eight cards: frontend, app, backend, AI & data, MLOps, quantum, cloud & community, security & tools |
| **Projects** | 13 project cards (vault) with filters, case-study modal, metrics and live/code links |
| **Certifications** | 43 credentials in a vault (search + category chips + prev/next modal + verify links) |
| **Blog** | Three articles in an in-page reader modal |
| **Contact** | Contact form (FormSubmit) + Email, GitHub, LinkedIn, Credly, CTA band |
| **AI Assistant** | Floating chat widget (Gemini via Cloudflare Worker proxy) — answers questions about my work |

## Stack

Plain **HTML, CSS and vanilla JavaScript** — no framework, no bundler, no build step.

- **Palette** — `#050507` base, crimson accent, cyan accent. Tokens in `:root` in `site.css` (light/dark themes).
- **Type** — Inter + JetBrains Mono.
- **Canvas FX** — custom 2D particle/boids field (`#fx`), DPR-capped, paused when hidden, reduced-motion safe.
- **Reveals** — rAF-throttled scroll reveal with per-sibling stagger.
- **Telemetry HUD** — FPS, memory, ping, connection, IST clock.
- **PWA** — `manifest.webmanifest` + `sw.js` (network-first HTML, SWR assets, never caches cert PDFs / GitHub API / FormSubmit).
- **Analytics** — privacy-friendly GoatCounter (no cookies), configured in `index.html`.

## Files

| Path | Purpose |
|------|---------|
| `index.html` | Live site markup + JSON-LD + CSP |
| `site.css` | Styling (tokens, layout, components, responsive) |
| `site.js` | Canvas, UI behavior, vaults, modals, palette, chat widget |
| `assets/` | Profile images, resume, icons/logo |
| `certificates/` | Certificate PDFs/images served by the cert modal |
| `chat-worker.js` | Cloudflare Worker (Gemini proxy for the AI assistant) — deploy separately, key in Worker secret |
| `sw.js` | Service worker (bump `CACHE_NAME` when site.css/site.js change) |
| `sitemap.xml`, `robots.txt` | SEO |

## Local preview

```bash
python -m http.server 8000   # then open http://localhost:8000
```

## Deploy

GitHub Pages serves the `main` branch root. Push to `main` and the site rebuilds in ~15–30 seconds.

## Editing notes

- Colours/spacing are `:root` custom properties at the top of `site.css`.
- Any element with `.reveal` fades up on scroll automatically.
- Project filter counts derive from `data-tags` in `site.js`.
- To add a certificate: drop file into `certificates/` and add a `.cert` button whose `data-cert` is `title|category|issuer|year|file|verifyUrl(optional)`.
- Bump `CACHE_NAME` in `sw.js` whenever `site.css`/`site.js` change.
- `assets/resume.pdf` is generated — rebuild from `Documents/` rather than editing here.

## AI assistant (Option B)

The chat widget calls a Cloudflare Worker (`chat-worker.js`) that proxies Gemini.

1. Create a Worker and deploy `chat-worker.js`.
2. Set secret: `GEMINI_API_KEY` (never commit it).
3. Set `CHAT_API` in `site.js` to your Worker URL.
4. Add your Worker origin to the CSP `connect-src` in `index.html`.

## Contact form

FormSubmit endpoint is configured in `index.html` (`data-endpoint`). **First-time activation required:** submit the form once and click the activation email from FormSubmit.

## Analytics

GoatCounter is configured via the `data-goatcounter` script in `index.html`. Create a GoatCounter site and set the URL to your code.
