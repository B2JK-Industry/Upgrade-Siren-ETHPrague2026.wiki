# Product Architecture

## Final Product Shape

Upgrade Siren has one core engine and two report surfaces.

```text
ENS subject name
  -> identity resolver
  -> source collectors
  -> evidence normalizer
  -> scoring engine
  -> confidence engine
  -> report renderer
```

Surfaces:

| Route | Surface | Primary question |
|---|---|---|
| `/b/[name]` | Agent Bench report | How senior, relevant, and verifiable is this agent? |
| `/compare?names=a,b,c` | Agent comparison | Which agent has stronger evidence and why? |
| `/r/[name]` | Contract Risk report | Is this upgradeable contract safe enough to trust? |

Agent Bench is the main final-demo surface. Contract Risk is a supporting evidence drilldown and a standalone safety product.

## End-to-End Flow

### Agent Bench

```text
User enters atlas.demo.upgradesiren.eth
  -> resolve ENS
  -> read agent-bench:bench_manifest if present
  -> infer public-read manifest if absent
  -> collect Sourcify evidence
  -> collect GitHub evidence
  -> collect on-chain evidence
  -> collect ENS-internal evidence
  -> collect portfolio claims
  -> normalize raw attributes
  -> apply trust multipliers
  -> compute seniority, relevance, confidence
  -> render report page
```

### Contract Risk Drilldown

```text
User opens a contract from the portfolio
  -> route to /r/[name]
  -> resolve upgrade-siren:* records when present
  -> read EIP-1967 implementation slot
  -> fetch Sourcify metadata
  -> compare previous vs current implementation
  -> verify signed Siren Report when present
  -> return SAFE / REVIEW / SIREN
```

## ENS Records

### Agent Bench Records

Namespace:

```text
agent-bench:*
```

Primary record:

```text
agent-bench:bench_manifest
```

Manifest shape:

```json
{
  "schema": "agent-bench-manifest@1",
  "subjectKind": "ai-agent",
  "displayName": "Atlas",
  "operator": "0x...",
  "portfolio": [
    {
      "kind": "contract",
      "name": "Atlas Treasury Monitor",
      "chainId": 11155111,
      "address": "0x...",
      "ens": "treasury.atlas.demo.upgradesiren.eth",
      "role": "production-monitor"
    }
  ],
  "github": {
    "org": "atlas-agent",
    "repos": ["atlas-core", "atlas-monitor", "atlas-sdk"],
    "verification": "unverified | ens-signed | verified"
  },
  "claims": [
    {
      "id": "claim-001",
      "type": "capability",
      "label": "Monitors grant opportunities daily",
      "evidenceUri": "https://...",
      "trust": "self-asserted"
    }
  ],
  "context": {
    "primaryDomain": "public-goods",
    "targetReviewer": "umia",
    "tags": ["grant-monitoring", "public-goods", "research"]
  },
  "updatedAt": "2026-05-09T18:00:00Z"
}
```

Rules:

- If the manifest exists, it becomes the subject's opt-in evidence index.
- If it is absent, the page enters public-read mode.
- Public-read mode can still produce a report, but confidence is lower.
- The manifest can point to public evidence but must not store secrets.
- Future signed manifests can bind the manifest to the ENS owner or operator.

### ENSIP-26 Compatibility

Agent names should also expose standards-compatible context records when available:

| Record | Meaning |
|---|---|
| `agent-context` | Human-readable summary of the agent and its evaluation context |
| `agent-endpoint[web]` | Public report URL |
| `agent-endpoint[mcp]` | Future MCP endpoint, not required for the final hackathon demo |

### Contract Risk Records

Namespace:

```text
upgrade-siren:*
```

Stable records:

| Record | Meaning |
|---|---|
| `upgrade-siren:chain_id` | Chain where the proxy lives |
| `upgrade-siren:proxy` | Proxy address |
| `upgrade-siren:owner` | Operator/report signer |
| `upgrade-siren:schema` | Schema version |

Atomic changing record:

```text
upgrade-siren:upgrade_manifest
```

The atomic manifest avoids multi-record desync during upgrades.

## Source Engines

### 1. Sourcify Engine

Purpose:

- Verify code.
- Extract ABI and storage layout.
- Detect proxy and implementation metadata.
- Provide contract-level evidence inside an agent portfolio.

Attributes:

