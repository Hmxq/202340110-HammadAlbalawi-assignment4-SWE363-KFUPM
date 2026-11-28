# AI Usage Report — Assignment 4

## Tools Used & Use Cases

- **Claude (Anthropic, Claude Code CLI — model: Sonnet 5)** — the only AI
  tool used for this assignment, in an interactive back-and-forth
  conversation (not a single one-shot generation). How it was used, in order:
  1. Explained Assignment 4's requirements (final polish, an innovation
     feature, and live deployment) so I could decide what to build.
  2. Reviewed code **I wrote myself** for all four Assignment 4 features —
     the project details toggle, the GitHub repository search, the message
     character counter, and the back-to-top button — confirming correctness
     and making small, explained fixes where something would actually break
     or look inconsistent (see Usage Log).
  3. Caught and fixed its own mistake (a stray closing brace introduced
     while merging my code) before it ever reached me, using a repeatable
     self-check (`node --check js/script.js`) after every merge from then on.
  4. Ran a full codebase review and a comprehensive automated browser test
     (Playwright) covering every feature from all four assignments, plus
     responsive and dark-mode screenshots, and made two small accessibility
     additions on its own initiative.
  5. Helped diagnose why a GitHub repository description couldn't be set
     through the GitHub API in this environment, and implemented the
     client-side workaround I asked for instead.
  6. Captured real, unedited screenshots of the live site and verified the
     GitHub Pages deployment actually works, before I built the
     presentation deck around them.
  7. Edited a presentation deck I designed myself (for the video
     presentation) to remove two decorative elements that didn't match
     professional slide-design conventions, without changing its content,
     colors, or layout otherwise.
  8. Helped assemble this report and package the AI evidence.

## Usage Log

