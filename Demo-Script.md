# Demo Script

The five-minute booth demo runs the Single-Contract flow first (3 minutes) and the Bench flow second (90 seconds), with 30 seconds for the sponsor close. Both flows share the same engine and brand tokens.

## Single-Contract Flow (3 minutes)

### Core moment

Input:

```text
vault.demo.upgradesiren.eth
```

Output:

```text
SIREN
Current implementation is unverified on Sourcify and does not match the ENS upgrade manifest.
```

Line:

> Same protocol name, same proxy, different code. **No source, no upgrade.**

### Beats

| Time | Action | Voiceover |
|---|---|---|
| 0:00 | Type `vault.demo.upgradesiren.eth` | "Upgradeable contracts can change underneath users while the address and brand stay the same. Upgrade Siren makes that moment public." |
| 0:20 | Show live ENS records: stable `upgrade-siren:*` and the atomic `upgrade-siren:upgrade_manifest` | "ENS is not cosmetic. Stable proxy and owner records. One atomic manifest. ENSIP-26 discovery." |
| 0:45 | Progressive checklist: `ENS`, `chain`, `Sourcify`, `diff`, `signature`. Show proxy address, manifest-declared previous impl, current impl from EIP-1967 slot, manifest-declared current impl. | "Live records, live chain reads. Manifest current implementation against the live slot — match or mismatch." |
| 1:10 | Open evidence drawer | "Previous implementation verified, current implementation verified or unverified. Report hash matches fetched bytes. EIP-712 signature recovers to `upgrade-siren:owner`. ABI diff. Storage-layout result. Sourcify links." |
| 1:45 | Run three prepared scenarios: Safe upgrade → `SAFE`. Dangerous upgrade → `SIREN`. Unverified upgrade → `SIREN`. | "Three scenarios. Verified safe upgrade. Verified dangerous upgrade with `sweep()` and incompatible storage. Unverified implementation." |
| 2:10 | Run live public-read scenario against an existing mainnet protocol without `upgrade-siren:*` records | "Protocols that have not opted in still get a verdict. Public-read mode. Lower confidence. Never `SAFE`." |
| 2:20 | Click "Copy governance comment", show short / forum / vote-reason format switcher | "Delegates can paste a one-paragraph reason directly into Snapshot or Discourse. Evidence link inside." |
| 2:45 | Sponsor close (Single-Contract) | "Sourcify is the evidence. ENS is the contract identity surface." |

### Required scenarios

| Scenario | Verdict |
|---|---|
| Verified safe upgrade | `SAFE` |
| Verified dangerous upgrade (`sweep` + incompatible storage) | `SIREN` |
| Unverified or mismatched upgrade | `SIREN` |
| Live public-read protocol | `REVIEW` or `SIREN`; never `SAFE` |

## Bench Flow (90 seconds)

### Core moment

Input:

```text
upgradesiren.eth
```

Output (real values vary per fetch):

```text
67 / 100 — Tier B
Seniority 71 · Relevance 63
Verified ⓘ Sourcify · Onchain · ENS    Unverified ⓘ GitHub
"Score measures verifiability and code-quality signals. It does not predict intent."
```

Line:

> Same product, second front door. Any ENS name. **No data, no score.**

### Beats

| Time | Action | Voiceover |
|---|---|---|
| 0:00 | Type a real existing ENS name (Daniel chooses on-site from a hackathon team's agent or a well-known agent ENS) | "Same engine, second front door. Any ENS." |
| 0:10 | Score banner renders | "One number. Seniority. Relevance. Disclaimer right there: it measures verifiability, not intent." |
| 0:20 | Source grid renders four tiles. GitHub tile shows `unverified` badge. | "Four sources. GitHub is unverified — values count for sixty percent until cross-signed. Sourcify, on-chain, ENS — all verified." |
| 0:35 | Click Sourcify tile → drawer → upgrade history timeline → row highlights `slot 5: uint256 → address` red | "Sourcify drawer: every contract, every upgrade. Slot five changed type — storage collision. Score reflects it." |
| 0:55 | Back to grid → click GitHub tile → repo grid → green CI badge on featured repo | "GitHub drawer: top twenty repos. CI pass rate. Test presence. Bug hygiene. Releases. All from public API." |
| 1:10 | Click on-chain tile → first tx 2018, recent 90d tx 412 | "On-chain: first transaction. Total volume. Recent activity." |
| 1:20 | (If P1 shipped) Click "Submit similarity" on unverified Sourcify entry → score climbs | "The unverified contract is structurally similar to a known one. Sourcify auto-verifies. Score climbs without any on-chain action." |
| 1:30 | Final sponsor close | "Sourcify: the only verified seniority source, plus storage-layout history. ENS: universal subject registry. Future Society: public-good transparency, not just for upgrades." |

### Required scenarios

| Scenario | Expected output |
|---|---|
| Subject with `agent-bench:bench_manifest` and verified Sourcify | High Bench score (B–A tier) with breakdown showing each component |
| Subject without manifest (public-read fallback) | Partial Bench score with `confidence: public-read` badge, tier ceiling A |
| Subject with one storage-collision in upgrade history | Score impacted; Sourcify drawer shows the collision row red |
| (P1) Subject with one unverified Sourcify entry, then similarity-submitted | Score lifts visibly after Sourcify confirms |

## Sponsor Close (30 seconds)

> *"Two surfaces. One engine. For Sourcify, the data is the core — queried in parallel, written back via similarity. For ENS, names are the universal registry — atomic manifests, subnames, live-resolved every request. For ETHPrague Future Society, this is public-good transparency for users, voters, agents, and teams."*

If pitching Umia (optional), append:

> *"Same Bench API powers a venture launch reviewer's screening pipeline. Per-subject due diligence. Continuous monitoring. Signed reports."*

## Booth Logistics

- Hotspot ready in case Wi-Fi fails.
- Recorded demo on disk with clearly labeled `recorded: true` overlay if shown.
- Pre-warmed cache for all four demo subjects (Single-Contract three + Bench three).
- Hardware: laptop + external monitor for visibility.
- Daniel chooses the on-site Bench subject ENS once Wi-Fi reliability is known. Fallback: a recorded run.

## Five-Second Moments (judging tie-break)

### Single-Contract

A protocol name resolves through ENS, the proxy implementation has changed, the screen turns from green to red:

> No source, no upgrade.

### Bench

An ENS name resolves through ENS, four source tiles render in parallel, the score banner reads `Tier B — Seniority 71 · Relevance 63`, the GitHub tile carries an unverified badge:

> No data, no score. Verifiability is rewarded.
