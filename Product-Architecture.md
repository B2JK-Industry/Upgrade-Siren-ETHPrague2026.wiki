# Product Architecture

## System Flow

```text
ENS name
  -> live records
  -> stable proxy/owner records + atomic upgrade manifest
  -> if absent: public-read fallback from address / ENS address record
  -> chain reads
  -> Sourcify evidence
  -> deterministic diff
  -> Siren Report
  -> public verdict
```

## ENS Layer

ENS stores stable public pointers:

- chain ID
- proxy address
- owner address authorized to sign reports
- schema pointer

Upgrade-specific data lives in one atomic record:

- `upgrade-siren:upgrade_manifest`
- previous implementation
- current implementation
- report URI
- report hash
- version
- effective timestamp
- previous manifest hash

ENSIP-26 context and web endpoint records are P1 sponsor polish.

ENS should not store secrets or fast-changing private state.

## Public-Read Fallback

If an existing protocol has no Upgrade Siren records, the app can still inspect an address or standard ENS address record:

- read EIP-1967 proxy state
- fetch Sourcify evidence
- return lower-confidence `public-read`
- never return `SAFE`

## Sourcify Layer

Sourcify provides:

- verification status
- source metadata
- ABI
- compiler metadata
- storage layout when available
- inspectable source links

## Verdict Engine

| Condition | Verdict |
|---|---|
| New implementation unverified | `SIREN` |
| ENS manifest current implementation mismatches proxy slot | `SIREN` |
| Upgrade Siren manifest absent | `REVIEW` unless a `SIREN` rule triggers; never `SAFE` |
| Owner absent in signed-manifest path | `SIREN` |
| Production report is unsigned or signature-invalid | `SIREN` |
| Storage layout incompatible | `SIREN` |
| Risky selector added | `REVIEW` or `SIREN` |
| Missing evidence | `REVIEW` unless a `SIREN` rule triggers |
| Verified and low-risk diff | `SAFE` |

## Siren Report

The report is JSON-first, then rendered into UI. It includes:

- ENS name
- chain ID
- proxy address
- old and new implementations
- verdict
- findings
- Sourcify links
- ENS resolution status
- report hash verification status
- confidence mode (`signed-manifest`, `public-read`, or `mock`)
- EIP-712 signature status against `upgrade-siren:owner`
- recommended action

## Siren Agent

Siren Agent monitors a watchlist and emits reports when contract state, ENS records, or Sourcify verification status changes.
