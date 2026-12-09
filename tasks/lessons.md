# Lessons

Rules from corrections, so the same mistake doesn't happen twice. When a
rule becomes part of the standing workflow it moves to CLAUDE.md and only a
one-line pointer stays here. Project gotchas (hooks, nvm, GITHUB_TOKEN PRs)
are in CLAUDE.md's Gotchas section.

- Preview URL with every PR (2026-11-12) → CLAUDE.md step 7.
- Don't push to a merged PR's branch (2026-11-12) → CLAUDE.md step 7.
- A bypass reaches further than it looks: the admin bypass covers pushes
  *and* merges, and Claude acts as admin (2026-11-12) → CLAUDE.md steps 1, 6.
- **Run a command before documenting it** (2026-11-12): a documented one-liner
  parsed `ls` output, and `ls` is aliased with color codes in Chris's shell,
  so the path broke. Use a glob (`printf '%s\n' dir/v22.*`) or `command ls`.
- **Production functions come from main's checkout** (2026-11-14): Netlify
  bundles `netlify/functions` from the clone it built in, not from the tag
  build-release.sh builds, so the script must copy in the tag's functions
  *and* node_modules. Any new build-time input needs the same check.
- **Kill switches fail closed on a variable we control** (2026-11-14):
  `PUBLIC_ALLOW_INDEXING` may not reach the Functions scope, so the review
  API is off whenever its passcode is unset, not only when indexing is on.
- **Test fact checks against real copy first** (2026-11-14): the first
  description test failed on "9:30" without "a.m."; run new content tests
  against every file before trusting the rule, and prove they catch a change.
- **Astro's content cache ignores function options** (2026-11-15): rendered
  Markdown is reused unless the config's plain values change, so a Markdown
  plugin option set from an env var gave stale output after switching modes.
  Test both directions (demo → go-live → demo) without clearing caches; a
  per-mode `cacheDir` fixed it.

## Verbatim quotes: don't carry the source's typos onto the website (2026-11-12)
Quoting the Operating Procedures word for word kept "To BEcome", and Chris
flagged it as a typo. Rule: for adopted church text, keep the wording but fix
plain typos and odd capitalization, and list each fix in the PR body. The one
exception is the statement of faith: change it only with elder approval.

## Show the pick back before building on it (2026-12-07)
Chris said "P1", then "A1", and I built the whole site change on A1. After
looking at the images again he wanted P3 (A1 with plum on the diagonal).
Codes on a review sheet are easy to misread. **Rule:** when a visual choice
is named only by its code, show that option's image in the reply ("This
one?") before building on it.

## Check the PR is still open before pushing review fixes (2026-12-09)
Chris merged #37 while its code review was still running, and I pushed the
review fixes to the merged branch, which CLAUDE.md forbids. **Rule:** before
pushing fixes to a PR branch, run `gh pr view <N> --json state`. If it's
merged, start a new branch from an updated `main`, cherry-pick the fixes,
open a new PR, and reply on the old threads with a link to it.
