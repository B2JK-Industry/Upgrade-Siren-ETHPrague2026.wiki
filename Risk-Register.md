# Risk Register

Risks are tracked across both modes. High-severity risks listed first; medium and low below.

## High Risks

| Risk | Mode | Severity | Response |
|---|---|---:|---|
| Looks like a generic scanner | both | High | Pitch is upgrade-specific (`/r/[name]`) and benchmark-specific (`/b/[name]`); both routes are ENS-anchored, both verdicts are deterministic, neither uses LLM-generated reasoning |
| ENS treated as decorative | both | High | Signed-manifest mode requires live ENS records; public-read fallback is visibly lower confidence; `agent-bench:bench_manifest` is the entry point for Bench, not optional metadata |
| Sourcify shallow integration | both | High | Sourcify data drives verdict logic, score logic, storage-layout hygiene aggregator, similarity-submit flow, cross-chain auto-discovery |
| False safety claims | both | High | UI states verified is necessary, not sufficient; honest-claims disclaimer in score banner is structural, not a footnote; mock paths labeled `mock: true` |
| Demo too synthetic | both | High | Single-Contract demo includes one live public-read scenario; Bench demo uses real existing ENS names chosen on-site |
| Adoption gap | both | High | Public-read fallback works before any subject or protocol publishes records |
| Undefined absent-record behavior | both | High | Single-Contract: missing manifest → public-read; missing owner in signed path → `SIREN`. Bench: missing manifest → public-read with tier ceiling A |
| Mentor answers arrive too late | both | High | Sourcify and ENS mentor sweeps front-loaded |
| Booth Wi-Fi fails | both | High | Hotspot, cached demo subjects, recorded fallback with clear `recorded: true` overlay |
| RPC rate limits | both | High | Alchemy RPC, retries, cached fixtures |
| Sourcify outage or rate limits | both | High | Cached responses with TTL; in extreme failure, demo runs against cached snapshot with `cacheState: stale` label |
| GitHub rate limits | Bench | High | PAT-backed authenticated requests (5000/hr); aggressive 1-hour cache for repo metadata, 15min for runs and issues; demo subjects pre-warmed |
| Storage-layout aggregator complexity | both | High | Time-boxed; if not closed by 10:00 Day 2, fallback to current-vs-previous single-pair diff |
| Unsigned report spoofing | Single-Contract | High | EIP-712 signature recovery against `upgrade-siren:owner`; hash alone is not authority |
| Multi-record ENS desync | both | Medium-High | Atomic manifest pattern in both namespaces (`upgrade-siren:upgrade_manifest` and `agent-bench:bench_manifest`) |

## Medium Risks

| Risk | Mode | Severity | Response |
|---|---|---:|---|
| Score gameability raised by judges | Bench | Medium | Trust-discount mechanic is the answer. Anti-gaming heuristics documented in `Product-Architecture` and `Score-Formula`. Weights favor verified signals |
| Brand confusion between `/r/[name]` and `/b/[name]` | both | Medium | Single front door at `/` with mode detection from records; identical brand tokens; sub-tagline `No data, no score.` used only on `/b/[name]` |
| Sponsor judges read this as two products | both | Medium | Pitch frames it as "two front doors, one engine"; demo emphasizes shared verdict pipeline reused inside Sourcify drawer |
| Real-ENS demo subject scores poorly | Bench | Medium | Daniel chooses on-site subject from candidate list with known fair scores |
| Provisional relevance weights ship without final review | Bench | Medium | Constants live in one file; clearly flagged for last-minute swap before submission |
| `agent-bench` schema clashes with future ENS standard | Bench | Low-Medium | Schema versioned `agent-bench-manifest@1`; one-line bump path |
| Naming collision on "Bench" sub-brand | both | Medium | Collision check completed Day 1; fallback names ranked: Profile, Score, Stand |
| ENS subgraph rate limit | Bench | Medium | Project-owned Graph Network API key; web3.bio fallback for `addr()` |
| Compiler version drift breaks raw-type-string comparison | both | Medium | Storage diff compares by `label + offset + size`, not raw type string |
| Vercel env/config failure | both | Medium | Env checklist, health endpoint, preview smoke test |
| Shared schema race | both | Medium | Siren Report and Bench Report schemas are P0 cross-stream items |
| Reviewer bottleneck | both | Medium | Daniel spot-checks high-risk PRs; can override |
| Umia distracts from Sourcify/ENS clarity | both | Medium | Umia is optional; pitched only after mentor validation |

