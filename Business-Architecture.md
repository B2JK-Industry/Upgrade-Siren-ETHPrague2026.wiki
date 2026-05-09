# Business Architecture

## Business Category

Upgrade Siren is public verification infrastructure for Ethereum:

- **Single-Contract Mode** — contract-risk intelligence for upgradeable systems.
- **Bench Mode** — universal subject reputation for any ENS-named entity.

Both surfaces serve as a transparency primitive: deterministic verdicts and scores derived from public evidence, with verifiability structurally rewarded over self-reporting.

## Buyer Logic

| Buyer | Single-Contract Mode | Bench Mode |
|---|---|---|
| **DAO** | Avoid approving dangerous upgrades; embed verdict in delegate dashboards | Screen delegate candidates and proposers by Bench score |
| **Delegate** | Get fast evidence before voting | Public Bench score becomes a credibility signal |
| **Wallet** | Warn users before interaction with newly upgraded contract | Show subject Bench score before signing transactions to that subject's contracts |
| **Explorer** | Add plain-language upgrade risk badge | Add Bench score badge to ENS profile pages |
| **Launch platform / Umia** | Screen ventures before funding | Per-subject scoring API for venture pipeline |
| **Fund** | Monitor portfolio contract risk | Score sourcing target subjects before allocation |
| **Hackathon judge** | Per-team upgrade audits | Per-team Bench score in real time |
| **Recruiter / talent platform** | n/a | Bench score for hiring pipeline of on-chain devs |

## Product Packaging

### Free tier (current)

- Public lookup at `/r/[name]` and `/b/[name]`.
- Public-read fallback for any ENS without opt-in records.
- Verdict + report link (Single-Contract).
- Bench score + breakdown drawer (Bench).
- Governance comment generator (Single-Contract).
- Signature status display.
- Source code, formula, and weights are open source.

### Paid (post-hackathon roadmap)

- **Watchlists** — subscribe to alerts when an upgrade fires or a Bench score crosses a threshold.
- **Operator report-signing workflow** — protocol teams self-sign Siren Reports for higher-confidence verdicts.
- **API** — programmatic Bench score access for protocols, wallets, and explorers.
- **Cross-sign verification** — flip GitHub claims from `unverified` to `verified` via signed gist + ENS owner cross-recovery.
- **Wallet/explorer SDK** — drop-in component to embed verdict and score into existing UIs.
- **Venture due-diligence monitoring** — continuous monitoring with signed report production.

## Adoption Path

```text
Today (post-hackathon):
  any ENS works in public-read mode
  protocols opt in by publishing upgrade-siren:* records
  agents/teams opt in by publishing agent-bench:bench_manifest

Phase 1:
  wallets and explorers display verdict/score badges
  delegates publish their Bench score on profile pages
  hackathon platforms integrate per-team Bench

Phase 2:
  venture launch platforms (Umia and similar) consume the API
  ENS subname registries auto-populate bench manifests
  cross-sign verification raises GitHub trust factor

Phase 3:
  ERC-8004 alignment: Bench score schema becomes interoperable with the
    emerging on-chain reputation standard
  optional on-chain Bench attestation registry
```

## Umia Fit

If pitched with Umia, the surface is the Bench API:

1. Umia ingests subject Bench scores during launch screening.
2. Subjects below a threshold are routed to manual review.
3. Continuous Bench monitoring fires alerts on score drops post-launch.
4. The Sourcify drawer's per-contract verdict becomes the launch-platform's contract-risk view (reuses Single-Contract Mode under the hood).

This complements Umia. It does not replace Umia's funding or venture mechanics.

## Why Verifiability Compounds

The trust-discount mechanic creates an adoption flywheel:

1. A subject can opt out of cross-sign verification and still publish a manifest. Their Bench score is capped at roughly 70% of the seniority axis.
2. A subject who cross-signs their GitHub ownership lifts the cap. Their score climbs.
3. Wallets and platforms learn to favor subjects with verified sources.
4. Subjects respond by cross-signing — and by publishing more evidence sources to grow their score legitimately.
5. Attempts to game the system through unverified claims hit the discount ceiling.

Verifiability becomes the path of least resistance to a higher score.

## Open Source Posture

The product is MIT-licensed. The score formula, weights, and trust-discount factor are public and inspectable. Score breakdown is rendered to every user, not hidden behind a tooltip. This is the structural defense against accusations that the product is a vibes-rating.

## Post-Hackathon Continuation

The repository is maintained as a public good. Continuation is funded primarily through:

- Future ETH ecosystem grants.
- Optional partner integrations (wallet/explorer SDK).
- Venture launch platform partnerships (Umia-style API).

Token issuance is not part of the roadmap.
