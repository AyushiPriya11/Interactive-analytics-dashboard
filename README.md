# PulseMetrics — Interactive Analytics Dashboard

A responsive, accessible, and performance-optimized mini web application built with semantic HTML5, modern CSS (Grid, Flexbox, Custom Properties), and vanilla JavaScript. It dynamically fetches operational SaaS data from a static JSON file (`data/dashboard-data.json`) and renders KPI cards, interactive SVG/HTML charts, a sortable/filterable transactions table, and an accessible order-detail drawer.

## Project Structure

```text
interactive-analytics-dashboard/
├── index.html                 # Semantic HTML5 layout with ARIA landmarks
├── css/
│   └── styles.css             # Responsive Grid/Flexbox styles + Light/Dark themes
├── js/
│   └── app.js                 # Fetch API, filtering, sorting, SVG chart, drawer, CSV export
├── data/
│   └── dashboard-data.json    # Static JSON dataset (KPIs, monthly trends, transactions)
├── WIREFRAME.md               # Requirements & responsive wireframe diagrams
├── PROJECT_REPORT.md          # Detailed project report & testing documentation
└── README.md                  # Quick-start guide
```

## Running Locally

Because browsers restrict `fetch()` requests over the `file://` protocol due to CORS, serve the directory with any static HTTP server:

```bash
# Using Python
python -m http.server 8080

# Or using Node.js
npx serve .
```

Then open `http://localhost:8080` in your browser.
