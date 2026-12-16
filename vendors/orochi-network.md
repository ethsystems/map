---
title: "Vendor: Orochi Network"
status: draft
maturity: PoC
---

# Orochi Network - Private eth_getBalance (private Ethereum balance lookups)

## What it is

Private eth_getBalance from Orochi Network lets a user look up an Ethereum mainnet balance without telling the server which address they asked about. It is a proof of concept built on RisePIR, a keyword private information retrieval (PIR) scheme that applies database updates in place. Orochi Network proposed it in a [research paper](https://eprint.iacr.org/2026/2082).

## Fits with patterns

- [Private Information Retrieval](../patterns/pattern-private-information-retrieval.md) - partial fit: the queried address stays hidden from a server that follows the protocol, but answers are not yet checked against an on-chain state root
- [Approach: Private Read](../approaches/approach-private-read.md) - implements the PIR part of "obfuscated aggregate reads", without a shared gateway or batching

## Not a substitute for

- **Network anonymity:** the server still sees the user's IP address and the time of each query. Hiding these needs a separate layer, such as [network-level anonymity](../patterns/pattern-network-anonymity.md).
- **A full private RPC:** it answers native ETH balances. Other calls, such as token balances or sending transactions, are refused by default.
- **Running a node:** an institution that runs its own node already keeps these reads private.

## Architecture

- **Server:** stores a key-value database that maps each account to its ETH balance. It follows finalized blocks, updates only the balances that changed, and publishes those changes as a small update for clients.
- **Client:** runs on the user's machine and works like a normal JSON-RPC endpoint.
  - **First run:** the client downloads the hint, a public file computed from the database, and uses it to decrypt answers. The hint is the same for every user, so its content says nothing about them.
  - **Balance lookup:** the client encrypts the address into a query. The server computes on its whole database and returns an encrypted answer, which the client decrypts on the user's machine.
  - **New blocks:** the client keeps the same hint. It downloads the server's small updates and applies them to get the current balance.

## Privacy domains

- **Server operator:** does not learn the queried address, as long as it follows the protocol. It can link queries from the same client, for example by IP address or by the block the client last synced to.
- **Network observers:** see that a user contacted the server and when, but not the queried address.
- **User's device:** keeps the address, the secret key and the decrypted balance.

## Enterprise demand and use cases

This is a research project with no commercial deployment yet. It can help:

- **Trading firms and asset managers** that do not want their RPC provider to learn which balances they check
- **Wallets** that want to load ETH balances without revealing their users' addresses
- **RPC providers** that want to offer private balance lookups

Related use case: [Private Read](../use-cases/private-read.md). Related RFP: [Private Reads / RPC Privacy](../rfps/rfp-private-reads.md)

## Technical details

- **Cryptography:** keyword PIR, which finds a record by its key (here, an address). Its privacy rests on the Learning With Errors (LWE) problem, which is believed to resist quantum computers. The [paper](https://eprint.iacr.org/2026/2082) (Section 6.3) sets the parameters for 128-bit classical security, using the lattice estimator with the ADPS16 cost model. See also [Post-Quantum Threats](../domains/post-quantum.md).
- **Method:** `eth_getBalance` on Ethereum mainnet, at a finalized block (about 13 to 19 minutes behind the chain head)
- **Code:** Rust, Apache-2.0
- **Measured performance**, reported by Orochi Network from a 2026-09-03 run, with 204.7 million accounts on a 16-vCPU cloud server ([full results](https://github.com/orochi-network/private-eth-getbalance/blob/main/docs/deployment-numbers.md)):
  - One private query: about 0.7 seconds from a nearby cloud machine, of which about 0.6 seconds is server computation. A separate test from a home laptop in Vietnam took about 2.2 seconds.
  - Traffic: about 435 KB each way per query, plus about 11 KB for each block since the last query
  - One block update: about 6 ms, compared with about 29 seconds to repeat the setup
  - Memory: about 27 GB on the server and 1.1 GB on the client
  - Accuracy: 300 of 300 test queries, mostly for recently active accounts, matched an independent provider. A separate check of the imported snapshot found 2 of 200 balances wrong; after a later import, 0 of 210.

## Strengths

- **Cryptographic privacy:** encryption hides the address from a server that follows the protocol, even if it keeps logs. The scheme needs one server, so there is no non-collusion assumption.
- **Query latency:** one private query over 204.7 million accounts takes about 0.7 seconds from a nearby cloud machine, with no other queries in flight
- **Incremental block updates:** the server applies a block in milliseconds, instead of repeating the setup
- **No special hardware:** the server runs on CPUs, without a GPU or trusted hardware
- **Open source:** anyone can read the code and run their own server

## Risks and open questions

- **Balances are not proven:** the client cannot detect a wrong balance, whether it comes from a dishonest server or from an error in the server's data sources. Verifiable answers are future work.
- **Privacy assumes the server follows the protocol:** a server can send bad answers on purpose and watch for a second query. A user, wallet or script that retries after an error can then leak something about the queried address.
- **Single operator:** whoever runs the server can refuse or delay service. The exit is to run your own.
- **Timing:** a query made seconds after a transaction can hint at the address, even though the query is encrypted.
- **Large download:** the hint is 554 MB. A client needs a fresh copy if it makes no query for about two hours, and after a day or more of continuous use.
- **Browser client:** the user also has to trust the site that serves the page.
- **Cost at scale:** one query keeps the 16-vCPU server busy for about 0.6 seconds. Performance with many users has not been measured.
- **No external audit:** neither the service nor the IKPIR library has had an external audit. An [internal security review](https://github.com/orochi-network/private-eth-getbalance/issues/83) is public.

## Links

- [Project website](https://risepir.org)
- [Private eth_getBalance source code](https://github.com/orochi-network/private-eth-getbalance)
- [Threat model](https://github.com/orochi-network/private-eth-getbalance/blob/main/docs/threat-model.md)
- [RisePIR source code (IKPIR)](https://github.com/orochi-network/IKPIR)
- [RisePIR paper, CANS 2026 (full version)](https://eprint.iacr.org/2026/2082)
