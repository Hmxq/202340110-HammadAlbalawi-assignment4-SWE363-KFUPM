# Technical Documentation

## Overview

This is a static, single-page portfolio built with plain HTML, CSS, and
JavaScript — no frameworks, build tools, or external libraries beyond a
Google Fonts stylesheet. This version builds on Assignments 1-3 with final
polish, an innovation feature, and live deployment for Assignment 4.

## File Structure

| Path                          | Purpose                                            |
| ------------------------------ | --------------------------------------------------- |
| `index.html`                  | Page markup — Home/Hero, About, Projects, Skills, Contact sections. |
| `css/styles.css`               | All styling: layout, colors, responsive rules, dark/light theme. |
| `js/script.js`                 | Interactivity: nav toggle, theme toggle, greeting, contact form handling, project filter. |
| `assets/images/`               | Placeholder SVG images (profile + project thumbnails). |
| `docs/ai-usage-report.md`      | AI tool usage documentation. |
| `docs/technical-documentation.md` | This file. |

## HTML Structure

The page is a single `index.html` with five main sections, each identified
by an `id` used for navigation:

1. `#home` — hero section with greeting, name, tagline, buttons, and a
   visitor-name box (Assignment 3, State Management).
2. `#about` — short bio and profile image.
3. `#projects` — list of project cards (image, title, description, tags),
   plus a filter control (`.project-filters`) above the card list.
4. `#github-projects` — repository cards fetched live from the GitHub API
   (Assignment 3), built entirely with JavaScript.
5. `#skills` — list of core skills/technologies.
6. `#contact` — a client-side-only contact form.

Basic semantic elements (`header`, `nav`, `main`, `section`, `footer`) are
used to keep the structure clear and readable. Each project card carries a
`data-status` attribute (`completed` or `progress`) used by the filter
feature.

## CSS Architecture

- **Colors**: plain hex color values, kept consistent across the page
  (e.g. `#4f46e5` as the main accent color).
- **Layout**: Flexbox (`display: flex`, `flex-wrap: wrap`, `gap`) is used
  throughout — the navbar, the About section, the project cards, the
  skills list, and the hero buttons — so the layout wraps naturally on
  smaller screens.
- **Dark mode**: a `.dark-mode` class is added to `<body>` by JavaScript;
  CSS rules under `body.dark-mode` override the background and text colors
  for the header, sections, cards, and form fields.
- **Responsiveness**: two `@media` breakpoints (`max-width: 768px` for the
  mobile navigation menu, `max-width: 480px` for tighter spacing on small
  phones).
- **Animations** (Assignment 2): `transition` is used on nav links, buttons,
  project filter buttons, and project cards so hover color/transform changes
  are smooth instead of instant. A `fadeIn` `@keyframes` animation plays once
  on the hero section when the page loads (fade + slight upward slide).

## JavaScript Behavior

`js/script.js` contains the following independent features:

1. **Mobile navigation toggle** — a `click` listener on the menu button
   toggles an `.open` class on the nav list.
2. **Dark/light theme toggle** — a `click` listener toggles a `.dark-mode`
   class on `<body>` and updates the button's text ("Dark Mode" /
   "Light Mode"). The chosen theme is saved to `localStorage` and re-applied
   automatically the next time the page loads.
3. **Time-of-day greeting** — uses `new Date().getHours()` with a simple
   `if / else if / else` to show "Good morning!", "Good afternoon!", or
   "Good evening!" above the hero heading.
4. **Contact form handling** — listens for the form's `submit` event, calls
   `event.preventDefault()`, then checks each field individually (name,
   email, email format via `.includes('@')`/`.includes('.')`, message) with
   `if / else if`, showing a specific error message for the first problem
   found. A `.form-status` class (`error` red / `success` green) is toggled
   to color-code the feedback. No data is sent anywhere (no backend, as per
   assignment scope).
5. **Footer year** — sets the copyright year using `new Date().getFullYear()`.
6. **Project filter and sort** (Assignment 2 filter, extended in Assignment
   3 with sorting) — `updateProjects()` combines two operations on every
   call: filters cards by `data-status` (`All`/`Completed`/`In Progress`),
   then sorts the visible array by project name (`localeCompare`, A-Z or
   Z-A from a `<select>`) and reorders the actual DOM nodes by re-appending
   them in sorted order. Filter buttons and the sort dropdown both trigger
   the same function, so the current filter and sort order are always
   re-applied together.
7. **Visitor name** (Assignment 3, State Management) — reads
   `localStorage.getItem('visitorName')` on load to show a "Welcome back,
   X!" message and pre-fill the input if a name was previously saved.
   "Save Name" validates non-empty input and persists it; "Clear Name"
   removes it from `localStorage` and resets the field.
8. **GitHub repositories** (Assignment 3, API Integration) — an `async`
   function calls `fetch()` against the public GitHub REST API
   (`api.github.com/users/Hmxq/repos`), builds one `.project-card` per
   repository with `document.createElement()`/`.appendChild()`, and handles
   three outcomes explicitly: a "Loading..." message while waiting, an
   "No GitHub projects found." message if the account has no repos, and a
   friendly "Could not load GitHub projects. Please try again later."
   message if the request fails (network error or a non-OK HTTP response),
   via `try/catch`. A `repoDescriptions` lookup object (Assignment 4)
   supplies a written-out description for the Assignment 1-3 repos, which
   have no description set on GitHub itself; any other repo still falls
   back to `repo.description` from the API, or "No description available."
9. **Project details toggle** (Assignment 4) — each "Show Details" button
   is wired via `button.nextElementSibling`, which relies on the matching
   `.project-details` paragraph being placed immediately after its button
   in the HTML. Clicking toggles the paragraph's `hidden` property and
   swaps the button text between "Show Details" and "Hide Details".
10. **GitHub search** (Assignment 4) — an `input` listener re-queries
    `#githubProjects .project-card` on every keystroke (not cached once,
    since GitHub cards are added asynchronously after the page loads) and
    shows/hides cards by whether their title includes the search text
    (case-insensitive). Shows "No projects found." only when the fetched
    list is non-empty but nothing matches, so it never overwrites the
    loading/empty/error messages from the GitHub fetch itself.
11. **Message character counter** (Assignment 4) — sets `messageField.
    maxLength = 300` so the browser itself blocks typing past the limit,
    and updates a live "`N` / 300 characters" counter on every keystroke,
    adding a `.warning` class (red) once 270+ characters are used.
12. **Back to top button** (Assignment 4) — a `window.addEventListener
    ('scroll', ...)` listener shows a fixed circular button once the page
    is scrolled past 300px, and clicking it calls
    `window.scrollTo({ top: 0, behavior: 'smooth' })` for an animated
    scroll back to the hero section. Labeled with `aria-label="Back to
    top"` for screen readers, since the button has no visible text.

## Browser/Device Testing

Manually verified via browser DevTools responsive mode at:
- Desktop (≥1200px)
- Tablet (~768px)
- Mobile (~375px)

## Performance

- The three project-card images (`project-bank.svg`, `project-hospital.svg`,
  `project-placeholder.svg`) use `loading="lazy"`, so the browser defers
  fetching them until they're close to entering the viewport instead of on
  initial page load.
- Images are lightweight inline-style SVGs (hand-drawn placeholders, not
  photos), so there is nothing heavy to compress in the first place.

## Known Limitations

- The contact form does not send data anywhere (by design — the assignment
  does not require a backend).
- Images are lightweight placeholder SVGs; they should be replaced with
  real project screenshots and a real profile photo in future iterations.
