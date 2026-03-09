---
icon: lucide/wrench
---

# Customization Guide

This guide explains how to customize every aspect of the Template Zensical Site to make it your own.

## 1. Site Name, Description, and Author

Edit `zensical.toml` at the root of the project:

```toml
[project]
site_name = "Your Site Name"
site_description = "A brief description of your site"
site_author = "Your Name"
site_url = "https://yourusername.github.io/your-repo/"
copyright = "Copyright &copy; 2026 Your Name"
```

## 2. Logo and Favicon

### Replacing the Logo

The site uses an icon-based logo by default. To use a custom image:

1. Place your logo file in `docs/assets/` (recommended: SVG or PNG, 48×48px minimum)
2. Update `zensical.toml`:

```toml
[project.theme]
# Remove or comment out the icon-based logo:
# [project.theme.icon]
# logo = "lucide/book-open"

# Instead, set the logo path (relative to docs/):
logo = "assets/your-logo.svg"
```

### Replacing the Favicon

1. Place your favicon in `docs/assets/` (recommended: PNG, 32×32px)
2. Update `zensical.toml`:

```toml
[project.theme]
favicon = "assets/your-favicon.png"
```

**Recommended dimensions:**

| Asset | Format | Size |
|-------|--------|------|
| Logo | SVG or PNG | 48×48px or larger |
| Favicon | PNG | 32×32px |

## 3. Color Scheme

The template uses an indigo color scheme with dark/light mode support. To change colors:

```toml
[[project.theme.palette]]
scheme = "default"          # Light mode
primary = "blue"            # Primary color
accent = "blue"             # Accent color
toggle.icon = "lucide/sun"
toggle.name = "Switch to dark mode"

[[project.theme.palette]]
scheme = "slate"            # Dark mode
primary = "blue"
accent = "blue"
toggle.icon = "lucide/moon"
toggle.name = "Switch to light mode"
```

**Available colors:** `red`, `pink`, `purple`, `deep-purple`, `indigo`, `blue`, `light-blue`, `cyan`, `teal`, `green`, `light-green`, `lime`, `yellow`, `amber`, `orange`, `deep-orange`.

## 4. Adding New Pages

### Create the Markdown file

1. Create a new `.md` file in the `docs/` directory:

```bash
# Create a new page
echo "# My New Page\n\nContent goes here." > docs/my-page.md
```

### Update the navigation

Add the page to the `nav` array in `zensical.toml`:

```toml
nav = [
  { "Home" = [
    { "Home" = "index.md" },
  ]},
  { "My New Section" = [
    { "My New Section" = "my-section/index.md" },
    { "My New Page" = "my-section/my-page.md" },
  ]},
  # ... other sections
]
```

## 5. Adding New Blog Posts

### File naming convention

Blog posts go in `docs/blog/posts/` and should use descriptive kebab-case names:

```
docs/blog/posts/my-new-post.md
```

### Front matter template

Every blog post should include front matter:

```yaml
---
title: My New Blog Post
description: A brief description of the post.
date: 2026-03-15
author: Your Name
tags:
  - topic1
  - topic2
---

# My New Blog Post

**Published:** March 15, 2026 | **Author:** Your Name | **Tags:** `topic1`, `topic2`

---

Your content starts here...
```

### Listing in the blog index

Add a link to the new post in `docs/blog/index.md`:

```markdown
### [My New Blog Post](posts/my-new-post.md)
*March 15, 2026 — by Your Name*

A brief description of the post.

---
```

Also add it to the `nav` in `zensical.toml`:

```toml
{ "Blog" = [
  { "Blog" = "blog/index.md" },
  { "My New Post" = "blog/posts/my-new-post.md" },
  # ... other posts
]},
```

## 6. Adding New Visualizations

### Plotly.js Chart

1. Add a container `<div>` with a unique ID
2. Include the Plotly.js script tag (only on pages that need it)
3. Add the chart initialization code

```markdown
<div id="my-chart" style="width:100%; height:400px;"></div>

<script src="https://cdn.plot.ly/plotly-2.30.1.min.js"></script>
<script>
(function() {
  var data = [{
    x: ["A", "B", "C"],
    y: [10, 20, 15],
    type: "bar"
  }];
  Plotly.newPlot("my-chart", data, {
    title: "My Chart"
  }, { responsive: true });
})();
</script>
```

### Tabulator.js Table

```markdown
<div id="my-table"></div>

<link href="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/css/tabulator.min.css"
      rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/js/tabulator.min.js">
</script>
<script>
(function() {
  new Tabulator("#my-table", {
    data: [
      { name: "Item 1", value: 100 },
      { name: "Item 2", value: 200 }
    ],
    columns: [
      { title: "Name", field: "name" },
      { title: "Value", field: "value" }
    ]
  });
})();
</script>
```

!!! tip "Performance tip"
    Only load Plotly.js (~3.5MB) and Tabulator.js (~200KB) on pages that actually use them. Do not add them to `extra_javascript` in `zensical.toml`.

## 7. Multi-Language Support

Zensical supports 60+ languages. To change the site language:

```toml
[project.theme]
language = "de"   # German
# language = "fr"   # French
# language = "ja"   # Japanese
# language = "es"   # Spanish
```

This translates built-in labels (search, navigation, footer text, etc.) to the specified language.

For full multi-language documentation sites with language selectors, refer to the [Zensical documentation on language setup](https://zensical.org/docs/setup/language/).

## 8. Social Media Links

Social links appear in the site footer. Edit `zensical.toml`:

```toml
[[project.extra.social]]
icon = "fontawesome/brands/github"
link = "https://github.com/yourusername"

[[project.extra.social]]
icon = "fontawesome/brands/x-twitter"
link = "https://x.com/yourusername"

[[project.extra.social]]
icon = "fontawesome/brands/linkedin"
link = "https://linkedin.com/in/yourusername"

[[project.extra.social]]
icon = "fontawesome/brands/mastodon"
link = "https://mastodon.social/@yourusername"
```

Available social icons include any from the [Font Awesome Brands](https://fontawesome.com/icons?d=gallery&s=brands) set.
