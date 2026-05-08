# Demo Script

## Core Moment

Input:

```text
vault.demo.upgradesiren.eth
```

Output:

```text
SIREN
Current implementation is unverified on Sourcify and does not match the ENS upgrade manifest.
```

Line:

> Same protocol name, same proxy, different code. No source, no upgrade.

## Demo Beats

1. Enter ENS name.
2. Show live ENS records: stable `upgrade-siren:*` records and `upgrade-siren:upgrade_manifest`.
3. Show proxy implementation slot.
4. Show Sourcify verification for old and new implementations.
5. Show report hash match and EIP-712 signature status.
6. Show ABI/storage diff.
7. Show verdict.
8. Show live public-read fallback for an existing protocol without Upgrade Siren records.
9. Copy governance comment in short, forum, or vote-reason format.

## Required Scenarios

| Scenario | Verdict |
|---|---|
| Verified safe upgrade | `SAFE` |
| Verified dangerous upgrade | `SIREN` |
| Unverified or mismatched upgrade | `SIREN` |
| Live public-read protocol | `REVIEW` or `SIREN`; never `SAFE` |

## Optional Umia Beat

Show Siren Agent watchlist:

- venture name
- contracts monitored
- latest verdict
- post-launch alert
