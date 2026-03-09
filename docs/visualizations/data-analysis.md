---
icon: lucide/database
---

# Data Analysis Showcase

This page demonstrates how Plotly.js and Tabulator.js can work together for a data analysis use case. The example below shows a sales dataset analyzed with both interactive charts and tables.

---

## Sales Data Table

Explore the raw sales data below. Click column headers to sort, and use the filters to narrow down results.

<div id="sales-table"></div>

---

## Sales by Region — Bar Chart

<div id="region-chart" style="width:100%; height:400px;"></div>

---

## Monthly Sales Trend — Line Chart

<div id="trend-chart" style="width:100%; height:400px;"></div>

---

## Product Category Distribution — Scatter Plot

<div id="category-scatter" style="width:100%; height:400px;"></div>

<!-- Load Plotly.js and Tabulator.js CDN -->
<link href="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/css/tabulator.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/js/tabulator.min.js"></script>
<script src="https://cdn.plot.ly/plotly-2.30.1.min.js"></script>

<script>
// =========================================================================
// Sample sales data
// =========================================================================
var salesData = [
  { id: 1, date: "2025-01-15", product: "Widget A", category: "Hardware", region: "North", units: 120, revenue: 3600, cost: 2400 },
  { id: 2, date: "2025-01-22", product: "Widget B", category: "Hardware", region: "South", units: 85, revenue: 4250, cost: 2550 },
  { id: 3, date: "2025-02-03", product: "Service X", category: "Services", region: "East", units: 40, revenue: 8000, cost: 3200 },
  { id: 4, date: "2025-02-14", product: "Widget A", category: "Hardware", region: "West", units: 150, revenue: 4500, cost: 3000 },
  { id: 5, date: "2025-02-28", product: "Software Y", category: "Software", region: "North", units: 200, revenue: 10000, cost: 2000 },
  { id: 6, date: "2025-03-10", product: "Widget C", category: "Hardware", region: "South", units: 95, revenue: 5700, cost: 3420 },
  { id: 7, date: "2025-03-18", product: "Service X", category: "Services", region: "East", units: 55, revenue: 11000, cost: 4400 },
  { id: 8, date: "2025-04-05", product: "Software Y", category: "Software", region: "West", units: 180, revenue: 9000, cost: 1800 },
  { id: 9, date: "2025-04-20", product: "Widget B", category: "Hardware", region: "North", units: 110, revenue: 5500, cost: 3300 },
  { id: 10, date: "2025-05-02", product: "Service Z", category: "Services", region: "South", units: 30, revenue: 9000, cost: 4500 },
  { id: 11, date: "2025-05-15", product: "Widget A", category: "Hardware", region: "East", units: 140, revenue: 4200, cost: 2800 },
  { id: 12, date: "2025-06-01", product: "Software Y", category: "Software", region: "North", units: 220, revenue: 11000, cost: 2200 },
  { id: 13, date: "2025-06-18", product: "Widget C", category: "Hardware", region: "West", units: 75, revenue: 4500, cost: 2700 },
  { id: 14, date: "2025-07-03", product: "Service X", category: "Services", region: "South", units: 45, revenue: 9000, cost: 3600 },
  { id: 15, date: "2025-07-22", product: "Widget B", category: "Hardware", region: "East", units: 130, revenue: 6500, cost: 3900 },
  { id: 16, date: "2025-08-10", product: "Software Z", category: "Software", region: "West", units: 160, revenue: 12800, cost: 3200 },
  { id: 17, date: "2025-08-25", product: "Widget A", category: "Hardware", region: "North", units: 100, revenue: 3000, cost: 2000 },
  { id: 18, date: "2025-09-08", product: "Service Z", category: "Services", region: "East", units: 35, revenue: 10500, cost: 5250 },
  { id: 19, date: "2025-09-20", product: "Widget C", category: "Hardware", region: "South", units: 88, revenue: 5280, cost: 3168 },
  { id: 20, date: "2025-10-05", product: "Software Y", category: "Software", region: "North", units: 250, revenue: 12500, cost: 2500 }
];

