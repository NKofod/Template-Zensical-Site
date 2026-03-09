# Specification: Template Zensical Site

> **Target Repository:** `NKofod/Template-Zensical-Site`
> **Date:** 2026-03-09
> **Agent:** GitHub Copilot Coding Agent (Claude Opus 4.6)

---

## 1. Project Overview

Build a **fully fleshed-out template GitHub Pages site** using **Zensical** (the modern static site generator by the creators of Material for MkDocs). The site must serve as a reusable starting point for:

- Personal Blogs
- Portfolios
- Project Showcases (programming projects, visualization & data analysis projects)
- Knowledge Bases

The final deliverable is a complete, working Zensical site deployed to GitHub Pages via the `gh-pages` branch, with CI/CD automation, rich placeholder content, and interactive JavaScript visualizations (Plotly.js & Tabulator.js).

---

## 2. Repository & Deployment

| Setting               | Value                                                              |
| --------------------- | ------------------------------------------------------------------ |
| Repository            | `NKofod/Template-Zensical-Site`                                    |
| Default branch        | `main`                                                             |
| GitHub Pages branch   | `gh-pages`                                                         |
| Site URL              | `https://nkofod.github.io/Template-Zensical-Site/`                 |
| Custom domain         | None                                                               |
| Existing files        | Only this `SPECIFICATION.md` — preserve it, do not delete or modify|

---

## 3. Zensical Version & Dependencies

| Dependency                  | Version / Pin                                                     |
| --------------------------- | ----------------------------------------------------------------- |
| **Zensical**                | `zensical==0.0.24` (latest as of 2026-03-09, pinned)             |
| **Python**                  | Use latest available in GitHub Actions (no specific constraint)   |
| **Plotly.js**               | v2.30.1 via CDN (`https://cdn.plot.ly/plotly-2.30.1.min.js`)     |
| **Tabulator.js**            | v6.4.0 via jsDelivr CDN (JS + CSS)                               |
| **Dependency file**         | `requirements.txt` at repo root                                  |
| **Plugins/Extensions**      | Use Zensical's recommended/default set (see Section 8)           |

### `requirements.txt`

```
zensical==0.0.24
```

---

## 4. Site Identity & Theme

| Setting            | Value                                                                 |
| ------------------ | --------------------------------------------------------------------- |
| **Site name**      | `Template Zensical Site`                                              |
| **Site purpose**   | Multi-purpose template (blog, portfolio, project showcase, knowledge base) |
| **Color scheme**   | Use Zensical defaults — must be **easily configurable** via `zensical.toml` |
| **Dark/Light mode**| **Required** — include a dark/light mode toggle                       |
| **Logo**           | Use a placeholder image/SVG. Include clear instructions in a `docs/customization.md` file on how to replace the logo and favicon |
| **Favicon**        | Use a placeholder. Include replacement instructions alongside logo    |

---

## 5. Content & Navigation Structure

### 5.1 Pages / Sections

The site must include the following top-level sections in a **multi-level sidebar** navigation:

```
Home
├── index.md (landing page with overview of the template)
Getting Started
├── getting-started/index.md (how to use this template)
├── getting-started/installation.md
├── getting-started/configuration.md
├── getting-started/deployment.md
API Reference
├── api-reference/index.md
├── api-reference/endpoints.md
├── api-reference/authentication.md
├── api-reference/examples.md
Visualizations
├── visualizations/index.md
├── visualizations/plotly-examples.md     ← Interactive Plotly.js demos
├── visualizations/tabulator-examples.md  ← Interactive Tabulator.js demos
├── visualizations/data-analysis.md       ← Sample data analysis showcase
Blog
├── blog/index.md
├── blog/posts/welcome-post.md            ← Sample: "Welcome to the Template"
├── blog/posts/getting-started-post.md    ← Sample: "Getting Started with Zensical"
├── blog/posts/visualization-post.md      ← Sample: "Building Interactive Visualizations"
About
├── about/index.md
```

### 5.2 Placeholder Content Requirements

The agent **must generate** meaningful, realistic placeholder content for:

1. **Home page** — Overview of the template, feature highlights, quick-start links
2. **Visualization pages** — **Specific, working examples** of:
   - **Plotly.js**: At least 3 different chart types (e.g., line chart, bar chart, scatter plot, 3D surface, etc.) with embedded sample data and full JavaScript rendering
   - **Tabulator.js**: At least 2 interactive tables (e.g., sortable/filterable data table, editable table) with embedded sample data and full JavaScript rendering
