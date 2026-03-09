---
icon: lucide/book-open
---

# Getting Started

Welcome to the **Getting Started** guide! This section will help you set up, configure, and deploy your own Zensical site using this template.

## Overview

Setting up your site involves three main steps:

1. **[Installation](installation.md)** — Clone the template and install dependencies
2. **[Configuration](configuration.md)** — Customize the site settings in `zensical.toml`
3. **[Deployment](deployment.md)** — Deploy to GitHub Pages or another hosting provider

## Prerequisites

Before you begin, make sure you have:

- [x] **Python 3.10+** installed on your system
- [x] **Git** for version control
- [x] A **GitHub account** (for GitHub Pages deployment)
- [ ] Basic familiarity with Markdown

## Quick Start

If you want to get up and running immediately:

```bash
# Clone the repository
git clone https://github.com/NKofod/Template-Zensical-Site.git
cd Template-Zensical-Site

# Install dependencies
pip install -r requirements.txt

# Start the development server
zensical serve
```

Your site will be available at `http://localhost:8000`.

!!! note "New to static site generators?"
    Don't worry! Each page in this section walks you through the process step by step. Start with [Installation](installation.md) and work your way through.
