# Risk Register

This register covers the final Agent Bench product and the supporting Contract Risk surface.

## Highest Risks

| Risk | Severity | Why it matters | Response |
|---|---:|---|---|
| Score looks like vibes | High | A black-box score kills trust instantly | Every score row shows raw value, normalized value, weight, trust multiplier, contribution, and evidence |
| Demo shows only one agent | High | One report does not prove comparative value | Final demo must show three agents side by side |
| Claims are trusted too much | High | Claim-heavy agents can game the product | Trust multipliers discount unverified claims |
| GitHub identity is unverified | High | Anyone can point to any repo | GitHub source is discounted unless cross-signed or otherwise verified |
| Sourcify integration is shallow | High | Sponsor and technical judges will see through it | Sourcify affects verified-code score, storage hygiene, ABI risk, and contract drilldown |
| ENS is decorative | High | ENS track fit fails | ENS is the identity entry point and manifest registry |
| Report page too dense | High | Judges will not understand the wow moment | Above-fold score first, details in drawers, breakdown table after source grid |
| Three-agent scores do not differ meaningfully | High | Demo loses the proof-vs-promises story | Demo fixtures must be shaped around Atlas/Nova/Mirage archetypes |
| Mock data is hidden | High | Credibility failure | Any mock path must show persistent `mock: true` |
| Product overclaims intent prediction | High | Legal and trust risk | Copy says verifiability and evidence quality, not intent or future returns |

## Scoring Risks

| Risk | Severity | Response |
|---|---:|---|
| S tier becomes impossible under confidence caps | Medium | Explain S requires high confidence; adjust demo target to A/B/C if needed |
| Relevance weights feel arbitrary | Medium | Show selected context and make weights visible |
| Seniority favors old but irrelevant agents | Medium | Separate seniority from relevance |
| Recent activity can be spammed | Medium | Combine activity with source diversity and identity binding |
| GitHub metrics reward noisy repos | Medium | Use CI/tests/releases/security hygiene, not only commit count |
| On-chain activity rewards bot spam | Medium | Use continuity, deployment linkage, unique interactors, and portfolio match |
| ENS subname count can be gamed | Low | Low weight; treat as identity maturity only |
| Self-asserted claims inflate relevance | High | Apply `0.35` trust multiplier or zero when evidence missing |

## Data Source Risks

| Risk | Severity | Response |
|---|---:|---|
| Sourcify API unavailable | High | Use stale cache with visible label; degrade source, not full page |
| GitHub rate limit | High | Authenticated requests, cache, graceful degradation |
| RPC rate limit | High | Retry/failover, cache, degraded on-chain card |
| ENS records malformed | Medium | Show raw record and parse error |
| Agent has no manifest | Medium | Public-read mode with lower confidence |
| Source freshness unclear | Medium | Every source card shows freshness |
| Portfolio address does not match evidence | High | Lower confidence and show mismatch |
| Claim evidence URL dies | Medium | Mark claim stale or missing |

## UX Risks

| Risk | Severity | Response |
|---|---:|---|
| First screen has too much text | High | Score banner, axes, confidence, source coverage only |
| Breakdown table overwhelms non-technical users | Medium | Put table below source grid; use drawers for details |
| Technical users cannot verify numbers | High | Every number links to evidence or raw row |
| Mobile comparison view breaks | Medium | Stack cards; keep axes visible |
| Color-only status is inaccessible | Medium | Text labels and icons for every status |
| Loading feels slow | Medium | Progressive source cards; show partial data as it arrives |
| Error states look like failure | Medium | Source-specific degraded states |

## Business Risks

| Risk | Severity | Response |
|---|---:|---|
| Umia sees it as outside their product | High | Frame as pre-screening and due diligence, not a competing platform |
| Product looks like audit replacement | High | Copy says evidence report and manual review aid |
| Product looks like generic reputation | Medium | Agentic venture due-diligence framing; portfolio-specific evidence |
| Agents dislike low scores | Medium | Show improvement path and public formula |
| Platforms want private data | Low | Public product first; private notes only in paid reviewer dashboard |
| Score creates liability | Medium | No investment advice; no intent prediction; open formula |

## Demo Risks

| Risk | Severity | Response |
|---|---:|---|
| Atlas/Nova/Mirage fixtures not ready | High | Build comparison fixtures before polish |
| Contract Risk drilldown not stable | Medium | Use cached known scenarios with labels |
| Live APIs slow down demo | Medium | Prewarm cache; show progressive loading |
| Judge asks "why not just use GitHub stars?" | Medium | Show trust discount, Sourcify, on-chain, ENS, portfolio claims |
| Judge asks "can agents game this?" | High | Show discounted claims and improvement path |
| Judge asks "what does Umia buy?" | High | Show reviewer routing table |

## Kill Conditions

Do not present the final Agent Bench demo if any of these are true:

- Only one agent report works.
- There is no three-agent comparison.
- The score has no visible breakdown.
- Trust discount is not visible.
- Sourcify evidence does not affect the score.
- ENS is not the subject entry point.
- GitHub claims are fully trusted without verification.
- The page hides source failures.
- Mock data is not visibly labeled.
- The pitch says the product predicts honesty, future returns, or intent.

## Healthy Signals

The product is in good shape when:

- Mirage looks weaker for explicit evidence reasons.
- Atlas looks stronger because verified sources contribute more.
- Nova is clearly promising but not over-scored.
- A reviewer can explain the score after one minute.
- A technical mentor can audit the formula after five minutes.
- Sourcify and ENS each have a real product role.
- Umia fit is obvious from the reviewer workflow.
- Every score component can be traced to a source.

## Risk Philosophy

The product should be honest when it does not know.

Correct behavior:

```text
We could not verify this claim, so it contributes less.
```

Incorrect behavior:

```text
We could not verify this claim, but the agent looks good anyway.
```

The product wins by refusing fake confidence.
