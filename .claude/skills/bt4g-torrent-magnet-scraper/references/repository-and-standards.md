# Repository and engineering standards

## Verified baseline (not a frozen specification)

- Repository: `ElektroStudios/BT4G-Torrent-Magnet-Scraper`, branch `main`; remote revision inspected: `fc92f3b28cd2be6350425a3f202ef05f18262ce1`.
- The supplied working archive has application version 1.2.0.0. Principal source, project and documentation blobs match that revision after CRLF-to-LF normalization. Local instructions and untracked files can differ. The supplied archive has no `.git` directory; remote commit bodies were obtained through GitHub.
- Windows console application, .NET Framework 4.8, x64, classic VB project with explicit Compile entries; tests are a separate SDK-style net48 x64 project. There is no net8/net10 product target.
- Current dependencies in the main project: HtmlAgilityPack 1.13.1, Selenium.WebDriver 4.52.0, Selenium.WebDriver.ChromeDriver 157.0.8103.7800, System.Collections.Immutable / System.Text.Json / System.Threading.Channels 11.0.0. Test packages: MSTest 4.5.3, Microsoft.NET.Test.Sdk 18.12.0. Re-read project files before changing dependencies; these numbers are observations, not upgrade targets.

## Real paths (repository-relative)

| Path | Role |
| --- | --- |
| `Source/BT4G Torrent Magnet Scraper.slnx` | Solution with x64 platform |
| `Source/BT4G Torrent Magnet Scraper/BT4G Torrent Magnet Scraper.vbproj` | Classic application project |
| `Source/BT4G Torrent Magnet Scraper.Tests/BT4G Torrent Magnet Scraper.Tests.vbproj` | SDK-style MSTest project |
| `Source/BT4G Torrent Magnet Scraper/Program.vb` | Application orchestration, configuration, decisions, counters, console and lifecycle |
| `Source/BT4G Torrent Magnet Scraper/AppGlobals.vb` | Paths relative to application directory, constants and settings |
| `Source/BT4G Torrent Magnet Scraper/helpers/` | ScraperHelper, TorrentSearchResult, NetworkHelper, SeleniumHelper, ConsoleTerminationWatcher |
| `Source/BT4G Torrent Magnet Scraper/DevCase/` | Local Selenium/Web wrappers, environment result and process helpers |
| `Source/BT4G Torrent Magnet Scraper/config/` | Shipped user configuration, not the developer's personal runtime data |
| `Source/BT4G Torrent Magnet Scraper/Resources/Mandatory_Forbidden_Keywords.txt` | Mandatory safety filter source |
| `Source/BT4G Torrent Magnet Scraper/My Project/Resources.resx` and `Resources.Designer.vb` in that directory | Strongly typed resource integration |
| `Source/BT4G Torrent Magnet Scraper/My Project/AssemblyInfo.vb` | Versions and InternalsVisibleTo |
| `Source/BT4G Torrent Magnet Scraper/manual/BT4G Torrent Magnet Scraper Manual.html` | User manual, copied to output |
| `Docs/CHANGELOG.md`, `README.md`, `.github/workflows/build.yml`, `appveyor.yml` | Public docs and CI |
| `# Inno Setup source-code.zip` | Installer source archive (do not unpack/repackage unless required) |

Respect exact case and spaces in paths, especially `helpers` versus `DevCase`. Runtime paths use Windows semantics and are not interchangeable with checked-out paths. Do not rename the solution or assemblies for convenience. New app VB files need explicit `<Compile Include=...>` entries. SDK tests use implicit globbing. Preserve resource entries, copy-to-output settings, binding redirects and test assembly name. Do not revert PackageReference to packages.config because of a stale comment in the test project.

## VB.NET and maintenance rules

- Use `Option Strict On`, `Option Explicit On`, `Option Infer Off` in new hand-written VB files. Existing project-level OptionInfer differs from file-level directives; avoid unrelated project-wide changes. Explicit variable types and qualified types when ambiguity exists.
- English identifiers, messages, comments and XML documentation; follow existing regions, spacing, debugger attributes and Microsoft-style XML documentation. Document added/modified API contracts, including exceptions; do not add decorative separator lines. Tests should use descriptive Method_Scenario_Outcome names and respect existing test style.
- Preserve UTF-8 BOM/CRLF for VB source in the supplied Windows archive; respect Git attributes and actual encodings for other files. Do not blindly transcode configuration or filter resources. For `.md` skill documents use UTF-8 without BOM and LF.
- Prefer fail-fast argument checks, meaningful exceptions, ordinal comparisons for protocol data, explicit units and deterministic results. Keep intended Try-patterns and missing-file behavior distinct from invalid arguments. Do not turn legitimate missing-result cases into exceptions merely for style.
- Keep hot paths simple; avoid needless allocations, unnecessary LINQ or recursive traversal. Use LINQ when it genuinely improves clarity outside hot paths. Avoid broad refactors of vendored DevCase helpers unrelated to the request.
- Use only net48-compatible APIs in the production target. No Span/Memory APIs or modern-only helpers in active net48 paths. Preserve existing conditional branches if useful to the shared helper; a branch compiling on modern .NET is not evidence the active net48 branch works.
- For library-like asynchronous helpers use ConfigureAwait(False) where safe. Do not block on async operations casually; preserve cancellation and disposal. Do not replace native process/console interop with modern-only APIs.
- Maintain clear orchestration in Program and deterministic browser-independent logic in ScraperHelper. Reuse existing helpers/tests rather than creating duplicate implementations. Do not introduce global mutable state into pure helpers.
- Fix warnings through correct code where feasible. Preserve existing narrowly scoped suppressions until reviewed; do not add NOSONAR, NoWarn or analyzer exclusions simply to obtain a green build. Verify the actual configured analyzer and target.
