# Upgrade Siren Wiki

Upgrade Siren is a dual-mode public verification surface for Ethereum: per-upgrade contract risk and per-subject reputation, both anchored in ENS and powered by Sourcify.

Master tagline:

> No source, no upgrade.

Bench Mode sub-tagline:

> No data, no score.

## Two Modes, One Engine

| Mode | Route | Question Answered |
|---|---|---|
| **Single-Contract** | `/r/[name]` | *Should this named protocol upgrade be trusted, reviewed, or rejected?* |
| **Bench** | `/b/[name]` | *How senior and how relevant is this subject — agent, team, or project — and how much of the claim is verifiable?* |

Both modes share the same Sourcify evidence engine, the same ENS resolver, the same EIP-712 reporting primitives, and the same brand tokens. Bench Mode embeds the single-contract verdict component inside its Sourcify drawer.

## Live

- Production deployment: <https://upgrade-siren.vercel.app>
- Single-contract example: <https://upgrade-siren.vercel.app/r/vault.demo.upgradesiren.eth>
- Bench example: <https://upgrade-siren.vercel.app/b/upgradesiren.eth>
- Source: <https://github.com/B2JK-Industry/Upgrade-Siren-ETHPrague2026>

## Start Here

1. [Project Overview](./Project-Overview.md) — what, why, non-goals
2. [Product Architecture](./Product-Architecture.md) — system flow for both modes
3. [Business Architecture](./Business-Architecture.md) — buyers, packaging, post-hackathon path
4. [Sponsor Strategy](./Sponsor-Strategy.md) — Sourcify, ENS, Future Society, optional Umia
5. [Demo Script](./Demo-Script.md) — sec-by-sec flow for both modes
6. [Risk Register](./Risk-Register.md) — high risks, mitigations, kill conditions

## Status

ETHPrague 2026 submission build. Scope locked 2026-05-09. Backlog `docs/13-backlog.md` (US-001..US-110) executed across three streams. All P0 user stories merged. Sepolia fixtures deployed and Sourcify-verified, ENS parents `upgrade-siren-demo.eth` (single-contract) and `upgradesiren.eth` (Bench) live, Playwright e2e suite green.

## Core Output

### Single-Contract verdicts

| Verdict | Meaning |
|---|---|
| `SAFE` | New implementation verified, expected upgrade path, no high-risk structural changes |
| `REVIEW` | Upgrade may be legitimate but contains changes that require human review |
| `SIREN` | Do not approve or fund until the risk is resolved |

### Bench score and tier

| Tier | Score | Meaning |
|---|---|---|
| `S` | 90+ | High verifiability across all four sources |
| `A` | 75–89 | Strong signal; some unverified components |
| `B` | 60–74 | Mid signal; mixed verification |
| `C` | 45–59 | Low signal; few sources opt-in |
| `D` | < 45 | Weak signal; consider review before trusting |
| `U` | unrated | Subject has fewer than two non-empty sources |

Bench score is a deterministic function of public evidence. The formula is open source. The breakdown drawer shows every contributing component, its weight, its raw value, and its trust factor.

## Sponsor Targets

| Priority | Target | Track |
|---|---|---|
| 1 | **Sourcify Bounty** | Verified-source layer; deeper field usage; storage-layout history aggregator; the only `verified` (non-discounted) seniority source in Bench Mode |
| 2 | **ENS** | Subject and contract registry via atomic manifest records (`agent-bench:bench_manifest` for Bench, `upgrade-siren:upgrade_manifest` for single-contract); track choice **AI Agents ($2K)** primary, Most Creative ($2K) fallback |
| 3 | **ETHPrague Future Society** | Public-good safety + transparency primitive |
| Optional | **Umia Best Agentic Venture** | Pitched only as a Bench-API surface for venture launch reviewers |

We do not submit Swarm, SpaceComputer, or Apify in v1.

## Honest Claims

The product surfaces public evidence and computes deterministic verdicts and scores. It does not predict intent. Mock-labeled paths are limited to Playwright e2e fixtures, all tagged `mock: true` per acceptance gate GATE-14.
