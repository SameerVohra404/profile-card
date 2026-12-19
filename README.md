# Profile Card

A responsive personal profile card in one self-contained `index.html` (HTML, CSS and vanilla JavaScript, no dependencies).

**Live demo:** https://sameervohra404.github.io/profile-card/

## Features
- Light/dark theme: follows the system setting, remembers your choice, no flash on load
- Interactive skill details: one panel open at a time, keyboard arrow-key navigation
- Responsive from 320px up; keyboard accessible with visible focus states

## Lighthouse audit

A desktop Lighthouse audit was run against the live site on 19 December 2026.

| Category | Score |
|---|---:|
| Performance | 100 |
| Accessibility | 100 |
| Best Practices | 100 |
| SEO | 100 |

Key lab metrics from this run: First Contentful Paint (FCP) 0.5 s, Largest Contentful Paint (LCP) 0.5 s, Total Blocking Time (TBT) 0 ms, Cumulative Layout Shift (CLS) 0, and Speed Index 0.5 s.

[View the full Lighthouse report (PDF)](docs/lighthouse%20report.pdf).

*Scores are from a single desktop test run and can vary with the testing environment. Automated Lighthouse checks are useful indicators, not a substitute for manual accessibility and cross-device testing.*

## Run locally
Open `index.html` in any browser.

## Notes
Built with OpenAI Codex as part of the AveFold Software Engineer practical assignment. Tested manually at several widths in both themes, by keyboard, with no console errors.
