# Lessons, regressions and investigation backlog

## Evidence and timeline

Use the current worktree as the source of truth. This document consolidates the supplied historical design conversation, current v1.2 code/CHANGELOG, and commit messages from `main` up to `fc92f3b28cd2be6350425a3f202ef05f18262ce1`. No historical test result is a current verification.

| Historical evidence | Permanent lesson |
| --- | --- |
| `a283ce3` (2026-11-08): v1.1 unit tests and fixes | Keep browser-independent logic in ScraperHelper, data holder and MSTest suite; preserve regression coverage. |
| `7661298` (2026-11-10): migrate to PackageReference and fix binding conflicts | Do not overwrite modernized project references with older packages.config or stale project files. |
| `6e04ad2` (2026-11-10): Sonar warning fixes | Do not reintroduce warnings or conceal them via unjustified suppressions. |
| `2694a1a`, `828bc5a`, `afd0189`: TorrentSearchResult changes | Preserve the latest class and validation rather than rebuilding from historic code examples. |
| `c18652c` (2026-11-15): mandatory illicit-content filter and package updates | Mandatory filter is independent of user config; keep resource packaging, fail-closed behavior and precedence. |
| `3e4451d`, `fc92f3b`: changelog and installer updates | Respect current v1.2 and packaging; do not release or version bump just to update skills. |

## Regressions fixed during v1.1/v1.2

- Timeout argument passed in milliseconds instead of seconds; use explicit units and bounded waits. Do not work around access restrictions to make a wait succeed.
- Optional config missing: warning followed by reading a nonexistent file; preserve optional behavior and required-file validation.
- Filesystem separator mistakenly used in a URL; keep URI and path logic distinct.
- HTML entity text leaked into parsed fields; retain decoding, malformed-input handling and offline tests.
- Invalid Windows output filenames and reserved device names prevented saving; preserve safe names and add collision tests when relevant.
- Overflow while parsing result counts; preserve TryParse and graceful invalid-count handling.
- Index alignment broke at formatted thousands separators; width must reflect displayed total.
- Missing parent folders for local output/history; preserve creation and I/O error propagation.
- Config whitespace was deliberate, especially leading-space keyword matching; never trim everything as cleanup.
- Historical tests ran on a temporary net8 host and one Win32 test was skipped. This is not a current net48 result. Current test framework is MSTest 4.5.3; old transcript lists 4.5.2.

## Current static risks (not fixed by creating this skill)

These are investigation priorities, not permission to change unrelated code. Confirm with focused tests and current source before modifying anything.

1. **High — mandatory resource integrity:** source bytes are not strict UTF-8 but Resources.resx declares UTF-8. `LoadMandatoryKeywords` rejects raw blank text but not a comment-only effective set. Verify decoding, nonempty effective content and compiled-resource binding; fail closed. Confirm constructor comparer is actually a comparer (the current initializer passes a StringComparison enum), and do not rely on constructor overload selection or implicit conversions. Do not reveal resource vocabulary.
2. **High — TLS and credentials:** `NetworkHelper.GetUrlStatusCodeAsync` unconditionally accepts certificates and enables default credentials. Verify usage, remove insecure trust overrides in an authorized security fix and avoid ambient credential forwarding.
3. **High — durability:** `AppendUrlToHistory` modifies memory before persistence, and output/history writes are not transactional. Test I/O failures and restarts; preserve files and define retry semantics rather than claiming exact-once delivery.
4. **Medium — counters/exit:** per-item exception handler logs without incrementing failed count. Verify terminal counters and exit codes. `Environment.Exit` on fatal path may bypass cleanup; audit lifetime independently.
5. **Medium — process and timeout ownership:** driver/service creation, native handler cleanup and exceptions in Finally need focused review. Never terminate unrelated browser processes or perform a live scraping stress test.
6. **Medium — paths and collisions:** sanitization may map different search terms to one filename. Verify containment, length and collision behavior if modifying output path logic. Do not claim collision-free naming from sanitization alone.
7. **Low — project metadata:** stale packages.config comment remains in SDK test project despite PackageReference migration. Historical dependency versions and test counts are not current requirements. Read actual project definitions first.
