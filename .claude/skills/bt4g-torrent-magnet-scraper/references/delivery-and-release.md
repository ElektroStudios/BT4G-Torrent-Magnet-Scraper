# Delivery, documentation, release and Git

## Changes and packaging

- Preserve the user's uncommitted changes and supplied baseline. Use Git status/diff when available; the archive may contain local files absent remotely. Do not fetch/pull/reset/clean automatically, replace unrelated files from GitHub, or assume branch HEAD includes uncommitted work. Report the exact revision actually inspected and any differences/limitations.
- For requested archive delivery include only new/modified files unless the user explicitly requests a cumulative or full ZIP. Preserve exact repository-relative paths, case, BOM and line endings. Include necessary project/solution/resource entries and dependencies of the change. Verify ZIP CRC, file list and intentional deletions/renames; describe deletions separately rather than pretending extraction removes files.
- Exclude `.git`, `.vs`, bin/obj, packages, caches, personal configs, search history, result files, user browser data, credentials, private notes and personal conversation references from normal code deliveries or commits. The owner may request private notes as a distinct local skill artifact; never automatically stage them. Do not change ignore rules without approval.
- Never commit, push, tag, publish, upload artifacts, register software or make releases without explicit authorization. Provide an English commit title and body summarizing actual changes and verification; the user performs the commit. No token, credential or private URL in the body.
- When maintaining skills, update the shared technical files in both installed copies and verify exact byte parity. Preserve intentionally private notes separately; do not include them in the technical comparison or treat them as required reading. Never add provider-specific tooling requirements to the shared skill.

## Versions and documentation

Current inspected release is 1.2.0.0. Both AssemblyVersion and AssemblyFileVersion are in `Source/BT4G Torrent Magnet Scraper/My Project/AssemblyInfo.vb`. Update these and `Docs/CHANGELOG.md` coherently for an authorized behavior change or bugfix release. Respect the user's requested version/commit boundary. Tests-only, documentation-only and skill-only work do not bump application version by default. Keep the current changelog heading and bullet conventions and accurate descriptions of shipped behavior; never add unimplemented features or unsupported guarantees.

Update README and the distributed HTML manual when configuration, safety behavior, output or supported platform changes. Preserve existing license, credits, badges and funding links. Examples must be lawful, harmless and synthetic; do not embed real searches, sensitive blocklist entries, private output or access-bypass instructions. Keep security limitations clear: a keyword filter does not prove legality or content safety.

## CI and distribution

- `.github/workflows/build.yml` uses Windows, SonarQube Cloud, NuGet restore and MSBuild against the `.slnx`. `appveyor.yml` uses Visual Studio 2026, Release build and test commands, then archives application binaries while excluding test binaries. Verify current scripts and x64 properties rather than relying on historical comments. A successful CI build is not a test result.
- Preserve existing CI secrets references and pinned actions; never print secrets, upload local artifacts or change exclusion patterns to hide defects. Do not clear the user's global NuGet caches as a default verification step merely because CI does so.
- The installer source resides in `# Inno Setup source-code.zip`. Do not execute it, regenerate it, alter installed applications or modify dependencies unless the user explicitly requests installer work. If release preparation requires changes, inspect the actual installer configuration, confirm application version and x64 payload, and ensure the mandatory resource and config/manual assets are present; exclude tests and private data.
- Final report in Spanish by default, code/docs/commit text in English. Distinguish static checks, compilation, test execution, Windows-only limitations and findings awaiting reproduction. Do not claim a package, browser or test run succeeded if not executed.
