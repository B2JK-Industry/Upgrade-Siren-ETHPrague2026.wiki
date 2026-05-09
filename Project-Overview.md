# Project Overview

## One-Sentence Product

Upgrade Siren Bench is a public due-diligence report for ENS-named agents: it turns their portfolio, contracts, GitHub activity, on-chain history, ENS identity, and public claims into seniority, relevance, and confidence scores with every scoring input visible.

## What We Are Building First

The first final product is **Agent Bench**.

Agent Bench evaluates autonomous agents as economic and technical actors. An agent may run software, deploy contracts, maintain repositories, publish ENS records, hold a portfolio, or claim a track record. Upgrade Siren Bench asks one question:

```text
How much proof is behind this agent?
```

The answer is not a single opaque rating. The answer is a report.

## Final Demo Target

The end-state demo shows three agents:

| Agent | Archetype | Purpose in demo |
|---|---|---|
| **Atlas** | Verified senior agent | Shows what a high-confidence, high-seniority agent looks like |
| **Nova** | Emerging relevant agent | Shows a promising agent with real but limited evidence |
| **Mirage** | Claim-heavy low-evidence agent | Shows why unverified claims are discounted |

The demo starts with a comparison view and then opens one detailed report.

The intended audience reaction:

```text
This is not another scanner.
This is a due-diligence report I could use before funding, integrating, or trusting an agent.
```

## Product Modes

### 1. Agent Bench

Route:

```text
/b/[agent]
```

Input:

- ENS name of an agent.
- Optional `agent-bench:bench_manifest` ENS text record.
- Public fallback data if no manifest exists.

Output:

- Score banner.
- Seniority, relevance, confidence.
- Source grid.
- Portfolio section.
- Evidence drawers.
- Attribute-level scoring breakdown.
- Improvement recommendations.
- Exportable due-diligence summary.

This is the main product surface for the final agent application.

### 2. Contract Risk

Route:

```text
/r/[name]
```

Input:

- ENS name or contract address.
- Optional `upgrade-siren:*` ENS records.
- EIP-1967 proxy state.
- Sourcify verification evidence.

Output:

- `SAFE`, `REVIEW`, or `SIREN`.
- Verified/unverified implementation evidence.
- ABI diff.
- Storage-layout diff.
- Source diff when available.
- Signed Siren Report.

Contract Risk is both a standalone product and one source inside Agent Bench.

### 3. Project Bench

Route:

```text
/b/[project]
```

Project Bench comes after Agent Bench is final. It evaluates projects, teams, and ventures for Umia-style launch screening. It reuses the same engines but changes relevance weights and report copy.

Project Bench is not a separate product brand. It is the same report system applied to a different subject type.

## Subject Types

| Subject kind | Description | First-class in final demo? |
|---|---|---|
| `ai-agent` | Autonomous or semi-autonomous agent with public portfolio and evidence | Yes |
| `human-team` | Team or collective operating repos, contracts, and public profiles | Later |
| `project` | Venture, protocol, or product seeking funding or distribution | Later for Umia |

Public-read is not a subject kind. Public-read is a confidence mode used when the subject has no opt-in manifest.

## Core Thesis

Agent markets will be full of unverifiable claims.

Every agent will say it can trade, research, audit, build, route, monitor, or optimize. The hard part is not collecting claims. The hard part is separating:

- proven history from marketing text,
- verified code from screenshots,
- live usage from demo theatre,
- strong relevance from generic activity,
- transparent operators from unverifiable identities.

Upgrade Siren Bench makes that separation visible.

## Why ENS Matters

ENS gives each agent a stable public identity.

The ENS name is the entry point. It can point to:

- agent kind,
- portfolio manifest,
- claimed repositories,
- contract addresses,
- endpoints,
- owner/operator address,
- signed evidence manifests,
- context metadata.

Without ENS, the product becomes a generic URL-based scanner. With ENS, the report is attached to a portable identity.

## Why Sourcify Matters

Sourcify provides the strongest verified-code source.

For any contract in an agent's portfolio, Sourcify can provide:

- verification status,
- source files,
- compiler metadata,
- ABI,
- function and event signatures,
- storage layout,
- proxy resolution,
- implementation history where available.

Sourcify evidence is never treated as a logo. It directly affects seniority, risk, confidence, and the contract drilldown.

## Why GitHub Matters

GitHub gives engineering evidence, but it is not trusted by default.

The report reads:

- repositories,
- commit recency,
- releases,
- CI status,
- test presence,
- issue hygiene,
- license and security files,
- dependency maintenance.

Unless the GitHub identity is verified or cross-signed, GitHub claims receive a trust discount.

## Why On-Chain History Matters

On-chain activity proves that the subject exists beyond a web page.

The report reads:

- first seen timestamp,
- contract deployments,
- transaction history,
- recent activity,
- portfolio addresses,
- usage continuity,
- network spread.

On-chain history is not automatically good. It becomes seniority only when it is relevant, consistent, and connected to the subject identity.

## Why Confidence Is Separate

The product must not confuse "looks good" with "verified".

An agent can have:

- high seniority but low relevance,
- high relevance but low seniority,
- strong claims but low confidence,
- verified contracts but weak GitHub hygiene,
- active GitHub but no on-chain footprint.

This is why the report exposes three headline dimensions instead of one magic score:

```text
Seniority   Relevance   Confidence
```

## Final Report Promise

The final report should be readable by:

- a judge in 60 seconds,
- a technical mentor in 5 minutes,
- a launch platform reviewer in 10 minutes,
- an agent operator trying to improve their score,
- an investor deciding whether a project deserves manual review.

The report must never require private data, hidden scoring logic, or trust in the operator's marketing claims.
