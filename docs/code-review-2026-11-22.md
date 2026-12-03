# Code review — 2026-11-22

## Scope

No scope argument was given. The `cv` working tree is clean (everything committed), so per the scope rules this reviews the whole project, concentrated on the files changed in this effort: the four privacy pages, `PrivacyLayout.astro`, CI/Dependabot/mise configuration, READMEs, and the cross-repo edits made alongside them (`forma` privacy widget and manifest query, `minesweeper` policy markdown, `teditox` comment removal). The `forma` and `minesweeper` repos contain unrelated uncommitted work; only the parts that affect claims made by files in this repo were inspected.

## Findings

### 1. `launchUrl` failure is an unhandled async exception, and the tap gives no feedback

- **Severity:** medium
- **Category:** Error handling and failure modes
- **Location:** `~/Documents/github/forma/lib/ui/core/forma_privacy_policy.dart:31-40`
- **Problem:** `onTap` fires `unawaited(_open(context))`. `launchUrl` does not only return `false` — it throws `PlatformException` when no handler exists or the platform channel fails (common on Linux without `xdg-open`, or Android with no browser). The throw escapes into the zone as an unhandled async error, and even the `false` path only writes a log line. The user taps "Privacy policy" and nothing visible happens.
- **Proposed solution:** Wrap the `launchUrl` call in `try`/`catch`, log via `FormaLogger().error(error: ..., stackTrace: ...)` per the repo's logging rule, and surface a failure message (a `SnackBar` needs a `ScaffoldMessenger` captured before `navigator.pop()`, or a `FormaText`-based inline message). Teditox's `_launchUrl` in `about_screen.dart` already shows a snackbar on failure and is a working pattern.

### 2. MineSweeper policy understates what Crashlytics receives

- **Severity:** medium
- **Category:** Safety and security (misleading disclosure)
- **Location:** `website/src/pages/minesweeper.astro:70-76` (and the mirrored `~/Documents/github/minesweeper/docs/privacy-policy.md`)
- **Problem:** The page says Crashlytics receives "fatal Flutter errors, and errors from Google sign-in". The current `minesweeper` source (`lib/main.dart:44-49`) also sets `PlatformDispatcher.instance.onError`, recording **every uncaught async/platform error as fatal**, and `lib/src/state/user.dart:50` records sign-out failures too. Play requires the policy to comprehensively disclose collection; this wording is narrower than the code.
- **Proposed solution:** Change the sentence to: Crashlytics receives crash reports and uncaught errors (with error details and stack traces), plus sign-in/sign-out failures. Apply the same edit in both copies.

### 3. Duplicate `id="en"` on every privacy page

- **Severity:** low
- **Category:** Bugs / edge cases (invalid HTML)
- **Location:** `website/src/layouts/PrivacyLayout.astro:27` plus `website/src/pages/{forma,minesweeper,aquapact,teditox}.astro:18`
- **Problem:** The layout wraps the slot in `<div id="en">`, and each page now also emits `<section id="en">`. Duplicate IDs are invalid HTML, and the `English` anchor (`#en`) resolves to the layout wrapper instead of the English section. Behaviour is close enough to look fine, which is why `astro check` and the build pass.
- **Proposed solution:** Rename the page sections to `id="policy-en"` / `id="policy-es"` and update the two anchor hrefs, or drop the `id="en"` from the layout wrapper (nothing styles by that ID; the classes carry the styling).

### 4. MineSweeper policy is pinned to a manifest detail already being removed

- **Severity:** low
- **Category:** Maintainability / misleading behavior risk
- **Location:** `website/src/pages/minesweeper.astro:64-68`
- **Problem:** "The release manifest still contains a Play Games app id" is true of the committed manifest, but the uncommitted working tree in `~/Documents/github/minesweeper` deletes that `meta-data`. The sentence becomes false the moment the next build ships, and it adds nothing a user needs.
- **Proposed solution:** Keep only "This version does not submit scores to Google Play Games." and delete the manifest sentence in both copies.

### 5. The MineSweeper policy exists in two repos with no sync mechanism

- **Severity:** info
- **Category:** Maintainability
- **Location:** `website/src/pages/minesweeper.astro` and `~/Documents/github/minesweeper/docs/privacy-policy.md`
- **Problem:** Two hand-maintained copies (plus two languages each) will drift; findings 2 and 4 already have to be applied twice. Unlike the CV content, there is no generator keeping them aligned.
- **Proposed solution:** Pick one canonical URL (e.g. `https://sp1ke.dev/minesweeper`) and make the GitHub Pages markdown a short stub that links to it, or generate the markdown from the Astro page content in a script.

### 6. Dependabot does not watch GitHub Actions

- **Severity:** info
- **Category:** Maintainability
- **Location:** `.github/dependabot.yml`
- **Problem:** The four Actions were just bumped by hand; nothing will flag the next major. This is an improvement, not a defect.
- **Proposed solution:** Add a second entry: `package-ecosystem: "github-actions"`, `directory: "/"`, weekly.

## Open questions

- The MineSweeper page claims to describe "the build currently on Google Play". The repo HEAD is `1.2.1+12` ("prepare for next open testing release") with substantial uncommitted changes on top. If the live Play build is older than HEAD, finding 2's wording should be checked against the tag that was actually shipped, not the working tree.

## Summary

The CI, dependency, and docs work is consistent and builds cleanly (`astro check` 0 errors, 6 pages). The real defects are in the newest surface: the Forma privacy launcher swallows/throws on failure without user feedback (1), the MineSweeper disclosure is narrower than the app's crash reporting (2), and all four privacy pages emit a duplicate `id="en"` (3). Findings 4–6 are cheap hardening. No high-severity issues found. Test gap: the Forma launch-failure path and the anchors on the privacy pages have no automated coverage; both were only exercised via build success.

## Resolution (applied 2026-11-22)

- **1** fixed: `forma_privacy_policy.dart` wraps `launchUrl` in try/catch, logs via `FormaLogger().error`, and shows a `couldNotOpenPrivacyPolicy` snackbar (new en/es strings). `flutter analyze` clean, 198 tests pass.
- **2** fixed: Crashlytics wording in `minesweeper.astro` (en/es) now covers uncaught errors and sign-out failures.
- **3** fixed: removed `id="en"` from the `PrivacyLayout.astro` wrapper; each built page now has exactly one `id="en"`.
- **4** fixed: manifest sentence removed from `minesweeper.astro` (en/es).
- **5** resolved upstream: minesweeper commit `b8be1a9` deleted `docs/privacy-policy.md`; its README points at `https://sp1ke.dev/minesweeper`, now the single source.
- **6** fixed: `.github/dependabot.yml` also watches `github-actions` weekly.
- Follow-up: the global `NODE_ENV=production` in `mise.toml` pruned devDependencies during `npm update` and let `astro check` pass silently without the checker. Removed the global env (Astro sets production for builds itself); dev deps reinstalled; `astro check` verified at 0 errors. Astro patched in-range to `7.4.14`, `npm audit` 0 vulnerabilities.
