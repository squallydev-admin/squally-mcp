# Changelog

## 0.11.2 — no plan names (unreleased)

No tool or behaviour change; works with the read API 1.0.0-beta.19 and
1.0.0-beta.20.

### Changed

- The vendored document is the read API 1.0.0-beta.20 as of its text-only
  change of 2026-12-05: the `days` parameter of `squally-find-run`,
  `squally-get-test-metrics`, `squally-list-tests` and `squally-list-errors`
  says it must not exceed the organization's retention
  (`settings.retentionDays`) instead of listing plans, and `tier_too_low`
  now tells the agent to contact support@squally.dev instead of naming a
  plan to upgrade to.
- The README no longer names a plan for read keys.

## 0.11.1 — vendored read API 1.0.0-beta.20

No tool or behaviour change; works with the read API 1.0.0-beta.19 and
1.0.0-beta.20.

### Changed

- The vendored document is the read API 1.0.0-beta.20: the project settings
  carry `prCommentsEnabled` for pull request comments (GitHub) and merge
  request notes (GitLab) alike, and `settings.github.prCommentsEnabled` is
  marked deprecated. No tool of this server reads the settings, so no answer
  changes.

## 0.11.0 — errors named as Squally shows them

Works with the read API 1.0.0-beta.19; with a server from before its
additive change of 2026-11-24 too (see Changed).

### Added

- `squally-list-errors`: every error carries `displayTitle` - the title
  Squally shows for it in the Error explorer, on the error's page and in a
  run's Errors tab, the test's own assertion message when it wrote one -
  and `kind` ("Not visible", "Wrong text", "Timeout", or null). The tool's
  description tells the model to name an error by them; `title` stays, the
  older spelling (kind, then locator).

### Changed

- Against a server whose errors carry no `displayTitle` yet, the server
  fills it from `title` and sets `kind` to null, so the answer still passes
  a client's output validation. The only place the server adds to the API's
  JSON; an answer that has the fields passes unchanged.
- The vendored document also carries the read API's other changes of
  2026-11-21 and 2026-11-23: the time-lost descriptions (a failed last
  attempt is lost time too), `category` documented as an enum, and the
  error signature built from the file the error was raised in.

## 0.10.0 — prepared for the official MCP Registry as dev.squally/mcp

No schema or behaviour change; works with the read API 1.0.0-beta.19 like
0.9.1.

### Added

- `package.json` carries `"mcpName": "dev.squally/mcp"`, the name the
  official MCP Registry checks the npm package against, and `server.json`
  describes the server for the registry: the npm package over stdio and its
  environment variables (`SQUALLY_API_KEY`, `SQUALLY_API_URL`,
  `SQUALLY_USE_SYSTEM_CA`).

### Changed

- The README's link to Squally opens the sign-up page with `?src=mcp`.

## 0.9.1 — the full-context prompt named by today's Fix panel

Text only, no schema or behaviour change; works with the read API
1.0.0-beta.19 like 0.9.0.

### Changed

- `squally-debug-failure` names the full-context prompt by where it is in
  Squally today: the text the Fix panel copies under **Fix in your agent,
  Without MCP**. It said "Copy the full context" in the "Debug with AI
  panel", names the app no longer has. The README says the same.

## 0.9.0 — breaking: requires read API 1.0.0-beta.19; tests counted once across Playwright projects

