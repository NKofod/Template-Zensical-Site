---
title: Getting Started with Zensical
description: A step-by-step guide to setting up your first Zensical project.
date: 2026-03-05
author: Admin
tags:
  - tutorial
  - zensical
  - getting-started
---

# Getting Started with Zensical

**Published:** March 5, 2026 | **Author:** Admin | **Tags:** `tutorial`, `zensical`, `getting-started`

---

[Zensical](https://zensical.org) is a modern static site generator that makes it easy to create beautiful, fast documentation sites and blogs. In this post, we'll walk through setting up a new Zensical project from scratch.

## Prerequisites

Before we begin, make sure you have:

- [x] Python 3.10 or higher
- [x] pip (Python package manager)
- [x] Git (for version control)
- [ ] A text editor (VS Code, Sublime Text, etc.)

## Step 1: Install Zensical

```bash
pip install zensical==0.0.24
```

Verify the installation:

```bash
zensical --version
# Output: 0.0.24
```

## Step 2: Create a New Project

```bash
mkdir my-site
cd my-site
zensical new .
```

This creates a basic project structure with a `zensical.toml` configuration file and a `docs/` directory for your content.

## Step 3: Start the Development Server

```bash
zensical serve
```

Open your browser to `http://localhost:8000` and you should see your new site!

## Step 4: Customize Your Site

Open `zensical.toml` and update the basic settings:

```toml
[project]
site_name = "My Awesome Site"
site_description = "My personal documentation site"
site_author = "Your Name"
```

## Step 5: Add Content

Create new Markdown files in the `docs/` directory:

```bash
# Create a new page
echo "# My New Page" > docs/new-page.md
```

The development server automatically detects changes and rebuilds your site.

## Project Structure

Here's what a typical Zensical project looks like:

```
my-site/
├── docs/
│   ├── index.md          # Home page
│   ├── getting-started/  # Section
│   │   ├── index.md
│   │   └── guide.md
│   └── assets/           # Images, CSS, JS
├── zensical.toml          # Configuration
└── requirements.txt       # Dependencies
```

## Key Configuration Options

Here are some commonly used configuration options:

| Option | Description |
|--------|-------------|
| `site_name` | Your site's title |
| `site_url` | The deployed URL |
| `nav` | Navigation structure |
| `theme.palette` | Color scheme |
| `theme.features` | Feature toggles |

## Adding Navigation

Define your navigation in `zensical.toml`:

```toml
nav = [
  { "Home" = "index.md" },
  { "Guide" = [
    { "Introduction" = "guide/index.md" },
    { "Setup" = "guide/setup.md" },
  ]},
]
```

## Building for Production

When you're ready to deploy:

```bash
zensical build
```

This generates a static site in the `site/` directory that you can deploy anywhere.

## Conclusion

Zensical makes it straightforward to create professional-looking static sites. With its rich set of features — from syntax highlighting to search to dark mode — you can focus on your content while Zensical handles the presentation.

In the next post, we'll explore how to add [interactive visualizations](visualization-post.md) to your Zensical site using Plotly.js and Tabulator.js.

---

*Found this helpful? Check out the [official Zensical documentation](https://zensical.org/docs/) for more details.*