| Attribute | Raw input | Normalized output | Used for |
|---|---|---|---|
| `verifiedContractsCount` | Number of portfolio contracts with Sourcify match | 0..1 | Seniority |
| `exactMatchRatio` | exact/full matches divided by total contracts | 0..1 | Seniority, confidence |
| `metadataCompleteness` | ABI, storageLayout, sources, compiler metadata present | 0..1 | Confidence |
| `storageHygieneScore` | No incompatible layout changes across proxy history | 0..1 | Seniority, risk |
| `riskySelectorCount` | Added risky selectors such as sweep, setOwner, arbitrary call | 0..1 inverted | Risk, relevance penalty |
| `sourceLicensePresence` | SPDX/license visibility | 0..1 | Seniority |
| `proxyResolutionCoverage` | Sourcify can resolve proxy -> implementation | 0..1 | Confidence |
| `contractRecency` | Recently verified or updated contracts | 0..1 | Relevance |

Drawer UX:

- Contract list with verification status.
- Exact/partial/unverified badge.
- Proxy and implementation chain.
- Storage-layout timeline.
- ABI diff table.
- Source links.
- "Open Contract Risk report" CTA to `/r/[name]`.

### 2. GitHub Engine

Purpose:

- Measure engineering maturity.
- Detect whether the agent has real maintained software.
- Discount unverified ownership.

Attributes:

| Attribute | Raw input | Normalized output | Used for |
|---|---|---|---|
| `repoCount` | Public repos in manifest/org | 0..1 | Seniority |
| `repoAgeMonths` | Oldest relevant repo age | 0..1 | Seniority |
| `recentCommits90d` | Commits in last 90 days | 0..1 | Relevance |
| `ciPassRate` | Recent workflow success ratio | 0..1 | Seniority |
| `testPresence` | Test folders/files detected | 0..1 | Seniority |
| `releaseCount` | Tagged releases | 0..1 | Seniority |
| `issueHygiene` | Closed bug/issues ratio and stale issue count | 0..1 | Seniority |
| `securityHygiene` | SECURITY.md, dependabot, lockfiles | 0..1 | Seniority |
| `licensePresence` | LICENSE and SPDX signals | 0..1 | Confidence |
| `readmeQuality` | README exists, not empty, includes usage | 0..1 | Relevance |

Trust:

- Verified GitHub ownership: multiplier `1.0`.
- ENS-signed GitHub claim: multiplier `0.85`.
- Unverified GitHub claim: multiplier `0.6`.
- Self-asserted repository URL with no ownership proof: multiplier `0.35`.

Drawer UX:

- Top repositories grid.
- CI status.
- Test presence.
- Release history.
- Issue hygiene.
- Security/license badges.
- Trust-discount explanation.

### 3. On-Chain Engine

Purpose:

- Prove the agent has public operational history.
- Detect age, activity, deployments, and continuity.

Attributes:

| Attribute | Raw input | Normalized output | Used for |
|---|---|---|---|
| `firstSeenAgeDays` | Earliest transaction or deployment | 0..1 | Seniority |
| `txCountTotal` | Total relevant transactions | 0..1 | Seniority |
| `txCountRecent90d` | Recent relevant transactions | 0..1 | Relevance |
| `contractsDeployedCount` | Deployed contracts linked to subject | 0..1 | Seniority |
| `uniqueInteractors` | Distinct interacting addresses | 0..1 | Relevance |
| `networkCoverage` | Mainnet/testnet/L2 spread | 0..1 | Seniority |
| `activityContinuity` | Activity across multiple months | 0..1 | Seniority |
| `portfolioAddressMatch` | Manifest addresses match observed chain evidence | 0..1 | Confidence |

Drawer UX:

- First seen.
- Recent activity.
- Deployment list.
- Address chips.
- Chain/network breakdown.
- Evidence links to explorers.

### 4. ENS Engine

Purpose:

- Bind the subject to a public identity.
- Measure identity completeness and stability.

Attributes:

| Attribute | Raw input | Normalized output | Used for |
|---|---|---|---|
| `ensNameAgeDays` | Registration or first seen date | 0..1 | Seniority |
| `manifestPresent` | `agent-bench:bench_manifest` exists | 0 or 1 | Confidence |
| `recordsCompleteness` | Required/optional records present | 0..1 | Confidence |
| `subnameCount` | Relevant subnames under the subject namespace | 0..1 | Seniority |
| `resolverStability` | Resolver changed rarely vs frequently | 0..1 | Confidence |
| `ownerConsistency` | Owner/operator/signers align | 0..1 | Confidence |
| `endpointPresence` | Web endpoint and context records present | 0..1 | Relevance |

Drawer UX:

- ENS name.
- Owner/operator.
- Resolved records.
- Manifest JSON viewer.
- Subname list.
- Standards-compatible records.
- Confidence warnings if ownership is ambiguous.

### 5. Portfolio Claim Engine

Purpose:

- Turn agent claims into evidence-weighted facts.

Claim categories:

| Claim type | Examples |
|---|---|
| Capability | "Finds grant opportunities daily" |
| Production usage | "Used by 4 DAOs" |
| Revenue | "Generated $X" |
| Security | "Audits upgrade risks" |
| Research output | "Publishes reports" |
| Public-good impact | "Supports civic or regenerative workflows" |

