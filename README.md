# Additional Maths Foundations

Static revision site for Additional Maths Foundations, following the same plain-HTML approach as the Year 11 Mock revision site.

## Contents

- `index.html` — Additional Maths Foundations dashboard with topic groups, progress stats, formula sheet, and teacher report.
- `topic-quadratics.html` — Topic 1: Quadratics, Inequalities & Polynomials, with Watch & Learn, Guided I Do / You Do, practice bank, AI prompt generator, and an untimed mini checkpoint.

The remaining topics are listed on the dashboard as “Coming Soon”.

## Development notes

- No build step: pages are plain HTML/CSS/JS using Tailwind CDN and KaTeX.
- Student progress is stored in the browser under `localStorage` key `hub_ib_aa_launchpad_v1`; there is no server or login.
- Unpublished source material belongs in `_maintenance/`; GitHub Pages ignores folders beginning with `_`.
