# Upgrade Siren Wiki

Upgrade Siren is a public upgrade-risk alarm for named Ethereum contracts.

Tagline:

> No source, no upgrade.

## Start Here

1. [Project Overview](./Project-Overview.md)
2. [Product Architecture](./Product-Architecture.md)
3. [Business Architecture](./Business-Architecture.md)
4. [Sponsor Strategy](./Sponsor-Strategy.md)
5. [Demo Script](./Demo-Script.md)
6. [Risk Register](./Risk-Register.md)

## Current Status

Project documentation is aligned around Upgrade Siren. Code remains blocked until Daniel locks the build scope and the backlog is generated.

## Core Idea

When an upgradeable contract changes implementation, Upgrade Siren resolves the protocol's ENS contract map, reads the live proxy state, checks Sourcify evidence, verifies signed report authority when available, and returns a public verdict. If a protocol has not published Upgrade Siren records yet, public-read fallback still produces a lower-confidence warning.

- `SAFE`
- `REVIEW`
- `SIREN`

## Sponsor Targets

| Priority | Target |
|---|---|
| 1 | Sourcify |
| 2 | ENS Most Creative Use |
| 3 | ETHPrague Future Society |
| Optional | Umia through Siren Agent due diligence |