3. **Blog posts** — At least 3 sample posts with front matter (title, date, tags, author), realistic prose, and proper formatting
4. **All other pages** — Meaningful placeholder text describing the section's purpose and how to customize it

---

## 6. Features Required

| Feature                        | Required | Notes                                                        |
| ------------------------------ | -------- | ------------------------------------------------------------ |
| Full-text search               | ✅ Yes   | Use Zensical's built-in search functionality                 |
| Blog / News section            | ✅ Yes   | With dated posts, tags, and author metadata                  |
| Multi-language support (i18n)  | ✅ Yes   | Configure the framework for i18n; English as default         |
| Code syntax highlighting       | ✅ Yes   | Use Zensical's built-in code highlighting with a good theme  |
| Social media links             | ✅ Yes   | GitHub, Twitter/X placeholders in footer/header              |
| Dark / Light mode toggle       | ✅ Yes   | User-facing toggle in the site header                        |
| Multi-level sidebar navigation | ✅ Yes   | Nested sections as described in Section 5                    |

---

## 7. JavaScript Integration (Plotly.js & Tabulator.js)

### 7.1 Loading Strategy

Include Plotly.js and Tabulator.js via CDN in a custom theme override or extra HTML head/body configuration:

```html
<!-- Plotly.js -->
<script src="https://cdn.plot.ly/plotly-2.30.1.min.js"></script>

<!-- Tabulator.js -->
<link href="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/css/tabulator.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/js/tabulator.min.js"></script>
```

> **Important:** These should only be loaded on pages that need them (visualization pages), not globally on every page, to keep load times fast. Use Zensical's mechanism for per-page extra scripts, or conditionally load them.

### 7.2 Plotly.js Examples (Minimum Required)

Each example must be a **fully working, self-contained** visualization embedded in the Markdown page:

1. **Line Chart** — Time series data (e.g., monthly revenue or temperature)
2. **Bar Chart** — Categorical comparison (e.g., programming language popularity)
3. **Scatter Plot** — Correlation data (e.g., height vs. weight)
4. *(Optional bonus)* 3D Surface Plot or Heatmap

### 7.3 Tabulator.js Examples (Minimum Required)

Each example must be a **fully working, self-contained** interactive table:

1. **Sortable & Filterable Table** — Dataset with at least 5 columns and 15+ rows, with column sorting and header filters enabled
2. **Editable Table** — Table with inline-editable cells demonstrating Tabulator's editing capabilities

---

## 8. Plugins & Extensions

Use Zensical's **recommended default plugin/extension set**. At minimum, ensure the following are configured:

- **Search** plugin (built-in)
- **Blog** plugin (if available as built-in) or equivalent blog setup
- **Table of Contents** with permalink anchors
- **Admonitions** (callout boxes: note, warning, tip, etc.)
- **Code highlighting** (with line numbers, copy button if available)
- **Tables** (Markdown tables support)
- **Task lists** (checkbox lists)

