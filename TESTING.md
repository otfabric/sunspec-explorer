# Testing

No hardware: Go tests run against go-sunspec's `testutil` fixture server or an in-process `sunspec.Server`. `docs/ARCHITECTURE.md` section 11 gives the strategy; this file says what exists and how to run it.

## Tiers

| Tier | Command | What | In CI (`.github/workflows/build.yml`) |
|---|---|---|---|
| Go tests with race | `make test` | Every package; the Wails shell needs its platform's libraries | as `make coverage-pkg-check` |
| Coverage gate | `make coverage-pkg-check` | The `TEST_PKGS` in the Makefile, at least `COVERAGE_MIN` (90%) in total and `COVER_PKG_MIN` per package | yes |
| End-to-end | `make e2e` | `e2e/` builds `sunspec-explorerd` and drives it as a process: token, a session on a simulated device over TCP, snapshot, refused targets, SIGTERM | yes, in the Go job |
| Frontend | `make frontend-check` | Typecheck and Vitest | yes |
| Web UI smoke | `TestWebUISmoke` in `internal/api` (runs `frontend/smoke/daemon.smoke.tsx`, `npm run test:smoke`) | The React application against a real daemon with a simulated device | yes, in the Go job |
| Fuzz | `make fuzz` (`FUZZTIME`, default 30s per target) | Every `Fuzz*` target in the `TEST_PKGS`, discovered; see below | `fuzz` job in `ci.yml`, 10 s per target; `nightly.yml`, 5 min |
| Chaos | `make chaos` (`CHAOS_ITERATIONS`, default 25) | `TestChaosPolling` with that many seeds. `make test` runs it with 2 | `nightly.yml`, 500 seeds |
| Soak | `make soak` (`SOAKTIME`, default 2m) | `TestSoak`, skipped unless `SUNSPEC_EXPLORER_SOAK` is set | `nightly.yml`, 30 min |
| Build checks | workflow steps | Daemon is static, has no Wails (A12), runs without a display on Debian 11, 12 and 13; the image runs (A18); web bundle free of the Wails runtime | yes |
| Vulnerabilities | `make vuln` | govulncheck | yes |

`make check` runs fmt, fmt-check, vet, lint, lint-ci, vuln, test, coverage-pkg-check and frontend-check.

`ci.yml` runs the fuzz job itself: the shared `go-ci` workflow, and with it its `fuzz-time` input, cannot build this repository (CI-002 in `.otfabric/exceptions.yaml`).

## Fuzz targets

| Package | Target | Input |
|---|---|---|
| `internal/engine` | `FuzzDeviceRegisters` | A device's register image, read over Modbus/TCP: discovery, snapshot against the published schema, CSV, device file |
| | `FuzzDecodeModel` | Registers of any model in the registry: view, JSON, CSV |
| | `FuzzParseTarget` | A target configuration: the stored form means the same and go-modbus accepts it |
| | `FuzzRecordingStore` | A sidecar and a recording file left in the data directory |
| | `FuzzRecordingCSV` | A recording file converted to CSV |
| | `FuzzRecordingName` | A recording name a client sends |
| | `FuzzLoadTLS` | The PEM files of a TLS identity |
| `internal/api` | `FuzzRequest` | Method, path, Host, Authorization, Range and body of a request |
| | `FuzzParseRange` | A Range header |
| `internal/daemon` | `FuzzReadToken`, `FuzzReadState` | The token file and the state file |
| | `FuzzListenAddress`, `FuzzTargetAllowList`, `FuzzSerialAllowList` | The flags `--listen`, `--allow-target`, `--allow-serial` |
| `internal/settings` | `FuzzSettingsFile` | The desktop application's settings file |
| `internal/web` | `FuzzHandlerPath` | A path asked of the web UI |

`go-modbus` fuzzes its own frame parsing. A failing input lands in `testdata/fuzz/<target>/` of its package: commit it with the fix, and `make test` replays it for good.

## Chaos and soak

`TestChaosPolling` (`internal/engine/chaos_test.go`) puts a seeded proxy between the engine and a simulated device. The proxy drops, delays, corrupts and truncates answers, closes connections, sends other transaction numbers, garbage, exceptions and split frames, then goes silent or refuses connections. The test's doc comment states the invariants. The N-th request of a seed meets the same fault on any machine; `SUNSPEC_EXPLORER_CHAOS_SEED=<seed>` replays a seed, and `SUNSPEC_EXPLORER_CHAOS_ITERATIONS` sets how many run.

`TestSoak` (`internal/engine/soak_test.go`) polls and records through the same proxy at a low fault rate, rolling recordings over, and compares live heap, goroutines and descriptors late in the run with early in it. `SUNSPEC_EXPLORER_SOAK=<duration>` runs it.

