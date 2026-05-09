# Sponsor Strategy

## Strategic Frame

Upgrade Siren Bench is strongest when pitched as a proof layer for agentic ventures.

The product can target:

1. **Umia** — agentic venture due diligence.
2. **Sourcify** — verified-code evidence and contract-risk drilldowns.
3. **ENS** — agent identity, discovery, and manifest registry.
4. **ETHPrague Future Society** — public-good transparency and anti-slop infrastructure.

The final submission should still respect the hard cap of two sponsor tracks plus one organizer track. This page explains the full fit so the team can decide the final submission set.

## Primary Commercial Story: Umia

### Why Umia Should Care

Umia wants high-quality agentic ventures. The problem is that agent quality is hard to verify.

Upgrade Siren Bench gives Umia a reviewer surface:

- ingest agent ENS name,
- read portfolio evidence,
- compute seniority,
- compute relevance,
- compute confidence,
- expose all evidence,
- route agent to fast-track, emerging, evidence-needed, or reject.

This is directly useful for a launch platform.

### Umia Demo Segment

The Umia-specific segment shows:

```text
Three agents apply.
All make strong claims.
Upgrade Siren Bench scores them differently because evidence quality differs.
Reviewer opens the detailed report and sees why.
```

Output:

| Agent | Seniority | Relevance | Confidence | Reviewer outcome |
|---|---:|---:|---|---|
| Atlas | High | High | High | Fast-track |
| Nova | Medium | High | Medium | Emerging review |
| Mirage | Low | Medium | Low | Ask for evidence |

### Umia Judge Line

```text
Umia funds agentic ventures. Upgrade Siren Bench tells Umia which agents have proof, not just promises.
```

### What We Must Show for Umia

Required:

- three-agent comparison,
- one detailed agent report,
- source breakdown,
- claim discounting,
- reviewer outcome,
- improvement recommendations.

Nice-to-have:

- project mode preview,
- API-shaped JSON output,
- threshold settings,
- manual review queue mock.

## Sourcify Fit

### Why Sourcify Is Core

Sourcify is the verified-code spine of the product.

For Agent Bench, Sourcify contributes:

- verified contract count,
- exact match ratio,
- source availability,
- ABI extraction,
- storage layout,
- proxy/implementation evidence,
- storage hygiene,
- risky selector detection,
- contract risk drilldown.

For Contract Risk, Sourcify is the main evidence layer behind `SAFE`, `REVIEW`, and `SIREN`.

### Sourcify Demo Moment

Open an agent portfolio contract:

```text
Agent report -> Sourcify card -> contract row -> /r/[name]
```

Show:

- current implementation,
- previous implementation,
- verification status,
- source links,
- storage diff,
- ABI/risky selector diff.

This proves Sourcify is not decorative. It changes the score and the risk report.

### Sourcify Judge Line

```text
Upgrade Siren turns Sourcify verification data into investor-readable agent due diligence and contract-level upgrade risk.
```

### Avoid Overclaim

Do not say:

```text
We write directly into the Sourcify dataset.
```

Correct wording:

```text
We consume Sourcify deeply, link every score to Sourcify evidence, and can request similarity verification for unverified contracts when that flow is enabled.
```

## ENS Fit

### Why ENS Is Core

ENS is the identity spine.

The product starts with a name:

```text
atlas.demo.upgradesiren.eth
```

From that name the product discovers:

- subject kind,
- portfolio manifest,
- operator,
- endpoints,
- portfolio contracts,
- GitHub claims,
- report context,
- signed evidence.

Without ENS, the product becomes a generic scanner with a URL input. With ENS, it becomes a public identity report.

### ENS Records in the Final Product

Agent Bench:

```text
agent-bench:bench_manifest
agent-context
agent-endpoint[web]
```

Contract Risk:

```text
upgrade-siren:chain_id
upgrade-siren:proxy
upgrade-siren:owner
upgrade-siren:schema
upgrade-siren:upgrade_manifest
```

Future:

```text
agent-endpoint[mcp]
```

MCP is future work, not required for the final hackathon demo.

### ENS Demo Moment

The user enters an ENS name. The report does not ask for a pasted JSON blob. It resolves identity and evidence pointers live.

### ENS Judge Line

```text
ENS becomes the public registry for agent due-diligence reports: one name, one manifest, many evidence sources.
```

## Future Society Fit

Upgrade Siren Bench is public-good transparency infrastructure.

It helps:

- users avoid trusting unverifiable agents,
- launch platforms resist slop,
- DAOs evaluate agent proposals,
- builders understand how to improve evidence quality,
- public-good agents prove legitimacy without private gatekeepers.

The product is anti-extractive because:

- scores are explainable,
- formulas are public,
- missing evidence is visible,
- operators can improve their score by publishing proof,
- no token is required,
- no private rating committee is required.

### Future Society Judge Line

```text
Agent markets need proof infrastructure before they become extractive. Upgrade Siren Bench makes public evidence legible.
```

## Sponsor Submission Options

| Option | Tracks | Why |
|---|---|---|
| A | Umia + Sourcify + Future Society | Strongest business story: agent due diligence plus verified code |
| B | Umia + ENS + Future Society | Strongest agent identity story |
| C | Sourcify + ENS + Future Society | Strongest infrastructure story, weaker business upside |

Recommended final target if Agent Bench ships:

```text
Umia + Sourcify + Future Society
```

ENS remains a core product argument even if not submitted as a sponsor track.

If ENS mentor feedback is very strong, use:

```text
Umia + ENS + Future Society
```

## What The Pitch Must Not Become

Do not pitch as:

- generic AI scanner,
- agent launchpad,
- tokenization platform,
- audit replacement,
- black-box reputation score,
- wallet warning widget only,
- "we use five APIs" demo.

Pitch as:

```text
A verifiable due-diligence report for agents and agentic ventures.
```

## Final Sponsor Checklist

Before final submission, the team must answer:

- Can we show three agents compared?
- Can we open one full report?
- Can we show every score component?
- Can we show Sourcify evidence changing the score?
- Can we show ENS as the identity entry point?
- Can we show unverified claims being discounted?
- Can we explain why Umia would use this in one minute?
- Can we say what is deterministic and what is not?
- Can we avoid claiming prediction, intent, or investment advice?

If the answer is no, the demo is not sponsor-ready.
