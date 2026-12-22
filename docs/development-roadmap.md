# Personal website development roadmap

## Mission
Make darkotushev.com a living, human-centered professional portfolio. Preserve the personal voice and existing articles, guides, library, and navigation. Polaris Shift remains the complementary home for research and strategic frameworks.

## Prioritized backlog
| Priority | Work | Status / acceptance |
| --- | --- | --- |
| P0 | Homepage search safety (PR #1) | Merged December 14; prior desktop/mobile smoke tests passed; live verification and security maintenance separate |
| P0 | Automated build checks | Build and Chromium tests passed on 5b8f620; audit reporting added |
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

### 2026-12-04
- PR #1 candidate a417c5fe14ec287f3efe08803489ab142a10c09a: Cloudflare preview deployed; npm ci and Astro build succeeded. GitHub job 144415126708 failed before browser execution because ubuntu-latest resolved to Ubuntu 26.04, unsupported by pinned Playwright 1.56.1. Browser tests were skipped, not failed assertions.
- Pinned CI runner to Ubuntu 24.04 and explicitly selected CommonJS for the inline Node smoke script, preserving the existing test assertions. Workflow commit 9d21d1abed89b5e5509f61c47eb3256f3aa31d83; fresh checks pending. No production merge.
- npm ci also reported 22 dependency vulnerabilities (8 moderate, 14 high); investigate dependency paths and runtime exposure before release, without forced upgrades. Build warned about chunks over 500 kB; add to performance audit. Neither finding is proof of an exploitable live vulnerability.
- PR #2 remains draft with successful Cloudflare preview; no editorial release today. Next: inspect fresh CI and audit findings before deciding release readiness.

### 2026-12-05
- Main remains cd2b7d8d6a963abe8a1d911ccc0d18796de6afce; PRs #1 and #2 remain open drafts. Reviewed PR #1 source diff and CI job 145066956854 for candidate 5b8f62003e1d833a1735605f7917bbd6f15638ab. Build and Cloudflare check succeeded; actual execution logs confirm search smoke tests passed at 1280px and 390px, including plain-text markup input, keyboard tab order, matching and clearing results, and horizontal overflow assertion. Hosted preview not independently browser-tested.
- npm ci still reports 22 vulnerabilities (8 moderate, 14 high). Dependabot alerts endpoint is not supported by available GitHub access. Added read-only npm audit JSON reporting for all dependencies and production scope, including advisory details, paths and suggested fixes, in workflow commit c50364b815bc60c17a2dcb1a44dced006eea77c7. No dependency upgrades or production merge. Audit output and new checks pending; assess actual exposure before release. Node action deprecation and large bundle warning remain maintenance items.
- PR #2 remains draft; Cloudflare preview successful, author review pending. No new article today.

### 2026-12-07
- Rechecked PR #1 head 1ae47fe626254936109c07e44e59c41fe33524de and unchanged main base cd2b7d8d6a963abe8a1d911ccc0d18796de6afce. GitHub build and Cloudflare checks successful. Job 145688887599 logs confirm Chromium at 1280px and 390px. Both audit scopes returned exit 1 and 21 affected packages (13 high, 8 moderate, 0 critical); the audit step reports findings rather than enforcing a gate.
- Triage: prioritize editor paste handling (prosemirror-view, GHSA-c8x8-7fp4-3x9w) and serialization (devalue, GHSA-j22f-vq7h-c4qm); inspect Keystatic route exposure and actual server bundle before concluding runtime reachability. Vite editor-launch advisories and Miniflare tooling require separate development/build exposure assessment. npm production scope includes tooling because package.json declares it in dependencies. Do not infer live exploitability from counts.
- Next remediation candidate: generate a lockfile-only npm audit fix without --force in an isolated checkout; review exact dependency changes and audit delta, then run build, search smoke tests and editor regression checks before release. No registry-backed lockfile generation or hosted browser verification performed in this run. Keep PR #1 draft.
- PR #2 head a78c4ec1709ebb678235af837f6e2447ef27548f remains draft with successful Cloudflare check; author position review outstanding. No Monday publication or duplicate article.

### 2026-12-11
- Main remains cd2b7d8d6a963abe8a1d911ccc0d18796de6afce; both PRs remain drafts. PR #1 candidate a054f686030fdd0d77a116d1e379ae5dfdae3b5a passed GitHub and Cloudflare checks. Job 146654138971 execution logs confirm desktop 1280px and mobile 390px search smoke tests; both audit scopes reported 21 affected packages (13 high, 8 moderate). No new local browser run.
- Added isolated non-forced lockfile remediation experiment to existing CI in commit 98b5dfd46546cd0c641a69e91bcca69c4182b0a5. It copies manifests to runner temporary storage, disables install scripts, reports candidate audit counts and version changes, checks that package.json is unchanged, and uploads candidate lockfile and audit for seven days. Existing application lockfile and regression tests remain unchanged. Candidate execution pending; review resulting dependency diff and test the actual candidate before adopting or releasing it.
- PR #2 remains draft with successful Cloudflare check; author review outstanding. No production merge or publication.

### 2026-12-18
- Confirmed PRs #1 and #2 merged December 14. PRs #4 (newsletter), #5 (article metadata) and #6 (optional llms.txt) remain open. Preserve concurrent work.
- Corrected Polaris Shift positioning in PR #6 to independent AI strategy and research publication; source read-back verified at 7781c08. Existing link list retained. Converted PR #6 to draft pending fresh build, browser and Cloudflare checks and link verification. No ranking or discovery benefit established.
- No article publication or production merge initiated. Next: complete PR #6 release gates, then homepage positioning audit. Archived dependency experiment not reopened.