Both end by comparing goroutines and descriptors with what the test started with, and a failure lists the descriptors of both moments. The baseline is taken after the runtime's network poller has started: it holds descriptors for the life of the process and starts with the first timer or socket. `go test`'s timeout is such a timer, so a process run with `-timeout=0`, as `make chaos` and `make soak` do, has not started it yet. `TestLeakCheckColdProcess` covers that case and `TestLeakCheckFindsLeaks` shows that the check can fail.

## Not automated here

The 24-hour soak of A14 at a 1 s interval: `TestSoak` compresses it, polling at 2 ms, and a hosted runner gives it 5 hours at most (`nightly.yml`, input `soak-time`). A real 24-hour run is `make soak SOAKTIME=24h` on a machine of your own.

## Contract and read-only tests

- `TestContract` in `internal/api` is the service contract suite (`docs/ARCHITECTURE.md` section 3).
- `TestFunctionCodes` in `internal/readonly`, and `TestWireOnlyReads` and `TestWireOnlyReadsThroughAPI`, hold the read-only guarantee on the wire. `.golangci.yml` bans `Write*` and go-sunspec's `Server` outside tests.
- `TestNoWailsNoCgo` in `cmd/sunspec-explorerd` runs `go list` to check that the daemon links no Wails package and nothing that needs cgo (A12).
- `schema_test.go` in `internal/api` validates output against `docs/schema/`.

## Lifecycle contract matrix

The rows of the engineering standards' matrix (lifecycle.md, L1–L16) for the long-lived types: `engine.Engine` with its sessions, their pollers and recordings; the event hub's subscriptions; the recording store; the daemon's `http.Server` (`runServe`). `daemon.TokenSource` only rereads a file, and `gui.App` cannot run without Wails. The tests decide the interleaving with events (a held log record, a device that holds a read, the I/O token held by the test) and with the state of the goroutines involved, read from the runtime's stack dump (`internal/engine/lifecycle_test.go`); a condition they wait for is polled with a bound. None sleeps.

| Row | Covered by | Gap or reason |
|---|---|---|
| L1 Close twice | `TestCloseConcurrently`: `CloseSession` and `Engine.Close` again after the close; `not_found`, nothing changes | — |
| L2 Two goroutines call Close | `TestCloseConcurrently`: two `CloseSession` and two `Engine.Close` at once while the session polls and records; every call returns, at most one `CloseSession` returns nil, one `closed` event, no poller left, the recording stopped | — |
| L3 Close during a blocked read | `TestCloseSessionDuringBlockedRead`: `CloseSession` waits for the read, which the request timeout ends, and returns after it. A session never closes the connection under a read: the read ends with its Modbus timeout, not with a closed error | — |
| L4 Close during a write | n/a: only the holder of the I/O token uses the connection, go-modbus writes each request whole, and `close` takes the token first | — |
| L5 Close during handshake | `TestEngineCloseDuringOpen`: `Engine.Close` while `OpenSession` discovers; the open fails ("engine is closed"), no session is listed, goroutines and descriptors return to the baseline. The TLS handshake is go-modbus's | — |
| L6 Cancel a pending request | `TestSnapshotContext` (a deadline while the token is held) | does not assert that the next request on the session succeeds |
| L7 Response after the request timed out | go-modbus; `TestChaosPolling` injects late answers and other transaction numbers | — |
| L8 Response after reconnect | go-modbus; `TestChaosPolling` drops connections | — |
| L9, L10 Callback calls a public method or Close | n/a: no callbacks; events are delivered over channels (`events.go`) | — |
| L11 Slow callback | `TestHubSlowSubscriber` | — |
| L12 Queue at capacity | `TestHubSlowSubscriber` (drop, then resync), `TestEventsResume` (small ring), `TestHubKeepsNewestSamplePerSession` and `TestEventRingWhilePolling` (what the ring keeps of samples) | — |
| L13 Concurrent sessions | sessions share only the hub and the guard | no test with two sessions polling at once |
| L14 Failure during construction | `TestOpenSessionFailures` (codes), `TestEngineCloseDuringOpen` (baseline after a failed open); the chaos baseline checks leaks at the end of its run | no per-case leak assertion in `TestOpenSessionFailures` |
| L15 `Shutdown(ctx)` | `TestShutdownTimeout` in `cmd/sunspec-explorerd`: a request still running after the bound is cut off and `shutdown` returns the deadline (exit status 1); a server with nothing running stops with nil. `TestSignalStops` in `e2e` | — |
| L16 Close racing reconnect | n/a in the engine: reconnecting is go-modbus's, and a closed client is not reopened | — |
| Start and stop racing close (engine) | `TestStartPollingConcurrent` (two restarts at once, then `StopPolling`: one poller in between, none after), `TestStartPollingRacesClose`, `TestStartRecordingRacesClose` (a start on a session that is closing returns `not_found` and starts nothing) | — |

Run them with the race detector and repeated: `go test -race -count=20 -run 'Concurrent|Races|During' ./internal/engine`.

