---
title: "Approach: Private Registry"
status: draft
last_reviewed: 2026-12-07

use_case: private-registry
related_use_cases: [private-identity]

primary_patterns: [pattern-verifiable-attestation, pattern-regulatory-disclosure-keys-proofs]
supporting_patterns: [pattern-crypto-registry-bridge-ewpg-eas, pattern-private-information-retrieval, pattern-private-mtp-auth]
---

# Approach: Private Registry

## Problem framing

### Scenario

A securities registry operator keeps holder positions for an issuer whose shareholder list is commercially sensitive. A regulator must be able to confirm the position of any holder on demand. A bank must verify that a license is valid before it onboards a counterparty. A customs authority abroad must check the registration of an entity, and neither side bulk-exports registry data. The operator needs efficient updates and revocations, decades of retention, and a change trail that auditors can check without seeing what changed. The existence, schema and aggregates of the registry are public. Entry contents, relationships and query patterns are not.

### Requirements

- Prove specific entries (positions, licenses, entity status) to authorized parties only
- Keep the full registry state and entry relationships hidden
- Support efficient updates and revocations without rebuilding proof structures
- Answer cross-border queries without bulk data export out of jurisdiction
- Give regulators and auditors scoped, on-demand access to entries and change history
- Keep an append-only, tamper-evident change trail across long retention

### Constraints

- Registries of record carry legal completeness and accuracy obligations
- Latency varies by use case: settlement wants near-real-time, business registries can wait minutes
- Jurisdictions use different identifiers, schemas and legal frameworks
- Revocations must reach relying parties without always revealing which entry was revoked
- Registered entities must be able to rely on the operator's liveness and correct state transitions
- Legal forms constrain designs. eWpG section 16(1) requires a forgery-proof recording system, and section 4(11) defines it as a decentralized one. A single operator that keeps a tree and anchors its root does not obviously qualify ([de-eWpG](../jurisdictions/de-eWpG.md))

## Approaches

The first two sub-approaches cover the domestic registry, and the comparison matrix covers only these two. A registry can also combine them, as in the hybrid. The cross-border attestation bridge is a layer over either of them, so it is outside the matrix.

### Sparse Merkle registry with selective proofs

```yaml
maturity: documented
context: both
crops: { cr: low, o: yes, p: partial, s: medium }
uses_patterns: [pattern-verifiable-attestation, pattern-regulatory-disclosure-keys-proofs, pattern-private-mtp-auth]
```

**Summary:** Registry entries are leaves in a sparse Merkle tree with a root anchored on-chain. Verifiers get Merkle proofs for specific lookups and do not see the rest of the tree.

**How it works:** The operator keeps the sparse Merkle tree and anchors its root on-chain each epoch. A verifier gets a Merkle proof of one leaf's inclusion and status, or a non-existence proof for a key. Updates and revocations touch only the affected paths, so they stay cheap in very large registries. Leaves are salted commitments, and a zero-knowledge proof can hide the path, as in [Private Client Authentication](../patterns/pattern-private-mtp-auth.md).

**Trust assumptions:**
- The operator keeps the tree honestly against the anchored root
- The anchoring cadence limits how stale a proof can be
- Verifiers trust the settlement guarantees of the anchoring chain
- Leaves are salted commitments. Without salt, an attacker can brute-force a low-entropy leaf from its hash

**Threat model:**
- An operator anchors a root that contains an unauthorized change, or shows different roots to different verifiers. Validity proofs over state transitions and a single canonical anchor mitigate this
- Repeated related queries leak structure through proof granularity
- A plain Merkle path shows which subtrees near the key are occupied, because empty subtrees hash to known defaults
- Operator liveness: an operator that stops freezes verifiability

**Works best when:**
- Verifiers need individual lookups, not bulk access
- The registry is large and update efficiency matters

**Avoid when:**
- Verifiers need to enumerate or join across entries
- The operator itself is the trust concern

CROPS rationale: CR low, because the operator gates who can query and no independent path bypasses that approval. Proofs answer only what a verifier asks, but admission is institutional. O yes: sparse Merkle constructions and anchoring are standard, open technology. P partial: individual entries stay hidden, but query patterns and aggregate structure stay observable. S medium: the cryptography is sound, and operator liveness and honest maintenance are the residual trust.

