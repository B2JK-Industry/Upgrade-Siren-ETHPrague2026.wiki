# Product Architecture

## Two-Mode Topology

```text
                    Browser
                       │
                       ▼
            ┌──────────────────────┐
            │ Landing mode-detect  │
            └─┬──────────────────┬─┘
              │                  │
   has        │                  │  has
   upgrade-   │                  │  agent-bench:
   siren:     │                  │  bench_manifest
   proxy      │                  │  (or fallback)
              ▼                  ▼
        ┌──────────┐       ┌──────────┐
        │ /r/[name]│       │ /b/[name]│
        │ Single-  │       │  Bench   │
        │ Contract │       │   Mode   │
        └────┬─────┘       └────┬─────┘
             │                  │
             └──────┬───────────┘
                    ▼
        ┌────────────────────────┐
        │ Shared evidence engine │
        │ ENS resolver           │
        │ Sourcify v2 fetcher    │
        │ EIP-1967 slot reader   │
        │ Verdict + score logic  │
        │ EIP-712 sign/verify    │
        └────────────────────────┘
```

## ENS Layer (Both Modes)

### Single-Contract namespace: `upgrade-siren:*`

Stable public pointers per protocol contract:

| Record | Purpose |
|---|---|
| `upgrade-siren:chain_id` | Chain where the contract lives |
| `upgrade-siren:proxy` | Proxy address |
| `upgrade-siren:owner` | Operator address authorized to sign reports |
| `upgrade-siren:schema` | JSON schema pointer for records |

Atomic upgrade manifest:

| Record | Purpose |
|---|---|
| `upgrade-siren:upgrade_manifest` | Single JSON: previous impl, current impl, report URI, report hash, version, effective timestamp, previous-manifest hash |

ENSIP-26 compatibility records (`agent-context`, `agent-endpoint[web]`, `agent-endpoint[mcp]`) are populated for demo names.

### Bench namespace: `agent-bench:*`

| Record | Purpose |
|---|---|
| `agent-bench:bench_manifest` | Single JSON describing every data source for the subject |
| `agent-bench:owner` | Address authorized to update the manifest |
| `agent-bench:schema` | Pointer to JSON schema version (`agent-bench-manifest@1`) |

Manifest shape:

```json
{
  "schema": "agent-bench-manifest@1",
  "kind": "ai-agent | human-team | project",
  "sources": {
    "sourcify": [{ "chainId": 1, "address": "0x...", "label": "..." }],
    "github":   { "owner": "...", "verified": false, "verificationGist": null },
    "onchain":  { "primaryAddress": "0x...", "claimedFirstTxHash": null },
    "ensInternal": { "rootName": "subject.eth" }
  },
  "version": 1,
  "previousManifestHash": "0x..."
}
```

Both namespaces co-exist on the same ENS without conflict. ENS does not store secrets or fast-changing private state.

## Single-Contract Mode

```text
ENS name
  → live records (stable + atomic upgrade manifest)
  → if absent: public-read fallback from ENS addr() or input address
  → chain reads (EIP-1967 slot + Upgraded events)
  → Sourcify evidence (verification, ABI, storage layout, compiler metadata)
  → deterministic diff (ABI risky-selector, storage-layout compatibility, dangerous-pattern)
  → EIP-712 signature recovery against upgrade-siren:owner (signed-manifest path)
  → Siren Report
  → public verdict (SAFE | REVIEW | SIREN)
```

### Public-Read Fallback (Single-Contract)

If a protocol has not published `upgrade-siren:*` records, the app inspects an address or standard ENS address record:

- Read EIP-1967 proxy state.
- Fetch Sourcify evidence for the live implementation.
- Return lower-confidence `public-read`.
- Never return `SAFE`. Verdicts are limited to `REVIEW` or `SIREN`.

## Bench Mode

