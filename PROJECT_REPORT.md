# Project Report: PulseMetrics Interactive Analytics Dashboard

## 1. Executive Summary
PulseMetrics is a responsive, accessible, and performance-optimized mini web application designed to synthesize core frontend engineering principles—semantic markup, responsive CSS architecture, dynamic client-side JavaScript, WCAG 2.1 Level AA accessibility, and zero-dependency performance optimization. The dashboard consumes structured SaaS operational data from a static JSON file (`data/dashboard-data.json`) and transforms it into an interactive workspace featuring real-time KPI summaries, custom SVG visualizations, multi-criteria filtering, sortable tabular data, an accessible detail drawer, theme persistence, and CSV export.

---

## 2. Requirements & Wireframe Design
Before writing production code, functional and non-functional requirements were documented in `WIREFRAME.md` alongside low-fidelity ASCII wireframes for desktop (`>= 1024px`) and mobile (`< 768px`) viewports.

### Core Architectural Decisions
- **Zero-Dependency Stack**: Rather than bundling heavy charting or UI frameworks, all charts, modals/drawers, and theme controls were implemented using native browser APIs, inline SVG, and vanilla ES6+ JavaScript. This eliminates third-party network latency and keeps the total payload lightweight.
- **Data-Driven Rendering**: All filter options (categories, regions, statuses), KPI totals, category breakdowns, and table rows are derived dynamically from `data/dashboard-data.json` via the `fetch()` API, ensuring the UI adapts automatically when dataset records change.

---

## 3. Features Implemented

### 3.1 Responsive Layout & Design System
- **CSS Custom Properties**: Centralized color tokens in `css/styles.css` power both Light and Dark themes (`[data-theme="dark"]`), with preference persisted in `localStorage` and initialized from `prefers-color-scheme`.
- **Fluid Grid & Flexbox**:
  - The filter bar adapts from a single-column stack on mobile, to a 2-column grid on tablets (`>= 640px`), to a 5-track horizontal toolbar on desktop (`>= 1024px`).
  - KPI cards reflow seamlessly across 1, 2, and 4 columns.
  - Charts stack vertically on mobile/tablet and arrange in a `1.45fr 1fr` asymmetric split on desktop.
  - The transactions table uses an overflow-scrollable container (`-webkit-overflow-scrolling: touch`) to preserve column readability on narrow screens without breaking page layout.

### 3.2 Interactive Visualizations & Controls
- **Monthly Performance SVG Chart**: Renders a scalable vector bar chart for July–December 2026 with a segmented control (`Revenue` vs. `Orders`) using `aria-pressed` state attributes. Hovering or keyboard-focusing any bar reveals a tooltip with exact figures.
- **Category Breakdown Panel**: Dynamically computes revenue totals and percentage shares per product category based on the currently filtered dataset, rendered with accessible `role="progressbar"` elements.
- **Multi-Faceted Filtering & Sorting**: Users can search across order IDs, customer names, emails, and plans, combine Category/Region/Status dropdown filters, and sort columns (`Order ID`, `Customer`, `Date`, `Amount`, `Status`) in ascending or descending order.
- **Slide-Over Order Detail Drawer**: Clicking **View** on any transaction opens a modal drawer displaying complete metadata (plan, seat count, email, region, amount, and status).
- **CSV Export**: Generates and downloads `pulsemetrics-transactions.csv` reflecting the active filtered view using `Blob` and `URL.createObjectURL`.

---

## 4. Accessibility Enhancements (WCAG 2.1 AA)
Accessibility was integrated throughout the markup and interaction model:
- **Skip Navigation & Landmarks**: Includes a `.skip-link` ("Skip to main content") and semantic `<header role="banner">`, `<main>`, `<section>`, `<aside role="dialog">`, and `<footer role="contentinfo">` landmarks.
- **Live Announcements**: An `aria-live="polite"` region (`#liveAnnouncer`) announces dataset load counts, filter result updates, sort direction changes, chart metric switches, and CSV exports to screen readers.
- **Accessible Tables & Charts**:
  - Table headers use `<th scope="col">` and dynamic `aria-sort="ascending|descending|none"` attributes.
  - SVG charts include `<title>`, `<desc>`, `role="img"`, and keyboard-focusable (`tabindex="0"`) bars with descriptive `aria-label` attributes.
- **Keyboard & Focus Management**: All interactive controls exhibit high-contrast `:focus-visible` outlines. Opening the detail drawer moves focus to the close button, supports `Escape` to dismiss, and restores focus to the triggering row button upon closing.
- **Motion & Contrast**: Respects `prefers-reduced-motion: reduce` by disabling transitions and pairs color-coded status pills with explicit text labels so status is never conveyed by color alone.

---

## 5. Performance Optimizations
- **Non-Blocking Script Loading**: `js/app.js` is loaded with `defer` so HTML parsing and initial paint are never blocked.
- **System Font Stack**: Uses native system UI fonts, eliminating external font requests and preventing Flash of Unstyled Text (FOUT) or Cumulative Layout Shift (CLS).
- **Debounced Search**: Search input events are debounced (`150ms`) to prevent redundant re-renders during rapid typing.
- **Batched DOM Updates**: Table rows, dropdown options, and category bars are assembled in memory using `DocumentFragment` before a single DOM insertion, minimizing layout thrashing.
- **CSS Containment**: Cards apply `contain: layout style` to isolate rendering scopes.

---

## 6. Testing & Verification Outcomes
The application was reviewed and verified across functional, responsive, accessibility, and code-quality dimensions:
1. **Static & Structural Verification**: Verified HTML5 landmark hierarchy, ARIA attribute bindings, CSS custom property coverage for both themes, and JavaScript event/error handling.
2. **Functional Testing**: Confirmed JSON fetching, multi-filter combinations (Search + Category + Region + Status), column sorting, chart metric toggling, drawer open/close/Escape behavior, and CSV export generation.
3. **Responsive Testing**: Verified layout adaptation across mobile (`375px`), tablet (`768px`), and desktop (`1280px`) breakpoints with zero horizontal page overflow.
4. **Accessibility Audit**: Confirmed full keyboard-only navigation (`Tab`, `Shift+Tab`, `Enter`, `Escape`), proper `aria-sort` and `aria-pressed` state transitions, and readable contrast across light and dark modes.
