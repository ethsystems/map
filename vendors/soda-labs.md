---
title: "Vendor: Soda Labs"
status: ready
maturity: mainnet
---

# Soda Labs - MPC SDK & Confidential Smart Contracts (Garbled Circuit for EVM)

## What it is

Soda Labs develops **open-source Garbled Circuit-based SMPC (Secure Multiparty Computation)** tools that enable confidential smart contracts and encrypted data processing directly on EVM-compatible networks.
The Garbled Circuit-based confidential compute engine operates in two modes: integrated and plug-and-play. In the integrated mode, the MPC protocol is embedded within the consensus layer to produce a fully fledged, privacy-preserving L1 or L2. The plug-and-play mode, on the other hand, is run by an external network (called Bubble) to enable privacy on existing chains with minimal integration effort and is designed to extend to cross-chain operations.

Bubble is a privacy layer for public EVM chains that uses multi-party computation (MPC) with garbled circuits. Soda Labs' implementation of ERC-7984 confidential tokens on Bubble encrypts amounts and balances with standard AES, while addresses remain visible. These tokens are live on seven mainnets: Ethereum, Arbitrum One, Polygon PoS, Avalanche C-Chain, Celo, Robinhood Chain and XDC Network ([ERC-7984 on Soda](https://www.sodalabs.xyz/erc-7984)).

## Fits with patterns

- [Private Stablecoin Shielded Payments](../patterns/pattern-private-stablecoin-shielded-payments.md) - Garbled Circuits enable encrypted balances/amounts for confidential transfers
- [Private Intent-Based Vaults](../patterns/pattern-private-vaults.md) - Garbled Circuit-enabled chains allow private strategy execution while keeping assets auditable
- [Shielded ERC-20 Transfers](../patterns/pattern-shielding.md) - Garbled Circuit-based implementation for confidential token transfers
- [Private L2s](../patterns/pattern-privacy-l2s.md) - Soda Labs's gcEVM provides Garbled Circuit-based rollup capabilities
- [Shielding](../patterns/pattern-shielding.md) - Garbled Circuit-based implementation achieves shielding capabilities similar to those of ZK

## Not a substitute for

- ZK-based L2 privacy (e.g., Aztec, Scroll)
- MPC or TEE for custody

## Architecture

- Soda Labs provides libraries for private instruction set analogous to the set supported by the EVM.
- In runtime, once a private instruction is encountered (e.g., private-ADD256) it triggers the execution of a garbled circuit for that specific instruction (the circuit receives encrypted inputs and produces encrypted output).
- Garblers continuously generate garbled circuits for the supported instructions, and the GCManager maintains an inventory so that the Evaluators (the parties responsible for the confidential computation) have ready-to-use circuits available.
- Given that inventory of garbled circuits, the Evaluators process privacy-preserving workloads by soldering the relevant garbled circuits together, using a constant number of communication rounds.


## Privacy domains

- Selective disclosure for regulatory compliance and audit trails: a holder can grant an auditor or regulator time-limited view access to their encrypted values, either across all contracts or for one token contract, through the on-chain ACL. Viewing access never lets anyone move a holder's balance.
- Enterprise treasury operations with confidential payment flows
- Standard AES encryption at the contract and variable level
- Publicly auditable computation: Bubble uses authenticated secret sharing and auditable soldering to verify computation on encrypted values. Garbled circuits are a building block used in ZK constructions.

## Enterprise demand and use cases

- Financial institutions seeking **on-chain confidentiality** with deterministic settlement.
- Private vaults, confidential lending, or yield strategies.

## Technical details

- EVM-compatible GC runtime (`gcEVM`)
- SDKs for Solidity and python
- ERC-7984 security review: in December 2026, four AI models reviewed Soda Labs' ERC-7984 core token, its extensions, the production wrapper and its factory, together with the on-chain Soda MPC network contracts that the token calls. The results were cross-checked. Soda Labs reports that the review found no blocking issues. The review found 1 Critical, 2 High, 1 Medium, 5 Low and 6 informational issues; the Critical issue, both High issues and 1 Low issue were fixed, and 1 Medium, 4 Low and 6 informational items remain open ([security review summary](https://www.sodalabs.xyz/erc-7984), [report](https://www.sodalabs.xyz/api/content-asset/assets/reports/Soda-Labs-ERC-7984-Audit-Report-Public.pdf)).

Related approaches: [Private Payments](../approaches/approach-private-payments.md)


## Strengths

- Native EVM integration
- Strong cryptographic research pedigree
- Relies on standard and time-tested & PQ-secure encryption scheme: AES 
- GC provides the lowest latency for general-purpose confidential computation
- Cheap: runs on low-end machines (no GPUs/FPGAs/ASICs are required)


## Risks and open questions

- Interoperability between GC networks still emerging
- Privacy holds as long as fewer than the threshold number of MPC nodes (evaluators) collude.


## Links

- [https://www.sodalabs.xyz](https://www.sodalabs.xyz)
- [https://github.com/soda-mpc/gcEVM-node](https://github.com/soda-mpc/gcEVM-node)
- [ERC-7984 confidential tokens](https://www.sodalabs.xyz/erc-7984)
- [ERC-7984 on Soda: confidential tokens with MPC](https://www.sodalabs.xyz/blog/erc-7984-on-soda)
- [Documentation](https://docs.sodalabs.xyz)
- [GitHub organization](https://github.com/soda-mpc)
- [ERC-7984 Token Contracts Security Review (December 2026, PDF)](https://www.sodalabs.xyz/api/content-asset/assets/reports/Soda-Labs-ERC-7984-Audit-Report-Public.pdf)