### Encrypted registry state with scoped viewing keys

```yaml
maturity: documented
context: both
crops: { cr: low, o: partial, p: partial, s: medium }
uses_patterns: [pattern-regulatory-disclosure-keys-proofs]
```

**Summary:** The registry stores its state encrypted. Role-scoped viewing keys let the operator, regulators and entry owners decrypt only their own slice.

**How it works:** The operator writes every entry encrypted, and the on-chain record carries commitments and version information, not plaintext. The operator issues [viewing keys](../patterns/pattern-regulatory-disclosure-keys-proofs.md) per role and scope: owners read their own entry, regulators read their jurisdiction or investigation, and the operator reads what it operates. Auditors get derived keys scoped to a time window. The window limits which data a key decrypts, not how long the holder can read it, and revocation cannot recall data already in scope. Change history stays encrypted, but auditors can verify the structure of the trail.

**Trust assumptions:**
- Key management is sound: a leaked regulator key exposes its whole scope
- The encryption layer and its implementations are open and audited
- The operator writes state transitions honestly, whether or not it can read them

**Threat model:**
- Key compromise reveals an entire scope, not just one entry
- Traffic analysis on update frequency correlates registry activity with external events
- Scope creep: keys issued for one investigation are used for another
- Viewing keys from elliptic-curve key exchange are exposed to harvest-now-decrypt-later: a quantum computer or a classical attack on 256-bit curves decrypts the archived history ([Post-Quantum Threats](../domains/post-quantum.md)). Use a hybrid post-quantum KEM before ciphertexts are published

**Works best when:**
- Entries are sensitive at the data layer, not just the query layer
- Regulators accept scoped keys instead of standing access

**Avoid when:**
- Key ceremony and recovery overhead outweigh the sensitivity of the registry
- Jurisdictions require plaintext mirroring of the registry of record

CROPS rationale: CR low, because the operator issues the keys, and no independent path exists. O partial: the cryptography is open, but key schemes are specific to each registry deployment. P partial: only ciphertext and commitments are public at the data layer. But the operator can read what it operates, and regulator keys narrow this visibility without removing it. S medium: concentrated key management is the dominant risk.

### Cross-border attestation bridge (layer)

```yaml
maturity: concept
context: i2i
crops: { cr: none, o: partial, p: partial, s: medium }
uses_patterns: [pattern-crypto-registry-bridge-ewpg-eas, pattern-verifiable-attestation, pattern-private-information-retrieval]
```

**Summary:** Signed attestations answer foreign registry queries, not raw data exchange, so registry data stays in its jurisdiction. The answering operator learns which entity is checked unless the lookup uses private information retrieval. On-chain attestations show query timing and volume to anyone.

**How it works:** Each registry operator runs an endpoint that answers defined queries, such as "is this license valid" or "is this entity registered". The answer is a signed, schema-defined [attestation](../patterns/pattern-verifiable-attestation.md). A querying institution in another jurisdiction verifies the attestation against the operator's public key and the anchoring chain, and never receives bulk data. Attestations anchored one at a time show the timing and volume of checks. Batched roots, or off-chain attestations with batched on-chain proofs, reduce that leak, and a [PIR](../patterns/pattern-private-information-retrieval.md) lookup hides which entity was checked. The two parties keep the query audit trail and disclose it to authorities through scoped disclosure when mutual legal assistance requires it.

**Trust assumptions:**
- Each operator attests honestly about its own registry
- The parties agree attestation schemas bilaterally or through a standards body
- Attestation validity windows limit staleness

**Threat model:**
- An operator attests about stale or altered state
- Query-volume analysis shows which entities are under review
- Schemas diverge, so attestations from different jurisdictions do not compare

**Works best when:**
- Bilateral or multilateral verification is recurring and well-defined
- Data sovereignty rules forbid bulk export

**Avoid when:**
- The query needs rich data, not a yes/no or attribute answer

CROPS rationale: CR none, because admission is bilateral and either operator can stop answering. The [bridge pattern](../patterns/pattern-crypto-registry-bridge-ewpg-eas.md) also scores CR none. O partial: the bridge pattern and attestation layers are open, but the middleware is often proprietary. The pattern covers one German registrar that mirrors record hashes, with no cross-border query flow. P partial: answers are scoped to the question, but the counterpart sees that queries exist, and their volume, unless the lookup uses PIR. S medium: attestation honesty and schema governance carry the trust.

