---
icon: lucide/line-chart
---

# Plotly.js Examples

Interactive chart examples built with [Plotly.js](https://plotly.com/javascript/) v2.30.1. Each chart below is fully interactive — hover over data points, zoom, pan, and use the toolbar.

---

## Line Chart — Monthly Revenue

A time series showing monthly revenue over two years.

<div id="line-chart" style="width:100%; height:450px;"></div>

---

## Bar Chart — Programming Language Popularity

A comparison of programming language popularity based on developer surveys.

<div id="bar-chart" style="width:100%; height:450px;"></div>

---

## Scatter Plot — Height vs. Weight

A scatter plot showing the correlation between height and weight measurements.

<div id="scatter-chart" style="width:100%; height:450px;"></div>

---

## How It Works

Each chart is rendered by embedding a `<div>` container and a `<script>` block in the Markdown file. Plotly.js is loaded via CDN only on this page, not globally.

```html
<div id="my-chart" style="width:100%; height:450px;"></div>

<script src="https://cdn.plot.ly/plotly-2.30.1.min.js"></script>
<script>
  var data = [{ x: [1, 2, 3], y: [4, 5, 6], type: "scatter" }];
  Plotly.newPlot("my-chart", data);
</script>
```

See the [Customization Guide](../customization.md) for more details on adding your own visualizations.

<!-- Load Plotly.js CDN -->
<script src="https://cdn.plot.ly/plotly-2.30.1.min.js"></script>

<script>
// =========================================================================
// Line Chart — Monthly Revenue
// =========================================================================
(function() {
  var months = [
    "Jan 2024", "Feb 2024", "Mar 2024", "Apr 2024", "May 2024", "Jun 2024",
    "Jul 2024", "Aug 2024", "Sep 2024", "Oct 2024", "Nov 2024", "Dec 2024",
    "Jan 2025", "Feb 2025", "Mar 2025", "Apr 2025", "May 2025", "Jun 2025",
    "Jul 2025", "Aug 2025", "Sep 2025", "Oct 2025", "Nov 2025", "Dec 2025"
  ];

  var revenue = [
    12400, 13800, 15200, 14600, 16800, 18200,
    17500, 19100, 21000, 20400, 22800, 25600,
    24200, 26800, 28400, 27100, 30500, 32800,
    31200, 34600, 36200, 35800, 38400, 42000
  ];

  var expenses = [
    9800, 10200, 11400, 11000, 12200, 13100,
    12800, 13600, 14800, 14200, 15600, 16800,
    16200, 17400, 18600, 18000, 19800, 21200,
    20600, 22000, 23400, 22800, 24600, 26200
  ];

  var trace1 = {
    x: months,
    y: revenue,
    type: "scatter",
    mode: "lines+markers",
    name: "Revenue ($)",
    line: { color: "#4051b5", width: 2 },
    marker: { size: 6 }
  };

  var trace2 = {
    x: months,
    y: expenses,
    type: "scatter",
    mode: "lines+markers",
    name: "Expenses ($)",
    line: { color: "#e91e63", width: 2, dash: "dash" },
    marker: { size: 6 }
  };

  var layout = {
    title: "Monthly Revenue vs. Expenses (2024–2025)",
    xaxis: { title: "Month", tickangle: -45 },
    yaxis: { title: "Amount ($)" },
    legend: { x: 0, y: 1.15, orientation: "h" },
    margin: { t: 60, b: 100 },
    hovermode: "x unified"
  };

  Plotly.newPlot("line-chart", [trace1, trace2], layout, { responsive: true });
})();

// =========================================================================
// Bar Chart — Programming Language Popularity
// =========================================================================
(function() {
  var languages = [
    "JavaScript", "Python", "TypeScript", "Java", "C#",
    "C++", "Go", "Rust", "PHP", "Swift"
  ];

  var popularity2024 = [65.6, 49.3, 38.5, 30.3, 27.1, 20.2, 14.3, 12.6, 18.2, 6.5];
  var popularity2025 = [63.8, 53.1, 42.8, 28.7, 26.5, 19.8, 16.1, 15.4, 16.0, 7.2];

  var trace1 = {
    x: languages,
    y: popularity2024,
    name: "2024 Survey",
    type: "bar",
    marker: { color: "#4051b5" }
  };

  var trace2 = {
    x: languages,
    y: popularity2025,
    name: "2025 Survey",
    type: "bar",
    marker: { color: "#00bcd4" }
  };

  var layout = {
    title: "Programming Language Popularity (%)",
    xaxis: { title: "Language" },
    yaxis: { title: "Usage (%)", range: [0, 80] },
    barmode: "group",
    legend: { x: 0.7, y: 1.0 },
    margin: { t: 60, b: 80 }
  };

  Plotly.newPlot("bar-chart", [trace1, trace2], layout, { responsive: true });
})();

// =========================================================================
// Scatter Plot — Height vs. Weight
// =========================================================================
(function() {
  // Sample data: height (cm) vs weight (kg)
  var maleHeight = [165, 170, 175, 180, 168, 172, 178, 183, 176, 169, 185, 174, 177, 182, 171, 179, 167, 181, 173, 186];
  var maleWeight = [68, 72, 78, 85, 70, 75, 82, 90, 80, 71, 92, 76, 81, 88, 73, 83, 69, 87, 74, 95];

  var femaleHeight = [155, 160, 165, 158, 162, 168, 157, 163, 170, 153, 166, 159, 164, 167, 156, 161, 169, 154, 171, 152];
  var femaleWeight = [52, 56, 62, 54, 58, 65, 53, 59, 68, 50, 63, 55, 60, 64, 51, 57, 66, 49, 70, 48];

  var trace1 = {
    x: maleHeight,
    y: maleWeight,
    mode: "markers",
    type: "scatter",
    name: "Male",
    marker: {
      color: "#4051b5",
      size: 10,
      opacity: 0.7
    }
  };

  var trace2 = {
    x: femaleHeight,
    y: femaleWeight,
    mode: "markers",
    type: "scatter",
    name: "Female",
    marker: {
      color: "#e91e63",
      size: 10,
      opacity: 0.7
    }
  };

  var layout = {
    title: "Height vs. Weight Correlation",
    xaxis: { title: "Height (cm)" },
    yaxis: { title: "Weight (kg)" },
    legend: { x: 0, y: 1 },
    margin: { t: 60 },
    hovermode: "closest"
  };

  Plotly.newPlot("scatter-chart", [trace1, trace2], layout, { responsive: true });
})();
</script>
