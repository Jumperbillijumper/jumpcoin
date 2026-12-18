# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| `v13.2.x` / `master` | Yes |
| Older releases | No |

## Reporting a Vulnerability

If you discover a security or consensus vulnerability in Jumpcoin Core:

1. **Do not open a public GitHub issue** for active or exploitable vulnerabilities.
2. Contact the maintainers privately via GitHub (`@Jumperbillijumper`) or private security advisory with reproduction steps, affected commit/version, and impact assessment.
3. Allow reasonable time for validation and patch release before public disclosure.

## Consensus & Checkpoint Policy

- Mainnet consensus parameters and genesis parameters are immutable without coordinated network upgrade consensus.
- Checkpoints and `nMinimumChainWork` updates in `src/chainparams.cpp` only reference independently verified historical mainnet blocks to harden Initial Block Download (IBD) against low-work fork attacks.
