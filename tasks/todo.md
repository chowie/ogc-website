# OGC Website Prototype — Plan

Replace the Wix site with an Astro static site. Content lives in Markdown/JSON
(`src/content/`, `src/data/`) so volunteers (later via a CMS) and Chris (locally
via git) edit the same files. GitHub → Netlify: production = newest release
tag, PRs = previews.

## Decisions
- **Astro 7.4** on **Node 22.23.4** (`.nvmrc`, pinned in `netlify.toml`).
  Started on Astro 5 to match local Node 20, but `npm audit` showed every Astro
  ≤ 7.3.1 has open advisories (XSS, image-optimizer RCE) with no 5.x backport.
  Node 22 installed via nvm; system default Node unchanged.
- **Plain CSS** with custom properties (design tokens). No Tailwind: fewer deps,
  tokens map cleanly onto the Wix template's type/color mood once we have it.
- **Team slug** = Markdown filename (`jane-doe.md` → `/team/jane-doe`).
  Optional `slug:` frontmatter pins the URL if the file is renamed.
- **Team photo** sits next to its Markdown file (`photo: ./jane-doe.jpg`) so
  Astro optimizes it. Missing photo → initials placeholder.
- **displayOrder** defaults to 999 (forgotten = sorted last); ties sort by name.
- **shortBio** stored in full (schema max 400); team cards show the first ~150
  chars cut at a word + "…". Changed from a hard 150 limit because every Wix
  Short Bio is 254–348 chars (Chris chose this, 2026-10-28).
- **noindex**: one switch, `PUBLIC_ALLOW_INDEXING` env var (unset = blocked).
  Drives both the `<meta name="robots">` tag and `/robots.txt`.
- **Events "upcoming"** is computed at build time. Static site → needs a
  daily Netlify build hook (scheduled) before go-live so past events drop off.

## Blocked on Chris
- [x] Wix template URL (visual model) — Wix "Urban Church" template #1852
- [x] Team text: Chris exported Wix Team CSV (2026-10-28); current site is oneidagospel.org
- [x] Photos: placeholders for now (Chris, 2026-10-28)
- [x] GitHub: Chris's account (`chowie`) for now; church org later
- [x] Netlify team: Funky Bunch (free)

## Content review (interim list, 2026-11-14)
Content that needs confirmation before go-live. Chris asked for this list on
2026-11-14; reviews are manual for now (the review system is set aside).
If it comes back, these move into its seeded to-dos. Page copy that needs
confirmation goes in the page's `needs:` instead.
- [ ] **Home search description** (`src/content/pages/index.md`): "Oneida
  Gospel Church in Grand Ledge, Michigan: a church family opening the Bible
  together. Sunday worship is at 10:30 a.m. Come as you are." Check: is this
  how the church wants to introduce itself in Google results?
- [ ] **Our Beliefs search description** (`src/content/pages/about/beliefs.md`):
  "What Oneida Gospel Church, a non-denominational church in Grand Ledge, MI,
  believes: in plain words first, then our full statement of faith." Check:
  leadership is happy with "non-denominational" as the label in search results.

## Phase 1 — Scaffold (no visual design, no real content)
- [x] Astro project, `package.json`, tsconfig
- [x] Content schema: team, sermons, events + site settings
- [x] Clearly-fake sample entries to prove schema + sorting
- [x] Netlify config (`netlify.toml`), robots/noindex switch
- [x] Bare routes: `/`, `/about`, `/team/[slug]`, `/sermons`, `/events`, `/visit`
- [x] `npm run build` passes; 151-char shortBio fails build
- [x] README: how to add a team member