Claim states:

| State | Meaning | Trust multiplier |
|---|---|---:|
| `verified` | Backed by public source and identity binding | 1.0 |
| `signed` | Signed by ENS owner/operator but not independently verified | 0.85 |
| `public-unverified` | Public URL exists but ownership or accuracy is not proven | 0.6 |
| `self-asserted` | Only stated in manifest | 0.35 |
| `missing` | Claimed elsewhere but no evidence found | 0 |

Drawer UX:

- Claim list.
- Evidence link per claim.
- Trust badge.
- Discount explanation.
- Contribution to relevance and confidence.

## Scores

### Seniority Score

Seniority measures proven history and operational maturity.

Weights:

| Component | Weight |
|---|---:|
| Sourcify verified-code maturity | 30 |
| GitHub engineering maturity | 25 |
| On-chain operational history | 20 |
| ENS identity maturity | 10 |
| Portfolio evidence depth | 15 |
| **Total** | **100** |

Example:

```text
seniority =
  sourcifyScore * 0.30 +
  githubScore * 0.25 +
  onchainScore * 0.20 +
  ensScore * 0.10 +
  portfolioScore * 0.15
```

Every component must expose:

- raw value,
- normalized value,
- weight,
- trust multiplier,
- final contribution,
- source link.

### Relevance Score

Relevance measures fit for the selected context.

Default context for the agent demo:

```text
agentic venture due diligence
```

Weights:

| Component | Weight |
|---|---:|
| Category fit | 25 |
| Recent activity | 20 |
| Portfolio alignment | 20 |
| Public-good / Umia fit | 15 |
| Claim credibility | 10 |
| Demo readiness | 10 |
| **Total** | **100** |

Relevance is contextual. A monitoring agent can be highly relevant for due diligence and weak for trading. The UI must show the selected context.

### Confidence Score

Confidence measures how much the report can trust its own inputs.

Inputs:

| Component | Meaning |
|---|---|
| Source coverage | How many expected sources returned usable data |
| Verification coverage | How much evidence is verified or signed |
| Identity binding | Whether ENS, GitHub, contracts, and operator align |
| Freshness | Whether data is recent enough |
| Error rate | Whether source fetches failed |
| Mock state | Whether any demo data is synthetic |

Confidence tiers:

| Tier | Meaning |
|---|---|
| High | Most important claims are verified or signed, sources are fresh |
| Medium | Useful report, but some claims or sources are unverified |
| Low | Report mostly public-read or claim-heavy |
| Mock | Demo-only, must be visibly labeled |

Confidence is not a quality score. It is a trustworthiness score for the report inputs.

### Overall Display Score

The report can show one headline score, but it must never hide the axes.

Recommended display:

```text
78 / 100
Seniority 82
Relevance 74
Confidence High
```

Formula:

```text
headlineScore = seniority * 0.55 + relevance * 0.45
```

Confidence does not directly raise the score. Low confidence caps the displayed tier.

Tier mapping:

| Tier | Rule |
|---|---|
| S | 90+ headline and high confidence |
| A | 75+ headline and medium-or-higher confidence |
| B | 60+ headline |
| C | 45+ headline |
| D | below 45 |
| U | not enough usable evidence |

Public-read mode cannot display `S`. Low confidence cannot display `S` or `A`.

## Agent Report Page UX

### Above the Fold

The first viewport must contain:

- ENS name.
- Display name.
- Subject kind.
- Headline score.
- Seniority score.
- Relevance score.
- Confidence tier.
- Last updated timestamp.
- Source coverage count.
- Primary warning if confidence is low.
- Compare CTA.
- Export/share CTA.

Visual priority:

1. Headline score.
2. The three axes.
3. Confidence explanation.
4. Source coverage.

### Source Grid

Five cards:

| Card | Required visible fields |
|---|---|
| Sourcify | verified contracts, unverified contracts, storage hygiene, risk count |
| GitHub | repos, CI, tests, releases, trust discount |
| On-chain | first seen, recent activity, deployments, interactors |
| ENS | manifest status, record completeness, owner consistency |
| Portfolio claims | claims count, verified claims, discounted claims |

Each card has:

- contribution number,
- trust badge,
- freshness badge,
- "open details" action.

### Score Breakdown Table

Required columns:

| Column | Meaning |
|---|---|
| Attribute | Human-readable attribute name |
| Source | Sourcify, GitHub, on-chain, ENS, portfolio |
| Raw value | Actual value before normalization |
| Normalized | 0..1 |
| Weight | Component weight |
| Trust | Multiplier applied |
| Contribution | Points contributed |
| Evidence | Link or drawer anchor |

