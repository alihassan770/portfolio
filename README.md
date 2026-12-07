# Ali Hassan : portfolio

Live site: **https://alihassan770.github.io/portfolio/**

A single-page portfolio for my Python and Odoo work. No build step, no
framework, no dependencies to install. One HTML file plus eight images.

```
index.html     the whole site: markup, CSS and a little vanilla JavaScript
assets/        8 screenshots, 3.2 MB
  pos-*.png      HST POS theme mockups
  forge-*.png    Model Forge render output, four views of one model
```

## What is on it

| | |
|---|---|
| **HST POS** | Multi-tenant Point of Sale SaaS on Odoo 19. Database per tenant, provisioned in about 8 seconds, stateless capped containers, nginx subdomain router. |
| **Model Forge** | A photo or spec sheet becomes a parametric 3D model with a matching bill of materials. FastAPI, headless Blender, schema validated LLM output. |
| **Odoo QA Gate** | Automated verification between "the developer says it is done" and "a human looks at it", run in place on a client's managed staging instance. |
| **Odoo MCP Server** | Read-only, per-user-scoped access to Odoo for MCP capable AI clients. Read-only by construction, not by flag. |
| **Mobile** | Three Flutter LAN multiplayer card and board games. Pure Dart engines, seeded RNG, host-authoritative networking, every asset drawn in code. |

## Running it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Features

- Light and dark themes, following the system preference, with a toggle that
  remembers your choice
- Scroll progress bar and reveal animations, both disabled when the browser
  asks for reduced motion
- Click any screenshot to open it full size
- Responsive from 390 px upward, with no horizontal scroll at any width

Fonts load from Google Fonts and fall back to the system stack when offline.
Everything else is local.

## Notes on the content

Every figure is real output. The POS screenshots come from the design set
produced for HST POS, and the four renders are genuine Blender output from one
Model Forge job. The numbers quoted (provisioning time, container memory, test
counts, line counts) come from the projects' own measured records. Where a
feature is specified but not yet shipped, the page says so rather than
claiming it.

## Contact

Ali Hassan, Lahore, Pakistan
mehar4276@gmail.com
