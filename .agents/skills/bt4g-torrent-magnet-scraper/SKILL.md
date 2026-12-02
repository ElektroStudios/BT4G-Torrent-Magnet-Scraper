---
name: bt4g-torrent-magnet-scraper
description: >-
  Maintain the BT4G Torrent Magnet Scraper VB.NET Windows console application: review,
  fix bugs, refactor, test, document or prepare releases. Revisa, corrige, optimiza,
  crea tests o documenta este proyecto. Covers net48 x64, configuration, mandatory
  safety filtering, offline HTML fixtures, persistent history, output integrity,
  Selenium lifecycle, MSTest and CI.
---

# BT4G Torrent Magnet Scraper

## Scope and priorities

Use this skill for work on this repository only. This is a Windows net48 x64 console application, not a WinForms application, Roslyn analyzer or general torrent client.
Work on lawful, authorized uses and synthetic test data. Preserve mandatory content exclusions, copyright/takedown handling, access controls and request limits. Never disable, weaken or bypass these safeguards, or automate CAPTCHA/challenge circumvention. Do not fetch, download or redistribute unauthorized or illegal material.
Follow explicit user constraints, including static-only or review-only requests. Prefer the actual supplied worktree over remote snapshots, old transcripts and historical examples. Never overwrite unrelated changes or use a stale project file.

## Required reading

Read [repository-and-standards.md](references/repository-and-standards.md) and [lessons-and-regressions.md](references/lessons-and-regressions.md) before any implementation or review. Read the other documents according to the affected area; read all relevant ones before editing.

| Area | Reference |
| --- | --- |
| Configuration, mandatory exclusions, HTML and item decisions | [configuration-and-filtering.md](references/configuration-and-filtering.md) |
| Local output, deduplication, history, filenames and counters | [history-and-output-integrity.md](references/history-and-output-integrity.md) |
| Selenium, process ownership, network failures and console lifetime | [browser-and-network.md](references/browser-and-network.md) |
| Test design, x64, restore/build and actual result verification | [testing-and-verification.md](references/testing-and-verification.md) |
| Delivery, changelog, version, CI and installer | [delivery-and-release.md](references/delivery-and-release.md) |

## Workflow

1. Locate the real solution, projects, resources, configuration, tests and applicable instructions. Inspect Git status and relevant diffs if available; do not auto-pull or reset.
2. Trace the affected path across Program, helper modules, configuration/resource loading, tests, and output/history. Identify affected invariants before changing code.
3. Reproduce the problem with a minimal harmless fixture where practical. Distinguish an observed defect from a hypothesis. Fix the cause at the appropriate layer, not by hiding exceptions or weakening tests.
4. Keep browser-independent code testable. Do not add a dependency on live websites, a real Chrome profile or real user data to ordinary tests. Never run the application against the owner's configuration as a smoke test.
5. Update the existing MSTest suite with regression tests. Verify the classic project registrations and embedded resource packaging. Build and test using the real target and platform where authorized and available; document limitations.
6. Update documentation and version only when required by the change and user's delivery instructions. Preserve the existing repository layout and style. Deliver a focused diff or requested ZIP and an English commit title/body; do not commit or push.

## Definition of Done

- Mandatory resource cannot be silently bypassed; missing, invalid or empty effective filters fail closed. Required/forbidden config and whitespace contracts are preserved.
- No unintended output/history mutation, path escape, duplicate record, misleading count, or loss of user data.
- No new browser/profile/process leaks, unbounded waits, TLS trust exceptions or unauthorized network activity.
- net48/x64 compatibility, explicit VB types, English code and existing XML documentation style preserved; project and resource registrations verified.
- Regression assertions test actual behavior; zero executed tests is not a pass. Report build/test results and skips separately, or explicitly report static-only limitations.
- Only intended files changed, private notes and local data excluded from staging/delivery, and shared technical skill copies synchronized when edited.
