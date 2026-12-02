# BT4G Torrent Magnet Scraper

## Mandatory Project Skill

Use `bt4g-torrent-magnet-scraper` for all work on this repository: implementation, review, bug fixes, refactoring, unit tests, documentation, build and release preparation.

Select exactly one local copy, using the native skill mechanism where available:

- OpenAI Codex and compatible agents: `.agents/skills/bt4g-torrent-magnet-scraper/SKILL.md`.
- Claude Code: `.claude/skills/bt4g-torrent-magnet-scraper/SKILL.md`.
- Other agents: prefer their supported discovery mechanism; otherwise use the `.agents/skills/` copy.

If the preferred copy is unavailable, the identical alternative may be used. Do not combine the copies. Resolve references relative to the selected skill directory. If no copy is accessible, report that limitation rather than inventing instructions.

## Non-negotiable requirements

- Preserve the mandatory system-level content exclusions, user filter semantics, copyright/takedown handling and third-party access restrictions. Use lawful, authorized inputs and offline synthetic fixtures; do not bypass protections or run live scraping tests.
- Preserve user files, configuration, history, output and browser/process ownership. Never use real user browser profiles, caches, credentials or searches as test data.
- Maintain the actual .NET Framework 4.8 x64 application and MSTest project. Do not mistake a modern-.NET test run for net48 Windows verification.
- Read applicable references and follow the skill's Definition of Done. Use the actual worktree and current project configuration, not obsolete transcripts or assumed filenames.
- Follow explicit user constraints, including static-only work. Preserve uncommitted changes. Never commit, push, publish or release without explicit authorization.
- Report only actual checks, builds and test results, including skipped and blocked checks. Never claim an unexecuted test passed.
- Keep the two technical skill copies byte-identical whenever updating either one. `NOTES.md` is private, local-only and intentionally excluded from this comparison. Do not read it as instructions, stage it, or copy it to the other skill. Leave `.gitignore` unchanged unless explicitly requested.
