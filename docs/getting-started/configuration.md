---
icon: lucide/settings
---

# Configuration

This guide explains the key configuration options in `zensical.toml` and how to customize them for your project.

## Configuration File

All site configuration lives in `zensical.toml` at the root of the project. The file uses [TOML](https://toml.io/) syntax.

## Core Settings

### Site Identity

```toml
[project]
site_name = "Template Zensical Site"
site_description = "A multi-purpose template for blogs, portfolios, and more."
site_author = "Your Name"
site_url = "https://yourusername.github.io/your-repo/"
copyright = "Copyright &copy; 2026 Your Name"
```

| Setting | Description |
|---------|-------------|
| `site_name` | Displayed in the header and browser tab |
| `site_description` | Used in HTML meta tags for SEO |
| `site_author` | Used in HTML meta tags |
| `site_url` | Canonical URL for the deployed site |
| `copyright` | Displayed in the footer (supports HTML) |

### Repository

```toml
repo_url = "https://github.com/NKofod/Template-Zensical-Site"
repo_name = "NKofod/Template-Zensical-Site"
```

This adds a repository link in the site header.

## Theme Configuration

### Language

```toml
[project.theme]
language = "en"
```

Zensical supports 60+ languages. Change `"en"` to your desired language code (e.g., `"de"`, `"fr"`, `"ja"`).

### Color Scheme

The template includes dark/light mode toggle:

```toml
[[project.theme.palette]]
scheme = "default"
primary = "indigo"
accent = "indigo"
toggle.icon = "lucide/sun"
toggle.name = "Switch to dark mode"

[[project.theme.palette]]
scheme = "slate"
primary = "indigo"
accent = "indigo"
toggle.icon = "lucide/moon"
toggle.name = "Switch to light mode"
```

Available color options include: `red`, `pink`, `purple`, `deep-purple`, `indigo`, `blue`, `light-blue`, `cyan`, `teal`, `green`, `light-green`, `lime`, `yellow`, `amber`, `orange`, `deep-orange`, `brown`, `grey`, `blue-grey`, and more.

### Features

```toml
features = [
    "navigation.instant",
    "navigation.sections",
    "navigation.top",
    "search.highlight",
    "content.code.copy",
    # ... and more
]
```

See the [Zensical documentation](https://zensical.org/docs/) for the full list of available features.

## Navigation

Navigation is defined in the `nav` array:

```toml
nav = [
  { "Home" = [
    { "Home" = "index.md" },
  ]},
  { "Getting Started" = [
    { "Getting Started" = "getting-started/index.md" },
    { "Installation" = "getting-started/installation.md" },
  ]},
]
```

Each entry maps a display title to a Markdown file path (relative to `docs/`).

## Social Links

Add social media links in the footer:

```toml
[[project.extra.social]]
icon = "fontawesome/brands/github"
link = "https://github.com/yourusername"

[[project.extra.social]]
icon = "fontawesome/brands/x-twitter"
link = "https://x.com/yourusername"
```

## Next Steps

After configuring your site, learn how to [deploy it](deployment.md).
