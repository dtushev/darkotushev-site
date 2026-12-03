# Personal website development roadmap

## Mission
Make darkotushev.com a living, human-centered professional portfolio. Preserve the personal voice and existing articles, guides, library, and navigation. Polaris Shift remains the complementary home for research and strategic frameworks.

## Prioritized backlog
| Priority | Work | Status / acceptance |
| --- | --- | --- |
| P0 | Homepage search safety (PR #1) | Source reviewed; earlier candidate build passed; full browser check pending |
| P0 | Automated build checks | Earlier candidate build passed; expanded browser workflow pending execution |
| P0 | Release process | Verify preview, then merge only after checks and review; confirm live deployment |
| P1 | Baseline site audit | Inventory pages, mobile usability, accessibility, metadata, links and performance |
| P1 | Homepage professional positioning | Preserve personal introduction; make professional expertise and career route clear |
| P1 | Interactive career journey | Accessible timeline with approved, public career facts |
| P1 | Discoverability | Review canonical URLs, sitemap, metadata and accurate structured data |
| P2 | Intelligent résumé | Accessible web version and approved downloadable PDF |
| P2 | Innovation Lab | Small, useful, working experiments; clear limitations |
| P2 | Portfolio assistant | Approved public sources only, citations, privacy and abuse controls |
| P3 | Knowledge map | Connect relevant published ideas and projects |

## Definition of done
- Inspect current main, relevant instructions and open PRs; preserve concurrent work.
- Work on a branch. Review changes and run a clean dependency install and production build.
- Test affected behavior in a browser, including mobile layout, keyboard access, and regressions where relevant.
- Do not publish confidential employer information, personal data, or unverified achievements.
- Keep production separate from experimental work. Verify deployment and affected live routes after an authorized merge.
- Record outcome, evidence, remaining blockers and next step here.

## Progress log
### 2026-12-03
- Verified repository access, Astro/React/Tailwind/Keystatic configuration and Cloudflare adapter.
- Existing draft PR #1 replaces HTML-string search result rendering with DOM text nodes. Source review completed; browser/build verification pending.
- Added a read-only GitHub Actions build workflow to the draft branch: Node 22, npm ci, npm run build. No deployment step or credentials. Execution result pending.
- Next: verify CI, smoke-test search (matching, no matches, markup-like input as plain text, clearing, keyboard and mobile), then review release readiness.
- Follow-up: GitHub build and Cloudflare checks succeeded for fcfb9613879bccdab619128146f341d655e11b04. Hosted preview inaccessible from the available external browser environment. Added automated Chromium smoke tests against the locally previewed production build at desktop and mobile viewport sizes (workflow commit 9f461c2cd44315914a1a9a39c779f5eea8a1d688); execution and fresh Cloudflare status pending. Keep PR #1 in draft until evidence supports release.
- Editorial PR #2 is a separate draft; Cloudflare check succeeded for a78c4ec1709ebb678235af837f6e2447ef27548f. Full preview and author voice review remain outstanding. Weekly editorial cadence: personal website Monday, Polaris Shift Thursday; no em dashes, no generic formulaic copy, verify sources and never invent anecdotes.