**This version requires the read API 1.0.0-beta.19.** The output schemas of
`squally-list-tests`, `squally-get-test-metrics` and `squally-list-errors`
require `projects` (and the first two `variants`, `medianDurationMs` and
`projectFilter`), so against an older API a client that validates structured
output (the MCP SDK's does) rejects their responses. 0.8.4 against
beta.19 fails too: the output schemas of `squally-list-tests` and
`squally-get-test-metrics` require the `browser` field beta.19 no longer
sends, so a validating client rejects every answer of the two. (0.8.4 sends
`browser` only when the agent passes it - beta.19 answers that with a 400.)
Release it on the day app.squally.dev serves beta.19.

A run counts like Playwright, as before: `squally-find-run`, `squally-get-run`
and `squally-debug-failure` have one result per test and Playwright project.
What is collected across runs counts a test once across its Playwright
projects and names them, as the Squally app does.

### Added

- `squally-get-test-metrics`: `project` (optional) - one Playwright
  project's variant only.
- `projects`, `variants` (each project's own runs, stable, flaky and failed
  runs, time lost and median duration) and `medianDurationMs` on every row
  of `squally-list-tests` and on `squally-get-test-metrics`;
  `projectFilter` echoes the project filter on both.
- `projects` on every error of `squally-list-errors`.
- The server instructions state the counting rule: a run counts like
  Playwright, what is collected across runs counts a test once across its
  Playwright projects, and flaky is a count, not a run status.

### Changed

- `squally-list-tests`: one row per test across its Playwright projects,
  where it was one per project's variant. `testName` is the name without the
  project; a run failed when the test failed in any project, and passed only
  after a retry when it did so in some project and failed in none. `browser`
  is `project`, a list (`["chromium", "firefox"]`).
- `squally-get-test-metrics`: `testName` without the project counts the test
  across all its projects; a stored name with its project still works and
  counts that project's variant only, like `project`.
- `squally-list-errors`: `testCount`, `testNames` (names without the project),
  `failedCount` and `flakyCount` count each test once across its projects.
- The descriptions of `squally-find-run`, `squally-get-run` and
  `squally-debug-failure` say they count per Playwright project variant;
  `squally-debug-failure`'s `testName` is the name `squally-get-run` lists,
  project included.
- `src/openapi/v1.json` vendored from squally-app's read API
  1.0.0-beta.19. It also brings the app's own rate limit: a 429 with a body
  and `Retry-After: 60`. This server's 429 sentence ("wait 60 seconds, then
  retry") still holds and did not change.

### Removed

- `browser` from `squally-list-tests` (input and every row) and from
  `squally-get-test-metrics`. An agent that still sends it is told it
  invented the argument; nothing is forwarded.

## 0.8.4 — annotations, the test's line, worker and start time

0.8.4 follows the read API 1.0.0-beta.18 as served since 01.11.2026, which
adds a test's annotations, its line, and each attempt's worker and start
time. The output schemas of `squally-debug-failure` and `squally-get-run`
require the new fields, so 0.8.4 needs a server that sends them;
app.squally.dev does.

### Added

- `squally-debug-failure`: every attempt carries `annotations` (Playwright's
  `test.info().annotations` - type, description with secrets masked, and
  where it was added; at most 20), `annotationsOmitted`, `location` (the
  test's line and column), `workerIndex`, `parallelIndex` and `startedAt`.
  Its description names them: an issue link or a skip/fixme reason is often
  the quickest answer to "why".
- `squally-get-run`: every test row carries `annotations` (the final
  attempt's types) and `location`.
- Results reported by squally-reporter before 0.19.0 have no annotations and
  `null` for the other fields.

## 0.8.3 — a firewall challenge is not reported as a key problem

No tool, schema or description changed; 0.8.3 still follows the read API
1.0.0-beta.18.

### Fixed

- When Vercel's firewall in front of Squally stops a request itself - HTTP
  403 with `x-vercel-mitigated: challenge` or `deny` - the tool result said
  only "The Squally API answered HTTP 403.", which reads like a refused key.
  It now says what happened and what to do: "Vercel's firewall in front of
  Squally challenged this request (HTTP 403, x-vercel-mitigated: challenge).
  This is not a key problem - the key was not checked. Wait a few minutes,
  then retry once; do not retry in a loop. If it persists, tell the user."
  Measured 30.10.2026: this server's Node fetch was challenged while curl
  with the same key got through. The server still does not retry on its
  own; the agent decides. The API's own 403s (`organization_deleted`,
  `tier_too_low`) carry no such header and keep their sentence and action.

## 0.8.2 — run counts for errors; tool texts corrected

0.8.2 follows the read API 1.0.0-beta.18 as served since 30.10.2026, which
adds `failedRunCount` and `flakyRunCount` to every error. The output schema
of `squally-list-errors` requires them, so 0.8.2 needs a server that sends
them; app.squally.dev does.

### Added

- `failedRunCount` and `flakyRunCount` on each error of
  `squally-list-errors`: the runs in which a test the error hit failed, and
  the runs in which none failed and one passed only after a retry.

### Fixed

- The description of `squally-list-errors` said `failedCount` and
  `flakyCount` say how the runs ended. They count (run, test) pairs - a run
  in which the error failed three tests counts three times. The description
  now points to `failedRunCount` and `flakyRunCount` for how the runs ended.
- The description of `squally-get-run` and the server instructions did not
  say that each test row is the test's final attempt. A test that passed
  only after a retry reads as `passed` with `attempts` above 1, and the
  errors of its failed attempts come only from `squally-debug-failure`.

### Changed

- `src/openapi/v1.json` re-vendored from the live document. Besides the two
  fields: the descriptions of a run's `status`, `cancellation.at` and
  `settled` name a cancel Squally recorded for the whole run and count the
  run timeout from the shards' last activity; `copyPrompt` names Copy
  prompt under Fix in your agent; the `invalid_period` examples read "Use
  one of 7, 14, 30.".

## 0.8.1 — security updates of dependencies; OpenAPI document refreshed

No tool, input schema or behaviour changed. 0.8.1 still follows the read
API 1.0.0-beta.18.

### Security

- `@modelcontextprotocol/sdk` 1.32.2 (was `^1.30.1`) and `zod` 4.6.7 (was
  `^4.6.5`); the lower bounds are raised so a fresh install gets the fixed
  versions. zod < 4.6.6 could exhaust memory on crafted input, and the
  server validates every tool call's arguments with zod. The SDK's
  advisories (OAuth client, experimental tasks, cross-origin redirects) and
  those of its HTTP dependencies (body-parser, hono, ip-address, fast-uri)
  sit in code the stdio server never loads; they are fixed all the same, so
  `npm audit` stays clean where squally-mcp is installed.

### Changed

- `src/openapi/v1.json` re-vendored from the current read API document,
  still 1.0.0-beta.18:
  - Output schemas write a nullable field as `"type": [<type>, "null"]`
    instead of an `anyOf` of the two (zod 4.6 output, the same schema in
    OpenAPI 3.1; the API changelog lists it as document only).
  - The `organization_deleted` 403 code, which the 0.8.0 vendoring missed,
    is in `x-error-codes` and the error texts, so a call against a deleted
    organization is explained instead of reported as an unknown code.

## 0.8.0 — behaviour change: follows read API 1.0.0-beta.18; source defaults to all

The read API 1.0.0-beta.18 counts CI and local runs when `source` is left
out; it counted CI runs only. `squally-get-test-metrics`,
`squally-list-tests` and `squally-list-errors` follow it. A call that sends
`source` gets what it got before - send `source=ci` for CI runs only. No
type or enum changed, and 0.8.0 works against beta.17 as well (there the
default is still `ci`, and `population` names what was counted).

### Changed

- `src/openapi/v1.json` re-vendored from the read API 1.0.0-beta.18: the
  `source` parameter's default is `all` on the overview, test and error
  operations.
- The descriptions of `squally-get-test-metrics`, `squally-list-tests` and
  `squally-list-errors`, and the server instructions: CI and local runs
  count by default; `source=ci` or `source=local` narrows to one of them.

## 0.7.0 — breaking: follows read API 1.0.0-beta.17; no stable branch

The read API 1.0.0-beta.17 drops the project's stable branch. 0.6.1's
output schemas require `stableBranch`, so against beta.17 a client that
validates structured output (the MCP SDK's does) rejects the responses of
`squally-list-projects` and `squally-find-run`. 0.7.0 works against
beta.16 and beta.17: its schemas no longer require the field, and an extra
field is allowed.

### Removed

- `stableBranch` from `squally-list-projects` (each project) and from
  `squally-find-run`.

### Changed

- `src/openapi/v1.json` re-vendored from the read API 1.0.0-beta.17. It
  also brings beta.16's change of 20.10.2026 into the descriptions of
  `status` and `settled` on `squally-find-run` and `squally-get-run`: a
  run waiting for a shard is `running` until it is overdue.

## 0.6.1 — text only: follows read API 1.0.0-beta.16

### Changed

- `src/openapi/v1.json` re-vendored from the read API 1.0.0-beta.16. No
  shape changed: `listErrors` names its order, and `copyPrompt` names the
  button that now copies it, Copy the full context in Squally's Debug with
  AI panel.
- `squally-debug-failure` calls that text the full-context prompt, not the
  Copy-for-AI prompt (the Copy for AI button is gone from Squally).
- `squally-list-errors` is titled "List errors", not "List error
  signatures", like the Squally page.

## 0.6.0 — breaking: requires API 1.0.0-beta.15; job key, attempt, re-run link, CI link, settled

**This version requires the read API 1.0.0-beta.15.** The output schemas of
`squally-find-run` and `squally-get-run` require `settled`, `jobKey`,
`attempt`, `rerunOf` and `ciRunUrl`, so against an older API a client that
validates structured output (the MCP SDK's does) rejects their responses.
0.5.0 keeps working against beta.15: its output schemas allow the new
fields. app.squally.dev serves beta.15.

### Added

- `settled` on every run of `squally-find-run` and on `squally-get-run`'s
  run: true when the run's status and counts are final and it counts in the
  dashboard's figures. An `incomplete` run that is not settled still waits
  for a shard within the run timeout.
- `jobKey` on the same runs: the job key from squally-reporter 0.11.0
  (`SQUALLY_CI_JOB_KEY`), or null. Each job with a key is its own run.
- `attempt` on the same runs: which attempt of its CI run this is, 2 after
  GitHub's Re-run failed jobs; null when not known.
- `rerunOf` on the same runs: `{ id, runNumber }` of the run this one
  re-ran, or null.
- `ciRunUrl` on the same runs: the CI run's page, the run page's View in
  CI link, or null.

### Changed

- The descriptions of `squally-find-run` and `squally-get-run`, the server
  instructions and the README say what the new fields mean - that a run
  that is not settled can still change, and that each job with a job key is
  its own run.
- The key's location in the README and in the configuration and expiry
  messages is Organization › Read keys (it said Settings → API keys, a page
  the app no longer has).
- The README says the server reads CI and local runs (it said CI runs), and
  `squally-get-test-metrics` says "no counted run" where it said "no counted
  CI run" - it counts local runs when asked to.
- The vendored OpenAPI document is 1.0.0-beta.15, with beta.14's
  document-only corrections.

No tool was added or removed.

## 0.5.0 — breaking: requires API 1.0.0-beta.14; one run status, local runs listed

**This version requires the read API 1.0.0-beta.14.** The output schemas of
`squally-find-run` and `squally-get-run` require `status` to be one of
`passed`, `failed`, `cancelled`, `incomplete` or `running` and require
`local`, and no longer have `cancelled`, so against an older API a client
that validates structured output (the MCP SDK's does) rejects their
responses; 0.4.0 against beta.14 fails the same way, the other way round.
app.squally.dev serves beta.14.

### Added

- `source` on `squally-find-run`: `all` (the default - every run, as
  before), `ci` or `local`. Unlike the counting tools it defaults to all:
  the run list counts nothing, it says what ran.
- `local` on every run of `squally-find-run` and on `squally-get-run`'s run:
  true when no shard of the run reported a CI provider.

### Changed

- `status` on `squally-find-run`'s runs and `squally-get-run`'s run is the
  dashboard's word: `passed`, `failed`, `cancelled`, `incomplete` or
  `running`, never null. A cancelled run is `cancelled`; it reported the
  outcome of what it ran before the stop.
- `squally-find-run`'s `status` filter takes all five values; a cancelled
  run matches `cancelled` only. It took `passed` and `failed`, and a
  cancelled run matched neither.
- `squally-get-run`: each shard's `status` (`run.shards.received[]`) in the
  same words - `cancelled`, `running`, `incomplete`, `failed` or `passed`,
  never null. It was the shard's own outcome, null until it finished.
- Counters on `squally-find-run` and `squally-get-run` count every test
  once over all of a run's shards, its final attempt chosen across them
  (API 1.0.0-beta.12); they summed each shard. `squally-get-run`'s tests are
  one row per test, `attempts` across every shard. The tests a cancel cut
  off count nowhere (beta.13), and `squally-find-run` places and orders a
  run by its first shard's start (beta.13).
- A run whose shard died, never started or was stopped by the monthly
  result limit counts once the run timeout has passed, with the results its
  shards reported, like a cancelled run (API 1.0.0-beta.10 and beta.11). The
  output-schema descriptions of `population` (all three tools that return
  it) and `unfinishedRuns` (`squally-list-errors`), the description of
  `squally-get-test-metrics` and the server instructions say so.
- The descriptions of `squally-find-run` and `squally-get-run`, the server
  instructions and the README say what the run status is, that runs of
  either source are listed, and what `local` means.
- The vendored OpenAPI document is 1.0.0-beta.14 (beta.10 to beta.13
  included).

### Removed

- `cancelled` (boolean) on `squally-find-run`'s runs and `squally-get-run`'s
  run: it repeated `status === "cancelled"`. `cancellation` stays - where the
  cancel came from, when and by whom - and is set exactly when `status` is
  `cancelled`.

No tool was added or removed.

## 0.4.0 — breaking: requires API 1.0.0-beta.9; local runs on request, errors counted per run

**This version requires the read API 1.0.0-beta.9.** The output schema of
`squally-list-errors` requires `population`, `failedCount`, `flakyCount`,
`massFailureRunCount` and `unfinishedRuns` and no longer has `isNew`, so
against an older API a client that validates structured output (the MCP
SDK's does) rejects its responses; 0.3.0 against beta.9 fails the same way,
the other way round. app.squally.dev serves beta.9.

### Added

- `source` on `squally-get-test-metrics`, `squally-list-tests` and
  `squally-list-errors`: `ci` (the default - what they counted before),
  `local` or `all`. A local run is one no shard reported a CI provider for;
  until now local runs counted nowhere.
- `squally-list-errors`: `population` (`ci_groups_finished`,
  `local_groups_finished` or `all_groups_finished` - mass-failure runs count
  here, unlike in the test metrics), `unfinishedRuns`, and per error
  `failedCount` and `flakyCount` - of the runs and tests the error hit, how
  many ended failed and how many passed after a retry, by the test's final
  attempt across the run's shards - and `massFailureRunCount`.

### Changed

- `population` on `squally-get-test-metrics` and `squally-list-tests` is one
  of `ci_groups_finished_not_mass_failure` (the default, unchanged),
  `local_groups_finished_not_mass_failure` and
  `all_groups_finished_not_mass_failure`. It was the first value alone.
- `squally-list-errors`: `runCount` counts runs, a sharded run once - it
  counted every shard the error appeared in. Every count is over finished
  runs of the source; runs still running or timed out no longer count, and
  local ones only when asked for. `firstSeen` is the earliest such run still
  stored; `unfingerprintedCount` covers the window only.
- The descriptions of `squally-get-test-metrics`, `squally-list-tests` and
  `squally-list-errors` and the server instructions say what `source` does,
  that a run still in progress counts once all its shards have finished, and,
  for errors, what failedCount and flakyCount mean. They said local runs never
  count.
- The vendored OpenAPI document is 1.0.0-beta.9 (beta.7 and beta.8
  included). Changes outside the tools: `/overview` (beta.7, beta.8) and
  `/errors/{fingerprint}`, whose `runs[].runId` is now the run's id as
  `squally-find-run` gives it - neither has a tool.

### Removed

- `squally-list-errors`: `isNew` on every error. Compare `firstSeen` with
  `window.from` instead.

No tool was added or removed.

## 0.3.0 — breaking: requires API 1.0.0-beta.6; a sharded CI run counts once in the test metrics

**This version requires the read API 1.0.0-beta.6.** The output schemas of
`squally-get-test-metrics` and `squally-list-tests` pin `population` to the
new value, so against an older API a client that validates structured output
(the MCP SDK's does) rejects their responses. 0.2.3 against beta.6 fails the
same way, the other way round. app.squally.dev serves beta.6.

### Changed

- `squally-get-test-metrics` and `squally-list-tests`: `population` is
  `"ci_groups_finished_not_mass_failure"`, was `"ci_completed_not_excluded"`.
  Counted are the CI runs of the period whose shards all finished - a sharded
  run counts once, placed in the period by its first shard's start - without
  runs that were a mass failure as a whole. It was every completed shard on
  its own.
- In both tools, `runs`, `stableRuns`, `flakyRuns`, `failedRuns` and the rates
  count per run, however many shards it had. Unchanged for a test that ran in
  one shard per run.
- `recentResults[].runId` is the run's id as `squally-find-run` gives it - one
  per run. It was the id of the shard the test ran in. A test that a
  cancellation interrupted no longer appears as `skipped`.
- Both tools' descriptions and the server instructions say what is counted
  now, and `squally-get-test-metrics` says its recent runs carry the
  `squally-find-run` run id.
- The vendored OpenAPI document is 1.0.0-beta.6. Its new
  `occurrences[].local` and `occurrences[].counted` belong to the test-history
  endpoint, which no tool calls.

No tool was added or removed, and no input schema changed.

## 0.2.3 — vendored API 1.0.0-beta.5: squally-list-tests and squally-get-test-metrics default to 30 days (was 14)

**No new minimum API version.** 0.2.3 works against the read API 1.0.0-beta.4
and beta.5 alike, as 0.2.2 does. The tools leave every default to the API, so
against beta.4 a call without `days` still covers 14 days; against beta.5 it
covers 30.

### Changed

- `squally-list-tests` and `squally-get-test-metrics`: the `days` argument's
  default is `30` in the input schema, where it was `14` - read API
  1.0.0-beta.5 made 30 the default of every endpoint. The allowed values
  (7, 14, 30, 90) are unchanged. To keep the old window, pass `days: 14`.
- The vendored OpenAPI document is 1.0.0-beta.5. It also carries two text-only
  changes the API made under beta.4: the errors tag describes errors rather
  than error signatures, and the error texts and hints name
  "Organization › Read keys" where they said "Settings > API keys".

Changed by the API underneath, with nothing to do in this package:
`squally-debug-failure`'s `copyPrompt` reads "Last 30 days on CI: …" where it
read "Last 14 days on CI: …".

No tool was added or removed, and no other input or output schema changed.

## 0.2.2 — requires API 1.0.0-beta.4; cancelled runs and attempt timeouts

**This version requires the read API 1.0.0-beta.4.** Its output schemas
require the fields that version added, so against an older API a client that
validates structured output (the MCP SDK's does) rejects the responses of
`squally-find-run`, `squally-get-run` and `squally-debug-failure`. 0.2.1 keeps
working against beta.4: it ignores the added fields.

### Changed

- `squally-find-run` (each run) and `squally-get-run` (`run`): `cancelled`
  (boolean) and `cancellation` (`source`, `at`, `byUserId`, or `null`).
  - A cancelled run keeps its `status` - `passed` or `failed`, or `running` /
    `incomplete` while a shard stopped by the same cancel is still open.
    `status` never says `cancelled`.
  - `source` is `reporter`, `cli` or `user`. In the output schema it is a
    plain string, not an enum, so a source added later does not break
    validation.
- `squally-get-run` (each test, its final attempt) and `squally-debug-failure`
  (each attempt): `timedOut` (boolean or `null`) and `timeoutMs` (integer or
  `null`). `null` means the reporter did not say (squally-reporter before
  0.10.0); `timeoutMs` 0 means no limit.
- New descriptions from the API:
  - `commitSha` is the commit the run is reported under - the pushed commit,
    or for a pull request its head;
  - `testedRevision` is the application revision the run was told it
    tested - opt-in, and never the pull request's head;
  - `squally-find-run`'s `sha` argument matches either of the two, and its
    `status` argument matches no cancelled run.
- The vendored OpenAPI document is 1.0.0-beta.4.

Changed by the API underneath, with nothing to do in this package: a
cancelled run's `finishedAt` and `durationMs` end at its latest finished
shard; `squally-debug-failure`'s `copyPrompt` names a timeout ("Timed out at
its N ms limit"); `squally-list-errors` reports `Timeout Issues` for an error
whose example attempt ran into its limit, for results from squally-reporter
0.10.0 on.

No tool was added or removed, and no other input schema changed.

## 0.2.1 — requires API 1.0.0-beta.3; skipped in recentResults

**This version requires the read API 1.0.0-beta.3.** From that version on, a
test's `recentResults` include the runs in which its final attempt was
skipped, with `result` `skipped`. 0.2.0's output schemas allow only `stable`,
`flaky` and `failed`, so a client that validates structured output (the MCP
SDK's does) rejects the response of `squally-get-test-metrics` or
`squally-list-tests` whenever a test's last 20 runs include a skip.

### Changed

- `squally-get-test-metrics` and `squally-list-tests`: in the output schema,
  `recentResults[].result` gains the enum value `skipped`, and it and
  `recentResults` carry the API's new descriptions. A skipped run is shown and
  never counted - not in `runs`, any rate, `timeLostMs`, `branches` or
  `topBranch`.
- `squally-get-test-metrics`' description says its last 20 runs include
  skipped ones, counted nowhere.
- The vendored OpenAPI document is 1.0.0-beta.3. It no longer has
  `GET /projects/{projectId}/flaky`, which no tool has called since 0.2.0.

No input schema and no other tool changed.

## 0.2.0 — breaking: requires Squally API 1.0.0-beta.2

**This version requires the read API 1.0.0-beta.2**, which removed the verdict
engine. Before that API version its two new tools have no endpoint to call;
from it on, the two removed tools have none.

### Removed

- `squally-get-test-status` — the stored flakiness status of one test. Use
  `squally-get-test-metrics`.
- `squally-list-flaky-tests` — the ranked flaky/broken list. Use
  `squally-list-tests`.

### Added

- `squally-list-tests` — `GET /api/v1/projects/{projectId}/tests`: every test
  with a completed CI run in the period, with runs, stability, flaky rate,
  failure rate and time lost. Arguments `days` (7, 14, 30, 90; default 14),
  `search`, `branch`, `browser`, `sort` (`stability`, `flakyRate`,
  `failureRate`, `runs`, `timeLost`; default `stability`), `page` and
  `perPage` (1–100, default 50), passed through unchanged.
- `squally-get-test-metrics` —
  `GET /api/v1/projects/{projectId}/tests/{testName}/metrics`: the same
  numbers for one test. Arguments `testName`, `filePath`, `days` and `branch`.
  `runs: 0` with `null` rates is an answer, not an error.

### Changed

- The metrics are fractions of runs and nothing more: stability = runs that
  passed on the first try ÷ runs, flakyRate = runs that passed only after a
  retry ÷ runs, failureRate = failed runs ÷ runs, over the completed CI runs of
  the period without mass-failure runs and never local runs. The tool
  descriptions and the server instructions say so, and say that there is no
  verdict.
- `squally-find-run` and `squally-get-run` count `flaky` where they counted
  `recovered`.
- `squally-find-run` and `squally-list-errors` accept `days: 14`.
- An `ambiguous_test` error lists the `filePath` values to retry with, a test
  with no file as `""`.

### Fixed

- An empty `filePath` is sent (`?filePath=`), so it reaches a test with no
  file instead of being dropped — in `squally-debug-failure` as well.
