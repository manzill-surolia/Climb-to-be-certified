# CLAUDE.md

manzill-surolia.github.io/Climb-to-be-certified/: the homepage of "Climb to be certified". `index.html` is the whole
site, with no build step; `.github/workflows/pages.yml` deploys that one file. See README.md.

- **A live step** has two links: its study site (`/CCAF/`, another repo served on the same host) and its GitHub repo.
- **A "Coming soon" step** (`class="step … soon"`: GH-500, GH-600, AI-200) opens its Microsoft Learn page. When its site
  is live, drop `soon`, copy the two links from a live step, replace the exam's own numbers with the library's counts,
  and update the three description tags in the `<head>` and the tables in README.md.
- **Codes, titles and numbers on a "Coming soon" step** come from the exam's study guide on Microsoft Learn: check there.
- **Counts on a step** (tasks, case studies, practice exams) come from that exam's repo; update them when it changes.
- **Layout (keep):** three panes, no header bar, the outer two empty, the exams centred as two rising
  flights of three (each step `--rise` taller, "You are here" between the flights), a stack on a phone, no animation.
- **Check** light, dark and phone width in a browser before calling a change done.
