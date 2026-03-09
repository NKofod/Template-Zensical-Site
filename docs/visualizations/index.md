---
icon: lucide/bar-chart-3
---

# Visualizations

This section showcases interactive visualizations built with **Plotly.js** and **Tabulator.js**, demonstrating how to embed rich, interactive content in your Zensical site.

## Libraries Used

| Library | Version | Purpose |
|---------|---------|---------|
| [Plotly.js](https://plotly.com/javascript/) | v2.30.1 | Interactive charts (line, bar, scatter, etc.) |
| [Tabulator.js](https://tabulator.info/) | v6.4.0 | Interactive data tables (sortable, filterable, editable) |

## Demos

### :lucide-line-chart: Charts with Plotly.js

Explore interactive chart examples including line charts, bar charts, and scatter plots.

[**View Plotly.js Examples →**](plotly-examples.md)

### :lucide-table: Tables with Tabulator.js

Explore interactive table examples including sortable/filterable tables and editable tables.

[**View Tabulator.js Examples →**](tabulator-examples.md)

### :lucide-database: Data Analysis Showcase

See a combined data analysis page that uses both Plotly.js and Tabulator.js together.

[**View Data Analysis Showcase →**](data-analysis.md)

## How to Add Your Own Visualizations

To add interactive visualizations to your own pages:

1. Include the library's CDN script in the markdown page using HTML `<script>` tags
2. Add a `<div>` container element with a unique `id`
3. Write the JavaScript to render the visualization

See the [Customization Guide](../customization.md) for detailed instructions.

!!! tip "Performance"
    The Plotly.js and Tabulator.js libraries are only loaded on pages that use them, keeping other pages fast.