| ID | Tool (model) | Date | Purpose | Files affected | What you changed and how you verified it |
|----|--------------|------|---------|-----------------|--------------------------------------------|
| A01 | Claude (Sonnet 5) | 2026-11-28 | Review my **Project Details Toggle** HTML/JS (each card's "Show Details" button + hidden details paragraph) | `index.html`, `js/script.js`, `css/styles.css`, `docs/technical-documentation.md` | I wrote the entire `detailsButtons` loop, the `nextElementSibling`-based toggle logic, and the HTML for the button/paragraph myself. Claude made zero logic edits, inserting my HTML exactly as given directly after each card's tags paragraph (required for `nextElementSibling` to find the right element). Claude made one hex-consistency fix (`color: white` → `color: #ffffff`, matching the project's hex-only convention) and added a `transition` to match other interactive buttons. Verified by clicking each button in the rendered site and confirming the paragraph toggles and the button text swaps correctly. |
| A02 | Claude (Sonnet 5) | 2026-11-28 | Merge my Project Details code, then merge my **GitHub Search** code (new innovation feature: live filter on the already-fetched GitHub cards) | `js/script.js` | While merging my Project Details code, Claude's own edit left a stray extra `}` at the end of the file, which would have crashed the whole script with a `SyntaxError`. Claude caught this itself by running `node --check js/script.js` before moving on — not something I flagged — and removed it, then re-ran the check to confirm. This was Claude's own mistake in applying my code, not a problem with my code. Claude adopted `node --check` as a standing step after every later merge in this assignment. |
| A03 | Claude (Sonnet 5) | 2026-11-28 | Review my **GitHub Search** input-filter logic | `index.html`, `js/script.js`, `css/styles.css`, `docs/technical-documentation.md` | I wrote the entire `input` listener myself: re-querying `.project-card` fresh on every keystroke (necessary since the GitHub cards are added asynchronously, so caching them once at load would always find zero cards), the case-insensitive `includes()` match, and the status-message logic that avoids overwriting the GitHub fetch's own loading/empty/error states. I also correctly reused the existing `githubProjects`/`githubStatus` constants instead of re-declaring them. Claude made zero logic edits, and found one real bug: `#githubSearch` had no dark-mode styling and would show a plain white box in dark mode. Fixed by adding it to the existing dark-mode input selector list. Verified live in both themes. |
| A04 | Claude (Sonnet 5) | 2026-11-28 | Full review of the whole codebase and a comprehensive end-to-end browser test, at my request, before continuing to more features | `index.html`, `docs/technical-documentation.md` | Claude re-read all of `index.html`, `css/styles.css`, and `js/script.js` top to bottom and ran a Playwright test covering every feature from all four assignments, plus responsive screenshots at mobile/tablet/desktop widths and a full dark-mode screenshot. No functional bugs were found. On its own initiative, Claude added `aria-label` attributes to the visitor-name and GitHub search inputs (matching the existing back-to-top button's precedent) and two short explanatory code comments. It also flagged, without changing it unasked, that the "More Coming Soon" project card referenced "future assignments," which no longer made sense as this is the final assignment; I asked for it to be reworded, and Claude rewrote it to describe the portfolio as an ongoing personal project instead. |
| A05 | Claude (Sonnet 5) | 2026-11-28 | Set a description on my Assignment 1-3 GitHub repositories so their cards under "My GitHub Repositories" would show something more useful than "No description available." | `js/script.js`, `docs/technical-documentation.md` | Claude first tried the real fix (`gh api -X PATCH` on each repository's `description` field), which was rejected by this session's GitHub proxy with "Repository settings writes are not permitted through this proxy" — the same restriction that blocked a repo rename in Assignment 2. I asked why, since pushing code clearly works; Claude explained that git-push access and GitHub repo-settings API writes are two separate permission paths, and only the latter is blocked here. I then asked for a website-side fix instead, so Claude added a `repoDescriptions` lookup object that supplies a written description for the three known repos by exact name match, falling back to the real GitHub `description` (or the default message) for anything else. Verified live against the real GitHub API response — the three custom descriptions display correctly, and the actual GitHub repositories themselves are unchanged. |
| A06 | Claude (Sonnet 5) | 2026-11-28 | Review my **Message Character Counter** logic (message field capped at 300 characters with a live counter) | `index.html`, `js/script.js`, `css/styles.css`, `docs/technical-documentation.md` | I wrote the entire `messageField.maxLength = 300` setup, the `input` listener, the counter text update, and the 270-character warning threshold myself, correctly reusing the existing `messageField` constant. Claude made zero logic edits. Claude's actual contribution: changed my original `charCounter.style.color = 'red'/''` to a class-based `charCounter.className = 'warning'/''` with a matching CSS rule (reusing the same red already used elsewhere for error states, and keeping "JS toggles a class, CSS owns the colors" as established in earlier assignments), and added dark-mode text colors, including a dedicated higher-specificity override so the warning red still wins over the dark-mode gray by cascade order. Verified the three color states (light mode, dark mode warning, dark mode non-warning) with a live computed-style check. |
| A07 | Claude (Sonnet 5) | 2026-11-28 | Review my **Back to Top Button** logic (scroll listener + smooth scroll) | `index.html`, `js/script.js`, `css/styles.css`, `docs/technical-documentation.md` | I wrote the entire `window.addEventListener('scroll', ...)` show/hide logic, the `scrollY` threshold, and the `scrollTo({behavior: 'smooth'})` call myself, including the button's `aria-label` for screen readers. Claude made zero logic edits. Claude's actual contribution was the same recurring hex-consistency fix (`color: white` → `color: #ffffff`) and a matching `transition`. No dark-mode override was needed since the button keeps its explicit purple background in both themes. Verified by scrolling past the threshold and clicking the button in the rendered site. |
| A08 | Claude (Sonnet 5) | 2026-11-28 | Capture real screenshots of the live site for my presentation, and confirm the GitHub Pages deployment actually works | None (screenshots only, saved outside the repository) | I asked for eight specific, unedited screenshots of the real running site (homepage, projects, project details, GitHub API section, GitHub search, dark mode, contact form, mobile view) with no AI-generated or modified images. Claude captured all eight with Playwright against the real local site and confirmed every feature shown was actually working, rather than faking any screenshot. I separately confirmed the public GitHub Pages link loads correctly in my own browser, since this session's network sandbox cannot reach `*.github.io` itself. |
| A09 | Claude (Sonnet 5) | 2026-11-28 | Polish a presentation slide deck **I designed myself** for the video presentation, without changing its content or design direction | Presentation file only (not part of the git repository) | I built the full 9-slide deck myself (text, structure, color palette, layout). I asked Claude to make it "more luxurious and modern" and gave it freedom to edit. Claude reviewed it slide by slide and found it already well-designed, so it limited its changes to removing two specific decorative elements that go against standard slide-design conventions: an identical vertical accent stripe repeated on the left edge of all 9 slides, and a one-off horizontal accent line under one subtitle on slide 5 that didn't appear anywhere else in the deck (so it was also inconsistent with itself). Nothing else — content, colors, layout, or the browser-mockup motif — was changed. Verified by re-rendering and visually inspecting all 9 edited slides, and by running the deck through a structural validator that confirmed no formatting was broken. |

## AI Usage Declaration

> I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

**Name:** Hammad Albalawi
**ID:** 202340110
**Date:** 2026-11-28

## What I Wrote Myself vs. What the AI Wrote

- **Written entirely by me, reviewed by Claude**: all four Assignment 4
  features' core logic — the project details toggle, the GitHub search
  filter, the message character counter, and the back-to-top button. In
  every case, Claude's edits were small, explained, and either (a) a
  required consistency fix (hex-only colors, a missing dark-mode rule), or
  (b) a class-based refactor of a color change I'd written as an inline
  style, following the project's established "JS toggles a class, CSS owns
  the colors" convention.
- **Written by Claude, unprompted-by-feature but necessary**: the
  `repoDescriptions` lookup object (a workaround for a GitHub API
  permission restriction, built at my explicit request after the real fix
  was blocked), the two accessibility `aria-label` additions, two short
  explanatory code comments, and the reworded "More Coming Soon" card text
  (which I asked for after Claude flagged the outdated wording).
- **Found and fixed by Claude during its own review, not written by either
  of us as "new" code**: the stray closing brace Claude's own merge had
  introduced (A02), and the dark-mode styling gap on the GitHub search
  input (A03).
- **Not part of the coding assignment itself**: the presentation deck
  (A09) is a separate deliverable I built myself for the video
  presentation; Claude's role there was limited to removing two decorative
  design elements, at my request, from a deck whose content and design
  direction are entirely mine.

## Benefits & Challenges

**Benefits**
- Writing every feature's actual logic myself first, then having Claude
  review it, meant every bug Claude caught was either its own mistake
  applying my code (the stray brace) or a genuine side-effect of styling a
  feature it had to place on the page (the dark-mode search input gap) —
  never a case where I had to wonder whether I actually understood my own
  code.
- Having Claude run `node --check` after every merge from Assignment 4
  onward turned one real mistake (a syntax error that would have crashed
  the whole page) into a non-issue, caught before I ever saw it.
- Asking Claude to be honest about a hard technical limitation (the GitHub
  repo-settings API being blocked) rather than silently working around it
  let me understand the actual constraint and choose the website-side fix
  myself, instead of being surprised later that the repo descriptions were
  never really set on GitHub.

**Challenges**
- Four assignments' worth of features living in one growing codebase means
  a late addition (like the GitHub search box) can interact with code from
  an earlier assignment (the asynchronously-loaded GitHub cards) in ways
  that aren't obvious until you think through the timing carefully — I had
  to understand why caching the card list once would have silently broken
  search, not just accept that it worked.
- Distinguishing "Claude is being appropriately cautious" from "Claude
  actually can't do this" took a real conversation (the repo-description
  API restriction) — the first explanation (a generic permissions error)
  wasn't enough on its own; I had to ask directly why git push worked but
  the API call didn't before I understood the real distinction.

## Learning Outcomes

- Learned that a syntax error from a single stray brace can silently break
  an entire script, and that a cheap static check (`node --check`) run
  after every edit is a reliable way to catch that before it ever reaches
  a browser.
- Learned why an event listener that needs to see elements added
  asynchronously after page load (my GitHub search box, over cards fetched
  from an API) has to re-query the DOM every time it runs, rather than
  caching a reference once — the same timing issue that made the Project
  Filter feature from an earlier assignment behave differently from this
  one.
- Learned the difference between a git repository's push/pull access and a
  platform's separate settings/administration API — two permission paths
  that can be independently allowed or blocked, which is why I could push
  code to a repo but not change its description through the API in this
  environment.
- Learned to keep state changes consistent with a project's existing
  conventions (toggling a CSS class instead of setting `style.color`
  directly) even when my own original code worked fine on its own, because
  consistency across a four-assignment codebase matters for
  maintainability, not just for whether one feature works in isolation.

## Responsible Use & Understanding

I can explain every feature in this project:
- The project details toggle, GitHub search, character counter, and
  back-to-top button are mine — I wrote them, and Claude explained exactly
  what it changed and why for every edit, before applying it.
- The `repoDescriptions` workaround, the accessibility additions, and the
  reworded project card text were Claude's, explained clearly enough that
  I can describe why they exist and what problem each one solves.
- I tested every feature myself in the rendered site, confirmed the live
  GitHub Pages deployment myself in my own browser, and reviewed Claude's
  automated test results in addition to my own manual testing before
  accepting the work as done.

This is disclosed per the assignment's academic integrity policy: AI use in
this assignment is fully declared above, nothing here is submitted as
unmodified AI output represented as entirely my own unassisted work, and I
take responsibility for understanding and being able to explain the
resulting solution.
