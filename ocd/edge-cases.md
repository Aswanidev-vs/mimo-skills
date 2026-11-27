# Edge-case probes

Used in step 5 of the pass. Pick the 3-4 probes that fit the change and actually try them: run the code, write a quick test, or trace the path line by line. Thinking "that would probably work" does not count.

## Always ask

- Empty input (empty string, empty list, zero, null/undefined, missing field)
- Maximum input (very long string, huge list, large number, big file)
- Malformed input (wrong type, bad encoding, unexpected shape, extra fields)
- A dependency fails (network error, timeout, 500, file missing, permission denied)
- It runs twice (retry, double click, duplicate request, re-run of a script)

## By kind of change

**Functions and logic**
- Off-by-one at the first and last element
- Negative numbers, zero, floating point rounding
- Time: timezones, DST, month ends, leap days, clock skew
- Unicode, whitespace, case differences

**APIs and backend**
- Missing or invalid auth; a user acting on another user's data
- Validation at the boundary: types, ranges, lengths, required fields
- Pagination edges (empty page, last page, page past the end)
- Idempotency of retried writes; partial failure halfway through
- Error responses leak no secrets or stack traces

**Async and concurrency**
- Two calls racing; out-of-order responses; stale results overwriting new ones
- Unhandled promise rejections; missing await
- Cleanup on cancel, unmount, or shutdown (timers, listeners, connections)

**Data and storage**
- Migration on existing data, not just a fresh database
- Null or legacy values in old rows
- Index or query behavior with many rows (N+1, unbounded queries)
- Transactions: what is left behind if step 2 of 3 fails

**CLI and scripts**
- No arguments, wrong arguments, `--help`
- Paths with spaces, missing files, no permissions
- Safe to re-run; destructive actions confirm or support dry-run

**Frontend runtime**
- Data still loading, data failed, data is empty
- Undefined or missing nested properties
- Server/client mismatch (hydration), stale cache, back/forward navigation
- Large lists (rendering cost), rapid input (debounce), unmount mid-request

**Security basics**
- Untrusted input reaching a query, shell command, file path, or HTML
- Secrets or tokens in code, logs, or client bundles
- Permission checks done server-side, not only in the UI

**Performance quick look**
- Work repeated inside loops or renders that could happen once
- Unbounded growth (arrays, caches, listeners)

## Recording results

For each probe tried, note it in one line in the report: what was tried and the outcome. If a probe exposes a bug, fix it (within the pass limit) and re-run the probe. If you could not try one that mattered, list it under "Not verified".
