# Roadmap

AgentTape prioritizes coding-agent I/O fidelity, sealed portability, TraceDiff and honest verdicts. This roadmap describes scope; it is not a delivery-date promise.

## Supported contract

Published v0.4.0 supports sequential, awaited JSON boundaries on Node 22/24 and explicitly grouped parallel tasks, JSON/byte pull streams and a virtual filesystem port. Strict matching stays default. In-memory `record()` has no journal; SDK `recordFile()` journals completed calls and `verifyFile()` replays from disk. The CLI defaults to in-memory capture/verification (64 MiB materialized reader cap) and supports opt-in `record --file-backed` and `verify --file-backed`, plus inspection-only `recover JOURNAL OUTPUT`. Recovery produces incomplete evidence: it cannot certify a fix or resume effects. Overlay observations are recorded through `new FileOverlay(initialFiles).bind(session)`; see the [v0.4.0 migration guide](docs/upgrade-0.3.md). Deployment means installing packages in a Node application or CI runner. AgentTape is not a sandbox, and frozen replay does not retest changed repository code.

## Release gates

- [x] All five verdicts with baseline-first verification and persistent violations.
- [x] Real filesystem/Git/shell example and offline installed-package smoke test.
- [x] Separate CLI workers, deadlines, JSON stdout and bounded logs.
- [x] Atomic no-overwrite artifacts and bounded UTF-8/schema reads.
- [x] Source installation, API, workflow, troubleshooting and contribution guides.
- [x] Automated package assembly and GitHub/npm release workflows.
- [x] Confirm Linux/macOS/Windows Node 22/24 CI for the readiness PR.
- [x] Merge readiness PR #2 after all checks pass, using the owner-approved one-time admin exception; restore review and admin protection.
- [x] Publish the first GitHub Release and verify downloaded assets.
- [x] Owner created npm organization agent-tape with npm account waqas-rashid; package scope updated to @agent-tape/\*.
- [x] Owner enables npm 2FA, publishes initial packages and configures trusted publishers.
- [x] Verify public npm installation, CLI, TypeScript declarations and replay verdicts for 0.1.0.
- [x] Publish through GitHub OIDC and verify registry signatures and provenance attestations.

Check both registry versions and [release evidence](https://github.com/waqas-rashid1/agent-tape/releases) using the [release guide](docs/releasing.md). Source changes need a completed publication before they are available from npm.

## Next contributions

- Extend the merged offline MCP example with further explicit integration contracts.
- Add minimized malformed-tape fixtures and deeper matcher/error regressions.
- Improve TraceDiff context and readable terminal output while retaining JSON output for CI.
- Add documentation examples for existing orchestrators without owning their agent loop.
- Use the configurable local benchmark to measure recording/replay resource use; retain workload and runtime context with performance claims.

## Design work before broader support

Published v0.4.0 retains streaming file integrity/diff, optional sidecars, archives, collected-stream helpers, diagnostics and onboarding. See [the upgrade contract](docs/upgrade-0.3.md). The v0.4.0 SDK provides file-backed SDK replay, inspection-only journal recovery, explicit parallel groups, pull-based JSON/byte streams and a virtual filesystem port. See [release notes](docs/releases/v0.4.0.md). Arbitrary wrapper interleaving, hidden transport framing, effect resumption and host filesystem interception remain outside that contract; do not silently relax these limits.

The 90-day non-goals in README continue to apply. No dashboard, durable runtime, cloud sandbox, gateway, memory service or full eval product is planned in this phase.
