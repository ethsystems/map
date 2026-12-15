---
title: "Approach: Private Read"
status: draft
last_reviewed: 2026-12-07

use_case: private-read
related_use_cases: [private-oracles]

primary_patterns: [pattern-tee-based-privacy, pattern-private-information-retrieval, pattern-network-anonymity]
supporting_patterns: [pattern-tee-network-anonymity, pattern-private-transaction-broadcasting]

open_source_implementations:
  - url: https://github.com/ethereum/anon-rpc
    description: "anon-rpc: draft standard for routing wallet RPC calls through a sandboxed, hash-pinned anonymizing-network client (Tor, Nym, Nox)"
    language: TypeScript
  - url: https://github.com/orochi-network/private-eth-getbalance
    description: "Private eth_getBalance: proof of concept for private ETH balance lookups over Ethereum mainnet state, using keyword PIR"
    language: Rust
---

# Approach: Private Read

## Problem framing

### Scenario

An asset manager monitors twenty addresses and queries transaction history before execution. Its RPC provider sees every JSON-RPC call that it makes. Read patterns leak portfolio composition, counterparty relationships and imminent trading intent. MEV searchers monetize this, and competitors collect it. The institution does not want to run its own infrastructure everywhere. The read path must stay private against both the RPC provider and network observers. Regulators get access as scoped disclosure, not standing visibility.

### Requirements

- Hide query source, targets and timing from the RPC provider and node operators
- Prevent pre-transaction read patterns from enabling MEV extraction
- Keep latency compatible with trading and monitoring applications
- Work for institutions that do not run their own infrastructure
- Give regulators scoped access to query audit trails for compliance
- Keep read-path privacy consistent with private transaction paths

### Constraints

- Institutions rarely control the full network path to a node
- The public mempool and block explorers leak state inferences, whatever the RPC privacy
- Trading-grade latency rules out heavyweight cryptography on the hot path
- MEV protection interacts with read privacy but does not replace it
- Cost scales with node operation, and most institutions will not pay it

## Approaches

### Institution-run nodes

```yaml
maturity: production
context: both
crops: { cr: high, o: yes, p: partial, s: medium }
uses_patterns: [pattern-network-anonymity, pattern-private-transaction-broadcasting]
```

**Summary:** The institution runs its own full or archive node and queries local state, so no third party sees its reads.

**How it works:** The institution operates open-source execution and consensus clients on the public peer-to-peer network. State reads resolve against local data, so query content, targets and timing stay inside the institution. The execution APIs have no method that returns the transactions of an address, so transaction history also needs a self-hosted indexer. The remaining exposure is on the write path: transactions that the node broadcasts leave from the institution's IP. [Private transaction broadcasting](../patterns/pattern-private-transaction-broadcasting.md) and [network anonymity](../patterns/pattern-network-anonymity.md) address this.

**Trust assumptions:**
- Client software is open source and runs as published
- The institution's own operations team keeps the node healthy
- Local state is only as fresh as the node's sync

**Threat model:**
- Transactions broadcast from the node reveal its IP as their origin. Pair with private transaction broadcasting
- History queries to a third-party indexer or explorer leak those reads, even when the node is self-hosted
- A node that lags serves stale state without warning
- A single node is a single point of failure for the desk

**Works best when:**
- The institution already runs infrastructure and can keep nodes healthy
- Read volume is high enough to justify the operation

**Avoid when:**
- The institution has no infrastructure function and low read volume
- Freshness demands exceed what a single sync can give

CROPS rationale: CR high, because no external party takes part in the read and no party can permission it. O yes: open-source clients and public peer-to-peer protocols. P partial: reads stay local, but transactions broadcast from the node reveal its IP, and history queries to a third-party indexer leak. S medium: no third-party trust. Operational failure and broadcast origin are the residual risks.

### TEE-hosted private RPC

```yaml
maturity: documented
context: both
crops: { cr: low, o: partial, p: partial, s: medium }
uses_patterns: [pattern-tee-based-privacy, pattern-tee-network-anonymity]
```

