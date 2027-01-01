# Changelog

All notable changes to the EthSystems Map are documented here.

## [Unreleased]

- fix(vendor): update [Soda Labs](vendors/soda-labs.md) with ERC-7984 mainnet deployments, the December 2026 security review and current links; link it from [Private Payments](approaches/approach-private-payments.md) and [Payments](domains/payments.md)
- feat(jurisdiction): [Japan / FSA](jurisdictions/jp-FSA.md) and [South Korea / FSC](jurisdictions/kr-FSC.md) -- adds Japan and South Korea to the APAC cards, including the travel rule in both and the South Korean reports on transfers to personal wallets. Linked from the [Hong Kong](jurisdictions/hk-crypto-licensing.md), [Singapore](jurisdictions/sg-MAS.md) and [Indonesia](jurisdictions/id-OJK.md) cards ([#225](https://github.com/ethsystems/map/pull/225))
- feat(vendor): add [Orochi Network](vendors/orochi-network.md) with Private eth_getBalance, a proof of concept for private ETH balance lookups using keyword PIR. Also listed in [Private Information Retrieval](patterns/pattern-private-information-retrieval.md), [Private Read](approaches/approach-private-read.md) and [Data & Oracles](domains/data-oracles.md). ([#230](https://github.com/ethsystems/map/pull/230))
- fix(jurisdiction): refresh [Hong Kong](jurisdictions/hk-crypto-licensing.md) (to 14 December 2026) and [Singapore](jurisdictions/sg-MAS.md) (to 25 November 2026). Hong Kong adds the Virtual Asset Services Legislation (Amendment) Bill 2026, the first secondary trading of tokenised SFC-authorised funds and CARF, and drops the H2 2026 HKD-stablecoin and unsourced token-classification bullets; Singapore records the stablecoin consultation as closed with no bill yet, and adds tokenised MAS Bills on SG Digital Ledger, Project Simbolon (EUR/SGD PvP across separate wholesale CBDC ledgers using zero-knowledge proofs), BLOOM's expansion and CARF ([#224](https://github.com/ethsystems/map/pull/224))
- docs: link [specs](https://specs.ethsystems.org) from related cards
- fix(vendor): [iExec](vendors/iexec.md) moves from Intel SGX to Intel TDX Trust Domains and Arbitrum mainnet, after iExec removed SGX/SCONE support in April 2026; drops two SGX-only risk lines ([#228](https://github.com/ethsystems/map/pull/228))
- feat(approach): [Private Oracles](approaches/approach-private-oracles.md), filling the "Approach TBD" gap on [Private Oracles](use-cases/private-oracles.md). Compares private information retrieval (concept), TEE-served encrypted queries (documented) and batched delivery with anchored provenance (documented). ([#227](https://github.com/ethsystems/map/pull/227))
- feat(approach): [Private Read](approaches/approach-private-read.md), filling the "Approach TBD" gap on [Private Read](use-cases/private-read.md). Compares institution-run nodes (production), TEE-hosted private RPC (documented) and obfuscated aggregate reads (concept). ([#227](https://github.com/ethsystems/map/pull/227))
- feat(approach): [Private Registry](approaches/approach-private-registry.md), filling the "Approach TBD" gap on [Private Registry](use-cases/private-registry.md). Compares a sparse Merkle registry with selective proofs (documented) and encrypted registry state with scoped viewing keys (documented), with a cross-border attestation bridge (concept) as a layer over either. ([#227](https://github.com/ethsystems/map/pull/227))
- fix(approach): [Private Payments](approaches/approach-private-payments.md) covers the broader [Private Payments](use-cases/private-payments.md) use case. A Variants section maps tokenized deposits and Private ISO 20022 onto the card, and consumer retail disputes become an open question. ([#227](https://github.com/ethsystems/map/pull/227))
- fix(domain): [Post-Quantum Threats](domains/post-quantum.md) names a classical attack on 256-bit elliptic curves next to a quantum computer, after the Ethereum Foundation BN254 warning, and recommends deploying lattice schemes as a hybrid with a classical scheme ([#226](https://github.com/ethsystems/map/pull/226))
- feat(approach): [Private Supply Chain and Procurement](approaches/approach-private-supply-chain.md), filling the "Approach TBD" gap on [Private Supply Chain](use-cases/private-supply-chain.md) and [Private Procurement](use-cases/private-procurement.md), whose recommended-approaches sections now link to the card. Compares an attested handoff chain (documented, I2I+I2U), committed logistics data with compliance proofs (concept) and sealed procurement on shared rails (concept, I2I), with a 10-row comparison matrix, persona perspectives, a conditional recommendation and open questions. ([#216](https://github.com/ethsystems/map/pull/216))
- fix(approach): update L1 shielded pool verification gas in [Private Payments](approaches/approach-private-payments.md) ([#222](https://github.com/ethsystems/map/pull/222))
- fix(approach): review of [Private Transaction Broadcasting](approaches/approach-private-broadcasting.md), with a new Private Relay sub-approach. Review of the patterns, vendors and use cases it links. [Threshold-Encrypted Mempool](patterns/pattern-threshold-encrypted-mempool.md) censorship resistance moves from `high` to `medium` ([#213](https://github.com/ethsystems/map/pull/213)).
- feat(approach): [Private Institutional Messaging](approaches/approach-private-messaging.md), filling the "Approach TBD" gap on [Private Messaging](use-cases/private-messaging.md), whose recommended-approaches section now links to the card. Compares anchored off-chain messaging (documented, I2I), mixnet-routed messaging (concept) and on-chain encrypted channels (concept), with a 10-row comparison matrix, persona perspectives, a conditional recommendation and open questions. ([#215](https://github.com/ethsystems/map/pull/215))
- feat(use-case): [Private Tokenized Deposits](use-cases/private-tokenized-deposits.md), bank deposits as claims on a shared ledger: payment privacy between banks, the interbank settlement leg, and the link to the core banking system. Linked from [Private Stablecoins](use-cases/private-stablecoins.md), the [Private Payments](approaches/approach-private-payments.md) approach and the [Payments](domains/payments.md) domain. Adds RTGS to the [Glossary](GLOSSARY.md) ([#214](https://github.com/ethsystems/map/pull/214))
- fix: factual audit of the [Private FX](use-cases/private-fx.md) entry.
- fix: factual audit of the [Private Repo](use-cases/private-repo.md) entry and the Private Trade Settlement cards it builds on.
- fix: factual audit of the [Private Identity](use-cases/private-identity.md) entry and the cards one hop out. 
- fix: factual audit of the [Private Bonds](use-cases/private-bonds.md) entry and the cards one hop out. In [Private Bonds](use-cases/private-bonds.md) set Trading as secondary domain, add the FHE PoC and the Atomic DvP Settlement approach, correct the PoC RFQ scope, mark ERC-6123 and ERC-7573 Draft and describe ERC-7573 as oracle-conditional settlement that hides no amounts, replace the unsourced HTLC-replacement forecast with the PoCs' actual DvP scope, and link the DvP, crypto-registry and ICMA BDT patterns, the eWpG jurisdiction and sibling bond use cases; in [Private Bonds](approaches/approach-private-bonds.md) refresh the Railgun figure to the project Dune dashboard (~USD 5.7b, Oct 2026), source the Aztec V5 vulnerability to its 2026-08-07 post, describe the PoC whitelist as its compliance hook, set FHE gas to the PoC measurement (~330K per transfer), scope the PoC disclosure claim to what each PoC exercises, and link eWpG, MiCA, the crypto-registry bridge and ERC-7573; in [Verifiable Attestation](patterns/pattern-verifiable-attestation.md) name the EIP-712 vs EIP-191 signing paths, add EAS (MIT) and ONCHAINID (GPL-3.0) licenses, cite ML-DSA (FIPS 204) and EIP-8051 for PQ migration, and note VC Data Model 2.0 Recommendation status; in [ICMA BDT](patterns/pattern-icma-bdt-data-model.md) scope the taxonomy to term-sheet data (no lifecycle event messages), state the royalty-free licence with ICMA-retained IP and replace the 2023 factsheet with the April 2026 FAQ; in [Crypto-registry bridge](patterns/pattern-crypto-registry-bridge-ewpg-eas.md) describe the eWpG register as a decentralised recording system (§4(11), §16) rather than an off-chain notarial store, scope attestation verification to existence, signer and time, replace dead BaFin links with the statute and the current BaFin licensing page and move EAS docs to docs.attest.org; in [DvP via ERC-7573](patterns/pattern-dvp-erc7573.md) state Draft status and that amounts and parties are observable in calls and events; mark ERC-6123 and ERC-7573 Draft and describe ERC-7573 as oracle-conditional settlement in [Private Corporate Bonds](use-cases/private-corporate-bonds.md); move the EAS docs link to docs.attest.org in [Selective Disclosure](patterns/pattern-regulatory-disclosure-keys-proofs.md); link these cards back to Private Bonds
- fix: factual audit of the [Private Treasuries](use-cases/private-treasuries.md) entry and the cards one hop out. Fill the empty context section with sourced cash-pooling, transfer-pricing (OECD Chapter X, BEPS Action 13) and Kinexys/JPMD bullets and scope regulatory capital and liquidity reporting to regulated group entities in [Private Treasuries](use-cases/private-treasuries.md); in [Private Payments](approaches/approach-private-payments.md) add the deposit verification cost, note Aztec Alpha and the July 2026 V5 proving-system disclosure, replace the exit-game description of Stateless Plasma with proof-based exits, mark Plasma user proofs as server-side, note that MPC configurations can hide addresses, correct relay-set floors to the PoC spec and state the Resilient Disbursement Rails PoC scope; add FATF R.16 Travel Rule access, the Swift shared-ledger plan and a Resilient Disbursement Rails link in [Private Payments](use-cases/private-payments.md); state GENIUS Act effective date and ERC-7573 Draft status and oracle dependence, and move the Zama link to zama.org, in [Private Stablecoins](use-cases/private-stablecoins.md); date and source the tokenized Treasury market figure (rwa.xyz, 5 Oct 2026) in [Private Money Market Funds](use-cases/private-money-market-funds.md); replace the unsourced Asia municipal-debt line with Hong Kong digital green bonds and Japan's 2026 Local Finance Act amendment in [Private Government Debt](use-cases/private-government-debt.md)
- fix(approach): [Private Money Market Funds](approaches/approach-private-money-market-funds.md): Phase 1 review for the MMF approach cycle. Stable- vs floating-NAV yield, aggregates at the fund's cadence, disclosure-key custody instead of threshold NAV opening, investor-side vs portfolio compliance, maturity corrected to `documented`, three new comparison rows, a conditional recommendation, and new open questions (collateral as a future extension). Links: `private-vaults` removed; `erc3643-rwa` and `private-mtp-auth` added.
- fix(use-case): [Private Money Market Funds](use-cases/private-money-market-funds.md): fills Additional Context, scopes Rule 2a-7 to registered funds, updates gates after the 2023 amendments, cross-links open questions to the approach card, and lists it in the [Funds & Assets](domains/funds-assets.md) domain.
- chore(pattern): re-review [Private Client Authentication for Institutional EOAs](patterns/pattern-private-mtp-auth.md) and [Compliance Monitoring](patterns/pattern-compliance-monitoring.md); no content change.
- feat(pattern): [Selective Disclosure](patterns/pattern-regulatory-disclosure-keys-proofs.md) adds standing register disclosure, a second mode in which a register of record (such as a transfer agent) receives a continuous encrypted feed and rebuilds beneficial ownership for any point in time without holder cooperation. It covers the key, protocol steps, the in-circuit ciphertext constraint and the added threat-model entries, and flags feed granularity as an open trade-off.
- feat(pattern): [ERC-3643 Tokenized RWAs](patterns/pattern-erc3643-rwa.md) adds a confidentiality-boundary section: the policy layer (claim topics, trusted issuers, ONCHAINID claims) is reusable, and the execution layer (`balanceOf`, `identity`, `isVerified`, `canTransfer`) is replaced.
- chore(pattern): re-review [Shielding](patterns/pattern-shielding.md), [Private Shared State (FHE)](patterns/pattern-private-shared-state-fhe.md) and [TEE Key Manager](patterns/pattern-tee-key-manager.md) against the Private Money Market Funds approach; no content change.
- fix: factual audit of the [Private RWA Tokenization](use-cases/private-rwa-tokenization.md) entry and the cards one hop out. Refresh RWA market figures to rwa.xyz (29 Sep 2026) and repair moved category links; correct Merces gas, MPC model and throughput in [Private Bonds](approaches/approach-private-bonds.md) and note the Aztec Alpha V5 soundness disclosure and decentralized sequencer set; scope the no-trusted-setup claim to the PoC in both approaches and mark Fhenix CoFHE testnet-only in [Private Payments](approaches/approach-private-payments.md); fix co-SNARK threat model (a colluding coalition breaks privacy, not soundness) and licensing in [co-SNARK](patterns/pattern-co-snark.md); fix HNDL misuse and post-quantum mitigations in [ERC-3643](patterns/pattern-erc3643-rwa.md), [ZK-KYC](patterns/pattern-zk-kyc-ml-id-erc734-735.md) and [L2 Encrypted Off-chain Audit](patterns/pattern-l2-encrypted-offchain-audit.md); scope amount privacy in [Private PvP via ERC-7573](patterns/pattern-private-pvp-stablecoins-erc7573.md) to contracts running inside the shielded layer; replace dead ERC-734/735 and EAS docs links
- fix: factual audit of the private-stablecoins entry and the cards one hop out
- fix(pattern): clarify [ERC-3643 Tokenized RWAs](patterns/pattern-erc3643-rwa.md) transfer-path semantics; distinguish investor-initiated transfer checks from mint and forced-transfer paths, and separate owner and agent controls.
- fix(pattern): correct cross-chain atomicity claims. [Private PvP via ERC-7573](patterns/pattern-private-pvp-stablecoins-erc7573.md) now follows the ERC-7573 shape (one leg locked, the other paid through the decryption contract, an oracle-released key that releases or returns the locked leg) and states conditional settlement instead of "both legs settle or both revert"; the old recipe finalised one leg and then claimed both escrows revert. [Atomic DvP via ERC-7573](patterns/pattern-dvp-erc7573.md) drops the timeout reclaim that ERC-7573 does not define and names the oracle condition. [Permissioned Ledger Interoperability](patterns/pattern-permissioned-ledger-interoperability.md) states the coordinator trust assumption of two-phase commit ([#198](https://github.com/ethsystems/map/pull/198))
- fix(ci): repair the Vale prose gate. Scope [EthSystems.Marketing](.vale/styles/EthSystems/Marketing.yml) to promotional claims instead of the bare words "only", "first" and "unique"; drop the [EthSystems.Terminology](.vale/styles/EthSystems/Terminology.yml) swap that forced "Multi-Party Computation" to lower case against GLOSSARY.md; ignore file names used as link text; pass `files` to `vale-action` as a JSON array, the one form the action parses, so the job lints the six content directories instead of the whole repository; and drop the `continue-on-error` added in [#196](https://github.com/ethsystems/map/pull/196), which kept the job green while Vale still exited 1 on 207 findings. Also clears the five real marketing terms and the remaining ERC-7573 and DA Layer terminology drift in the prose. Vale findings in the linted scope: 187 to 0 ([#197](https://github.com/ethsystems/map/pull/197))
- feat(vendor): add [Interfold](vendors/interfold.md), plus patterns [Publicly Verifiable DKG and Threshold Decryption](patterns/pattern-verifiable-dkg-threshold-decryption.md) and [Ephemeral Committees](patterns/pattern-ephemeral-committees.md), covering single-use committees that dispose of key material after decryption ([#178](https://github.com/ethsystems/map/pull/178))
- feat(vendor): add [The Graph](vendors/the-graph.md), decentralized indexing and query infrastructure as the audit read path ([#186](https://github.com/ethsystems/map/pull/186), landed via [#193](https://github.com/ethsystems/map/pull/193))
- feat(pattern): add [Reproducible Audit Extraction](patterns/pattern-reproducible-audit-extraction.md), the verifier's data-acquisition leg the disclosure patterns presuppose ([#186](https://github.com/ethsystems/map/pull/186), landed via [#193](https://github.com/ethsystems/map/pull/193))
- feat(pattern): [Confidential Policy Verdicts](patterns/pattern-confidential-policy-verdicts.md) -- pre-execution allow/deny for agent actions, proven in zero knowledge against a policy never disclosed on-chain, bridging [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004) identity and [ERC-7812](https://eips.ethereum.org/EIPS/eip-7812) policy commitments ([#183](https://github.com/ethsystems/map/pull/183), tracks [ethereum/ERCs#1919](https://github.com/ethereum/ERCs/pull/1919))
- feat(pattern): [Private Geospatial Attestation](patterns/pattern-private-geospatial-attestation.md) -- prove a plot polygon does not intersect a committed deforestation layer without revealing coordinates, with the reference-layer commitment named as the load-bearing assumption ([#184](https://github.com/ethsystems/map/pull/184))
- feat(vendor): add [Bermuda](vendors/bermuda.md), a shielded-UTXO privacy layer for EVM chains with in-circuit issuer policy enforcement ([#191](https://github.com/ethsystems/map/pull/191))
- fix(vendor): [Privacy Pools](vendors/privacypools.md) -- v1 has been live on Ethereum mainnet since March 2025; replace the stale "not yet deployed at large scale" line and point the GitHub link at [0xbow-io/privacy-pools-core](https://github.com/0xbow-io/privacy-pools-core) (reported by 0xbow in [#92](https://github.com/ethsystems/map/pull/92))
- feat(vendors): add [Inco](vendors/inco.md) vendor page (TEE-based confidential compute — confidential ERC-3643, private vaults, shielded stablecoin payments); wire Inco into custody, funds-assets, and payments domains and the relevant TEE/privacy patterns ([#177](https://github.com/ethsystems/map/pull/177))
- feat(approach): link private-stocks, private-commodities, private-fx, and private-repo to [Private Trade Settlement](approaches/approach-private-trade-settlement.md), and private-treasuries to [Private Payments](approaches/approach-private-payments.md), as explicit variants ([#190](https://github.com/ethsystems/map/pull/190), part of [#138](https://github.com/ethsystems/map/issues/138))
- feat(pattern): add [CMTAT](https://cmta.ch/standards/cmta-token-cmtat) as an alternative to ERC-3643 in [ERC-3643 Tokenized RWAs](patterns/pattern-erc3643-rwa.md), a blockchain-agnostic compliant-tokenization standard with an Aztec/Noir privacy-preserving implementation, cross-referenced in GLOSSARY.md and [Private RWA Tokenization](use-cases/private-rwa-tokenization.md) ([#190](https://github.com/ethsystems/map/pull/190), closes [#174](https://github.com/ethsystems/map/issues/174))
- feat(vendor): [Gateway Open Privacy Suite](vendors/gateway-open-privacy-suite.md) — governed JSON-RPC access, selective disclosure, and compliance controls for private EVM networks and Gateway L2/validium deployments ([#189](https://github.com/ethsystems/map/pull/189))
- docs: add the [Beasley](https://eprint.iacr.org/2026/2010) preprint to the [vOPRF Nullifiers](patterns/pattern-voprf-nullifiers.md) `## See also` section, an implemented lattice VOPRF and candidate post-quantum replacement for the DDH construction
- docs: add Espalier preprint reference to [ZK Proof Systems](patterns/pattern-zk-proof-systems.md), [Post-Quantum Threats](domains/post-quantum.md), and [Safe Proof Delegation](patterns/pattern-safe-proof-delegation.md) `## See also` sections
- feat(jurisdiction): [Indonesia / OJK (Digital Financial Assets)](jurisdictions/id-OJK.md) and [Singapore / MAS](jurisdictions/sg-MAS.md) -- adds ASEAN coverage, including the POJK 27/2024 listing criterion that bars assets whose features conceal ownership or transaction information ([#182](https://github.com/ethsystems/map/pull/182))
- feat(jurisdiction): [EU / EUDR (Deforestation Regulation)](jurisdictions/eu-EUDR.md) -- Article 9 plot-level geolocation and the DDS reference-number model, ahead of the 30 December 2026 application date ([#181](https://github.com/ethsystems/map/pull/181))
- fix(vendor): [Zama](vendors/zama.md) -- mainnet maturity, symbolic-execution architecture, TFHE-rs, ERC-7984; sync fhEVM status and docs link in [Private Shared State (FHE)](patterns/pattern-private-shared-state-fhe.md) ([#180](https://github.com/ethsystems/map/pull/180))
- chore: fix 18 terminology inconsistencies across 11 files -- ZK proof, zk-SNARK, Data Availability, FHE encryption, ERC-3643 ([#67](https://github.com/ethsystems/map/issues/67))

## [0.4.0] - 2026-07-02

23 commits, 166 files changed since [v0.3.0](https://github.com/ethsystems/map/releases/tag/v0.3.0) (Apr 2026). Major additions: resilience use cases (civic participation, disbursement rails, identity continuity), I2U protection patterns, pattern/approach schema v2 (strict flip) with CROPS and post-quantum analysis, domain reframing beyond FIs, and a Q2 2026 content QA audit.

- chore: Q2 2026 content audit pass across all patterns, use cases, approaches, domains, jurisdictions, and vendors; corrections tracked in [QA-AUDIT.md](QA-AUDIT.md) ([#130](https://github.com/ethsystems/map/pull/130))
- chore: remove the dormant `weekly-updates/` directory and `scripts/weekly-summary.sh` (single entry, unused since 2026-01) ([#130](https://github.com/ethsystems/map/pull/130))
- docs(domains): reframe [Domains index](domains/README.md), [Payments](domains/payments.md), [Identity & Compliance](domains/identity-compliance.md), [Funds & Assets](domains/funds-assets.md), [Trading](domains/trading.md), and [Data & Oracles](domains/data-oracles.md) to cover public-sector, NGO, and resilience contexts alongside FIs; add [Civic Coordination & Governance](domains/governance.md) domain; add `governance` to the use-case schema enum ([#170](https://github.com/ethsystems/map/pull/170), closes [#169](https://github.com/ethsystems/map/issues/169))
- refactor(use-cases): rename `## 2) Additional Business Context` to `## 2) Additional Context` across [_template](use-cases/_template.md) and 23 use-case cards; strip reader-facing "Confidential context" placeholder line from 20 private-* cards ([#170](https://github.com/ethsystems/map/pull/170), closes [#169](https://github.com/ethsystems/map/issues/169))
- feat(use-case): [Resilient Civic Participation](use-cases/resilient-civic-participation.md) -- credentialed petition protocol with per-signer forward-secure ratcheting, blob-anchored signature batches, and a resolution SNARK over chain state alone (ECI, repository governance, workplace organising); adds [Approach: Civic Participation](approaches/approach-civic-participation.md) and generic patterns [Forward-Secure Pseudorandom Tree](patterns/pattern-forward-secure-pseudorandom-tree.md) and [Blob-Anchored State With KZG Dispute](patterns/pattern-blob-anchored-state-with-dispute.md) ([#165](https://github.com/ethsystems/map/pull/165))
- chore(approach): I2U analysis pass across [Private Payments](approaches/approach-private-payments.md), [White-Label Deployment](approaches/approach-white-label-deployment.md), and [Private Broadcasting](approaches/approach-private-broadcasting.md). Adds [Self-Custodial Deployment](approaches/approach-white-label-deployment.md) (context: i2u) to White-Label. Relabels L1 Shielded Payments, Stateless Plasma, and Private Rollups from `i2i` to `both` where the underlying technology already serves end users. Closes [`#124`](https://github.com/ethsystems/map/issues/124) ([`#167`](https://github.com/ethsystems/map/pull/167))
- feat(pattern): [Private Information Retrieval](patterns/pattern-private-information-retrieval.md), plugs client-side query leakage in shielded-pool path retrieval and note discovery, and applies to any indexed lookup whose index is itself sensitive ([`#168`](https://github.com/ethsystems/map/pull/168), companion to [ethsystems/pocs#68](https://github.com/ethsystems/pocs/issues/68))
- feat(pattern): [Immutable Guarantees](patterns/pattern-immutable-guarantees.md), separating mutable operational parameters from immutable safety invariants, with a published invariant set that survives hostile operators ([#166](https://github.com/ethsystems/map/pull/166), closes [#127](https://github.com/ethsystems/map/issues/127))
- fix(domains): refresh Adjacent vendors across [payments](domains/payments.md), [custody](domains/custody.md), [data-oracles](domains/data-oracles.md), [funds-assets](domains/funds-assets.md), [identity-compliance](domains/identity-compliance.md), and [trading](domains/trading.md). Remove Chainlink ACE (weak CROPS fit on openness and censorship resistance) and backfill with CROPS-aligned vendors already documented in [vendors/](vendors/) ([#164](https://github.com/ethsystems/map/pull/164)).
- fix(ci): stabilize [full markdown link checks](.github/workflows/link-check-full.yml) by ignoring bot-blocked external references and repairing stale internal links ([#163](https://github.com/ethsystems/map/pull/163))
- feat(schema): flip [pattern.json](scripts/schemas/pattern.json) and [validate-patterns.js](scripts/validate-patterns.js) to strict v2. All v1 aliases (`os`, `privacy`, `security` CROPS keys; `PoC`/`pilot`/`prod`/`experimental` maturity values; `privacy_goal`, `assumptions`, `dependencies`, `## Ingredients`, `## Guarantees` section names) now fail validation instead of warning. ([#156](https://github.com/ethsystems/map/pull/156))
- feat(schema): approach template v2 -- replace [_template.md](approaches/_template.md) with the v2 skeleton from [#151](https://github.com/ethsystems/map/issues/151) and update [validate-patterns.js](scripts/validate-patterns.js) to check v2 sections (`## Problem framing`, `## Approaches`, `## Comparison`, `## Persona perspectives`, `## Recommendation`, `## Open questions`), required frontmatter (`title`, `status`, `last_reviewed`, `use_case`, `primary_patterns`), and the `^Approach:\s` title prefix. Lenient mode (warnings, not errors) until a future strict-flip ([#161](https://github.com/ethsystems/map/pull/161))
- refactor(approach): port 9 approach cards in [approaches/](approaches/) to v2 schema (frontmatter, per-sub-approach YAML blocks, comparison table, persona perspectives, recommendation) ([#160](https://github.com/ethsystems/map/pull/160), [#151](https://github.com/ethsystems/map/issues/151))
- chore(approach): remove `approaches/approach-privacy-standards-survey.md` (does not fit v2 schema; relocation tracked in [#159](https://github.com/ethsystems/map/issues/159)) ([#160](https://github.com/ethsystems/map/pull/160))
- feat(use-case): [Resilient Disbursement Rails](use-cases/resilient-disbursement-rails.md) -- humanitarian disbursement to recipients in adversarial jurisdictions, with off-ramp unlinkability as the primary cryptographic requirement ([#157](https://github.com/ethsystems/map/pull/157))
- feat(pattern): [Forward-Secure Signatures](patterns/pattern-forward-secure-signatures.md), [Mesh Store-and-Forward Submission](patterns/pattern-mesh-store-forward-submission.md), [Relay-Mediated Proving](patterns/pattern-relay-mediated-proving.md), and [Recipient-Derived Receive Addresses](patterns/pattern-recipient-derived-receive-addresses.md) -- generic patterns supporting constrained-signer participation in proof-gated systems ([#157](https://github.com/ethsystems/map/pull/157))
- feat(approach): Resilient Disbursement Rails section in [Private Payments](approaches/approach-private-payments.md) for humanitarian disbursement under adversarial-jurisdiction threat models ([#157](https://github.com/ethsystems/map/pull/157))
- feat(schema): pattern template v2 -- structured `crops_context`, `post_quantum`, `context_differentiation`, `related_patterns`, `open_source_implementations`, `sub_patterns`, and `type: meta` flag in [_template.md](patterns/_template.md), [pattern.json](scripts/schemas/pattern.json), and [validate-patterns.js](scripts/validate-patterns.js). Validator stays permissive during migration; existing v1 patterns continue to pass with deprecation warnings. ([#152](https://github.com/ethsystems/map/pull/152), [#150](https://github.com/ethsystems/map/issues/150))
- feat(pattern): [ZK Wrappers](patterns/pattern-zk-wrappers.md) -- verify off-chain signatures (passport, DKIM, attestation) inside a ZK circuit for attribute proofs without credential disclosure ([#153](https://github.com/ethsystems/map/pull/153))
- feat(pattern): [Social Recovery](patterns/pattern-social-recovery.md) -- guardian-quorum rotation of account keys or identity anchors without issuer or custodian involvement ([#153](https://github.com/ethsystems/map/pull/153))
- feat(pattern): [Onion Routing](patterns/pattern-onion-routing.md) -- Tor-based multi-hop relay for sender IP anonymity (PSE tor-js, Flashbots .onion) ([#146](https://github.com/ethsystems/map/pull/146))
- feat(pattern): [Mixnet Anonymity](patterns/pattern-mixnet-anonymity.md) -- batching, reordering, and cover traffic for strongest network anonymity (Nym, HOPR) ([#146](https://github.com/ethsystems/map/pull/146))
- refactor(pattern): split [Network-Level Anonymity](patterns/pattern-network-anonymity.md) into umbrella pattern linking onion routing, mixnet, and TEE sub-patterns ([#146](https://github.com/ethsystems/map/pull/146))
- feat(pattern): [User-Controlled Viewing Keys](patterns/pattern-user-controlled-viewing-keys.md) -- user-held viewing key custody for I2U privacy sovereignty ([#146](https://github.com/ethsystems/map/pull/146))
- feat(pattern): enhance [Network-Level Anonymity](patterns/pattern-network-anonymity.md) with I2U analysis ([#146](https://github.com/ethsystems/map/pull/146))
- feat(pattern): [zk-promises](patterns/pattern-zk-promises.md) -- stateful anonymous credentials with async callbacks for blind compliance enforcement ([#132](https://github.com/ethsystems/map/pull/132))
- feat(pattern): [Proof of Innocence](patterns/pattern-proof-of-innocence.md) -- association set membership/exclusion proofs for compliance without surveillance ([#132](https://github.com/ethsystems/map/pull/132))
- feat(approach|use-case): [Resilient Identity Continuity](use-cases/resilient-identity-continuity.md) and [added approach](approaches/approach-private-identity.md) ([#145](https://github.com/ethsystems/map/pull/145))

### Removed

- chore: Retire `PRD-IPTF-PUBLIC-Q1-2026.md` -- Q1 closed; remaining unfinished items tracked in [#143](https://github.com/ethsystems/map/issues/143) ([#144](https://github.com/ethsystems/map/pull/144))

## [0.3.0] - 2026-04-13

71 commits, 162 files changed since v0.2.0. Major additions: CROPS evaluation framework, 20+ new patterns, 12 new use cases, 4 new approaches, post-quantum threat analysis, CI quality guardrails.

### Added

#### Patterns
- feat(pattern): [Forced Withdrawal](patterns/pattern-forced-withdrawal.md) — L1 escape hatch for asset recovery without operator cooperation ([#125](https://github.com/ethsystems/map/issues/125))
- feat(pattern): [TLS Payment Bridge](patterns/pattern-tls-payment-bridge.md) — trust-minimized fiat-to-onchain swaps via zk-TLS proofs on instant payment rails ([#88](https://github.com/ethsystems/map/issues/88))
- feat(pattern): [Native Account Abstraction](patterns/pattern-native-account-abstraction.md) — EIP-8141 modular verification logic for PQ auth agility ([#121](https://github.com/ethsystems/map/pull/121))
- feat(pattern): [ZK Proof Systems](patterns/pattern-zk-proof-systems.md) — taxonomy of proving systems with PQ safety analysis ([#121](https://github.com/ethsystems/map/pull/121))
- feat(pattern): [Private Set Intersection (DH-based)](patterns/pattern-private-set-intersection-dh.md) - Bilateral ECDH-PSI for private matching of identifier sets
- feat(pattern): [Private Set Intersection (OPRF-based)](patterns/pattern-private-set-intersection-oprf.md) - OT/OPRF-based PSI scaling to millions of elements
- feat(pattern): [Private Set Intersection (Circuit-based)](patterns/pattern-private-set-intersection-circuit.md) - Garbled circuit PSI for computing arbitrary functions over intersections
- feat(pattern): [Private Set Intersection (FHE-based)](patterns/pattern-private-set-intersection-fhe.md) - FHE-based PSI for asymmetric set sizes with post-quantum security
- feat(pattern): [Permissionless Spend Auth](patterns/pattern-permissionless-spend-auth.md) - Outer/inner circuit split for permissionless, user-chosen spend authorization without fragmenting anonymity sets (EIP-8182)
- feat(pattern): [Safe Proof Delegation](patterns/pattern-safe-proof-delegation.md) - Intent-based delegation to non-custodial provers with revocable visibility (EIP-8182)
- feat(pattern): [Network-Level Anonymity](patterns/pattern-network-anonymity.md) - Umbrella pattern for transport-layer sender anonymity (Tor, mixnets, private RPC, TEE-assisted, VPN)
- feat(pattern): [TEE-Assisted Network Anonymity](patterns/pattern-tee-network-anonymity.md) - TEE+secret-sharing approach for low-latency sender anonymity (Flashbots Flashnet)
- feat(pattern): Private Shared State split into [co-SNARKs](patterns/pattern-private-shared-state-cosnark.md), [FHE](patterns/pattern-private-shared-state-fhe.md), [TEE](patterns/pattern-private-shared-state-tee.md) — each with distinct CROPS profile and trust model ([#104](https://github.com/ethsystems/map/issues/104))
- feat(pattern): Enhanced [Hybrid TEE + ZK Settlement](patterns/pattern-tee-zk-settlement.md) with trust framework, TEE API surface, stealth address design, anti-pattern table, and PoC learnings ([#79](https://github.com/ethsystems/map/issues/79))
- feat(pattern): [Compliance Monitoring](patterns/pattern-compliance-monitoring.md) - Transaction screening with privacy-preserving audit trails ([#73](https://github.com/ethsystems/map/pull/73))
- feat(pattern): [L2 Privacy Evaluation Framework](patterns/pattern-l2-privacy-evaluation.md) - Methodology for institutions to compare privacy L2s (PR-011)
- feat(pattern): [Cross-chain Privacy Bridge](patterns/pattern-cross-chain-privacy-bridge.md) - Bridge assets between chains while preserving privacy
- feat(pattern): [Stateless Plasma Privacy](patterns/pattern-plasma-stateless-privacy.md) - Client-side proving with minimal on-chain footprint (Intmax-style)
- feat(pattern): [vOPRF Nullifiers](patterns/pattern-voprf-nullifiers.md) - Threshold vOPRF-based nullifier generation for credentials/signals ([#61](https://github.com/ethsystems/map/pull/61))
- feat(pattern): [Modular Privacy Stack](patterns/pattern-modular-privacy-stack.md) - Four-layer privacy architecture ([#54](https://github.com/ethsystems/map/pull/54))
- feat(pattern): [Hybrid public-private modes](patterns/pattern-hybrid-public-private-modes.md)
- feat(pattern): [Private transaction broadcasting](patterns/pattern-private-transaction-broadcasting.md) ([#43](https://github.com/ethsystems/map/pull/43))
- feat(pattern): [TEE-based privacy](patterns/pattern-tee-based-privacy.md) ([#44](https://github.com/ethsystems/map/pull/44))
- feat(pattern): [Threshold encrypted mempool](patterns/pattern-threshold-encrypted-mempool.md) ([#45](https://github.com/ethsystems/map/pull/45))

#### Approaches
- feat(approach): [Private Money Market Funds](approaches/approach-private-money-market-funds.md) - Privacy-preserving MMF operations with ZK NAV proofs
- feat(approach): Restructured [Private Trade Settlement](approaches/approach-private-trade-settlement.md) — separated single-chain and cross-chain approaches, added TEE+ZK, MPC, and intent-based settlement with trade-off matrices ([#77](https://github.com/ethsystems/map/issues/77))
- feat(approach): Enhanced [Private Bonds](approaches/approach-private-bonds.md) with PoC learnings, coprocessor model analysis (co-SNARKs vs FHE), comparison matrix, and implementation guidance
- feat(approach): [Privacy Standards Survey](approaches/approach-privacy-standards-survey.md) - Standards catalog, gap analysis, and decision guidance ([#64](https://github.com/ethsystems/map/pull/64))
- feat(approach): [White-label infrastructure deployment](approaches/approach-white-label-deployment.md) ([#55](https://github.com/ethsystems/map/pull/55))
- feat(approach): [Atomic DvP Settlement](approaches/approach-dvp-atomic-settlement.md) ([#56](https://github.com/ethsystems/map/pull/56))
- feat(approach): Expanded [Private Payments](approaches/approach-private-payments.md) with Plasma and TEE approaches

#### Use Cases
- feat(use-case): [Private Supply Chain](use-cases/private-supply-chain.md), [Private Procurement](use-cases/private-procurement.md), [Private Registry](use-cases/private-registry.md), [Private Read](use-cases/private-read.md), [Private Corporate Bonds](use-cases/private-corporate-bonds.md), [Private Government Debt](use-cases/private-government-debt.md), [Private FX](use-cases/private-fx.md), [Private Stocks](use-cases/private-stocks.md), [Private Commodities](use-cases/private-commodities.md), [Private Repo](use-cases/private-repo.md), [Private Money Market Funds](use-cases/private-money-market-funds.md), [Private Treasuries](use-cases/private-treasuries.md), [Private Payments](use-cases/private-payments.md), [Private Oracles](use-cases/private-oracles.md), [Private Messaging](use-cases/private-messaging.md)

#### Domains & Vendors
- feat(domain): [Post-Quantum Threats](domains/post-quantum.md) — PQ threat landscape, Ethereum layer analysis, and application-layer breakage index ([#121](https://github.com/ethsystems/map/pull/121))
- feat(vendor): [Peer](vendors/peer.md) — P2P fiat-to-crypto onramp using TLSNotary proofs ([#88](https://github.com/ethsystems/map/issues/88))
- feat(vendor): [EY Starlight](vendors/ey.md#starlight) - Solidity transpiler for private on-chain state
- feat(vendor): [TACEO Merces](vendors/taceo-merces.md) - MPC + ZK approach for private stablecoin transfers
- feat(vendor): [Fhenix](vendors/fhenix.md) - FHE privacy ([#32](https://github.com/ethsystems/map/pull/32))
- feat(vendor): [Space and Time](vendors/space-and-time.md) ([#46](https://github.com/ethsystems/map/pull/46))

#### CROPS Framework & Evaluation
- feat(template): [crops_profile](patterns/_template.md) frontmatter block added to pattern template for CROPS dimension indexing ([#101](https://github.com/ethsystems/map/issues/101))
- feat(template): [crops_profile](vendors/_template.md) frontmatter block and CROPS evaluation criteria added to vendor template and README ([#102](https://github.com/ethsystems/map/issues/102))
- docs(glossary): [CROPS, I2I, I2U](GLOSSARY.md#ethereum-systems-evaluation-frameworks) evaluation framework definitions ([#100](https://github.com/ethsystems/map/issues/100))
- docs(readme): [Evaluation Framework](README.md#evaluation-framework) section with CROPS alignment statement ([#100](https://github.com/ethsystems/map/issues/100))
- feat(patterns): CROPS-aligned 18 patterns with `crops_profile` frontmatter and deployment-context Trade-offs notes ([#104](https://github.com/ethsystems/map/issues/104))
- feat(patterns): Add `context` and `crops_profile` CROPS frontmatter to additional patterns

#### CI & Quality
- feat(ci): Enhanced AI content quality guardrails ([#58](https://github.com/ethsystems/map/issues/58))
  - Vale prose linter with custom EthSystems styles for marketing language, hedging, and terminology
  - GLOSSARY.md term consistency checker (`scripts/check-terminology.js`)
  - Extended validation to all content types (vendors, use-cases, approaches, jurisdictions)
  - JSON Schema validation for frontmatter
  - Husky pre-commit hooks with lint-staged
  - LLM-based content review tool (`scripts/llm-review.js`)
- feat(ci): Pattern validation workflow ([#40](https://github.com/ethsystems/map/pull/40))

#### Documentation
- docs(glossary): Add PQ cryptography terms (CRQC, HNDL, ML-KEM, ML-DSA, SLH-DSA, Poseidon) ([#121](https://github.com/ethsystems/map/pull/121))
- docs: Q1 2026 PRD with sprint planning ([#39](https://github.com/ethsystems/map/pull/39))
- docs: [CHANGELOG.md](CHANGELOG.md) and weekly summary script ([#49](https://github.com/ethsystems/map/pull/49))
- docs: [weekly-updates](weekly-updates/) directory ([#59](https://github.com/ethsystems/map/pull/59))

### Changed

- chore(approach|use-case): Updated [Private Payments](approaches/approach-private-payments.md) approach and [use case](use-cases/private-payments.md) with PoC validation data
- refactor(use-case): Renamed Private Authentication → [Private Identity](use-cases/private-identity.md) — authentication reframed as one application of private identity (also renamed approach)
- feat(use-case): Enriched [Private Payments](use-cases/private-payments.md) with conditional & programmable payment privacy (grant disbursement, milestone-based releases)
- feat(use-case): Enriched [Private Government Debt](use-cases/private-government-debt.md) with fiscal transparency vs operational privacy tension
- feat(use-case): Enriched [Private Identity](use-cases/private-identity.md) with credential portability & reuse problem, government credential sources
- feat(use-case): Enriched [Private Oracles](use-cases/private-oracles.md) with data provenance & consent angle
- feat(use-case): Broadened [Private Identity](use-cases/private-identity.md) beyond institutional KYC to cover governance and national identity use cases
- feat(approach): Restructured [Private Identity Approach](approaches/approach-private-identity.md) with credential-source taxonomy and validated deployment references
- fix(patterns): Add PQ exposure notes to Trade-offs of 16 affected patterns and cross-refs to 4 PQ-aware patterns ([#121](https://github.com/ethsystems/map/pull/121))
- fix(pattern): Refreshed [TEE-Based Privacy](patterns/pattern-tee-based-privacy.md) — added CPU-encrypted vs hypervisor-isolated platform classification and threat model comparison

### Removed

- refactor(patterns): Deleted 4 redundant patterns ([#104](https://github.com/ethsystems/map/issues/104)):
  `pattern-zk-derivative-delta.md` (covered by shielding + co-SNARKs),
  `pattern-zk-htlc.md` (covered by cross-chain privacy bridge + shielding),
  `pattern-zk-shielded-balances.md` (merged into [Shielding](patterns/pattern-shielding.md)),
  `pattern-zk-spv.md` (removed from map)
- refactor(patterns): Deleted original `pattern-private-shared-state.md`, replaced by 3 trust-model-specific cards ([#104](https://github.com/ethsystems/map/issues/104))

### Fixed

- fix(pattern): include tradeoff around handling of stock splits in [ERC-3643](patterns/pattern-erc3643-rwa.md) ([#81](https://github.com/ethsystems/map/pull/81))
- fix(refs): Updated [Private Bonds](use-cases/private-bonds.md) PoC links to ethsystems/pocs
- fix(pattern): Required frontmatter fields across all patterns ([#42](https://github.com/ethsystems/map/pull/42))

## [0.2.0] - 2025-12-19 (End of Year)

### Added

- feat(pattern): [TEE key manager](patterns/pattern-tee-key-manager.md) ([#33](https://github.com/ethsystems/map/pull/33))
- feat(pattern): [EIL](patterns/pattern-eil.md) - Encrypted Inline Ledger ([#26](https://github.com/ethsystems/map/pull/26))
- feat(pattern): [FOCIL-EIP7805](patterns/pattern-focil-eip7805.md) ([#26](https://github.com/ethsystems/map/pull/26))
- feat(pattern): [Lean Ethereum](patterns/pattern-lean-ethereum.md) ([#26](https://github.com/ethsystems/map/pull/26))
- feat(pattern): [OIF](patterns/pattern-oif.md) - Optimized Integrity Framework ([#26](https://github.com/ethsystems/map/pull/26))
- feat(pattern): [Noir private contracts](patterns/pattern-noir-private-contracts.md) ([#21](https://github.com/ethsystems/map/pull/21))
- feat(vendor): [Paladin](vendors/paladin.md) ([#19](https://github.com/ethsystems/map/pull/19))
- feat(vendor): [State Labs](vendors/tx-shield.md) - Tx Shield, OpenTMP LLM, Collab-Key ([#7](https://github.com/ethsystems/map/pull/7))
- feat(vendor): [Soda Labs](vendors/soda-labs.md)
- feat(vendor): [Miden](vendors/miden.md) docs ([#18](https://github.com/ethsystems/map/pull/18))
- feat(approach): [Private broadcasting](approaches/approach-private-broadcasting.md) ([#6](https://github.com/ethsystems/map/pull/6))
- feat(approach): [Private bonds](approaches/approach-private-bonds.md)
- feat(jurisdiction): [EU Data Protection](jurisdictions/eu-data-protection.md) ([#8](https://github.com/ethsystems/map/pull/8))
- docs: [GLOSSARY.md](GLOSSARY.md) - privacy terminology ([#5](https://github.com/ethsystems/map/pull/5))

### Changed

- refactor: Split patterns directory into patterns + approaches ([#2](https://github.com/ethsystems/map/pull/2))

### Fixed

- fix(pattern): [DvP ERC-7573](patterns/pattern-dvp-erc7573.md) updates ([#31](https://github.com/ethsystems/map/pull/31))
- fix(use-case): [Private Identity](use-cases/private-identity.md) - revocation, zk-TLS mechanism
- fix(docs): Glossary - clarified core privacy concepts ([#29](https://github.com/ethsystems/map/pull/29))
- fix(docs): ZKsync naming standardization ([#20](https://github.com/ethsystems/map/pull/20))

## [0.1.0] - 2025-10-06 (MVP)

### Added

- feat: Initial repository import with 62 files
- feat(pattern): 20+ privacy patterns (ZK, MPC, TEE, stealth addresses, etc.)
- feat(use-case): [private-identity](use-cases/private-identity.md)
- feat(use-case): [private-bonds](use-cases/private-bonds.md)
- feat(use-case): [private-derivatives](use-cases/private-derivatives.md)
- feat(use-case): [private-rwa-tokenization](use-cases/private-rwa-tokenization.md)
- feat(use-case): [private-stablecoins](use-cases/private-stablecoins.md)
- feat(domain): [custody](domains/custody.md)
- feat(domain): [data-oracles](domains/data-oracles.md)
- feat(domain): [funds-assets](domains/funds-assets.md)
- feat(domain): [identity-compliance](domains/identity-compliance.md)
- feat(domain): [payments](domains/payments.md)
- feat(domain): [trading](domains/trading.md)
- feat(jurisdiction): [DE eWpG](jurisdictions/de-eWpG.md)
- feat(jurisdiction): [EU MiCA](jurisdictions/eu-MiCA.md)
- feat(jurisdiction): [Banking Secrecy](jurisdictions/int-banking-secrecy.md)
- feat(jurisdiction): [US SEC](jurisdictions/us-SEC.md)
- feat(vendor): [Aztec](vendors/aztec.md)
- feat(vendor): [Chainlink ACE](vendors/chainlink-ace.md)
- feat(vendor): [Curvy](vendors/curvy.md)
- feat(vendor): [Fireblocks](vendors/fireblocks.md)
- feat(vendor): [Miden](vendors/miden.md)
- feat(vendor): [PrivacyPools](vendors/privacypools.md)
- feat(vendor): [Railgun](vendors/railgun.md)
- feat(vendor): [Renegade](vendors/renegade.md)
- docs: [GLOSSARY.md](GLOSSARY.md) with standardized terminology
- docs: CC0 public domain license

[Unreleased]: https://github.com/ethsystems/map/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/ethsystems/map/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/ethsystems/map/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ethsystems/map/releases/tag/v0.1.0
