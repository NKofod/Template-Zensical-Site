# Template Zensical Site

A fully featured, multi-purpose static site template built with [Zensical](https://zensical.org) — the modern static site generator.

**[🌐 Live Site](https://nkofod.github.io/Template-Zensical-Site/)**

---

## Features

- 🎨 **Dark / Light Mode** — Toggle between themes with a single click
- 🔍 **Full-Text Search** — Built-in search across all content
- 📊 **Interactive Visualizations** — Working Plotly.js charts and Tabulator.js tables
- ✍️ **Blog** — Sample posts with metadata, tags, and dates
- 💻 **Code Highlighting** — Syntax highlighting with copy button for 100+ languages
- 🌐 **i18n Ready** — Internationalization support with English as default
- 📱 **Responsive Design** — Works on desktop, tablet, and mobile
- 🚀 **Automated Deployment** — GitHub Actions CI/CD to GitHub Pages
- 🔗 **Social Links** — GitHub, Twitter/X in the footer

## Quick Start

```bash
# Clone the repository
git clone https://github.com/NKofod/Template-Zensical-Site.git
cd Template-Zensical-Site

# Install dependencies
pip install -r requirements.txt

# Start the development server
zensical serve
```

Open [http://localhost:8000](http://localhost:8000) to view the site.

## Project Structure

```
├── .github/workflows/deploy.yml   # CI/CD workflow
├── docs/                           # Site content (Markdown)
│   ├── index.md                    # Home page
│   ├── customization.md            # Customization guide
│   ├── getting-started/            # Getting started section
│   ├── api-reference/              # API reference section
│   ├── visualizations/             # Interactive visualizations
│   ├── blog/                       # Blog posts
│   ├── about/                      # About page
│   └── assets/                     # Images, logos, favicon
├── zensical.toml                   # Site configuration
├── requirements.txt                # Python dependencies
├── SPECIFICATION.md                # Template specification
└── README.md                       # This file
```

## Deployment

Push to the `main` branch to automatically deploy via GitHub Actions:

```bash
git add .
git commit -m "Update site content"
git push origin main
```

The site will be built and deployed to GitHub Pages automatically.

## Customization

This template is designed to be easily customizable. See the [Customization Guide](https://nkofod.github.io/Template-Zensical-Site/customization/) for detailed instructions on:

- Changing the site name, description, and author
- Replacing the logo and favicon
- Changing the color scheme
- Adding new pages and blog posts
- Adding interactive visualizations
- Configuring multi-language support
- Updating social media links

## Tech Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| [Zensical](https://zensical.org) | 0.0.24 | Static site generator |
| [Plotly.js](https://plotly.com/javascript/) | 2.30.1 | Interactive charts |
| [Tabulator.js](https://tabulator.info/) | 6.4.0 | Interactive data tables |
| [GitHub Actions](https://github.com/features/actions) | — | CI/CD pipeline |
| [GitHub Pages](https://pages.github.com/) | — | Static site hosting |

## License

This template is available under the MIT License. Feel free to use it for any purpose.