**Summary:** Queries are encrypted to an attested enclave that a private-RPC provider operates. The provider cannot read query content, but it sees who queries, when and how much. To hide which state the enclave reads, it needs an oblivious state store (ORAM).

**How it works:** The provider runs its RPC serving layer inside a [Trusted Execution Environment](../patterns/pattern-tee-based-privacy.md). Before it sends a query, the institution uses remote attestation to verify the exact enclave code. The institution authenticates, encrypts queries to the attested key and receives responses. The provider sees who authenticates, when and how much, but not query content. The host controls every byte that crosses the enclave boundary, so state lookups are visible to it unless the state store is oblivious. The provider still fronts the public network, so its own node connections follow normal visibility rules. [TEE network anonymity](../patterns/pattern-tee-network-anonymity.md) hides the institution's network address, but not the identity that it authenticates with. A network-anonymity client such as [anon-rpc](https://github.com/ethereum/anon-rpc) does the same over Tor or a mixnet, with the same limit.

**Trust assumptions:**
- TEE hardware and attestation infrastructure behave as specified
- The enclave code is open and matches its measurement
- An oblivious state store (ORAM) hides which state the enclave reads
- The provider's billing and access systems are separate from the enclave

**Threat model:**
- Side channels against the enclave recover query content
- The provider denies or throttles service selectively
- Without ORAM, the host sees which state the enclave reads
- Traffic analysis at the provider's edge correlates request timing with institutions

**Works best when:**
- The institution cannot run its own nodes but needs query content hidden from the provider
- Latency must stay trading-grade, with no proving on the hot path

**Avoid when:**
- The threat model includes the hardware supply chain
- Policy requires cryptographic privacy rather than hardware-rooted privacy

CROPS rationale: CR low, because the provider can deny or throttle service selectively. Under the rubric, this is exclusion through institutional control. O partial: the enclave code can be open, but the hardware vendor controls the TEE stack. P partial: the provider authenticates and bills each caller, so it always sees who queries, when and how much. The enclave hides only content, and it needs ORAM to hide which state it reads. S medium: hardware trust and side channels are the weak links, as with any TEE deployment.

### Obfuscated aggregate reads

```yaml
maturity: concept
context: both
crops: { cr: low, o: partial, p: partial, s: medium }
uses_patterns: [pattern-private-information-retrieval, pattern-network-anonymity]
```

**Summary:** A shared gateway batches reads from many consumers and randomizes their timing, and PIR hides which record a consumer reads. The gateway still sees who sends each request, and when.

**How it works:** A gateway batches reads from many consumers and randomizes timing within windows. This hides individual reads from the systems behind the gateway, but not from the gateway. For record lookups, [PIR](../patterns/pattern-private-information-retrieval.md) also hides which record is read from the gateway. The gateway still sees that a query was issued and how often, and network metadata is outside the scope of PIR. So the gateway logs show who read and when, but for PIR reads they do not show which record.

**Trust assumptions:**
- Each batch is large enough that individual reads blend in
- The gateway software is open and implements the batching policy honestly
- PIR hides only the record index. Network-level metadata is outside its scope

**Threat model:**
- Small batches or sparse windows allow timing correlation
- The gateway colludes with an MEV searcher and shares coarse features
- Batching without proofs leaks through request size distributions

**Works best when:**
- Many institutions share similar read rhythms, and the gateway aggregates them
- A middle ground between self-hosting cost and vendor trust is necessary

**Avoid when:**
- The volume of a single consumer dominates the batch, so the batch re-identifies it
- Strict real-time latency rules out batching windows

CROPS rationale: CR low, because the gateway operator gates admission and can exclude a consumer. O partial: PIR libraries are open, but no gateway implementation exists. P partial: the gateway sees who reads and when, and PIR hides only which record. S medium: batch discipline and an honest gateway carry the privacy.

## Comparison

