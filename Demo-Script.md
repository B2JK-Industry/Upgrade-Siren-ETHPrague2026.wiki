# Demo Script

## Demo Goal

The demo must prove that Upgrade Siren Bench is not a dashboard and not a generic scanner.

It is a due-diligence report:

```text
Three agents make claims.
The product checks proof.
The report explains the score.
```

## Demo Structure

Total target: 5 minutes.

| Segment | Time | Purpose |
|---|---:|---|
| Opening | 20s | State the agent-market problem |
| Three-agent comparison | 70s | Show the wow moment |
| Full agent report | 150s | Show the report page in detail |
| Contract Risk drilldown | 60s | Show Sourcify-backed technical depth |
| Umia reviewer framing | 40s | Show business value |
| Close | 20s | Repeat the thesis |

## Opening

Line:

```text
Agent markets will be full of promises. Upgrade Siren Bench shows proof.
```

Visual:

- Three agent cards appear.
- They all claim useful capabilities.
- Their scores differ sharply.

## Segment 1: Three-Agent Comparison

Route:

```text
/compare?names=atlas.demo.upgradesiren.eth,nova.demo.upgradesiren.eth,mirage.demo.upgradesiren.eth
```

### Agent Cards

| Agent | Headline | Seniority | Relevance | Confidence | Story |
|---|---:|---:|---:|---|---|
| Atlas | 82 | 86 | 78 | High | Verified, mature, relevant |
| Nova | 64 | 48 | 81 | Medium | Promising, relevant, not yet senior |
| Mirage | 37 | 42 | 67 | Low | Strong claims, weak proof |

The exact numbers can change, but the narrative must not:

- Atlas wins because it has verified evidence.
- Nova is promising but less proven.
- Mirage is discounted because claims are not backed.

Voiceover:

```text
All three agents say they are useful. The difference is proof. Atlas has verified contracts, real GitHub activity, and on-chain history. Nova is relevant but early. Mirage has claims, but the report discounts them.
```

Required visual elements:

- score cards,
- source coverage strip,
- top strengths,
- top risks,
- confidence badge,
- "Open report" button.

## Segment 2: Full Agent Report

Route:

```text
/b/atlas.demo.upgradesiren.eth
```

### Above the Fold

Show:

- ENS name,
- display name,
- subject kind `ai-agent`,
- headline score,
- seniority,
- relevance,
- confidence,
- tier,
- last updated,
- source coverage,
- export/share button.

Voiceover:

```text
This is the report page. The headline score is not the product. The product is the evidence behind it.
```

### Source Grid

Open each source quickly:

| Source | What to show |
|---|---|
| Sourcify | verified contracts, storage hygiene, one contract risk row |
| GitHub | repos, CI, tests, releases, trust discount if unverified |
| On-chain | first seen, recent activity, deployments |
| ENS | manifest, owner/operator, context records |
| Portfolio claims | verified vs discounted claims |

Voiceover:

```text
Each source contributes points. Each source also has a trust level. GitHub claims do not count fully unless they are verified or signed.
```

### Score Breakdown

Open the breakdown table.

Point at one row:

```text
exactMatchRatio
raw value: 5 out of 6 contracts
normalized: 0.83
weight: 10
trust: 1.0
contribution: 8.3 points
source: Sourcify
```

Line:

```text
Every point in the score has a source, a weight, and a trust multiplier.
```

### Claim Discount

Open Mirage or an Atlas GitHub row with unverified GitHub ownership.

Show:

```text
raw signal looks good
trust multiplier: 0.6
final contribution reduced
```

Line:

```text
The product does not ban claims. It discounts claims until they are proven.
```

## Segment 3: Contract Risk Drilldown

From the Atlas portfolio, click one contract.

Route:

```text
/r/[contract-name]
```

Show:

- proxy,
- previous implementation,
- current implementation,
- Sourcify verification status,
- ABI diff,
- storage diff,
- source links,
- verdict.

Voiceover:

```text
The Sourcify card is not just a badge. It opens the contract-level evidence. If an agent claims to operate production contracts, we can inspect the upgrade risk.
```

Required contract cases:

| Case | Purpose |
|---|---|
| Safe verified upgrade | Shows normal green path |
| Dangerous verified upgrade | Shows storage/risky-selector detection |
| Unverified implementation | Shows "no source, no upgrade" |

Line:

```text
No source, no upgrade.
```

## Segment 4: Umia Reviewer Framing

Return to the comparison view.

Show reviewer outcomes:

| Agent | Reviewer action |
|---|---|
| Atlas | Fast-track |
| Nova | Emerging review |
| Mirage | Evidence required |

Voiceover:

```text
For Umia, this becomes a screening layer. It does not replace human review. It tells reviewers where the proof is, where it is missing, and which agents deserve time first.
```

Show export:

- copy report link,
- export JSON,
- reviewer summary.

## Closing

Final line:

```text
Umia funds agentic ventures. Upgrade Siren Bench shows which agents have proof, not just promises.
```

Optional infrastructure close:

```text
ENS gives the agent a name. Sourcify gives the code evidence. Upgrade Siren turns both into a report humans can use.
```

## Required Demo UX

The final demo must include:

- three-agent comparison,
- one full `/b/[agent]` report,
- five source cards,
- attribute-level score breakdown,
- visible trust discount,
- at least one contract risk drilldown,
- one `SAFE` or `REVIEW` contract case,
- one `SIREN` contract case,
- Umia reviewer outcome,
- no unlabeled mock data.

## Fallback Demo

If live APIs fail:

- use cached evidence,
- show `cacheState: stale`,
- show `mock: true` for any synthetic data,
- keep the report layout identical,
- do not pretend the data is live.

The fallback is acceptable only if labels are visible.

## Demo Anti-Patterns

Do not:

- spend the first minute explaining architecture,
- show only one agent,
- show a score without breakdown,
- hide trust discounts,
- claim the product predicts intent,
- pitch it as an audit replacement,
- pitch it as a token launchpad,
- let the Sourcify section look like a logo integration,
- let the ENS section look like a name lookup only.

## Short Version

If time is tight:

1. Three-agent comparison.
2. Open Atlas report.
3. Show score breakdown row.
4. Show Mirage discount.
5. Open Sourcify contract drilldown.
6. Close with Umia reviewer line.

This preserves the core story.
