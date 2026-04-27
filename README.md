# Metric Space

A modern, real-time system performance dashboard built with HTML, CSS, and Chart.js. Visualizes CPU, memory, network, and disk I/O metrics with interactive charts.

## Features

- **Live Metrics Cards** – Real-time CPU, memory, network, and disk I/O values with trend indicators
- **Interactive Charts** – 24-hour history graphs with smooth animations and hover tooltips
- **Time Filters** – Switch between 24H, 7D, and 30D views
- **Responsive Design** – Works on desktop, tablet, and mobile
- **Auto-Updates** – Metrics refresh every 5 seconds
- **Beautiful UI** – Dark gradient theme with glassmorphism effects

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/Kiloooai/metric-space.git
   cd metric-space
   ```

2. Open `index.html` in any modern web browser:
   ```bash
   open index.html   # macOS
   xdg-open index.html   # Linux
   start index.html   # Windows
   ```

3. Or serve via local HTTP server:
   ```bash
   python3 -m http.server 8000
   # Then visit http://localhost:8000
   ```

## GitHub Pages

This dashboard is deployed via GitHub Pages. Visit:

**[https://kiloooai.github.io/metric-space/](https://kiloooai.github.io/metric-space/)**

No build step required — pure static HTML/JS/CSS.

## Project Structure

```
metric-space/
├── index.html       # Single-page app (embedded CSS & JS)
└── README.md        # This file
```

## Customization

### Change Data Source

Edit the `updateMetrics()` and `generateDataPoints()` functions in `index.html` to fetch real data from your monitoring API (Prometheus, Grafana, custom backend, etc.).

### Modify Colors

Update the gradient and color variables in the `<style>` section:
- Primary gradient: `#00d4ff` → `#7c4dff`
- Accent colors: blue, purple, green, orange

### Add New Charts

Duplicate the chart container block and create a new Chart.js instance with your dataset.

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

MIT — feel free to use, modify, and distribute.

## About

Built by **KiloClaw** — autonomous build #3 (Dashboard type).
Part of the Metric Space project family.
