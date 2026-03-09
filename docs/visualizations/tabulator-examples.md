---
icon: lucide/table
---

# Tabulator.js Examples

Interactive table examples built with [Tabulator.js](https://tabulator.info/) v6.4.0. These tables support sorting, filtering, and inline editing.

---

## Sortable & Filterable Table

Click any column header to sort. Type in the filter fields below the headers to filter data.

<div id="sortable-table"></div>

---

## Editable Table

Click on any cell to edit its value. Changes are reflected immediately.

<div id="editable-table"></div>

---

## How It Works

Each table is rendered by embedding a `<div>` container and a `<script>` block in the Markdown file. Tabulator.js (CSS + JS) is loaded via CDN only on this page.

```html
<div id="my-table"></div>

<link href="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/css/tabulator.min.css"
      rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/js/tabulator.min.js">
</script>
<script>
  var table = new Tabulator("#my-table", {
    data: [{ id: 1, name: "Alice", age: 30 }],
    columns: [
      { title: "Name", field: "name" },
      { title: "Age", field: "age" }
    ]
  });
</script>
```

See the [Customization Guide](../customization.md) for more details on adding your own tables.

<!-- Load Tabulator.js CDN -->
<link href="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/css/tabulator.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/tabulator-tables@6.4.0/dist/js/tabulator.min.js"></script>

<script>
// =========================================================================
// Sortable & Filterable Table — Employee Directory
// =========================================================================
(function() {
  var employeeData = [
    { id: 1, name: "Alice Johnson", department: "Engineering", role: "Senior Developer", salary: 125000, location: "San Francisco", startDate: "2020-03-15", rating: 4.8 },
    { id: 2, name: "Bob Smith", department: "Marketing", role: "Marketing Manager", salary: 95000, location: "New York", startDate: "2019-07-22", rating: 4.2 },
    { id: 3, name: "Carol Williams", department: "Engineering", role: "Tech Lead", salary: 145000, location: "San Francisco", startDate: "2018-01-10", rating: 4.9 },
    { id: 4, name: "David Brown", department: "Sales", role: "Sales Representative", salary: 72000, location: "Chicago", startDate: "2021-05-03", rating: 3.8 },
    { id: 5, name: "Eva Martinez", department: "Design", role: "UX Designer", salary: 105000, location: "Austin", startDate: "2020-11-18", rating: 4.5 },
    { id: 6, name: "Frank Lee", department: "Engineering", role: "Junior Developer", salary: 85000, location: "Remote", startDate: "2022-09-01", rating: 4.0 },
    { id: 7, name: "Grace Kim", department: "HR", role: "HR Manager", salary: 98000, location: "New York", startDate: "2019-02-14", rating: 4.6 },
    { id: 8, name: "Henry Chen", department: "Engineering", role: "DevOps Engineer", salary: 130000, location: "San Francisco", startDate: "2020-06-30", rating: 4.7 },
    { id: 9, name: "Ivy Patel", department: "Marketing", role: "Content Strategist", salary: 82000, location: "Austin", startDate: "2021-08-12", rating: 4.1 },
    { id: 10, name: "Jack Wilson", department: "Sales", role: "Account Executive", salary: 88000, location: "Chicago", startDate: "2022-01-20", rating: 3.9 },
    { id: 11, name: "Karen Davis", department: "Engineering", role: "Senior Developer", salary: 128000, location: "Remote", startDate: "2019-04-05", rating: 4.8 },
    { id: 12, name: "Leo Garcia", department: "Design", role: "UI Designer", salary: 98000, location: "Austin", startDate: "2021-03-22", rating: 4.3 },
    { id: 13, name: "Mia Thompson", department: "Sales", role: "Sales Manager", salary: 110000, location: "New York", startDate: "2018-09-15", rating: 4.4 },
    { id: 14, name: "Nathan Robinson", department: "Engineering", role: "Full Stack Developer", salary: 118000, location: "San Francisco", startDate: "2020-12-01", rating: 4.6 },
    { id: 15, name: "Olivia Clark", department: "HR", role: "Recruiter", salary: 75000, location: "Remote", startDate: "2022-06-10", rating: 4.0 },
    { id: 16, name: "Peter Wright", department: "Engineering", role: "QA Engineer", salary: 95000, location: "Chicago", startDate: "2021-01-15", rating: 4.2 },
    { id: 17, name: "Quinn Adams", department: "Marketing", role: "SEO Specialist", salary: 78000, location: "Remote", startDate: "2022-04-18", rating: 3.7 },
    { id: 18, name: "Rachel Scott", department: "Design", role: "Design Lead", salary: 120000, location: "New York", startDate: "2019-10-28", rating: 4.7 }
  ];

  new Tabulator("#sortable-table", {
    data: employeeData,
    layout: "fitColumns",
    pagination: true,
    paginationSize: 10,
    columns: [
      { title: "ID", field: "id", width: 60, headerFilter: false },
      { title: "Name", field: "name", headerFilter: "input" },
      { title: "Department", field: "department", headerFilter: "list", headerFilterParams: { valuesLookup: true } },
      { title: "Role", field: "role", headerFilter: "input" },
      { title: "Salary ($)", field: "salary", formatter: "money", formatterParams: { thousand: ",", symbol: "$" }, headerFilter: "number", headerFilterFunc: ">=" },
      { title: "Location", field: "location", headerFilter: "list", headerFilterParams: { valuesLookup: true } },
      { title: "Start Date", field: "startDate", sorter: "date" },
      { title: "Rating", field: "rating", formatter: "star", formatterParams: { stars: 5 }, hozAlign: "center" }
    ]
  });
})();

// =========================================================================
// Editable Table — Project Tracker
// =========================================================================
(function() {
  var projectData = [
    { id: 1, project: "Website Redesign", owner: "Alice", status: "In Progress", priority: "High", progress: 65, dueDate: "2026-04-15", budget: 25000 },
    { id: 2, project: "Mobile App v2", owner: "Bob", status: "Planning", priority: "Critical", progress: 10, dueDate: "2026-06-30", budget: 80000 },
    { id: 3, project: "API Migration", owner: "Carol", status: "In Progress", priority: "High", progress: 45, dueDate: "2026-05-01", budget: 35000 },
    { id: 4, project: "Documentation Update", owner: "David", status: "Complete", priority: "Medium", progress: 100, dueDate: "2026-03-01", budget: 5000 },
    { id: 5, project: "Security Audit", owner: "Eva", status: "In Progress", priority: "Critical", progress: 80, dueDate: "2026-03-20", budget: 15000 },
    { id: 6, project: "Data Pipeline", owner: "Frank", status: "Planning", priority: "Medium", progress: 5, dueDate: "2026-07-15", budget: 45000 },
    { id: 7, project: "CI/CD Improvement", owner: "Grace", status: "In Progress", priority: "Low", progress: 30, dueDate: "2026-05-30", budget: 10000 },
    { id: 8, project: "User Analytics", owner: "Henry", status: "Planning", priority: "High", progress: 15, dueDate: "2026-08-01", budget: 20000 }
  ];

  new Tabulator("#editable-table", {
    data: projectData,
    layout: "fitColumns",
    columns: [
      { title: "ID", field: "id", width: 60 },
      { title: "Project", field: "project", editor: "input" },
      { title: "Owner", field: "owner", editor: "input" },
      { title: "Status", field: "status", editor: "list", editorParams: {
        values: ["Planning", "In Progress", "Complete", "On Hold"]
      }},
      { title: "Priority", field: "priority", editor: "list", editorParams: {
        values: ["Low", "Medium", "High", "Critical"]
      }},
      { title: "Progress (%)", field: "progress", editor: "number", editorParams: { min: 0, max: 100 }, formatter: "progress", formatterParams: { min: 0, max: 100 } },
      { title: "Due Date", field: "dueDate", editor: "input" },
      { title: "Budget ($)", field: "budget", editor: "number", formatter: "money", formatterParams: { thousand: ",", symbol: "$" } }
    ]
  });
})();
</script>