## Phase 2 — Design + content (after URLs arrive; check in first)
- [x] Study Wix template: layout, spacing, type scale, color mood (no code/images/text copied)
- [x] Design tokens + base layout, header/nav (mobile menu), footer
- [x] Home: hero, service times, welcome, upcoming events, latest sermon, Plan a Visit CTA
- [x] About/Team list (cards: photo, name, role, short bio, Read More)
- [x] Team detail page
- [x] Sermons list, Events list
- [x] Plan a Visit: address, map embed, service times, Netlify form
- [x] Seed real team text from Wix CSV export (6 people, Wix Sort Order → displayOrder,
      Wix slugs kept so /team/<name> URLs match the old site). Emails in the CSV
      deliberately NOT imported (two are personal Gmail).
- [x] Sermons imported from youtube.com/@OneidaGospelChurch (3 public videos)
      via `npm run sermons:import` (RSS feed; parses 🎙/📖/🗓 description lines).
- [x] Scheduled import: GitHub Actions twice daily (12:00 + 22:00 UTC) runs
      sermons:import, validates build, commits to main as github-actions[bot].
      Tested 2026-10-28: no-change run, and delete→re-import (54a4443, identical file).
      Deploys depend on the Netlify GitHub App access below.
- [x] site.json filled from the channel's video descriptions: 3048 E. Strange
      Hwy., Grand Ledge, MI 48837; Sundays 10:30 a.m.; YouTube + Facebook;
      Google Maps embed. Sunday School placeholder removed (time unknown).
- [x] Office phone 517.627.7112 + office@oneidagospel.org added (Chris, 2026-10-28)
- [x] Events: 3 upcoming from oneidagospel.org/events (Women's Bible Study,
      Who Is Oneida? Nov 15, Membership Class Dec 6). Trunk or Treat skipped (past).
      Flyer's personal cell numbers deliberately omitted → "call the church office".
- [x] Recurring events: `repeat: weekly` (+ optional `until`) on events; next
      occurrence computed DST-safe in src/lib/time.ts. Women's Bible Study uses it.
- [x] Daily rebuild: NETLIFY_BUILD_HOOK secret added by Chris; manual run
      2026-10-28 produced Netlify production deploy titled "Daily rebuild".
- [x] Team photos downloaded from the current site's Wix CDN (Chris approved
      2026-10-28); EXIF/ICC metadata stripped (no GPS was present). Photos still placeholders.
- [x] Phone + desktop check; Lighthouse a11y ≥ 90

## Commit email
- [x] History rewritten (git filter-repo, 2026-10-28): my personal Gmail →
      366047+chowie@users.noreply.github.com on all commits; main force-pushed.
