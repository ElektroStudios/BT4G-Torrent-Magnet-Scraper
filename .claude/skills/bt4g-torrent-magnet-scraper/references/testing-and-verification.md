# Tests, build and verification

## Existing infrastructure

The solution contains an SDK-style `BT4G Torrent Magnet Scraper.Tests` project targeting net48/x64, with MSTest 4.5.3 and Microsoft.NET.Test.Sdk 18.12.0 in the inspected revision. The application grants `InternalsVisibleTo("BT4G Torrent Magnet Scraper.Tests")`. Do not switch frameworks to xUnit or modern .NET as an incidental cleanup. The historical count of 180 cases is not a current measured execution result.

| Test file relative to the test project | Purpose |
| --- | --- |
| `ScraperHelper/ConfigAndHistoryTests.vb` | config/history sets, missing file, append and round trip |
| `ScraperHelper/FilteringTests.vb` | substring matching, whitespace, takedown classification |
| `ScraperHelper/HtmlParsingTests.vb` | synthetic HTML, missing nodes, malformed values |
| `ScraperHelper/UrlBuildingTests.vb` | offline composition and argument validation |
| `ScraperHelper/OutputTests.vb` | safe names, local append, single BOM and invalid input |
| `ScraperHelper/FormattingTests.vb` | console width, text display and helper contracts |
| `TorrentSearchResultTests.vb` | immutable holder and argument checks |
| `ShippedConfigFilesTests.vb` | distributed config format and intentional whitespace |
| `DevCase/IWebDriverExtensionsTests.vb`, `DevCase/UtilWebTests.vb` | offline classification and malformed log input |
| `DevCase/UtilSeleniumTests.vb`, `DevCase/MiscellaneousTypesTests.vb` | local cache trees, environment result and Win32 lifetime |
| `Infrastructure/HtmlFixtures.vb`, `Infrastructure/TemporaryDirectory.vb` | reusable synthetic input and isolated file fixtures |

## Regression strategy

- Use existing MSTest attributes and data-driven tests; keep expected results independent of the implementation. Use explicit VB types, English names and clear Arrange/Act/Assert. No real site requests, Selenium launches, personal profiles or actual magnet downloads in unit tests.
- Test mandatory resource availability/strict decoding/effective nonempty set and precedence using harmless stand-ins. Do not duplicate its real content in fixtures or failure output. Add tests for the actual resource binding without printing its terms. The current v1.2 safety boundary deserves direct coverage, not just tests of generic matching.
- Check config missing/empty/whitespace/comment behavior, case-sensitive set deduplication vs case-insensitive matching, and output safety with synthetic inputs. Use exact bytes when checking BOM and persistence. Simulate I/O failure and verify in-memory state, counters and disk content; never weaken assertions to green.
- Include malformed HTML and numeric overflow, filename collision/containment, lifecycle disposal and ordinary failure/cancellation tests for affected code. Test ownership with fake or disposable test processes, not the user's process tree. Preserve existing Windows-only categorization and justify any skipped tests.
- Scope environment-variable changes and restore their original values even on failure. Use a fresh temporary directory per test, dispose streams, avoid shared temp paths and avoid cleaning directories you do not own. Do not run `Program.Main` in the test process because it calls Environment.Exit and may launch a browser.

## Windows verification commands

Run from the actual repository root in a Windows developer shell with a compatible Visual Studio/MSBuild, .NET Framework 4.8 targeting pack, .NET SDK/test host and package restore available. Confirm MSBuild supports `.slnx` and x64. Inspect actual tool versions and source paths first. These examples are instructions for a future authorized verification, not claims that they ran when this skill was authored.

```powershell
$solution = 'Source/BT4G Torrent Magnet Scraper.slnx'
$testProject = 'Source/BT4G Torrent Magnet Scraper.Tests/BT4G Torrent Magnet Scraper.Tests.vbproj'
& msbuild $solution /restore /p:Configuration=Release /p:Platform=x64 /m
if ($LASTEXITCODE -ne 0) { throw 'Solution build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('BT4G-Tests-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
& dotnet test $testProject -c Release -p:Platform=x64 --logger 'trx;LogFileName=BT4G.trx' --results-directory $results
if ($LASTEXITCODE -ne 0) { throw 'Test command failed; inspect the test output and TRX.' }
```

If `msbuild /restore` is unavailable or incompatible, use the actual CI restore method and report the limitation; do not invent SDK paths or silently install tools. Do not assume the CI cache or a previous build matches the current worktree. Build in Debug too when changing `#If DEBUG` logic or configuration-specific paths, if authorized. Do not use `--no-build` except after verifying the exact tested artifacts were built from this worktree with the same configuration/platform.

Inspect the fresh TRX and runner summary; check nonzero executed cases, passed, failed, skipped/not-executed, aborted and inconclusive outcomes separately. A zero exit code alone is insufficient. Report runner exit code and real counts; if reports disagree or are absent, do not claim a complete pass. Do not overwrite or reuse old results. A Windows-only skip on Linux is a limitation, not a pass. For static-only requests do not restore, compile or run tests at all.

A temporary modern-.NET port of selected test sources may provide additional evidence only if authorized and accurately described. It is not net48/x64 runtime verification, and it must not be committed as a replacement project. Preserve native Windows tests for actual Windows execution. If tooling is missing, provide honest static analysis and exact follow-up commands, not fabricated counts.