## Comparison

| Axis | Sparse Merkle registry with selective proofs | Encrypted state with scoped viewing keys |
|---|---|---|
| **Maturity** | documented | documented |
| **Context** | both | both |
| **CROPS** | CR low · O yes · P partial · S medium | CR low · O partial · P partial · S medium |
| **Trust model** | honest operator, anchored root | key management per role |
| **Privacy scope** | entries hidden; query patterns visible | data encrypted; keys gated |
| **Performance** | cheap per-lookup proofs, cheap updates | encryption on the write and read paths |
| **Operator req.** | Yes (tree maintenance) | Yes (key issuance) |
| **Cost class** | low | medium |
| **Regulatory fit** | depends on jurisdiction; see [eWpG](../jurisdictions/de-eWpG.md) | strong where regulators accept scoped keys: regulator access without bulk mirroring |
| **Failure modes** | operator liveness; stale proofs | key compromise; scope creep |

## Persona perspectives

### Business perspective

A registry operator's product is trust in its records, and the two domestic models differ in what that trust costs to run. The sparse Merkle design changes the least and keeps the operator's role ordinary: keep the tree, anchor roots, answer proofs. Encrypted state is worth its key-management overhead only when entry contents are the sensitive asset, as with securities holders or personal licenses. The attestation bridge opens cross-border business. It answers foreign queries without breaking the sovereignty rules that otherwise block them, and it works over either domestic model. Most operators will start domestic and add the bridge when cross-border demand arrives.

### Technical perspective

The sparse Merkle registry is well known. Non-existence proofs, cheap updates and anchored roots are standard, and the engineering risk is cadence and tooling, not cryptography. Encrypted state brings key management into the core of the registry, and revocation is subtle. Revoking a key stops future grants but cannot recall data already in scope, and revoking an entry without showing which one needs care. The attestation bridge is the lightest to build, but it needs the most governance to keep schemas aligned across jurisdictions. Decades of retention are easiest in the Merkle model, where old roots and proofs stay small. They are hardest in the encrypted model, where encrypted archives need durable key custody.

### Legal & risk perspective

Registries of record carry statutory completeness and accuracy duties. A privacy-preserving design must still meet the jurisdiction's rules about the authoritative form of the registry. An encrypted registry can need a defined reconciliation with the legal record. Revocation propagation has legal consequences for relying parties. The design should state the window between a revocation and the moment relying parties know about it. Cross-border attestations sit inside mutual legal assistance frameworks. Design the scoped disclosure path for the actual request procedures of the authorities. Give errors and court-ordered corrections a defined path in an append-only structure. This is not legal advice.

## Recommendation

### Default

For the baseline registry operator, the sparse Merkle registry with selective proofs is the default. It gives verifiable lookups and cheap updates with the smallest change from conventional registry engineering. Regulators get access through scoped disclosure on the same trail.

### Decision factors

- If entry contents are the sensitive asset, use encrypted state with scoped viewing keys.
- If cross-border queries are the binding constraint, add the attestation bridge over the domestic model.
- If the operator's own honesty is the main trust concern, neither domestic model removes it. Distribute the operator role instead.

### Hybrid

Run the domestic registry as a sparse Merkle tree for lookups. Encrypt the sensitive entries under scoped viewing keys. Give foreign verifiers access through the attestation bridge over the same anchored roots.

## Open questions

1. What data structure best supports privacy-preserving registries with efficient updates at national scale (sparse Merkle trees, indexed Merkle trees, append-only logs)?
2. How do privacy-preserving registries interact with existing registry legal frameworks, such as the eWpG crypto-registry requirements ([de-eWpG](../jurisdictions/de-eWpG.md))?
3. What is the minimum viable cross-border attestation protocol that meets both privacy and sovereignty requirements?
4. How should registry corrections (errors, court orders) work in an append-only privacy-preserving system?
5. What trust assumptions must registered entities make about operator liveness, censorship resistance, Data Availability and honest state transitions, and how can they be minimized or made verifiable?
