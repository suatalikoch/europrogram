# europrogram

A centralized discovery platform for searching, filtering, sorting, and inspecting European programs in one place.

---

## Overview

Finding relevant European funding and institutional programs often requires navigating scattered portals and dense documentation. **europrogram** consolidates program data into a single, structured interface—allowing users to quickly search opportunities, apply multi-criteria filters, sort results by priority, and inspect program requirements without switching between sources.

---

## Core Features

- **Centralized Program Directory:** Aggregates European program listings into one unified, searchable catalog.
- **Multi-Criteria Filtering:** Narrow down opportunities by category, eligibility, status, and program attributes.
- **Dynamic Sorting:** Reorder results to prioritize deadlines, relevance, or key program metrics.
- **Structured Program Inspection:** View clear, standardized breakdowns of each program's scope, requirements, and details in one place.

---

## Tech Stack

> *Update this section to reflect your exact dependencies.*

- **Frontend:** Next.js / React / TypeScript / Tailwind CSS
- **Data & State:** Client-side / API search, filtering, and sorting pipeline
- **Deployment:** GitHub / Vercel

---

## Project Structure

```text
europrogram/
├── src/
│   ├── app/            # Application routes and pages
│   ├── components/     # Search bar, filter controls, program cards, and detail views
│   ├── data/           # Program datasets or ingestion adapters
│   ├── lib/            # Filtering, sorting, and search utilities
│   └── types/          # Domain interfaces for EU programs
├── public/             # Static assets
├── package.json        # Dependencies and scripts
└── README.md           # Project documentation
```

---

## Getting Started

### Prerequisites

- **Node.js** 20+
- **npm** (or pnpm / yarn)

### Installation & Local Development

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/suatalikoch/europrogram.git](https://github.com/suatalikoch/europrogram.git)
   cd europrogram
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. Open `http://localhost:3000` in your browser.

---

## Build

```bash
npm run build
```

---

## Planned Improvements

- Saved bookmarks and side-by-side program comparison
- Deadline alerts and status tracking
- Automated data synchronization with official EU portals
