# Risk Register

## High Risks

| Risk | Severity | Response |
|---|---:|---|
| Looks like generic scanner | High | Keep upgrade-specific and ENS-named |
| ENS decorative | High | Product must require ENS records |
| Sourcify shallow | High | Use Sourcify data in verdict logic |
| False safety claims | High | Say verified is necessary, not sufficient |
| Demo too synthetic | Medium | Deploy real fixtures and verify them |
| Umia distracts | Medium | Keep Umia optional |
| Mentor answers arrive too late | High | Front-load Sourcify and ENS mentor sweeps |
| Booth Wi-Fi fails | High | Prepare hotspot, cache, local fallback, and recorded demo |
| RPC rate limits | High | Use Alchemy RPC, retries, and cached fixtures |
| Sourcify outage or rate limits | High | Cache fixture responses and label cache state honestly |
| ENS registration delay | Medium | Register chosen parent early; use alternate if needed |
| Vercel env/config failure | Medium | Add env checklist, health endpoint, and preview smoke test |
| Shared schema race | Medium | Make Siren Report schema a P0 cross-stream item |
| Reviewer bottleneck | Medium | Daniel spot-checks high-risk PRs and can override |
| Unsigned report spoofing | High | Verify EIP-712 report signature against `siren:owner`; hash alone is not authority |
| Multi-record ENS desync | Medium | Use one atomic `siren:upgrade_manifest` record instead of separate mutable implementation/report records |

## Kill Conditions

- No live ENS resolution.
- No live Sourcify fetch.
- No chain read.
- No dangerous demo case.
- Verdict is only AI text.
- Production report is unsigned or signature-invalid.
- Pitch says generic scanner or AI auditor.
- Booth demo requires live services but has no fallback.
- Vercel production deploy lacks required environment variables.

## Strong Signals

- Sourcify mentor sees the data used deeply.
- ENS mentor sees creative contract-map usage.
- ENS mentor sees stable records, ENSIP-26 reuse, and atomic manifest design.
- Non-technical judge understands the red verdict immediately.
- Technical judge can inspect the evidence links.
