---
title: "Approach: Private Oracles"
status: draft
last_reviewed: 2026-12-07

use_case: private-oracles
related_use_cases: [private-read, private-derivatives]

primary_patterns: [pattern-private-information-retrieval, pattern-tee-based-privacy, pattern-verifiable-attestation]
supporting_patterns: [pattern-network-anonymity, pattern-mixnet-anonymity, pattern-regulatory-disclosure-keys-proofs]
---

# Approach: Private Oracles

## Problem framing

### Scenario

An institutional trading desk queries price feeds many times a day. The oracle operator sees which institution requested which prices, and when. These query patterns show trading intent before execution. A bank that is also a data provider needs assurance that consumers use its feed contributions only as licensed. Consuming institutions need proof that the data is fresh and comes from authorized sources, without exposing their own request patterns. Regulators need a selective audit path into both sides: query provenance for market surveillance, and data provenance for accuracy. The whole stack must be private: no layer can leak what the cryptographic layer hides.

### Requirements

- Hide query source, targets, timing and frequency from the oracle operator
- Preserve data integrity, freshness and availability while hiding requests
- Keep provider contributions and license terms confidential between parties
- Anchor data provenance and consent so consumption is provably authorized
- Give regulators a selective path into query and data provenance
- Keep serving latency compatible with trading and settlement use

### Constraints

- Trading-grade latency rules out heavyweight proving on the hot path
- Data protection frameworks apply to provider-side pipelines
- Consent must be granular, revocable and auditable
- Many consumers share the oracle infrastructure

## Approaches

### Private information retrieval

```yaml
maturity: concept
context: both
crops: { cr: low, o: yes, p: full, s: high }
uses_patterns: [pattern-private-information-retrieval]
```

**Summary:** The consumer fetches a record from the oracle's dataset, and the server does not learn which record it fetched.

