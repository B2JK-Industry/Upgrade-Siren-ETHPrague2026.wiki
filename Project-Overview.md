# Project Overview

## What We Are Building

Upgrade Siren is a public alarm for upgradeable Ethereum contracts. It helps DAO voters, delegates, wallets, explorers, and launch reviewers understand whether a named contract upgrade is transparent enough to trust.

The product does not claim to audit contracts fully. It answers a narrower question:

> Did this named protocol upgrade to code that is verified, expected, and not obviously dangerous?

## Why It Matters

Upgradeable proxies preserve the same user-facing address while changing implementation code. That is powerful, but risky. Users often see the same protocol name and the same address while the trust assumption has changed.

Upgrade Siren makes that change visible.

## Product Loop

1. Resolve ENS name.
2. Try the signed manifest path with stable `upgrade-siren:*` records and the atomic upgrade manifest.
3. If records are absent, enter public-read fallback from address / ENS address record.
4. Fetch Sourcify verification evidence.
5. Compare old and new implementations.
6. Verify the Siren Report hash and EIP-712 signature against `upgrade-siren:owner` when using signed-manifest mode.
7. Produce `SAFE`, `REVIEW`, or `SIREN`.
8. Generate a public report and governance-ready comment.

## Non-Goals

- Not a generic scanner.
- Not an AI auditor.
- Not a token launchpad.
- Not a marketplace.
- Not a replacement for audits.
- Not a claim that verified source means safe code.

## Success Criteria

A judge should understand in under 10 seconds:

> The same protocol name now points to changed code, and Upgrade Siren can prove whether that code is verified, expected, and operator-signed.
