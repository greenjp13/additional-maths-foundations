# Additional Maths Foundations

Static revision site for Additional Maths Foundations, following the same plain-HTML approach as the Year 11 Mock revision site.

## Contents

- `index.html` — Additional Maths Foundations dashboard with topic groups, per-lesson progress stats & direct mini-lesson links, formula sheet, and teacher report.
- `topic-quadratics.html` — Topic 1: Quadratics, Inequalities & Polynomials, broken down into 5 bite-sized sub-topic mini-lessons (each with IGCSE bridge notes, 1 short core video + optional extras with durations, an interactive "Spot the Trap" check, a Guided I Do / You Do pair, and 4 progressive practice questions with model SVG sketches), followed by a Mixed Review stage (Exam Shuffle, AI prompt generator, and untimed 22-mark Mini Checkpoint).
- `topic-functions.html` — Topic 2: Functions & Modulus (Domain, Range & One-to-One; Composite Functions; Inverse Functions; Modulus Graphs; Modulus Equations & Inequalities), using the same 5 mini-lesson structure and Mixed Review stage as Topic 1.

Two topics are live; the remaining topics are listed on the dashboard as “Coming Soon”.

Preferred video channels for future topic content are recorded in [`CHANNELS.md`](CHANNELS.md).

## Development notes

- No build step: pages are plain HTML/CSS/JS using Tailwind CDN and KaTeX.
- Student progress is stored in the browser under `localStorage` key `hub_add_maths_foundations_v1` (with backward-compatible fallback to `hub_ib_aa_launchpad_v1`); there is no server or login.
- Unpublished source material belongs in `_maintenance/`; GitHub Pages ignores folders beginning with `_`.
