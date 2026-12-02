# ouuwz.study

A lightweight, offline-first Engineering Mathematics study website for 26MTT-101 (Semester I).

## Run locally

Extract the ZIP. Open `index.html` in a modern browser. No installation or external services are required.

## Deploy on GitHub Pages

1. Create a GitHub repository (for example, `ouuwz-study`).
2. Upload **all extracted files and folders to the repository root**, including `assets/` and `.nojekyll`. Do not upload just the ZIP.
3. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. Open the GitHub Pages URL after deployment. Relative asset paths and hash-based navigation support project sites without configuration.

All study data are stored locally in the browser. Export progress from **Bookmarks & notes** before moving to another browser, device, or URL. No user data is sent to a server. The site works locally without internet; a hosted copy requires connectivity to load assets unless already cached by the browser. No service worker is installed.

## Study features

- 184 exact source pages, 122 lesson sections, 146 worked examples and all original question/solution sections.
- One animated completion checkbox at the top of each lesson. Mark it when you can solve the material independently.
- Editable exam date: **Study planner → Exam date**. The countdown and suggested schedule update together. Default: 11 December 2026 (source book date).
- Progressive solution reveals, quizzes, flashcards, formula sheet, exam timer and manual marking, calculators, graphs, notes and bookmarks.
- Dark/light themes, responsive layout, keyboard focus and reduced-motion support. All animations use CSS; no animation frameworks or external dependencies.

## Source and limitations

Only the supplied 184-page Worked Examples Edition PDF is included. Mathematical source excerpts use rendered images to preserve notation. Photographed questions may not be text searchable. Extra explanations and quizzes are supplementary. The mock is self-marked. The original book's source limitations remain unchanged.

## Validation

JavaScript syntax and logic smoke tests passed for all 122 lesson templates (one checkbox each), all 146 worked-example templates, all 184 source page assets, route rendering, and the custom date save/reset logic. The original PDF matches the supplied file byte-for-byte. Browser navigation was blocked by the managed environment; full visual, touch and browser-interaction testing was not possible. GitHub Pages has not been deployed from this environment.
