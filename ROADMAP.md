# Product Roadmap — Croydon Tourist Board

The site has a landing page and an attractions section, but each attraction isn't yet its own
shareable, crawlable thing — the joke works best when a single attraction can be sent to a
friend or found by someone searching "world's largest tombstone Croydon". Everything below is
scored against four jobs:

- **Acquisition** — brings new visitors in
- **Engagement** — deepens a single visit
- **Retention** — earns a repeat visit
- **Fun** — no metric, just delight

Every feature is broken into a **PR sequence** — each step small enough for a human to review in
about 15 minutes. Genuinely atomic changes are left as one PR. Tick a step off once its PR merges.

## Now (ship in weeks — reuses existing infra)

### 1. Individual attraction pages — *Acquisition, Fun*
Each attraction gets its own URL, not just a listing entry — so "the Chicken Mile" is a page you
can link to directly.

- [x] **One PR.** Static per-attraction pages under `attractions/[slug].astro`, built from whatever
  attraction data already backs the listing page — self-contained, reuses existing content.

### 2. Share button — *Acquisition, Fun*
A one-tap "send this to someone who doesn't believe Croydon has the world's largest tombstone"
share link on each attraction page (depends on feature 1 existing first).

- [x] **One PR.** A share component using the Web Share API with a URL/text fallback, added to the
  attraction page template from feature 1.

### 3. Attraction structured data — *SEO, Acquisition*
TouristAttraction structured data on each attraction page so it can surface directly in search.

- [x] **One PR.** A single JSON-LD block added to the attraction page template — no new logic.

## Next (this quarter — more content, needs more attractions written first)

### 4. More attractions — *Acquisition, Fun*
The roadmap's biggest lever is simply more content — more absurd/genuine Croydon landmarks
written up in the site's voice.

- [ ] **Not a PR — a content task.** Write up 5-10 more attractions in the existing comedic voice.
  Raise as a GitHub issue rather than a PR, since it's editorial writing, not code.

### 5. "Chicken Mile crossover" link — *Acquisition*
A simple outbound link/mention from the Chicken Mile attraction entry to the standalone
`croydon-chicken-mile` site, if the user wants the two connected.

- [x] **One PR, only once confirmed with the user** — don't assume the two sites should cross-link
  without asking first, since they're separate repos with no shared infra today.

## Yarn 4 migration — *Tech debt*

Yarn 1 is frozen (security fixes only), and Cloudflare Workers Builds defaults to Yarn 4. Until this
is done, a Cloudflare build needs `"packageManager": "yarn@1.22.22"` to stay on Yarn 1. Migrate the repo.
**Wait until the trial run in croydon-chicken-mile has landed cleanly**, then follow the same steps.

- [ ] Switch to Yarn 4 in one PR: `corepack enable` + `yarn set version stable`; add `.yarnrc.yml` with
  `nodeLinker: node-modules` (not Plug'n'Play); set `packageManager` to the exact Yarn 4 version; replace
  glob `resolutions` keys (`**/pkg` → `pkg`); regenerate `yarn.lock`; in CI run `corepack enable`
  before install and change `--frozen-lockfile` to `--immutable`. The lockfile diff is big but mechanical,
  so keep everything else out of this PR. Check that install, build, lint and tests pass locally and on the
  hosting build.
- [ ] Update docs and scripts for Yarn 4 commands (`yarn upgrade` → `yarn up`, README setup steps).

---
*Croydon Tourist Board — product roadmap, 2 September 2026*
