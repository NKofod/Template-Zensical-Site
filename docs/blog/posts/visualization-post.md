---
title: Building Interactive Visualizations
description: How to embed Plotly.js charts and Tabulator.js tables in Zensical.
date: 2026-03-09
author: Admin
tags:
  - tutorial
  - visualizations
  - plotly
  - tabulator
---

# Building Interactive Visualizations

**Published:** March 9, 2026 | **Author:** Admin | **Tags:** `tutorial`, `visualizations`, `plotly`, `tabulator`

---

One of the most powerful features of this template is its support for interactive visualizations. In this post, we'll show you how to embed [Plotly.js](https://plotly.com/javascript/) charts and [Tabulator.js](https://tabulator.info/) tables directly in your Markdown pages.

## Why Visualizations Matter

Static documentation is great, but sometimes you need to present data in a way that allows readers to explore it interactively. With Plotly.js and Tabulator.js, you can:

- Create **interactive charts** that users can zoom, pan, and hover over
- Build **sortable and filterable tables** for large datasets
- Add **editable tables** for data entry use cases
- Combine both for **comprehensive data analysis pages**

## Adding a Plotly.js Chart

Here's how to add a simple bar chart to any Markdown page:

### 1. Add a container `div`

```html
<div id="my-chart" style="width:100%; height:400px;"></div>
```

### 2. Load the Plotly.js library and create the chart

```html
<script src="https://cdn.plot.ly/plotly-2.30.1.min.js"></script>
<script>
  var data = [{
    x: ["Apples", "Oranges", "Bananas"],
    y: [10, 15, 7],
    type: "bar",
    marker: { color: "#4051b5" }
  }];

  Plotly.newPlot("my-chart", data, {
    title: "Fruit Sales"
  }, { responsive: true });
</script>
```

### Live Demo

Here's that chart rendered live:

<div id="demo-bar" style="width:100%; height:350px;"></div>

## Adding a Tabulator.js Table

Similarly, here's how to add an interactive table:

### 1. Add a container `div`

```html
<div id="my-table"></div>
```

### 2. Load Tabulator.js and create the table

```html
<link href="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/css/tabulator.min.css"
      rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/js/tabulator.min.js">
</script>
<script>
  new Tabulator("#my-table", {
    data: [
      { name: "Alice", score: 95 },
      { name: "Bob", score: 87 },
      { name: "Carol", score: 92 }
    ],
    columns: [
      { title: "Name", field: "name" },
      { title: "Score", field: "score", sorter: "number" }
    ]
  });
</script>
```

### Live Demo

<div id="demo-table"></div>

## Best Practices

!!! tip "Load libraries only where needed"
    Include the `<script>` tags only on pages that use visualizations, not globally. This keeps other pages fast.

!!! tip "Use IIFEs to avoid variable collisions"
    Wrap your chart code in an immediately-invoked function expression (IIFE) to avoid polluting the global scope:

    ```javascript
    (function() {
      // Your chart code here
    })();
    ```

!!! tip "Make charts responsive"
    Always pass `{ responsive: true }` as the config option to `Plotly.newPlot()` so charts resize with the browser window.

## More Examples

Check out the full visualization examples:

- [Plotly.js Examples](../../visualizations/plotly-examples.md) — Line charts, bar charts, scatter plots
- [Tabulator.js Examples](../../visualizations/tabulator-examples.md) — Sortable/filterable tables, editable tables
- [Data Analysis Showcase](../../visualizations/data-analysis.md) — Combined Plotly + Tabulator analysis

---

*Have you built interesting visualizations with this template? Share your work by [opening a discussion](https://github.com/NKofod/Template-Zensical-Site/discussions) on GitHub!*

<!-- Load libraries for demos on this page -->
<link href="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/css/tabulator.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/js/tabulator.min.js"></script>
<script src="https://cdn.plot.ly/plotly-2.30.1.min.js"></script>

<script>
// Demo bar chart
(function() {
  var data = [{
    x: ["Apples", "Oranges", "Bananas", "Grapes", "Strawberries"],
    y: [10, 15, 7, 12, 9],
    type: "bar",
    marker: {
      color: ["#4051b5", "#00bcd4", "#e91e63", "#ff9800", "#4caf50"]
    }
  }];

  Plotly.newPlot("demo-bar", data, {
    title: "Fruit Sales Example",
    xaxis: { title: "Fruit" },
    yaxis: { title: "Units Sold" },
    margin: { t: 50 }
  }, { responsive: true });
})();

// Demo table
(function() {
  new Tabulator("#demo-table", {
    data: [
      { name: "Alice Johnson", score: 95, grade: "A", subject: "Mathematics" },
      { name: "Bob Smith", score: 87, grade: "B+", subject: "Physics" },
      { name: "Carol Williams", score: 92, grade: "A-", subject: "Chemistry" },
      { name: "David Brown", score: 78, grade: "B", subject: "Biology" },
      { name: "Eva Martinez", score: 98, grade: "A+", subject: "Computer Science" }
    ],
    layout: "fitColumns",
    columns: [
      { title: "Name", field: "name", headerFilter: "input" },
      { title: "Subject", field: "subject" },
      { title: "Score", field: "score", sorter: "number" },
      { title: "Grade", field: "grade", hozAlign: "center" }
    ]
  });
})();
</script>
