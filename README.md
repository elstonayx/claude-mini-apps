# Claude Mini Apps

A collection of interactive browser-based tools built with Claude Code.

## Apps

| App | Description |
|-----|-------------|
| [Singapore Condo ROI Calculator](./condo-roi-calculator/) | Calculate ROI for a Singapore condo purchase. Covers BSD, ABSD, SSD, mortgage, property tax, MCST fees, rental income, and S&P 500 comparison across multiple holding periods. |

## Structure

```
.
├── index.html               # Landing page listing all apps
└── condo-roi-calculator/
    └── index.html           # Singapore Condo ROI Calculator
```

Each app is a self-contained directory with a single `index.html` — no build step required.

## Deployment

The site is deployed via GitHub Pages. The landing page at `index.html` links to each app subdirectory.

## Adding a New App

1. Create a new directory (e.g., `my-new-app/`)
2. Add a self-contained `index.html` inside it
3. Add a card linking to it in the root `index.html`