// =========================================================================
// Sales Data Table
// =========================================================================
(function() {
  new Tabulator("#sales-table", {
    data: salesData,
    layout: "fitColumns",
    pagination: true,
    paginationSize: 10,
    columns: [
      { title: "ID", field: "id", width: 50 },
      { title: "Date", field: "date", sorter: "date", headerFilter: "input" },
      { title: "Product", field: "product", headerFilter: "input" },
      { title: "Category", field: "category", headerFilter: "list", headerFilterParams: { valuesLookup: true } },
      { title: "Region", field: "region", headerFilter: "list", headerFilterParams: { valuesLookup: true } },
      { title: "Units", field: "units", sorter: "number" },
      { title: "Revenue ($)", field: "revenue", formatter: "money", formatterParams: { thousand: ",", symbol: "$" } },
      { title: "Cost ($)", field: "cost", formatter: "money", formatterParams: { thousand: ",", symbol: "$" } }
    ]
  });
})();

// =========================================================================
// Sales by Region — Bar Chart
// =========================================================================
(function() {
  var regionTotals = {};
  salesData.forEach(function(row) {
    if (!regionTotals[row.region]) {
      regionTotals[row.region] = { revenue: 0, cost: 0 };
    }
    regionTotals[row.region].revenue += row.revenue;
    regionTotals[row.region].cost += row.cost;
  });

  var regions = Object.keys(regionTotals);
  var revenues = regions.map(function(r) { return regionTotals[r].revenue; });
  var costs = regions.map(function(r) { return regionTotals[r].cost; });

  Plotly.newPlot("region-chart", [
    { x: regions, y: revenues, name: "Revenue", type: "bar", marker: { color: "#4051b5" } },
    { x: regions, y: costs, name: "Cost", type: "bar", marker: { color: "#e91e63" } }
  ], {
    title: "Total Revenue vs. Cost by Region",
    barmode: "group",
    xaxis: { title: "Region" },
    yaxis: { title: "Amount ($)" },
    margin: { t: 50 }
  }, { responsive: true });
})();

// =========================================================================
// Monthly Sales Trend — Line Chart
// =========================================================================
(function() {
  var monthlyRevenue = {};
  salesData.forEach(function(row) {
    var month = row.date.substring(0, 7);
    if (!monthlyRevenue[month]) monthlyRevenue[month] = 0;
    monthlyRevenue[month] += row.revenue;
  });

  var months = Object.keys(monthlyRevenue).sort();
  var values = months.map(function(m) { return monthlyRevenue[m]; });

  Plotly.newPlot("trend-chart", [{
    x: months,
    y: values,
    type: "scatter",
    mode: "lines+markers",
    line: { color: "#4051b5", width: 3 },
    marker: { size: 8 },
    fill: "tozeroy",
    fillcolor: "rgba(64, 81, 181, 0.1)"
  }], {
    title: "Monthly Revenue Trend",
    xaxis: { title: "Month" },
    yaxis: { title: "Revenue ($)" },
    margin: { t: 50 }
  }, { responsive: true });
})();

// =========================================================================
// Product Category Distribution — Scatter Plot
// =========================================================================
(function() {
  var categories = ["Hardware", "Software", "Services"];
  var colors = { "Hardware": "#4051b5", "Software": "#00bcd4", "Services": "#e91e63" };

  var traces = categories.map(function(cat) {
    var items = salesData.filter(function(d) { return d.category === cat; });
    return {
      x: items.map(function(d) { return d.units; }),
      y: items.map(function(d) { return d.revenue; }),
      text: items.map(function(d) { return d.product; }),
      mode: "markers",
      type: "scatter",
      name: cat,
      marker: {
        color: colors[cat],
        size: items.map(function(d) { return Math.sqrt(d.revenue) / 2; }),
        opacity: 0.7
      }
    };
  });

  Plotly.newPlot("category-scatter", traces, {
    title: "Units Sold vs. Revenue by Category",
    xaxis: { title: "Units Sold" },
    yaxis: { title: "Revenue ($)" },
    hovermode: "closest",
    margin: { t: 50 }
  }, { responsive: true });
})();
</script>
