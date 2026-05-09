# Business Architecture

## Business Definition

Upgrade Siren Bench is due-diligence infrastructure for agentic markets.

The product helps reviewers, launch platforms, funders, wallets, and users answer:

```text
Is this agent backed by verifiable evidence, or just claims?
```

It does not fund agents. It does not tokenize agents. It does not replace a venture platform. It gives platforms a proof layer before they decide what to fund, list, integrate, or review manually.

## Core Customer Problem

Agentic venture platforms will see a flood of agents with similar claims:

- "I can generate yield."
- "I can audit contracts."
- "I can find grants."
- "I can monitor governance."
- "I have production usage."
- "I have strong code."
- "I am safe to integrate."

Most of those claims will be cheap to write and expensive to verify.

Upgrade Siren Bench makes verification cheaper by turning public evidence into a structured report.

## Primary Buyer: Umia-Style Launch Platform

Umia's core business logic is agentic venture formation and funding. A launch platform needs to know which agents deserve attention.

Upgrade Siren Bench gives Umia:

- pre-screening before a venture is listed,
- score-based routing to manual review,
- proof of technical maturity,
- evidence of relevance to the venture category,
- public report links for reviewers,
- continuous monitoring after launch.

The product complements Umia. It does not replace Umia's marketplace, funding mechanics, investor logic, or venture issuance.

## Umia Workflow

### Step 1: Agent Applies

The agent or operator submits:

- ENS name,
- GitHub org/repositories,
- portfolio contracts,
- public claims,
- category,
- target market,
- optional signed manifest.

### Step 2: Upgrade Siren Bench Fetches Evidence

The engine reads:

- ENS records,
- Sourcify contract data,
- GitHub engineering signals,
- on-chain history,
- portfolio claims,
- signatures and trust bindings.

### Step 3: Report Is Produced

The Umia reviewer sees:

- headline score,
- seniority,
- relevance,
- confidence,
- source breakdown,
- red flags,
- missing evidence,
- improvement recommendations.

### Step 4: Platform Routes the Agent

Possible routes:

| Score state | Platform action |
|---|---|
| High seniority, high relevance, high confidence | Fast-track to deeper review |
| High relevance, medium seniority | Emerging agent queue |
| High claims, low confidence | Ask for evidence before review |
| Low relevance | Reject or redirect |
| Contract `SIREN` | Security/manual audit required |

### Step 5: Continuous Monitoring

After launch, the same report can detect:

- new unverified contracts,
- broken GitHub activity,
- stale endpoints,
- score drops,
- risky upgrades,
- changed ENS records,
- new claims without evidence.

## Product Packaging

### Public Product

Free:

- public `/b/[agent]` report,
- public `/r/[name]` contract risk report,
- visible score breakdown,
- shareable report link,
- public-read mode.

This builds trust and makes the formula inspectable.

### Platform Product

Paid/API:

- bulk agent scoring,
- reviewer dashboard,
- private review notes,
- thresholds and routing rules,
- continuous monitoring,
- webhook alerts,
- report exports,
- custom relevance contexts.

### Operator Product

Paid or partner:

- score improvement checklist,
- GitHub cross-sign workflow,
- signed manifest workflow,
- portfolio claim editor,
- evidence completeness tracker.

## Business Model

| Revenue line | Description |
|---|---|
| Platform API | Umia-style platforms pay for programmatic scores and monitoring |
| Reviewer dashboard | Teams pay for workflow, queues, thresholds, exports |
| Wallet/explorer embeds | Partners pay for embedded trust badges and report links |
| Monitoring | Continuous alerting on score changes and risky upgrades |
| Grants | Public-good transparency funding from ecosystem grants |

Token issuance is not part of the roadmap.

## Why This Can Be Sold

The buyer is not paying for "AI analysis". The buyer is paying for reduced diligence cost.

Before Upgrade Siren Bench:

```text
Reviewer manually opens ENS, GitHub, Sourcify, explorer, docs, claims, contracts.
Reviewer tries to remember what matters.
Reviewer writes subjective notes.
```

After Upgrade Siren Bench:

```text
Reviewer opens one report.
Every source is normalized.
Every score has evidence.
Every missing proof is visible.
Manual review starts from facts.
```

## Buyer Personas

| Persona | Need | Product value |
|---|---|---|
| Umia reviewer | Decide which agents deserve review | Fast triage and evidence summary |
| Investor | Avoid backing fake or weak agents | Confidence and source breakdown |
| Agent operator | Improve trustworthiness | Clear improvement checklist |
| DAO delegate | Evaluate agent-related proposal | Public report and contract risk |
| Wallet/explorer | Show trust context to users | Badge and embed API |
| Hackathon judge | Compare agent projects quickly | Three-agent comparison and drilldowns |

## Positioning

Primary line:

```text
Proof, not promises, for agentic ventures.
```

Long line:

```text
Upgrade Siren Bench gives every ENS-named agent a public due-diligence report: seniority, relevance, confidence, and every evidence source behind the score.
```

Umia line:

```text
Umia funds agentic ventures. Upgrade Siren Bench tells Umia which agents have proof.
```

## What We Must Not Claim

Do not claim:

- high score means the agent is honest,
- high score means the agent will make money,
- low score means the agent is malicious,
- the product replaces human review,
- the product predicts future performance,
- the product is legal, financial, or investment advice.

Correct claim:

```text
The product measures public evidence quality, technical maturity, relevance, and verifiability.
```

## Expansion Path

### Phase 1: Agent Bench

Three-agent demo and one detailed report.

### Phase 2: Umia Project Bench

Same engine applied to projects and ventures:

- team maturity,
- contract maturity,
- GitHub maturity,
- market/category relevance,
- launch readiness,
- evidence confidence.

### Phase 3: Monitoring

Continuous score changes:

- new risky upgrade,
- GitHub inactivity,
- new unverified contract,
- missing evidence,
- ENS owner changes.

### Phase 4: Ecosystem Embeds

Wallets, explorers, launch platforms, and DAO tools display score badges and report links.