> **Critical Instruction:** The agent **must consult the official Zensical documentation at [zensical.org/docs](https://zensical.org/docs)** for the correct version (0.0.24) to verify the exact configuration syntax, available plugins, and extension names before writing `zensical.toml`. Do not guess or assume MkDocs syntax carries over 1:1.

---

## 9. GitHub Actions CI/CD Workflow

Create `.github/workflows/deploy.yml` that:

1. **Triggers on:** Push to `main` branch
2. **Sets up Python** and installs dependencies from `requirements.txt`
3. **Builds the site** using `zensical build`
4. **Deploys to `gh-pages` branch** using the GitHub Pages deployment actions
5. **Uses proper permissions:** `contents: read`, `pages: write`, `id-token: write`
6. **Includes concurrency control** to prevent race conditions

### Workflow Skeleton

```yaml
name: Deploy Zensical Site to GitHub Pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.x'
      - run: pip install -r requirements.txt
      - run: zensical build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: site/  # Verify this is Zensical's default output directory

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

> **Note:** The agent should verify the correct output directory (`site/` or other) from Zensical documentation.

---

## 10. Customization Documentation

Create a `docs/customization.md` page (linked in the sidebar) that documents:

1. **How to change the site name, description, and author** in `zensical.toml`
2. **How to replace the logo and favicon** (file paths, recommended dimensions)
3. **How to change the color scheme** (theme palette configuration)
4. **How to add new pages** and update the navigation
5. **How to add new blog posts** (file naming convention, front matter template)
6. **How to add new visualizations** (embedding Plotly/Tabulator in Markdown)
7. **How to configure multi-language support**
8. **How to update social media links**

---

## 11. File Structure (Expected)

```
NKofod/Template-Zensical-Site/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── docs/
│   ├── index.md
│   ├── customization.md
│   ├── getting-started/
│   │   ├── index.md
│   │   ├── installation.md
│   │   ├── configuration.md
│   │   └── deployment.md
│   ├── api-reference/
│   │   ├── index.md
│   │   ├── endpoints.md
│   │   ├── authentication.md
│   │   └── examples.md
│   ├── visualizations/
│   │   ├── index.md
│   │   ├── plotly-examples.md
│   │   ├── tabulator-examples.md
│   │   └── data-analysis.md
│   ├── blog/
│   │   ├── index.md
│   │   └── posts/
│   │       ├── welcome-post.md
│   │       ├── getting-started-post.md
│   │       └── visualization-post.md
│   ├── about/
│   │   └── index.md
│   └── assets/
│       ├── logo-placeholder.svg (or .png)
│       ├── favicon-placeholder.png
│       └── js/
│           └── (any custom JS if needed)
├── overrides/
│   └── (theme overrides for extra JS/CSS if needed)
├── zensical.toml
├── requirements.txt
├── SPECIFICATION.md (preserve �� do not modify)
└── README.md
```

---

## 12. Quality Assurance & Testing Requirements

> ⚠️ **CRITICAL — The agent MUST complete ALL of the following before marking the PR as ready for review:**

### 12.1 Build Verification

- [ ] Run `zensical build` — **must complete with zero errors**
- [ ] Verify all pages are generated in the output directory
- [ ] Verify no broken internal links

### 12.2 Serve Verification

- [ ] Run `zensical serve` — **must start with zero errors**
- [ ] Verify the site loads correctly at `localhost:8000` (or equivalent)

### 12.3 Content Verification

- [ ] All 6 top-level sections render correctly
- [ ] All Plotly.js visualizations render (charts are interactive)
- [ ] All Tabulator.js tables render (tables are interactive, sortable, filterable)
- [ ] Blog posts display with correct dates, tags, and formatting
- [ ] Search functionality works
- [ ] Dark/Light mode toggle works
- [ ] Multi-level sidebar navigation works
- [ ] Code blocks have syntax highlighting

### 12.4 CI/CD Verification

- [ ] GitHub Actions workflow YAML is valid
- [ ] Workflow would successfully build and deploy (validate syntax and structure)

---

## 13. Documentation Consultation Requirement

> ⚠️ **CRITICAL — The agent MUST consult official documentation before implementing:**

1. **Zensical docs** at [https://zensical.org/docs/](https://zensical.org/docs/) — for all configuration, plugin, and extension decisions
2. **Plotly.js docs** at [https://plotly.com/javascript/](https://plotly.com/javascript/) — for chart implementation
3. **Tabulator.js docs** at [https://tabulator.info/docs/6.4/](https://tabulator.info/docs/6.4/) — for table implementation
4. **GitHub Actions docs** — for deployment workflow best practices

The agent must use the documentation for the **correct versions** specified in this document. Do not assume syntax from other tools (e.g., MkDocs) works identically in Zensical.

---

## 14. README.md

Create a `README.md` at the repo root with:

1. Project title and description
2. Live site link (`https://nkofod.github.io/Template-Zensical-Site/`)
3. Features list
4. Quick start instructions (clone, install, serve locally)
5. How to deploy (push to `main` triggers auto-deploy)
6. How to customize (link to the customization docs page)
7. Tech stack (Zensical, Plotly.js, Tabulator.js, GitHub Pages)
8. License placeholder

---

## 15. Summary of Critical Requirements

1. **Pin Zensical to `0.0.24`** in `requirements.txt`
2. **Dark/Light mode toggle** must be present and functional
3. **Plotly.js** (v2.30.1) and **Tabulator.js** (v6.4.0) must have **specific working examples**, not just placeholders
4. **GitHub Actions** workflow must auto-deploy to `gh-pages` on push to `main`
5. **Consult official docs** for every plugin/extension before implementing
6. **Test thoroughly** — build and serve must complete with **zero errors** before PR is ready
7. **Preserve `SPECIFICATION.md`** — do not delete or modify it
8. **Multi-level sidebar** navigation with all sections from Section 5
9. **Full-text search, blog, i18n support, syntax highlighting, social links** all configured
10. **Customization docs page** with clear instructions for template users
