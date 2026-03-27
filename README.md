# D3.js Practical Programs – README

A collection of **12 beginner-friendly D3.js programs** covering your complete practical syllabus.

---

## 📁 File Structure

```
project/
├── 01-svg-shapes.html           ← Exp 1: Basic SVG shapes
├── 02-data-binding.html         ← Exp 2: Data binding
├── 03-static-bar-chart.html     ← Exp 3: Static bar chart
├── 04-animated-bar-chart.html   ← Exp 4: Animated transitions
├── 05-line-chart.html           ← Exp 5: Line chart (time series)
├── 06-pie-chart.html            ← Exp 6: Pie chart with labels
├── 07-scatter-plot.html         ← Exp 7: Scatter plot (2D data)
├── 08-tooltips.html             ← Exp 8: Tooltips on hover
├── 09-load-data.html            ← Exp 9: Load CSV/JSON data
├── 10-network-graph.html        ← Exp 10: Force-directed graph
├── 11-geojson-map.html          ← Exp 11: GeoJSON world map
├── 12-interactive-dashboard.html← Exp 12: Combined dashboard
├── data/
│   ├── sales.json               ← Sample JSON data (for Exp 9)
│   └── sales.csv                ← Sample CSV data (for Exp 9)
└── README.md                    ← This file
```

---

## 🛠️ D3.js Setup

**No installation needed!** All programs load D3.js v7 from a CDN:

```html
<script src="https://d3js.org/d3.v7.min.js"></script>
```

You just need a **web browser** (Chrome, Firefox, Edge, etc.).

---

## ▶️ How to Run

### Programs 1–8, 10–12 (No server needed)
Simply **double-click** the `.html` file to open it in your browser.

### Program 9 (Requires a local server)
Program 9 loads external files (CSV/JSON), so browsers block it when opened as a file. Use one of these:

**Option A – Python (easiest)**
```bash
# Open a terminal in the project folder and run:
python -m http.server 8000
# Then open http://localhost:8000/09-load-data.html
```

**Option B – VS Code Live Server**
1. Install the "Live Server" extension in VS Code
2. Right-click `09-load-data.html` → "Open with Live Server"

**Option C – Node.js**
```bash
npx -y serve .
# Then open http://localhost:3000/09-load-data.html
```

### Program 11 (Needs internet)
The GeoJSON map loads world data from GitHub. Make sure you have an **active internet connection**.

---

## 📋 Program Summary

| # | Experiment | Key D3 Concepts |
|---|-----------|-----------------|
| 1 | SVG Shapes | `append()`, `attr()`, `<rect>`, `<circle>`, `<line>`, `<ellipse>` |
| 2 | Data Binding | `selectAll()`, `.data()`, `.enter()`, `.append()` |
| 3 | Static Bar Chart | `scaleBand()`, `scaleLinear()`, `axisBottom()`, `axisLeft()` |
| 4 | Animated Bar Chart | `.transition()`, `.duration()`, `.ease()`, dynamic updates |
| 5 | Line Chart | `d3.line()`, `scalePoint()`, `.curve()`, `.datum()` |
| 6 | Pie Chart | `d3.pie()`, `d3.arc()`, `scaleOrdinal()`, legends |
| 7 | Scatter Plot | Two-axis linear scales, grid lines, point labels |
| 8 | Tooltips | Mouse events (`mouseover`, `mousemove`, `mouseout`), DOM tooltip |
| 9 | Load CSV/JSON | `d3.json()`, `d3.csv()`, `.then()`, error handling |
| 10 | Network Graph | `forceSimulation()`, `forceLink()`, `forceManyBody()`, drag |
| 11 | GeoJSON Map | `geoNaturalEarth1()`, `geoPath()`, projections, GeoJSON |
| 12 | Dashboard | Multiple charts, cross-chart interactivity, click events |

---

## 💡 Tips for Beginners

1. **Read the comments** – Every line has an explanation
2. **Use browser DevTools** – Press `F12` to see the console and inspect SVG elements
3. **Modify values** – Change numbers, colors, and data to see what happens
4. **D3.js docs** – https://d3js.org/ for reference