**How it works:** The oracle publishes an indexed dataset, such as price history or reference data. The consumer sends an encrypted [PIR](../patterns/pattern-private-information-retrieval.md) query, and the server returns a response that only the consumer can decrypt to the requested record. In single-server PIR, the server must touch every bit of the database to answer one query. Consumers also download a preprocessing hint, which is 121 MB for a 1 GB database in [SimplePIR](https://www.usenix.org/system/files/usenixsecurity23-henzinger.pdf). Each dataset update makes the server repeat part of the preprocessing, so for price data the update cost is the binding cost. A signed snapshot or a state-root anchor gives the consumer a separate check of freshness and correctness.

**Trust assumptions:**
- The PIR implementation and its parameters are public and audited
- The snapshot signer or state-root anchor is honest and current. PIR itself does not prove integrity
- Single-server PIR rests on computational assumptions. Multi-server variants need operators that do not collude

**Threat model:**
- Query timing and rate leak trading intent. Implementations that are not oblivious can also leak the index
- A consumer that does not check the anchor can receive stale or altered data
- Server operators that collude break multi-server privacy

**Works best when:**
- The dataset is indexable, and the sensitive part is who reads what
- The dataset changes slowly, because each update repeats part of the server preprocessing

**Avoid when:**
- The oracle serves real-time tick data under strict latency at very high rates

CROPS rationale: CR low, because the operator holds the only copy of the dataset and can deny any read. The pattern scores this single-operator case CR low. O yes: the implementations are open. P full: PIR hides which record is read by construction. S high: modern schemes reduce to LWE or RLWE. Side channels in implementations that are not oblivious stay open.

### TEE-served encrypted queries

```yaml
maturity: documented
context: both
crops: { cr: low, o: partial, p: partial, s: medium }
uses_patterns: [pattern-tee-based-privacy, pattern-network-anonymity]
```

**Summary:** Queries arrive encrypted to a key inside a Trusted Execution Environment, and the operator cannot read query content. The operator still sees when queries arrive. It also sees which consumer sends them, unless the consumer connects anonymously and does not authenticate.

**How it works:** The oracle runs its serving logic inside a [TEE](../patterns/pattern-tee-based-privacy.md). Before it sends a query, the consumer uses remote attestation to verify the exact enclave code. The consumer then encrypts the query to the attested key, and the enclave decrypts it, looks up the data and returns it. The enclave logs only aggregate counters. To hide who queries, the consumer connects through a [network-anonymity](../patterns/pattern-network-anonymity.md) layer. This layer hides the consumer's network address, but not an identity that the consumer uses to authenticate or pay.

**Trust assumptions:**
- TEE hardware and its attestation infrastructure behave as specified
- The enclave code is open and matches the measured attestation
- The specific hardware generation resists side channels

**Threat model:**
- Side-channel attacks on the enclave recover query content
- The operator withholds or delays service selectively, because it controls availability
- Attestation forgery, or rollback to older enclave code

**Works best when:**
- Latency matters: lookup is fast, with no proving on the hot path
- The operator is a separate party whose visibility is the threat

**Avoid when:**
- The threat actors include the hardware supply chain
- Policy requires cryptographic privacy rather than hardware-rooted privacy

CROPS rationale: CR low, because the operator can withhold or delay service selectively. Under the rubric, this is exclusion through institutional control. O partial: the enclave code can be open, but the hardware vendor controls the TEE stack. P partial: query content is hidden from the operator if the hardware holds. The operator still sees query timing and volume, and sees who connects unless the consumer uses the network-anonymity layer and does not authenticate. S medium: hardware trust and side channels are the weak links.

### Batched delivery with anchored provenance

```yaml
maturity: documented
context: i2i
crops: { cr: low, o: yes, p: partial, s: medium }
uses_patterns: [pattern-verifiable-attestation, pattern-mixnet-anonymity]
```

**Summary:** Feeds publish in fixed rounds with provider provenance attested on-chain. A consumer's individual queries hide inside a round, but round cadence, volume and the set of contributing providers stay visible.

**How it works:** The oracle publishes feeds in fixed rounds. Consumers get the round bundle, or a subset of it, through a [mixnet](../patterns/pattern-mixnet-anonymity.md). A network observer then sees only that an institution consumed a round, not which series it priced off. Each round carries [attestations](../patterns/pattern-verifiable-attestation.md) of the contributing providers, the methodology version and freshness. Consent receipts anchor provider-consumer data-use agreements on-chain, and auditors and regulators get [scoped disclosure](../patterns/pattern-regulatory-disclosure-keys-proofs.md) into the provenance trail.

**Trust assumptions:**
- Each batch is large enough that inference about one institution fails
- Attestation signers are honest about provenance and methodology
- Consent receipts match the agreements that they record

**Threat model:**
- In small batches, an observer correlates timing with consumption
- An observer attributes a provider's contribution from the aggregated outputs
- Consent receipts drift from the negotiated terms

**Works best when:**
- Many institutions consume the same reference data on similar cadences
- Provider licensing and consent management is the live problem

**Avoid when:**
- A consumer needs bespoke data at request time, outside the rounds

CROPS rationale: CR low, because the operator runs the rounds and can exclude a consumer. O yes: open components can implement the scheme. P partial: individual queries hide inside a round, but cadence and volume leak. S medium: attestation and consent integrity depend on the signers and the anchor infrastructure.

## Comparison

| Axis | Private information retrieval | TEE-served encrypted queries | Batched delivery with anchored provenance |
|---|---|---|---|
| **Maturity** | concept | documented | documented |
| **Context** | both | both | i2i |
| **CROPS** | CR low · O yes · P full · S high | CR low · O partial · P partial · S medium | CR low · O yes · P partial · S medium |
| **Trust model** | computational (PIR) or non-colluding servers; separate integrity anchor | hardware attestation and enclave code | signers and batch size |
| **Privacy scope** | record index hidden from server | query content hidden from operator; availability stays with the operator | consumption hidden within rounds; provenance selective |
| **Performance** | server touches every bit per query; hint of 121 MB for a 1 GB database (SimplePIR); update cost binds | fast lookups, no hot-path proving | round cadence latency |
| **Operator req.** | Yes (dataset hosting) | Yes (TEE infrastructure) | Yes (round operation) |
| **Cost class** | medium | medium | low |
| **Regulatory fit** | strong on query privacy; integrity from a separate anchor | strong; audit path is operator-side | strong: provenance and consent are first-class |
| **Failure modes** | side channels; stale data if the anchor is not checked | side channels; selective denial | small-batch correlation; consent drift |

## Persona perspectives

### Business perspective

A trading firm's first concern is that no party between it and the data learns its interest. Private information retrieval and TEE serving both address this, and the choice is operational. PIR moves cost into server compute and dataset updates. TEE serving moves cost into enclave hardware and a hardware-vendor trust anchor. A bank that is both provider and consumer needs the batched model's provenance and consent layer in all cases. Its licensing terms are the asset. Anchored consent receipts make a legal arrangement auditable. Regulators care most about the selective paths, which only the batched model gives natively. A practical desk pairs TEE serving or PIR on the hot path with the attestation layer of the batched model for provenance.

### Technical perspective

Private information retrieval moves complexity into infrastructure: dataset packaging, update streams, server cost per query, and parameter choices that need an audit. TEE serving is the shortest path to deployment. But it ties the deployment to a hardware vendor and its side-channel record, and the operator keeps control of availability. Batched delivery is simple to build and cheap to run. Its privacy depends on batch size, which is a product decision as much as an engineering one. Rounds and attestations do not depend on how a single query is hidden, so they compose with the other two. Teams should first decide what the operator can know, because that choice selects the sub-approach.

### Legal & risk perspective

Query patterns are commercially sensitive, but market-surveillance regimes can demand access to them. The design should give regulators a path scoped to investigations, not a standing feed. On the provider side, data protection frameworks apply to the oracle pipeline when personal or licensed data flows through it. Anchored consent receipts help only if their terms are precise and the system honors revocation in-band. Attestation-based provenance raises an evidentiary question, as other on-chain records do: will an auditor accept a cryptographic attestation of methodology in place of source documents? This is not legal advice.

## Recommendation

### Default

For an institutional consumer that buys reference data with latency requirements, TEE-served encrypted queries are the default. They hide query content from the operator without proving on the hot path, at the cost of a hardware-vendor trust anchor.

### Decision factors

- If the operator must not learn which record is read, even under a hardware compromise, use private information retrieval instead.
- If licensing and consent management is the binding constraint, add the batched delivery layer with anchored provenance.
- If regulators require query-level audit, keep it behind scoped disclosure rather than standing access.

### Hybrid

Serve the hot path through a TEE or PIR. Publish reference data in attested rounds with consent receipts for the provider side. Give regulators access through scoped disclosure keys over the same trail.

## Open questions

1. What PIR server economics are acceptable for trading-grade feeds, and do batched multi-server deployments work in practice?
2. How do market-surveillance regimes treat an oracle's query audit trail, and what disclosure granularity will they accept?
3. Can consent receipts be standard enough that providers and consumers anchor the same agreement in the same way?
4. How can contributions from multiple providers aggregate without a single trusted party, while provider attribution and revenue sharing stay private? No sub-approach in this card meets this.