## Low Risks

| Risk | Mode | Severity | Response |
|---|---|---:|---|
| Diamond proxies in real demo subject | both | Low | Tile shows `kind: diamond, hygiene unsupported`; documented limit |
| Cross-sign verification ships post-hackathon | Bench | Low | Schema reserves `github.verificationGist` field; flipping the trust factor is one-line code |
| Bench formula needs ERC-8004 alignment later | Bench | Low | Output schema designed to be compatible; alignment tracked as post-hackathon work |
| ENS registration delay | both | Low | Demo parents already registered (`upgrade-siren-demo.eth`, `upgradesiren.eth`) |
| Namespace collision | both | Low | Project-specific `upgrade-siren:*` and `agent-bench:*` records, not broad `siren:*` or `bench:*` |

## Kill Conditions

Do not submit if any of the following are true:

### Single-Contract Mode

- Signed manifest mode has no live ENS resolution.
- No live Sourcify fetch.
- No chain read.
- No dangerous demo case.
- Verdict is only AI text.
- Production report is unsigned or signature-invalid.
- No live public-read protocol scenario.

### Bench Mode

- `/b/[name]` does not render a real ENS in under 5 seconds (cached).
- Score is computed by an LLM (must be deterministic formula).
- Bench profile renders without any per-source live fetch (sources must be live, not mocked, except in Playwright runs explicitly tagged).
- Trust-discount factor is hidden or absent from the breakdown panel.
- Public-read fallback returns `S` tier (ceiling must be `A`).

### Both modes

- Pitch says generic scanner or AI auditor.
- Booth demo requires live services but has no recorded fallback.
- Vercel production deploy lacks required environment variables.
- README or wiki claims a feature that is not present in the shipped code.

## Strong Signals

The following signals indicate the submission is healthy:

- Sourcify mentor sees the data used deeply (verdict + score + similarity + history).
- ENS mentor sees universal subject registry shape (subnames + atomic manifest + AI Agents track fit).
- Future Society judge understands the verdict and the score immediately, without slides.
- Technical judges can inspect every component contribution in the breakdown drawer.
- Live public-read scenario produces a reasonable verdict for an actually existing protocol.
- Bench score climbs visibly when bytecode-similarity submit auto-verifies an unverified contract.
- Storage-layout collision scenario surfaces a concrete red row in the upgrade history timeline.

## Operational Risks (post-hackathon)

| Risk | Severity | Response |
|---|---|---|
| GitHub PAT compromise | Medium | Read-only token; rotate on signal; never committed to repo |
| Upstash Redis cache poisoning | Low | Cache values are derived from public APIs; worst case is a fresh fetch on TTL expiry |
| Sourcify deprecates an endpoint | Medium | Pinned API version; fallback path documented |
| ENS subgraph deprecation by Graph Network | Medium | Project-owned API key; fallback to direct RPC + ENSjs |
| Subject sues over a low score | Low | Disclaimer is structural; formula is open source; subject can publish more evidence to lift score |
| ERC-8004 standardizes incompatibly | Low | Schema is versioned; alignment is one-pass migration |

## Mitigation Index

- All P0 acceptance gates (`docs/06-acceptance-gates.md`, GATE-1..GATE-34) must pass before submission.
- All `mock: true` paths must be visible in CI output.
- Final Devfolio submission references this Risk Register and the Acceptance Gates explicitly.