- [x] `.gitconfig` in repo sets user.email; enable per clone with
      `git config include.path ../.gitconfig` (done in Chris's local clone).
- [x] Repo deleted and recreated 2026-10-28 to drop old PR #1 refs. Gmail
      also scrubbed from every version of this file (it had been written here).
      Verified on GitHub: 0 files and 0 commits mention it. Netlify app access
      and NETLIFY_BUILD_HOOK secret re-added by Chris; git deploy, daily rebuild
      and sermon import all re-verified.
- [x] Repo made public by Chris (2026-10-28). Anonymous check: only no-reply
      emails in commits; workflows have no pull_request triggers, so forks
      can't reach the NETLIFY_BUILD_HOOK secret.

- [x] Gmail backup bundles deleted (Chris turned on GitHub email protection).
- [x] Portfolio polish: README intro + screenshots (docs/screenshots/), repo
      description, homepage URL, topics. Home tagline now service time + town.

## Versioning + deploy from tag (2026-10-28)
SemVer 2.0.0, tags `vX.Y.Z`; live site = newest release tag, never main HEAD.
Bump rules + steps in README "Releasing". Chris decided: auto-imported
sermons wait for the next manual release (prototype; needn't be current);
current main becomes v0.1.0.
- [x] `npm test` (node:test, event date math, DST both ways, until cutoff);
      `npm run verify` = test + check + build. Added @types/node (fresh
      clones failed `astro check` on node:test imports without it).
- [x] CHANGELOG.md (Keep a Changelog 1.1.0).
- [x] `npm run release -- patch|minor|major|X.Y.Z [--dry-run]`.
- [x] Netlify production context → scripts/build-release.sh builds the newest
      vX.Y.Z tag in a git worktree (RELEASE_TAG env pins one for rollback);
      deploy previews unchanged. Tested in a fresh clone: unreleased HEAD
      change not published, -rc tag ignored, RELEASE_TAG pin works.
- [x] v0.1.0 released (2528453) and live. Netlify log confirms
      "build-release: building v0.1.0". The live site no longer follows main HEAD.

## Phase 3 — Ship (confirm each with Chris)
- [x] Create GitHub repo, push — https://github.com/chowie/ogc-website (public; commits use the GitHub no-reply email set in `.gitconfig`)
- [x] Create Netlify site in Funky Bunch, linked to repo — https://app.netlify.com/projects/ogc-website
- [x] **Chris:** grant Netlify GitHub App access to `ogc-website` (done 2026-10-28)
      (GitHub → Settings → Applications → Netlify → Configure → add repo).
      Until then git-triggered builds fail ("Repository not found"); demo is
      deployed manually with `netlify deploy --prod --dir dist`.
- [x] Git-triggered build of main deployed (84093b7). Test PR chowie/ogc-website#1
      got https://deploy-preview-1--ogc-website.netlify.app (noindex header), prod
      unchanged; PR closed unmerged. Manual `netlify deploy` no longer needed.
- [x] Verify demo URL, noindex live — https://ogc-website.netlify.app (robots Disallow + noindex meta confirmed; contact form registered, form detection enabled)

## PR workflow + Conventional Commits + Claude review (2026-11-12) — done
Goal: work like ogc-asana-intake-form (branch → push → PR → Netlify preview),
plus Conventional Commits and a Claude code review on each PR.
Decisions: review runs locally (`/code-review <n> --comment`, no Action or
secret). Chris's ruleset `default-branch-ruleset` on main: PR required
(0 approvals, conversations must be resolved; merge/squash/rebase allowed),
no force push or deletion. Admin bypass is unconditional and Claude uses
Chris's credentials, so never push, force-push or delete main; the bypass is
for `npm run release` only.
- [x] PR #1: `scripts/check-commit-msg.mjs` + `.githooks/` (commit-msg,
      pre-commit chaining) + `pr-checks.yml`; previews run `npm run verify`;
      README "Contributing". Review: 10 findings, all fixed.
- [x] PR #2: sermon import opens and squash-merges its own PR (preflight stops
      on a stuck import PR; runs `npm run verify` first). Review: 8 findings.
      End-to-end test: run on the branch re-added a removed sermon via bot
      PR #3, merged automatically.
- [x] PR #4: `CLAUDE.md` quick reference (environment, commands, deploys,
      gotchas); machine-specific notes in git-ignored `CLAUDE.local.md`.
      Review: 9 findings.
- [x] Chris: "Allow GitHub Actions to create and approve pull requests" on.
- [x] Chris: Netlify deploy notifications (commit status + PR comment) on;
      PRs now get "Deploy Preview ready!" and a link comment.
- [x] nvm default was `lts/*` → uninstalled Node 26, so new shells had no
      npm; set `nvm alias default 22`.

## Demo on the proposed menu structure (2026-11-12, plan approved)
Source: Notion "Website Outline: Menu Structure and Page Content". Full plan:
~/.claude/plans/zazzy-munching-aurora.md. Decisions: placeholders labeled +
hidden /content-status page; forms really submit, marked "demo — not
monitored"; no photos of children until a consent policy exists; Chris
reviews rewritten copy on the PR preview (statement of faith verbatim,
plain-language summary marked for elder review).
- [x] PR 1 `feat/nav-structure`: nav.ts, dropdown header + footer, every route
      (Markdown `pages` collection + catch-all route), redirects, status
      badges, /content-status, link checker. PR #7: review (10 findings)
      fixed in f848e7c; merged 2026-11-12