| Axis | Institution-run nodes | TEE-hosted private RPC | Obfuscated aggregate reads |
|---|---|---|---|
| **Maturity** | production | documented | concept |
| **Context** | both | both | both |
| **CROPS** | CR high · O yes · P partial · S medium | CR low · O partial · P partial · S medium | CR low · O partial · P partial · S medium |
| **Trust model** | no third party on the read path | hardware attestation and enclave code | batch discipline and honest gateway |
| **Privacy scope** | reads private; broadcasts reveal origin IP | query content hidden from provider; caller identity and timing visible | record hidden for PIR reads; gateway sees sender and timing |
| **Performance** | local reads, fastest | fast, no hot-path proving | batching windows add latency |
| **Operator req.** | Yes (the institution's own) | Yes (provider infrastructure) | Yes (gateway operation) |
| **Cost class** | medium to high | low to medium | high (server compute); not measured |
| **Regulatory fit** | institution holds its own logs | provider-side audit path | structural privacy complicates audit |
| **Failure modes** | stale state; single node failure | side channels; selective denial | timing correlation; batch re-identification |

## Persona perspectives

### Business perspective

The choice is mostly about who operates infrastructure. An institution with an infrastructure team gets the cheapest-per-read answer from its own nodes. It also keeps its logs inside its own perimeter, which regulators tend to prefer. An institution without that function buys privacy from a provider. The TEE-hosted RPC keeps query content from the provider, but the provider still sees who queries and when, and the trust moves to hardware. The obfuscated aggregate design suits a shared gateway, where many institutions buy read privacy together and no single one dominates the batch. MEV exposure is a revenue question, not only a security one: leaked pre-transaction reads are a direct cost.

### Technical perspective

Institution-run nodes are operationally ordinary, but they are strict about freshness and failover. The desk should plan for redundant nodes and lag monitoring. The TEE RPC needs the least engineering from the institution. Its hard questions are attestation verification in the client, ORAM for state access, and the side-channel record of the hardware generation. Obfuscated aggregate reads are the newest and the least proven. Batching policy, window size and PIR parameters all become part of the threat model, and no standard implementation exists. On every path, settle the read privacy design together with the private transaction path, because each leaks into the other.

### Legal & risk perspective

Regulators can want visibility into institutional queries. The three sub-approaches differ in who holds the logs: the institution, a provider, or a gateway that cannot link reads to records. A design that cannot attribute reads needs a documented, scoped disclosure route to stay usable under compliance regimes. Institutions should confirm that they meet their own recordkeeping obligations when audit trails exist only in aggregates. Hardware-rooted privacy raises procurement questions about supply-chain assurance that pure cryptography does not. This is not legal advice.

## Recommendation

### Default

For an institution that can run infrastructure, institution-run nodes are the default. Reads stay local and fast, and the institution controls its logs, at the cost of operations. Pair the nodes with private transaction broadcasting for the write path. For institutions that cannot run infrastructure, the TEE-hosted private RPC is the default.

### Decision factors

- If the provider must never see query content, pick the TEE-hosted RPC over ordinary private RPC services.
- If the institution cannot operate infrastructure and must minimize provider trust, wait for or build the obfuscated aggregate model.
- If compliance requires institution-held logs, self-hosting is the only sub-approach that guarantees it.

### Hybrid

Run own nodes for the hot trading path, and route low-frequency monitoring through a TEE-hosted RPC as overflow. Use network-anonymity measures on both paths, such as anon-rpc for calls to a third-party endpoint.

## Open questions

1. What disclosure granularity is correct when regulators ask for institutional read logs under a structurally private design?
2. How should read-path and transaction-path privacy compose end to end, so that neither leaks the other? See [Approach: Private Transaction Broadcasting](approach-private-broadcasting.md).
3. What batch sizes and window policies make aggregate read privacy hold against timing correlation in practice?
4. Can consumer tooling verify TEE attestation as routinely as it verifies TLS certificates today?
