# AM International Group — Corporate Website

The parent-company homepage for **AM International Group** (aminternationalgroup.com). It introduces the group, presents its eight business divisions and links each one to its own subdomain. It also covers the group's operations and team, and includes a partnership enquiry form.

## Technology

- Plain **HTML5**, **CSS3** and **vanilla JavaScript**: no frameworks, no build step, no package manager.
- Shared header and footer in `components/`, loaded into each page by `script.js` using `fetch`.
- Contact form powered by **Web3Forms** (client-side access key).
- Google Fonts: Cormorant Garamond (headings) and Jost (body text).

## Structure

```text
/
├── index.html            Homepage (all sections)
├── privacy.html          Placeholder until the Privacy Policy is written
├── terms.html            Placeholder until the Terms are written
├── style.css             All styles; brand colours and fonts are at the top
├── script.js             Header/footer loading, menu, scrolling, form
├── components/
│   ├── header.html       Navigation (edit once, updates every page)
│   └── footer.html       Footer (edit once, updates every page)
└── assets/
    ├── am-logo.webp      Full crown logo
    ├── am-logo-mark.webp Crown + "AM" mark (transparent) for header/footer
    └── images/           Division logos, section photography, social image
```

## Run it locally

The header and footer are loaded with `fetch`, and browsers block `fetch` for pages opened directly from disk (`file://`). Use any simple local web server from the project folder, for example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

(VS Code's "Live Server" extension works too.)

## Common edits

| To change… | Edit |
| --- | --- |
| Navigation links | `components/header.html` |
| Footer links, contact details, address | `components/footer.html` |
| Section text | `index.html` (each section is labelled with a comment) |
| Colours and fonts | Variables at the top of `style.css` |
| A division image | Replace the file in `assets/images/` with the same name (square WebP, ~600px) |
| Add a division | Copy one `<li class="division">` block in `index.html` |
| Add a team member | Copy one `<article class="member">` block in `index.html`; instructions for photos and LinkedIn are in the comment above the section |

## Still to do

- **Division websites:** every division card links to its own subdomain (for example `https://construction.aminternationalgroup.com`). Those sites still need to be built and given DNS records in Cloudflare.
- **Legal pages:** `privacy.html` and `terms.html` are placeholders until the real documents are written.
- **Registered office address:** add it to `components/footer.html` once it's confirmed.
- **Team:** add photos and LinkedIn URLs when they're available.
