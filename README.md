<div align="center">

# 🎨 TemplateHub

**Browse 500 website templates, then make one your own.**

![HTML 5](https://img.shields.io/badge/HTML-5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-C99500?style=flat&logo=javascript&logoColor=white)
![Templates 500](https://img.shields.io/badge/Templates-500-238636?style=flat)

</div>

---

TemplateHub is a gallery of standalone HTML, CSS, and JavaScript templates across 25 categories. Use it to explore layouts, practice front-end development, or start a customized website without a framework build step.

![TemplateHub gallery with search and category navigation](docs/screenshots/overview.png)

*Local capture of the repository's 500-template gallery on December 6, 2026. The hosted preview may be an older version.*

## Find a starting point

- Business: company profiles, landing pages, portfolios, and technology services.
- Commerce: ecommerce, restaurants, real estate, automotive, and beauty.
- Communities: education, nonprofit, events, sports, and government.
- Interfaces: admin dashboards, blogs, utility pages, and more.

See the [complete category and template catalog](CATALOG.md). Each template folder includes its own README and customization notes.

## Run locally

```bash
git clone https://github.com/joshuasetiawann/template-website.git
cd template-website
```

Open the root `index.html` in your browser, or use Python 3 to serve the directory:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Visit **http://127.0.0.1:8000**. Search the gallery, choose a category, and open a template. No npm installation is required for the root gallery.

## Customize a template

1. Copy the chosen folder from `templates/<category>/<template>/`.
2. Read its README for page-specific behavior.
3. Edit `index.html` for content, `style.css` for styling, and `script.js` for interactions.
4. Replace sample images, text, links, and metadata.
5. Check the page at desktop and phone widths before publishing.

## What these templates provide

These are front-end templates. A cart, login screen, dashboard, or contact form in a template does not by itself provide payment processing, authentication, persistent storage, or email delivery. Connect and validate a backend when your project needs those services.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html`, `style.css`, `script.js` | Searchable gallery |
| [templates/](templates/) | Category folders and individual templates |
| [CATALOG.md](CATALOG.md) | Full catalog and extended customization reference |

The 500-template count refers to template entry pages in this repository. Check each template's documentation and included asset terms before reuse.
