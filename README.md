# Playwright Cookbook — verify browser-game flows with isolated synthetic fixtures

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs</strong><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A **Playwright cookbook** for browser-game QA: automated quest playthroughs, flow assertions, and visual checks. Examples use synthetic players and local fixtures unless a recipe explicitly documents an external test environment. Never commit real player data, credentials, session cookies, or production traces.

## Purpose and scope

Browser automation recipes for local, synthetic ZQM Labs game fixtures. A passing fixture suite is not full-stack or field certification.

## Status

**Status:** Active, public — first automated playthrough implemented.

**What this repository is:** Practical Playwright recipes for testing the public player path through browser games, from quest start and objective progression to completion and failure states.

**What it contributes:** Part of the ZQM Labs game-development portfolio. It complements ZQM Computing's geospatial cookbooks by validating interactive game behavior rather than spatial data processing.

**Quality bar:** Pin test tooling, use stable accessible selectors, assert visible outcomes, isolate fixtures from production services, and document what each test does not prove. A green synthetic fixture is not evidence that a live backend or paid fulfillment path works.

## Who this is for

Game developers building repeatable browser playtests and regression checks for quest-style games.

## Prerequisites

- Node.js 20+
- Chromium installed by Playwright
- No live accounts or external game services for the first example

## Quickstart

From the repository root:

```sh
npm install
npx playwright install chromium
npm test
```

The test opens a local HTML fixture directly; no web server or external service is required for the game fixture. Browser installation may require network access. The manifest pins the direct Playwright dependency; until a lockfile is committed, transitive dependency versions are not fully frozen.

## Examples / Patterns

### 01 — First quest playthrough (implemented)

[Open the example](examples/01-first-quest-playthrough/). Drives a synthetic quest through start, ordered objectives, completion, and demo reward visibility. Includes keyboard activation and live status assertions.

### 02 — Quest-flow checks (implemented foundation)

The first suite now verifies that later objectives stay disabled until prerequisites are met and that saved local progress restores after reload, including completed objectives and reward visibility. Duplicate objective events are also tested against the local fixture. This is browser-local recovery only; it is not account sync or backend persistence.

### 03 — Narrow viewport usability (implemented foundation)

The first quest suite runs at a 320-pixel viewport and checks for horizontal overflow, in-viewport controls, minimum 44-pixel button height, and successful completion. This is a focused layout smoke test, not a full device/browser matrix or screenshot baseline.

### 04 — CI headless runs (implemented foundation)

[Workflow](.github/workflows/examples.yml) installs the declared Playwright test package and Chromium, then runs the first playthrough on pull requests and pushes to main. Browser coverage is Chromium-only until additional projects are deliberately configured.

## Repository layout

```text
playwright-cookbook/
├── .github/workflows/examples.yml
├── examples/
│   └── 01-first-quest-playthrough/
│       ├── quest.html
│       ├── first-playthrough.spec.js
│       └── README.md
├── package.json
├── playwright.config.js
└── README.md
```

## Engineering principles

- Prefer accessible roles and labels over brittle CSS selectors.
- Include a narrow-viewport smoke test for critical player flows; test keyboard operation and visible control bounds, not just desktop rendering.
- Assert user-visible state and meaningful transitions, not implementation details alone.
- Test both permitted and denied flows as a game adds authorization-sensitive behavior.
- Keep demo fixtures synthetic and offline where possible.
- Never treat an unlocked client-side UI as proof of payment or server authorization.
- Capture traces on failure, but review them for tokens, personal data, and sensitive URLs before sharing.
- Distinguish fixture tests from live integration tests and production certification.

## Roadmap

1. Add a separate backend-persistence integration recipe; current recovery is browser-local only.
2. Commit and maintain a lockfile for reproducible dependency resolution.
3. Expand viewport coverage to selected phone/tablet widths and add controlled screenshot testing only where visual baselines provide value.
4. Add an integration recipe that runs against an explicitly configured local game build.
5. Expand browser coverage only when the CI runtime and test matrix are maintained.

## Validation

See the workflow and test-boundary notes below. Fixture tests do not prove production authorization or fulfillment.

## Performance and operational limits

The current workflow runs one Chromium-based fixture suite on the configured self-hosted runner. It does not establish cross-browser coverage, device GPU performance, large-scale parallelism, mobile rendering, or production service reliability. Narrow-viewport, keyboard, and visible-control assertions cover only the cases actually implemented; expand the test matrix when the runtime and device evidence are maintained.

## Security

Treat browser traces, screenshots, console logs, and network captures as potentially sensitive: review them for tokens, personal data, access codes, and private URLs before sharing. Keep tests local/synthetic by default and do not silently retarget them at production. Assert server-authoritative state for purchases and entitlements; a visible unlock or success page is not proof of payment or authorization.

## Relationships

Use this repository as the **behavioral verification layer** across the game client and backend boundaries. A passing synthetic browser test proves only the behavior of its configured fixture.

| System under test | Related cookbook | What to verify |
|---|---|---|
| Game client and scene behavior | [Godot Cookbook](https://github.com/ZQM-Labs/godot-cookbook) | User-visible interactions, keyboard operation, viewport behavior, and the documented engine/runtime version. |
| Authentication and private player data | [PocketBase Cookbook](https://github.com/ZQM-Labs/pocketbase-cookbook) | Authenticated own-profile access, cross-player denial, unauthenticated list/direct-read denial, and owner-mutation rejection. |
| Paid checkout and fulfillment | [Stripe Cookbook](https://github.com/ZQM-Labs/stripe-cookbook) | Verified webhook handling, duplicate/replay behavior, and entitlement grant/denial against a disposable integration environment. |

### Test-boundary rules

- Keep the default examples local and synthetic. Do not silently retarget tests at production.
- Separate browser-only UI assertions from API authorization tests and payment-provider event tests.
- For end-to-end coverage, define a dedicated disposable environment, seed synthetic identities/orders, and document cleanup before running mutations.
- Assert the authoritative server state for purchases and entitlements; a visible success page or client-side unlock is not proof of payment.
- Report each boundary independently so a green fixture suite cannot be mistaken for full-stack certification.

These cookbooks are **not currently wired into one shared test harness**. Cross-repository links describe ownership and handoff contracts; an integrated pipeline still needs explicit environment provisioning, compatible test data, API contracts, and cleanup procedures.

## Maintenance

Maintained independently by ZQM Labs. The cookbook requires Node.js 20+ and pins @playwright/test 1.56.1; CI installs Chromium and runs `npx playwright test`. Add and maintain a lockfile before claiming fully reproducible transitive dependency resolution. Keep fixture tests, API authorization tests, payment-provider tests, and production certification as separate evidence categories.

## Contributing

Each recipe should include a runnable fixture or clearly defined test target, exact commands, expected outcomes, known limitations, and privacy-safe artifacts. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Playwright, Chromium, and third-party assets retain their own terms.


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