```text
ENS name
  → agent-bench:bench_manifest (atomic JSON)
  → if absent: public-read manifest inferred from addr() + Sourcify all-chains
  → 4 source fetchers in parallel:
       Sourcify    (verified)    — per-contract verdict, storage-layout history aggregator
       GitHub      (unverified)  — workflows, repos, issues, releases, contents probes
       On-chain    (verified)    — first tx, totals, recent activity, deploys
       ENS-internal(verified)    — registration, subnames, text records, last update
  → trust-discount applied (unverified × 0.6)
  → score engine
       seniority axis: 6 components, weights sum 1.0
       relevance axis: 4 components, weights sum 1.0
       score = 0.5*seniority + 0.5*relevance, scaled 0–100
  → tier mapping (S | A | B | C | D | U)
  → render: score banner + 4-tile source grid + per-source drawer
```

### Public-Read Fallback (Bench)

When a subject ENS has no `agent-bench:bench_manifest`:

- `sources.onchain.primaryAddress` ← ENS `addr()` record
- `sources.sourcify` ← `GET /v2/contract/all-chains/{primaryAddress}` matches
- `sources.github` ← absent
- `sources.ensInternal` ← derived from ENS subgraph

Banner shows `confidence: public-read`. Tier ceiling is `A` until an opt-in manifest is published.

## Sourcify Layer

Used identically in both modes. Field selection priority:

| Tier | Fields |
|---|---|
| P0 | `match`, `creationMatch`, `runtimeMatch`, `abi`, `signatures.function`, `signatures.event`, `storageLayout`, full `compilation`, `metadata.sources[].license`, `sources` |
| P1 | `proxyResolution.isProxy/proxyType/implementations`, `creationBytecode.recompiledBytecode` vs `onchainBytecode`, `userdoc`, `devdoc` |
| P2 | `cborAuxdata`, `transformations`, `stdJsonInput`, `stdJsonOutput` |

GREEN tile rule: a Sourcify-tracked contract is GREEN only when both `creationMatch == exact_match` AND `runtimeMatch == exact_match`.

### Storage-Layout Hygiene Aggregator

For each proxy in a subject's portfolio:

1. Fetch `proxyResolution.implementations` from Sourcify.
2. Order chronologically (RPC deployment block; fallback `verifiedAt asc`).
3. For each consecutive pair, compare storage-layout arrays:
   - same slot, same type, same label → SAFE
   - same slot, same type, diff label → SOFT (rename)
   - same slot, different type → COLLISION
   - slot used in earlier impl, missing in later → REMOVED
   - new variable in unused slot → SAFE (append)
4. Per-proxy hygiene = avg over upgrade pairs of `{1.0 SAFE, 0.5 SOFT, 0.0 COLLISION/REMOVED}`.
5. Per-subject portfolio hygiene = avg over proxies (proxies with no upgrades count as 1.0).

### Bytecode Similarity Submit

For unverified Sourcify entries in a subject's portfolio:

```text
POST /v2/verify/similarity/{chainId}/{address}
  → poll /v2/verify/{verificationId} until terminal
  → if SUCCESS, re-fetch /v2/contract/{chainId}/{address}
  → re-evaluate score (may climb)
```

The product writes back into the Sourcify dataset, not just consumes it.

## Verdict Engine (Single-Contract)

| Condition | Verdict |
|---|---|
| New implementation unverified | `SIREN` |
| ENS manifest current implementation mismatches proxy slot | `SIREN` |
| Upgrade Siren manifest absent (public-read mode) | `REVIEW` unless a `SIREN` rule triggers; never `SAFE` |
| Owner absent in signed-manifest path | `SIREN` |
| Production report unsigned or signature-invalid | `SIREN` |
| Storage layout incompatible | `SIREN` |
| Risky selector added (e.g. `sweep`, arbitrary `call`) | `REVIEW` or `SIREN` depending on mitigation context |
| Missing evidence (ABI/storage absent) | `REVIEW` unless a `SIREN` rule triggers |
| Verified, low-risk diff | `SAFE` |

## Score Engine (Bench)

### Seniority axis (locked, weights sum 1.0)

