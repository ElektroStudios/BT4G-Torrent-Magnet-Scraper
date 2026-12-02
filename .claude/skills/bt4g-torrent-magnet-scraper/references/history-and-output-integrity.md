# History, output integrity and console reporting

## Storage contracts

The application stores its history under `cache/BT4G History.txt`, browser data under `cache/chrome user data`, and results under `output/`, relative to the application directory (see AppGlobals). `config/` contains the shipped inputs. Keep these separate from build outputs and test directories; do not alter or upload actual user caches, history, configuration, result files or browser credentials.

- `ParseHistoryLines` trims, ignores blank and comment lines and returns an ordinal-ignore-case set. `LoadUrlsHistory` returns an empty set for an absent file and propagates appropriate I/O errors. Do not reset a valid history or silently lose entries.
- `AppendUrlToHistory` deduplicates keys, creates the parent directory and appends using the specified encoding. Currently it inserts into the in-memory set before the write; failure after insertion may leave memory and disk inconsistent. Treat this as a testable risk. Preserve the first failure and avoid marking an unpersisted entry as durable.
- `AppendMagnetResult` validates its input, creates missing parents and appends using the supplied encoding. Maintain the existing record format and single UTF-8 BOM behavior for new files, and never truncate an existing output file merely to simplify a change. Use fabricated inert records for tests only; never download or launch links.
- Current output and history writes are separate operations. Do not claim exactly-once behavior across crashes or concurrent processes. If touching these paths, define the durable commit/retry semantics and test partial failures, duplicate keys, existing files and restart behavior. Avoid losing existing data during recovery.
- Respect the existing handling of takedown notices as skipped and non-actionable. Do not try another source to recover removed content or bypass that result.

## Windows filename and path safety

`ToSafeFileName` handles invalid Windows filename characters, controls, trailing periods/spaces and reserved device basenames. `GetOutputFilePath` combines a sanitized filename and output directory. Preserve the v1.2 fix for ordinary user search terms containing invalid characters. Do not use platform-specific invalid-character tables alone when tests run on a non-Windows host.

Investigate collisions (distinct input strings can sanitize to the same filename), long names, existing files, Unicode, path traversal and reparse points where relevant. Require resulting paths to remain within the intended output location and never follow a test path into real user directories. Do not silently overwrite an existing unrelated file. Preserve public filename conventions unless the user approves changes; document any conflict policy.

## Counters and reporting

`Program` reports saved, skipped and failed items; the current normal exit status is 0 for no counted failures and 1 otherwise. Count each terminal item once, and distinguish skipped, malformed, failed, and successfully persisted outcomes. An exception in an item's catch block currently logs an error without incrementing the failed count; verify and correct if tasked with reporting. Do not claim a successful run after hidden errors.

`FormatItemIndex` aligns the index using the width of the formatted total (including thousands separators). `ShortenTorrentName` is display-only, never mutate stored data for column width. Retain English console output, existing color meaning and en-US formatting where intentional. Sanitize untrusted control sequences for presentation if required without silently changing underlying record identity. Preserve actual decimal and eight-digit hexadecimal exit-code reporting. Never log cookies, auth data, raw forbidden vocabulary or private search results in diagnostics.
