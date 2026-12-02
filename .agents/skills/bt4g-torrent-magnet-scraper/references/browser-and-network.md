# Browser, network and process lifecycle

## Boundaries

`Program.Main` coordinates startup, the visible Chrome session, processing and shutdown. `SeleniumHelper` wraps navigation; `DevCase/UtilSelenium.vb` handles the local Selenium environment and process helpers. `IWebDriverExtensions.vb`, `ChromeDriverExtensions.vb` and `UtilWeb.vb` are existing shared-code imports. `NetworkHelper.vb` owns connectivity/HTTP helpers. Keep these responsibilities distinct from ScraperHelper's deterministic logic.

This skill is for maintenance, not for evading a third party's security. Respect site terms, permission boundaries, takedowns, CAPTCHA and rate limits. On a challenge, denial or service restriction, stop or report it and require authorized resolution; never add stealth techniques, automated challenge solving, proxy rotation, token harvesting/reuse instructions or alternate routes intended to bypass restrictions. Do not reduce throttling to evade service limits or use live scraping as a test.

Use explicit time units and bounded waits; the historical milliseconds-versus-seconds bug must not recur. Review all timeout conversions and timeout restoration in `SeleniumHelper.NavigateTo`. Ensure cleanup errors in Finally cannot mask the primary navigation failure. A lack of network connectivity, blocked access, timeout and missing HTML are different outcomes. Do not silently retry forever or misreport them as successful.

## Browser environment and ownership

- Preserve the existing Windows x64 environment and verify compatibility of the installed driver/browser pair with the declared Selenium packages. Never download binaries, install a browser or modify user settings just to run ordinary unit tests. Use synthetic cache directory trees for tests of path helpers.
- Keep application-owned browser data separate from a real personal Chrome profile. No tests may touch personal browser sessions or inspect cookies. Do not copy caches into ZIPs, fixtures, logs or support reports.
- Own and dispose only the processes/services created for the current run. Prefer normal driver shutdown; forced termination, if necessary, must be limited to positively identified owned processes and must not kill every Chrome/chromedriver process on the machine. Preserve unrelated browser windows. Track driver service creation explicitly and verify that exceptions and cancellation do not leak it.
- `ConsoleTerminationWatcher` is IDisposable and uses the Win32 `SetConsoleCtrlHandler` API. Keep the delegate rooted for the registered lifetime and unregister it safely. Preserve the native signature, error handling and x86/x64 ABI rules. Cleanup must be bounded and idempotent under repeated events and should not throw across a native callback. Do not test by killing the user's console or real browser.
- `Program.ExitWithMessage` calls `Environment.Exit`; audit fatal-path ordering because it may bypass pending Finally/Using cleanup. Do not invoke Main or an exit helper in the unit-test host. Any separate-process smoke test must avoid real network access and operate on isolated fixtures.

## Network security and failure behavior

`NetworkHelper.GetUrlStatusCodeAsync` currently sets a certificate validation callback that returns True and enables default credentials. These are static findings, not endorsed requirements. If changing this helper, preserve normal TLS trust validation, avoid forwarding ambient credentials to untrusted hosts, bound redirects and timeouts, and use only authorized endpoint tests. Never log cookies or secrets. Test error and cancellation paths without making requests to real services; use local fake responses or injected test seams if necessary.

Treat remote URLs and downloaded tool metadata as untrusted. Do not launch or execute an arbitrary retrieved artifact. Changes to package restore, installer or driver acquisition require verified origins and user authorization where appropriate. Avoid dependency upgrades as a workaround for a logic defect.
