# Project Overview

## What We Built

Upgrade Siren is a public verification surface for Ethereum. It ships with two front doors:

### Single-Contract Mode (`/r/[name]`)

A public alarm for upgradeable Ethereum contracts. It helps DAO voters, delegates, wallets, explorers, and launch reviewers understand whether a named contract upgrade is transparent enough to trust.

The product does not claim to audit contracts fully. It answers a narrower question:

> Did this named protocol upgrade to code that is verified, expected, and not obviously dangerous?

### Bench Mode (`/b/[name]`)

A public benchmark for any ENS-named subject — AI agent, human team, or project. It helps anyone evaluating a subject before committing capital, attention, or trust.

The product answers a single question:

> How senior and how relevant is this subject, and how much of the claim is verifiable?

## Why It Matters

Two trust assumptions sit underneath everyday Ethereum interactions:

### Upgradeable proxies

Upgradeable proxies preserve the same user-facing address while changing implementation code. That is powerful, but risky. Users often see the same protocol name and the same address while the trust assumption has changed. Single-Contract Mode makes that change visible.

### Subject reputation claims

An ENS-named entity may claim ownership of contracts, GitHub repos, prior deploys, audits, and partnerships. Verifying every claim by hand is impractical. Bench Mode pulls the public evidence behind those claims and folds it into one number, with verifiability rewarded structurally.

## Product Loop

### Single-Contract Mode

1. Resolve ENS name and read stable `upgrade-siren:*` records and the atomic upgrade manifest.
2. If records are absent, enter public-read fallback against the ENS address record.
3. Read the proxy implementation slot from chain.
4. Fetch Sourcify verification evidence for old and new implementations.
5. Compare implementations: ABI risky-selector diff, storage-layout compatibility diff, dangerous-pattern detection.
6. Verify the Siren Report hash and EIP-712 signature against `upgrade-siren:owner` when in signed-manifest mode.
7. Produce `SAFE`, `REVIEW`, or `SIREN`.
8. Generate a public report and governance-ready comment.

### Bench Mode

1. Resolve ENS name and read the atomic `agent-bench:bench_manifest` record.
2. If the manifest is absent, infer a partial manifest from public sources (`addr()` + Sourcify cross-chain lookup).
3. Fan out four parallel source fetchers:
   - Sourcify: per-contract evidence + storage-layout hygiene aggregator across implementation history.
   - GitHub: top-20 repos, workflow runs, contents probes, issues, releases.
   - On-chain: first tx, total tx, recent 90-day tx, contracts deployed.
   - ENS-internal: registration date, subname count, text record count, last update.
4. Apply the trust-discount rule: unverified-source signals are multiplied by `0.6` before aggregation.
5. Compute the seniority axis (six components) and the relevance axis (four components).
6. Produce a 0–100 score, a tier (`S`/`A`/`B`/`C`/`D`/`U`), and a full breakdown.
7. Render the score banner, the four-tile source grid, and the per-source drawer with raw evidence.

## Universal Subject Scope

Bench Mode treats four subject kinds (`kind` field in manifest):

- `ai-agent` — autonomous on-chain agents
- `human-team` — developer teams or individual maintainers
- `project` — protocols, DAOs, libraries
- *(implicit fourth)* public-read mode for any ENS without an opt-in manifest

The score formula does not branch on `kind` in v1. The label is used only for UI and pitch framing.

## Non-Goals

- Not a generic scanner.
- Not an AI auditor (verdicts and scores are deterministic, not LLM-generated).
- Not a token launchpad.
- Not a marketplace.
- Not an ENS profile page.
- Not a replacement for audits.
- Not a claim that verified source means safe code.
- Not a claim that a high Bench score predicts good intent.

## Five-Second Moments

### Single-Contract

A protocol name resolves through ENS, the proxy implementation has changed, and the screen turns from green to red:

> No source, no upgrade.

### Bench

An ENS name resolves through ENS, four source tiles render in parallel, the score banner shows `67 / 100 — Tier B — Seniority 71 · Relevance 63`, the GitHub tile carries an unverified badge:

> No data, no score. Verifiability is rewarded.

## Success Criteria

A judge should understand in under 10 seconds:

- **Single-Contract:** *"The same protocol name now points to changed code, and Upgrade Siren can prove whether that code is verified, expected, and operator-signed."*
- **Bench:** *"This ENS represents a subject. Sourcify, GitHub, on-chain, and ENS-internal evidence is pulled live, weighted, and discounted for unverified claims. One number out, full breakdown visible."*