| Component | Source | Trust | Weight |
|---|---|---|---|
| `compileSuccess` | Sourcify | verified | 0.25 |
| `ciPassRate` | GitHub | unverified | 0.20 |
| `testPresence` | GitHub | unverified | 0.15 |
| `bugHygiene` | GitHub | unverified | 0.10 |
| `repoHygiene` | GitHub | unverified | 0.15 |
| `releaseCadence` | GitHub | unverified | 0.15 |

Effective max seniority without GitHub cross-sign verification = 0.70.

### Relevance axis (provisional, weights sum 1.0)

| Component | Source | Trust | Weight |
|---|---|---|---|
| `sourcifyRecency` | Sourcify | verified | 0.30 |
| `githubRecency` | GitHub | unverified | 0.30 |
| `onchainRecency` | RPC | verified | 0.25 |
| `ensRecency` | ENS subgraph | verified | 0.15 |

Effective max relevance = 0.88.

### Aggregation with trust discount

```text
contribution(c) = weight(c) * value(c) * trust_factor(c)
trust_factor    = 1.0 if source verified, else 0.6

seniority = sum of seniority contributions
relevance = sum of relevance contributions
score_raw = 0.5 * seniority + 0.5 * relevance
score_100 = round(score_raw * 100)
```

Tier mapping: S(90+) / A(75+) / B(60+) / C(45+) / D(<45) / U(<2 non-empty sources).

## Siren Report Schema (Single-Contract)

```json
{
  "name": "vault.demo.upgradesiren.eth",
  "chainId": 11155111,
  "proxy": "0x...",
  "previousImplementation": "0x...",
  "currentImplementation": "0x...",
  "verdict": "SAFE | REVIEW | SIREN",
  "summary": "Human-readable explanation",
  "findings": [],
  "sourcify": { "previousVerified": true, "currentVerified": false, "links": [] },
  "mode": "signed-manifest | public-read | mock",
  "confidence": "operator-signed | public-read | mock",
  "ens": { "recordsResolvedLive": true, "manifestHash": "0x...", "owner": "0x..." },
  "auth": {
    "status": "valid | missing | invalid | not-applicable",
    "signatureType": "EIP-712",
    "signer": "0x...",
    "signature": "0x...",
    "signedAt": "ISO-8601"
  },
  "recommendedAction": "approve | review | reject | wait",
  "generatedAt": "ISO-8601"
}
```

Production reports are EIP-712 signed. The verdict engine refuses unsigned or invalidly signed production reports. Mock-labeled reports are tagged `mock: true`.

## Subject Bench Report Schema (Bench)

```json
{
  "subject": { "ens": "subject.eth", "kind": "ai-agent", "owner": "0x..." },
  "manifestSource": "agent-bench-manifest@1 | public-read",
  "sources": {
    "sourcify":     { "verified": true,  "signals": { ... }, "contracts": [ ... ] },
    "github":       { "verified": false, "signals": { ... }, "repos": [ ... ] },
    "onchain":      { "verified": true,  "signals": { ... } },
    "ensInternal":  { "verified": true,  "signals": { ... } }
  },
  "score": {
    "value": 67,
    "tier": "B",
    "seniority": 71,
    "relevance": 63,
    "breakdown": [ { "component": "compileSuccess", "weight": 0.25, "value": 1.0, "trust": 1.0, "contribution": 0.25 }, ... ]
  },
  "fetchedAt": "ISO-8601",
  "cacheState": "fresh | hit | stale"
}
```

## Caching

Upstash Redis via Vercel Marketplace. Key shapes and TTLs:

| Key | TTL |
|---|---|
| `sourcify:{chainId}:{address}:fields=...` | 24h verified, 60s unverified |
| `github:{owner}:meta` | 1h |
| `github:{owner}:repos` | 1h |
| `github:{owner}:{repo}:runs` | 15min |
| `github:{owner}:{repo}:issues:bug` | 15min |
| `github:{owner}:{repo}:contents:{path}` | 1h |
| `onchain:{chain}:{address}:firstTx` | 24h (immutable) |
| `onchain:{chain}:{address}:counts` | 5min |
| `ens-internal:{name}` | 5min |
| `bench:{name}:report` | 5min |