## Callback isolation matrix (C1 to C12)

The callback regression rows C1 to C12 (otfabric/engineering `standards/concurrency.md`, policy 1.8, CONC-R01 and CONC-R02) cover application code: code that a component does not own and runs under its own locks or from its own goroutines. The Explorer has no such boundary of its own. Every package is under `internal/` or `cmd/`, so no other module supplies code to it; it loads no plugin, script or hook, and device files and recordings are data. The code it does not own falls into two groups:

- **Event consumers** (the browser's server-sent event stream in `internal/api`, the Wails window in `internal/gui/app.go` `ServiceStartup`). The hub hands each event to a subscriber's bounded channel without blocking (`internal/engine/events.go`, `publish` and `deliver`, 256 events per subscriber); a subscriber that lags misses events and gets a resync, and each consumer reads its channel on a goroutine of its own (L11, L12).
- **Callbacks the engine passes into go-modbus**: the client `Metrics`, `readonly.Guard` (`internal/readonly/guard.go`), which only counts with atomics and logs the first refused request once. go-modbus calls `ClientMetrics` with its request turn released (otfabric/engineering `audit/reviews/policy-1.8/go-modbus.md`, Application execution boundaries). The Explorer sets no client logger, `Dialer`, retry policy or TLS callback (a static certificate and root pool, `internal/engine/session.go`), so the go-modbus findings about those sites (MB-3, MB-5) are not reached; it runs no go-modbus or go-sunspec server, so the server-side findings (MB-1, MB-2, MB-4, MB-6, MB-7, SUNS-1 to SUNS-4) are not reached either.

| Row | Reason it does not apply |
|---|---|
| C1 A callback blocks indefinitely | n/a: no application code runs on an engine goroutine. A consumer that stops reading blocks only its own goroutine and loses events to a resync (`TestHubSlowSubscriber`) |
| C2 A callback re-enters the API that called it | n/a: the event consumers call the `Service` as ordinary clients, with no engine lock held; `Guard` calls nothing back |
| C3 A callback calls another API of the library | n/a: as C2, so no lock order to invert |
| C4 A callback calls `Close` | n/a: no callback of the Explorer's; a consumer's `CloseSession` is an ordinary request (L1, L2) |
| C5 Every execution reservation is occupied | n/a: no execution reservation for code the Explorer does not own. Its own limits (`MaxSessions`, the hub's buffer, the recording limits) are tested where they are defined |
| C6 Timeouts repeat under sustained load | n/a: no callback runs under a timeout of the Explorer's; requests time out in go-modbus |
| C7 A result arrives after its deadline, session end or `Close` | n/a: the Explorer applies no result of code it does not own; late answers are go-modbus's (L7) |
| C8 An observer or event consumer blocks or fails during a state change | n/a as a callback: events are published after the change, to bounded channels, without blocking; a consumer cannot change or delay the engine's state (`TestHubSlowSubscriber`, `TestEventsResume`) |
| C9 A store commits and then fails or stops responding | n/a: no application-supplied store; the recording store is the Explorer's own files |
| C10 A callback panics or calls `runtime.Goexit` during a concurrent mutation | n/a: no code the Explorer does not own runs on its goroutines or under its locks |
| C11 Shutdown while a callback is abandoned | n/a: no callback to abandon; the daemon's shutdown is bounded (`TestShutdownTimeout`, L15) |
| C12 No callback is configured | n/a: nothing can be configured from outside the module |

## Coverage policy

`TEST_PKGS` is the engine, the daemon and what they are built from. `cmd/sunspec-explorer` and `internal/gui` are excluded: the Wails shell needs a window. `codecov.yml` ignores `cmd/**`, `internal/gui/**` and `frontend/**`.

## Skips

`go test -short` skips the tests that run npm or `go list`, and `TestChaosPolling`. `TestWebUISmoke` also skips without npm or `frontend/node_modules`: run `make frontend-install` first, or the smoke test does not run. File-mode tests skip on Windows.

## When CI runs

| Event | Workflow | What runs |
|---|---|---|
| Pull request | `pr.yml` | `policy.yml` (otfabric-policy) always; `ci.yml` unless every changed file is documentation; then `OT Fabric Required Checks` |
| Push to a branch | none | nothing; dispatch `ci.yml` to test a branch without a pull request |
| Push to `main` | `policy.yml` | the light checks; the merged commit was tested as the pull request's merge commit |
| Schedule | `nightly.yml` | the scheduled runs, on `main` |
| Release | `release.yml` | the release workflow tests the release commit again |

Documentation means an added or modified `*.md` file outside `.github/`, `testdata/` and `vendor/`, other than `AGENTS.md` and `CLAUDE.md`. A deleted or renamed document, or any other file, runs everything. `OT Fabric Required Checks` fails unless every job that applies succeeded; its summary lists them.