- [x] PR 2 `content/site-content`: demo content + live-site copy rewritten by a
      content specialist, photos (no children), realistic placeholders
      PR #8: merged 2026-11-12
- [x] Source notes on every section (`feat/content-provenance`): origin +
      per-section from/on/note, collapsed "Source" toggle, /content-status
      PR #9: merged 2026-11-12
- [x] Deacons on Our Team (`content/deacons`): Chris, Derek, Jordan with draft
      bios; Bonnie Schulert as Office Manager placeholder. PR #10: merged 2026-11-13
- [x] PR 3 `feat/home-forms-events`: outline home page, 4 forms, event pages +
      share buttons. PR #11: review (10 findings) fixed in a1172b2; merged 2026-11-13
- [x] Our Team: placeholder cards for the proposed Mission Board (4 members)
      and Treasurer (1), from Chris (2026-11-13). PR #12: merged 2026-11-13
- [x] Watch & Listen: "Can't Make It on Sunday?" for homebound members, podcast
      link in site settings and footer. PR #13: merged 2026-11-13
- [x] Welcome video example (Chris, PR #11 comment, 2026-11-13): a proposed
      transcript for the 60–90 second pastor welcome video, plus suggestions
      for staging it (setting, framing, light, sound) and any other
      direction. Presented as an example, not a final script.
      PR #14 (docs/welcome-video-example.md): merged 2026-11-13
- [x] "Add to calendar" link on every event (Chris, PR #11 comment): .ics
      download plus Google Calendar link on event pages, tiles and the
      calendar list; weekly events repeat. Locations include the church's
      street address (Chris), `address:` for off-site events, `until` is
      date-only. PR #15: merged 2026-11-13
- [ ] Plan Your Visit mode: moved to "Later phases (TBD)" (Chris, 2026-11-15)
- [x] Chris decided to release instead of demoing from a deploy preview:
      v0.2.0 released 2026-11-13 (c4c90f1, everything since v0.1.0: PRs
      #1–#16). Netlify's production deploy built c4c90f1 ("release: v0.2.0")
      and is live at https://ogc-website.netlify.app (still noindex).
- [x] v0.3.0 released 2026-11-19 by Chris (a0fb9a9, PRs #17–#29). Netlify's
      production deploy built a0fb9a9 and is ready; the new pages and the
      Women page change load on the live site, which still sends noindex.

## SEO and discoverability (2026-11-13, branch `seo-discoverability`)
Chris's 5-phase brief. Phase 1 inventory approved. See docs/seo-audit.md
(findings and questions), docs/redirect-map.md, docs/seo-offsite-checklist.md.
- [x] Indexing: robots.txt Allow + X-Robots-Tag noindex until go-live
- [x] Real 301s in public/_redirects; check-links validates redirect targets
- [x] Sitemap (git-dated lastmod) + canonicals; `site` from Netlify's URL
- [x] Open Graph / Twitter cards (church photo)
- [x] 404 page
- [x] JSON-LD: Church+WebSite (home), Event, BreadcrumbList; check-links validates
- [x] llms.txt (generated; not counted as a win)
- [x] Lighthouse mobile before/after: perf and a11y 100, no regressions;
      go-live mode SEO 100
- [x] Chris answered questions 1–10 on 2026-11-13 (see docs/seo-audit.md). Follow-ups:
      Notion items for the missing facts (due 11-14) and the keyword map (due 11-13);
      separate PRs for the restored Wix sections and the blog-post audit;
      logo concepts (5 options) pending Chris's pick.
- [x] Demo banner on every page plus llms.txt note (demo, not the official site)
- [x] Phone format is now (517) 627-7112 everywhere
- [x] Merged as PR #18 (2026-11-14), then #19 (restored Wix sections) and
      #20 (blog-post audit).
- [x] Cutover redirects: 27 Wix pages + 25 blog posts, with check-links
      guards for duplicate sources and sources that are real pages → PR #21
      (merged 2026-11-15). Held back for Chris: Sunday School ×9, leap-day-lunch,
      womens-new-year-breakfast, festival-of-prayer, we-are-hiring, reading
      plan, `/blog-feed.xml` (recommended: 404).
- [x] Titles and descriptions from the approved keyword map (Chris approved
      in Notion, 2026-11-14): `seoTitle` ≤ 60, `description` ≤ 160, plus a
      test that times in descriptions match site.json → PR #22 (merged
      2026-11-15).
- [x] Go-live mode drops every demo label and `/content-status`; the go-live
      build warns (doesn't fail; Chris, 2026-11-15) while any section is a
      placeholder (33 on 2026-11-15); so does `npm run release` once the
      live site is indexed
- [ ] Before go-live: replace the placeholders (the build lists them); sign
      off draft copy; privacy/photo policy (or leave the footer line out);
      Netlify form notifications to the office; favicon/logo (Chris picking;
      round 4 adds terracotta seals)

## Review system (set aside 2026-11-15)
Chris wants reviewers to comment on the demo (point at a section, element or
highlighted text), with comments becoming a to-do list whose items jump to
the content. Decided: our own build on Netlify Functions + Blobs; shared link
+ passcode, no accounts; only Chris closes items; off at go-live. Built as a
reusable public package, `chowie/review-layer` (local checkout
`~/Documents/projects/review-layer`). Plan:
`~/.claude/plans/zazzy-munching-aurora.md`.

**Set aside (Chris, 2026-11-15)** to focus on finishing the website; reviews
are manual for now. Not abandoned. The site integration (PR #23: the
function, netlify.toml `[functions]`, the deps, build-release.sh shipping the
tag's functions and node_modules, docs) is kept on branch
`feat/review-layer-integration` and was removed from main by reverting #23.
To pick it back up: revert that revert (or merge the branch), have Chris set
the passcodes, then continue below.
- [x] review-layer v0.1.0 (tagged a40f53d): API handler, memory + Blobs
      stores, seed merge, anchor matching, CLI; 16 tests
- [x] PR #23 merged, then set aside (see above)
- [ ] Later: passcodes, verify on a preview (curl 401 / 403 / 201 + CLI),
      review-layer v0.2.0 (overlay, search-listing panel, to-do list UI,
      `?review=<id>` deep links, review-layer#1), then ogc PR B (loader,
      `/review` page, `seed.json`, docs)

## Later phases (TBD)
Ideas Chris still wants, set aside on 2026-11-15 so the focus stays on
finishing the website. Don't start these until Chris brings them back.
- [ ] **Plan Your Visit mode** (Chris, PR #11 comment; needs refinement
      before building). Clicking Plan Your Visit turns it on; while
      the visitor browses, they can add things to a custom itinerary (e.g.
      Sunday School for their kids, a class, talking to a specific person, or
      meeting someone while they're there). Anything that involves a specific
      person must reach the office so it can be coordinated. Open questions:
      where the itinerary is kept, how it's sent (likely with the visit
      form), and who receives and coordinates it. Tracked as a research task
      in Chris's Notion Work Items.
- [ ] **Review system:** see "Review system" above (branch
      `feat/review-layer-integration`).

## Logo + palette: P3 (2026-12-07, branch `feat/a1-logo`)
Chris picked **P3** (round 5: A1 with plum on the diagonal: slate top left,
plum top right and lower left, terracotta lower right, white cross). He
first said A1, then corrected to P3 after looking at the images again; PR #32
was built with A1 and switched to P3 in its third commit. Leadership approved replacing coral with terracotta.
Scope: the whole site plus the asset files.
- [x] Asset files in `public/brand/` (lockup + mark: colour, on-dark,
      one-colour slate, reversed white; SVG + PNG) with a README
- [x] Favicon set: `favicon.svg`, `favicon.ico` (16/32/48),
      `apple-touch-icon.png` (180, full-bleed slate), `theme-color`
- [x] Header and footer: the on-dark lockup replaces the text wordmark
- [x] Palette: `--coral*` tokens renamed `--terracotta*`, values from round 3
      (`#de7356` fill, `#f0957a` fill on dark, `#a94b32` text, `#f2a088` text
      on dark); all contrast pairs re-checked
- [x] JSON-LD `logo` on the Church node (the "no logo yet" note goes)
- [x] README, CHANGELOG, screenshots re-shot
- [x] `npm run verify`, PR, preview, code review: PR #32, merged 2026-12-07
      and released in v0.4.0
- Header: the lockup is 2.5rem tall on desktop, and the menu gaps shrank
  (1rem to 0.75rem; 1.5rem to 1rem before Give) so logo + menu + button fit
  the 72rem container (it overran by ~33px otherwise).
- Generator scripts and all concept rounds backed up outside /tmp to
  `~/Documents/projects/voneida/ogc-logo-source/` (not in the repo).
- Print kit for Aaron Lonsway (t-shirt tests): sent by Chris via Google
  Drive on 2026-12-07; local zip deleted (unzipped copy in
  `ogc-logo-source/share/ogc-logo-P3-print-kit/`).
- [x] /contact: the Send Message button overlapped the "Office Hours" heading
      (the copy's first `##` lost its top margin to `.prose h2:first-child`).
      Fixed on `fix/contact-form-overlap`: `.prose + .prose` gets a
      section's top margin (PR #34, merged 2026-12-09; not yet released). /plan-your-visit uses the same layout; no visible
      change there (the map's margin already made the gap).

## Review
### Phase 1 (2026-10-28)
Verified: `astro check` 0 errors; team sorts by displayOrder (missing → last);
past events hidden; `slug:` pins URL; 151-char shortBio fails build with a clear
message; noindex meta + `Disallow: /` by default, flipped by
`PUBLIC_ALLOW_INDEXING=true`. Pages are unstyled markup only.

### Phase 2 design (2026-10-28)
Palette sampled for mood only (slate #3f4359, plum #6a4e77, coral #ff6a48),
coral adjusted for WCAG contrast (dark ink on coral; #b83e25 for coral text).
Display font: Unbounded (OFL, self-hosted via Fontsource) stands in for the
template's wide bold caps. Hero uses a CSS gradient placeholder, no images.
Nothing copied from the template's code, images or text. No horizontal
overflow at 375px on any page. Lighthouse accessibility 100 on all six pages
(mobile + desktop).

## Stopped Here
2026-12-09: v0.4.0 (PRs up to #32, the P3 logo) is live at
https://ogc-website.netlify.app, still noindex. Merged since, waiting for
the next release: #33 (task notes) and #34 (/contact spacing fix, under
`[Unreleased]` in CHANGELOG.md). Nothing else is in flight. The review system is set aside
(branch `feat/review-layer-integration`; see "Review system"); focus is on
finishing the website, with reviews handled manually.
Every change: branch → PR → Netlify preview + PR checks → Claude review →
Chris merges (see CLAUDE.md). Exception: the sermon import's bot PRs merge
themselves after `npm run verify`. Independent PRs can run in parallel
worktrees (plan and retro in .claude/orchestration/, git-ignored); a PR that
depends on an open PR waits until that one merges.
Content needing confirmation goes on the content review list ("Content
review" list above), in the same PR as the content.
Chris's open decisions: the Home and Our Beliefs descriptions (separate
step), the held-back blog posts and `/blog-feed.xml`, Give page missionary
blurbs vs the verbatim Missions page. Logo decided 2026-12-07: P3 + terracotta
palette (see "Logo + palette: P3").
Later phases (TBD, don't start): the Plan Your Visit mode and the review
system. Other candidates: real content from the `needs:` lists (see
/content-status). Still open from the content rewrite: pastor tenure, the
membership class steps, the hero photo. Re-shoot docs/screenshots/ after
visual changes.
