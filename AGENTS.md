# AGENTS.md — AM International Group website

## What this is
A static, single-page corporate site for AM International Group, the parent company of eight independent divisions. The owner maintains it by hand, so **keep it plain HTML/CSS/vanilla JS**: no frameworks, bundlers, package.json or build step. The owner plans to host it on GitHub with Cloudflare DNS. It also deploys on Netlify, where `netlify.toml` publishes the project root unchanged.

## Architecture
- `index.html`: every homepage section: hero (`#home`), `#who-we-are`, `#what-we-do` (divisions), `#our-operations`, `#our-team`, `#contact`.
- `components/header.html` and `components/footer.html` are shared partials. Any element with `data-include="path"` is replaced by that file through `fetch` in `script.js` (`loadIncludes`). Header behaviour (sticky state, mobile menu, active link) starts **after** the includes load.
- `privacy.html` / `terms.html`: deliberate placeholders. They don't contain legal text; don't invent any.
- `style.css` is in numbered sections. Brand tokens are in `:root` (charcoal backgrounds, silver metallic accents, restrained burgundy). Fonts: Cormorant Garamond for display, Jost for body text.
- `script.js` is an IIFE with no dependencies: includes, header, mobile menu, smooth anchor scrolling (handles `/#id` and `#id`), active-section highlighting, `[data-reveal]` scroll reveals, Web3Forms submission.

## Conventions and non-obvious decisions
- Navigation links use root-relative `/#section` hrefs so they work from any page. The click handler in `script.js` smooth-scrolls when the link points at the current page.
- Division links **must** stay external subdomains (`https://<division>.aminternationalgroup.com`). They also appear in `components/footer.html`, so keep both lists in sync.
- The contact form posts JSON to `https://api.web3forms.com/submit`. The access key is a public client-side key. The JS copies the selected enquiry type into `enquiry_type` and rewrites `subject` to "New website enquiry: <type>" for a clearer email subject. Without JS, the form falls back to a normal POST.
- The contact email domain is `am-internationalgroup.com` (with a hyphen), exactly as the owner supplied it, while the website domain is `aminternationalgroup.com`.
- Don't add claims (offices, projects, licences, certifications, statistics, team biographies) that the owner hasn't supplied. Structured data in `index.html` contains only verified details.
- Images are pre-optimised WebP files committed in `assets/`. Use plain `<img>` with width/height and `loading="lazy"` below the fold. Don't use Netlify Image CDN URLs, because the site must also work on GitHub Pages and Cloudflare.
- Division artwork consists of the owner's crown logos. Hero, Who We Are and Operations photography was generated as restrained, desaturated editorial images; replace it with real photography when available.
- Respect `prefers-reduced-motion` (already handled in CSS).
