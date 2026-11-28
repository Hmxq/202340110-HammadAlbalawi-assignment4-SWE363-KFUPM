# Hammad Albalawi — Personal Portfolio (Assignment 4)

A personal portfolio website, continuing from Assignments 1-3, with final
polish and innovation features added for Assignment 4, now live-deployed on
GitHub Pages.

## Live Demo

**[hmxq.github.io/202340110-HammadAlbalawi-assignment4-SWE363-KFUPM](https://hmxq.github.io/202340110-HammadAlbalawi-assignment4-SWE363-KFUPM/)**

## Features

### Carried over from Assignments 1-3
- **About Me** section with a short intro and tagline.
- **Projects** section featuring the Bank Management System (C++) and a
  Hospital Management System (Java).
- **Skills** section listing core technologies.
- **Time-based greeting** ("Good morning/afternoon/evening") generated with JavaScript.
- **Responsive design** using CSS Flexbox — tested on desktop, tablet, and mobile widths.
- **Mobile navigation menu** with a toggle button.
- **Persisted dark/light theme** — saved to `localStorage` and re-applied on load.
- **Hover transitions & fade-in animation** on buttons, links, and cards.
- **Per-field contact form validation** with color-coded feedback.
- **Live GitHub repositories** — fetches real repository data from the
  public GitHub API and renders a card per repo, with loading / empty /
  error states.
- **Combined project filter + sort** — alphabetical sort (A-Z / Z-A) applied
  together with the Completed/In Progress/All status filter.
- **Visitor name** — saves a visitor's name to `localStorage` so a "Welcome
  back" message and pre-filled input persist across visits.
- **Lazy-loaded images** on all project-card images.

### New in Assignment 4
- **Project details toggle** — a "Show Details" button on the Bank and
  Hospital project cards expands/collapses extra project information
  in-place.
- **GitHub repository search** — a live, case-insensitive text filter over
  the GitHub cards already fetched from the API (no extra network request
  per keystroke).
- **Message character counter** — the Contact form's message field is
  capped at 300 characters with a live counter that turns red once 270+
  characters are used.
- **Back to top button** — a floating button appears after scrolling past
  the hero section and smooth-scrolls back to the top when clicked.
- **Live deployment** — the site is published and publicly reachable via
  GitHub Pages (link above).

## Project Structure

```
.
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
└── .gitignore
```

## Setup Instructions (Run Locally)

No build tools or dependencies are required — this is a static HTML/CSS/JS site.

1. Clone the repository:
   ```bash
   git clone https://github.com/Hmxq/202340110-HammadAlbalawi-assignment4-SWE363-KFUPM.git
   cd 202340110-HammadAlbalawi-assignment4-SWE363-KFUPM
   ```
2. Open `index.html` directly in your browser, **or** serve it locally for a
   more accurate preview (needed for the GitHub API fetch to work reliably,
   since some browsers restrict `fetch()` on `file://` pages):
   ```bash
   # Python 3
   python3 -m http.server 8000
   # then open http://localhost:8000
   ```
3. That's it — no installation, no dependencies.

## AI Usage

This project was built with help from an AI assistant (Claude, Sonnet 5). I
wrote the core logic for all four Assignment 4 features (project details
toggle, GitHub search, character counter, back-to-top button) myself; Claude
reviewed each one, made small consistency fixes (hex-only color values,
matching transition timing, dark-mode styling gaps), and helped with a
full-codebase review and browser test pass. Full details, including a
row-by-row usage log, are in
[`docs/ai-usage-report.md`](docs/ai-usage-report.md). Technical
implementation notes are in
[`docs/technical-documentation.md`](docs/technical-documentation.md).

## Tech Stack

- HTML5 (semantic markup, `data-*` attributes, `loading="lazy"`)
- CSS3 (Flexbox, media queries, transitions, `@keyframes` animations)
- Vanilla JavaScript (no frameworks), including `async`/`await`, the
  Fetch API, and the Web Storage API (`localStorage`)
- [GitHub REST API](https://docs.github.com/en/rest) (public, unauthenticated)
- [GitHub Pages](https://pages.github.com/) (deployment)

## License

This project is for educational purposes as part of a course assignment.