This table is non-negotiable. It is the core defense against "vibes score" criticism.

### Portfolio Section

Each portfolio item card shows:

- name,
- kind,
- role,
- chain/address/ENS if contract-backed,
- verification status,
- relevance tag,
- risk status,
- link to `/r/[name]` if contract-backed,
- source references.

Portfolio items can be:

- contracts,
- repositories,
- endpoints,
- reports,
- datasets,
- public claims,
- external integrations.

### Improvement Section

Every report ends with "How to improve this score".

Examples:

- Verify contracts on Sourcify.
- Publish an `agent-bench:bench_manifest`.
- Cross-sign GitHub ownership.
- Add tests and CI.
- Publish a SECURITY.md.
- Add evidence for claimed production usage.
- Keep portfolio contracts linked under ENS.
- Reduce unverified claims.

This turns the product from a judgement tool into an improvement loop.

## Comparison View UX

Route:

```text
/compare?names=atlas,nova,mirage
```

Required layout:

- Three agent cards side by side on desktop.
- Stacked cards on mobile.
- Same score axes on every card.
- Source coverage strip.
- Top three strengths.
- Top three risks.
- "Open full report" button.

Comparison matrix:

| Row | Meaning |
|---|---|
| Headline score | Overall visible score |
| Seniority | Proven history |
| Relevance | Context fit |
| Confidence | Evidence trust |
| Sourcify | Verified-code contribution |
| GitHub | Engineering contribution |
| On-chain | Operational contribution |
| ENS | Identity contribution |
| Portfolio claims | Claim verification |

The comparison page must make Mirage visibly weaker because its claims are discounted, not because the UI says so.

## Contract Risk Report UX

Route:

```text
/r/[name]
```

Verdicts:

| Verdict | Meaning |
|---|---|
| `SAFE` | No high-risk signal found and evidence is sufficient |
| `REVIEW` | Evidence incomplete or moderate risk found |
| `SIREN` | High-risk signal found |

Contract Risk must show:

- proxy,
- previous implementation,
- current implementation,
- Sourcify verification status,
- signature status when signed report exists,
- ABI diff,
- storage diff,
- source links,
- governance comment.

Inside Agent Bench, Contract Risk appears as a drilldown from a portfolio contract.

## Data Freshness

Every source card shows freshness.

Recommended TTLs:

| Source | TTL |
|---|---:|
| ENS records | 5 minutes |
| Sourcify verification status | 15 minutes |
| Sourcify metadata/source files | 24 hours |
| GitHub repo metadata | 1 hour |
| GitHub workflow runs/issues | 15 minutes |
| On-chain reads | 5 minutes |
| Score result | 5 minutes |

If cache is stale, the UI labels it. Stale data can still be useful, but must never look fresh.

## Error States

Every failure must be visible.

| Failure | UI response |
|---|---|
| ENS name not found | Show name-not-found state and allow raw address when relevant |
| No `agent-bench` manifest | Enter public-read mode |
| GitHub rate limit | Show GitHub card degraded, not page failure |
| Sourcify unavailable | Show Sourcify card degraded and use stale cache if available |
| On-chain RPC failure | Show source failure and lower confidence |
| Malformed manifest | Show parse error and raw record |
| No evidence | Return `U` tier, not fake score |
| Mock data | Show persistent `mock: true` banner |

The report must degrade source-by-source. One failed source must not kill the full report unless it is the identity resolver.

## Report JSON

Final report output:

```json
{
  "schema": "agent-bench-report@1",
  "subject": {
    "name": "atlas.demo.upgradesiren.eth",
    "kind": "ai-agent",
    "displayName": "Atlas",
    "mode": "manifest | public-read | mock"
  },
  "scores": {
    "headline": 78,
    "seniority": 82,
    "relevance": 74,
    "confidence": {
      "value": 88,
      "tier": "high"
    },
    "tier": "A"
  },
  "sources": {
    "sourcify": {},
    "github": {},
    "onchain": {},
    "ens": {},
    "portfolio": {}
  },
  "breakdown": [
    {
      "attribute": "exactMatchRatio",
      "source": "sourcify",
      "rawValue": "5/6 contracts exact match",
      "normalized": 0.83,
      "weight": 10,
      "trust": 1.0,
      "contribution": 8.3,
      "evidence": "https://..."
    }
  ],
  "recommendations": [
    "Cross-sign GitHub ownership to remove the 0.6 trust discount."
  ],
  "generatedAt": "2026-05-09T18:00:00Z",
  "mock": false
}
```

## Non-Goals

The final product is not:

- an investment recommendation,
- an intent predictor,
- a token launchpad,
- a private audit replacement,
- a generic AI rating site,
- an LLM vibes score,
- a blacklist.

The product measures public verifiability, technical maturity, relevance, and evidence quality.
