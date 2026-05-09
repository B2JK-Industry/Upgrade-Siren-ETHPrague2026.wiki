# Sponsor Strategy

## Primary: Sourcify Bounty

Sourcify is the **only `verified` (non-discounted) seniority source** in Bench Mode and the core evidence layer in Single-Contract Mode. Without Sourcify the product physically does not exist.

### What the demo shows

| Surface | Sourcify usage |
|---|---|
| Single-Contract verdict | Verification status, ABI, storage layout, compiler metadata, source links per implementation |
| Single-Contract diff | ABI risky-selector diff, storage-layout compatibility diff, recompiled-vs-onchain bytecode sanity check |
| Bench Sourcify drawer | Per-contract verdict (reuses Single-Contract component) for every contract in the subject's portfolio |
| Bench Sourcify hygiene | Storage-layout history aggregator across all implementations of every proxy in the portfolio |
| Bench Sourcify-similarity | `POST /v2/verify/similarity/{chainId}/{address}` for unverified contracts; auto-verify lifts the score live during the demo |
| Bench cross-chain | `GET /v2/contract/all-chains/{address}` discovers same contract on additional chains |
| Bench seniority | `compileSuccess` (the single highest-weighted verified component) |
| Bench relevance | `sourcifyRecency` (highest-weighted relevance component) |

### Field depth

The product consumes the full P0 field surface of `GET /v2/contract/{chainId}/{address}?fields=all`:

| Tier | Fields |
|---|---|
| P0 | `match`, `creationMatch`, `runtimeMatch`, `abi`, `signatures.function`, `signatures.event`, `storageLayout`, full `compilation`, `metadata.sources[].license`, `sources` |
| P1 | `proxyResolution.isProxy/proxyType/implementations`, `creationBytecode`/`runtimeBytecode` recompiled-vs-onchain check, `userdoc`, `devdoc` |
| P2 | `cborAuxdata`, `transformations`, `stdJsonInput`, `stdJsonOutput` |

### Sponsor-native test

> *If we replace Sourcify with any alternative (custom verification, third-party explorer, Etherscan source view), does the product still function in the same shape?*

**No.**

- Storage-layout history aggregator requires Sourcify's per-implementation storage layout records.
- Bytecode similarity submit is a Sourcify-specific endpoint.
- The "verified" trust label that lifts seniority above the 0.70 cap is sourced exclusively from Sourcify match levels.
- Cross-chain auto-discovery uses `/v2/contract/all-chains/{address}`.

Sourcify is core, not decoration.

### Judge line

> Upgrade Siren turns Sourcify data into both a per-upgrade verdict and a per-subject benchmark, and writes back into the dataset by submitting unverified contracts to similarity verification.

### Adoption flywheel

- Protocols want higher-confidence verdicts (Single-Contract Mode).
- Subjects want higher Bench scores.
- Both pressures push teams to verify their source on Sourcify.
- Unverified upgrades become public `SIREN`. Unverified subject contracts depress the Bench score.
- The product makes verification the path of least resistance.

## Secondary: ENS

ENS is the universal subject and contract registry. Both modes anchor identity to ENS records.

### Track choice

| Track | Status | Why |
|---|---|---|
| **AI Agents ($2K)** | Primary target | Bench Mode treats `agent-bench:bench_manifest` as the canonical agent registry, with subname support for delegated portfolios |
| **Most Creative ($2K)** | Fallback | If the AI Agents framing does not land, the contract-map shape (`upgrade-siren:upgrade_manifest`) remains the Most Creative pitch |

### What the demo shows

| Surface | ENS usage |
|---|---|
| Single-Contract identity | `upgrade-siren:proxy`, `upgrade-siren:owner`, `upgrade-siren:upgrade_manifest` resolved live |
| Single-Contract version map | One atomic record holds previous-impl, current-impl, report URI, report hash, version, effective timestamp, and previous-manifest hash |
| Bench identity | `agent-bench:bench_manifest` resolved live as the index of all subject sources |
| Bench subject types | `kind` field accepts `ai-agent`, `human-team`, `project` |
| Bench public-read | Subject without opt-in manifest still gets a partial Bench profile from `addr()` + Sourcify all-chains |
| ENSIP-26 records | `agent-context`, `agent-endpoint[web]`, `agent-endpoint[mcp]` populated for demo names |
| ENS-internal source | Bench reads registration date, subname count, text record count, last record update |

### Sponsor-native test

> *If we replace ENS with anything else, does the product still function?*

**No.**

- The atomic manifest pattern depends on ENS text records as a single signed identity surface.
- Subject registration is implicit in ENS — anyone with an ENS name can opt into Bench by publishing one record.
- Public-read fallback queries ENS first; without ENS there is no front door.
- AI Agents track shape (subnames as delegation surfaces, manifest as agent identity) cannot be expressed in any non-ENS namespace.

### Judge line

> ENS becomes a readable upgrade map and a universal subject registry. Subnames carry agent identity. One atomic record carries the manifest. Live-resolved on every request.

### Sponsor requirements check

| Requirement | Status |
|---|---|
| Integration is obvious and functional | Both modes use ENS as the only entry point |
| No hardcoded values | All records resolved live |
| Resolution/lookups run live | Cache TTL applies, but no static data |
| No secrets in public text records | Schema explicitly excludes private state |

## Organizer: ETHPrague Future Society

Public-good safety + transparency tooling.

- Helps DAO voters (governance comment generator, deterministic verdicts).
- Helps users (verdict appears within five seconds of a name lookup).
- Helps anyone evaluating a subject before committing capital or trust.
- Does not require private audit access.
- Source code, score formula, weights, and trust-discount factor are public.
- Honest-claims disclaimer is a structural UI element, not a footnote.

### Judge line

> Two surfaces, one transparency primitive. Per-upgrade safety and per-subject reputation, both deterministic, both open source.

## Optional: Umia Best Agentic Venture

Pitched only if mentor feedback validates. The angle:

> Bench API as a per-subject scoring surface for venture launch reviewers.

If activated, the demo includes a 30-second Umia panel showing the Bench API consumed by a launch reviewer to gate a funding decision. Otherwise omitted entirely.

### Why optional

Umia is a $12K bounty but expects venture shape with revenue path and post-hackathon continuation. The Bench API is plausible as that shape, but adding it to the pitch dilutes the Sourcify and ENS sponsor-native test stories. We submit only if the trade-off is favorable after mentor sweeps.

## Track Cap

Hard cap: **2 sponsor tracks + 1 organizer track**. Umia is the only optional addition. We do not submit Swarm, SpaceComputer, or Apify in v1.

## Honest Claims

- Sourcify is core, not a logo.
- ENS is identity and discovery, not a label.
- Verdicts and scores are deterministic, not LLM-generated.
- Mock paths are limited to Playwright fixtures, all tagged `mock: true`.
- No claim that a high score predicts good intent — score measures verifiability and code-quality signals only.
