<p align="center"><img src="banner.png" alt="Two signatures, from block one" width="100%"></p>

# Two signatures, from block one

*How Nostra signs payments for the quantum era. A design note from the Nostra team, 4 December 2026, before the networks opened. The numbers left open then are decided now: [nostra.sh/coin](https://nostra.sh/coin) and the [protocol](https://github.com/NostraPQ/nostra-chain/blob/main/docs/protocol.md).*

Nostra is a proof-of-work layer 1 for the quantum era. This note explains the choice at its heart: every payment carries two post-quantum signatures, built on different maths, and both must be valid.

## The problem

A blockchain asks two things of cryptography:

- **Hashes** link the blocks together and set the mining puzzle.
- **Signatures** prove that the owner of the coins approved a payment.

Quantum computers threaten these two in very different ways.

**Signatures are the weak point.** Most blockchains sign with elliptic curves, such as ECDSA or Ed25519. Shor's algorithm [1] solves factoring and discrete logarithms in polynomial time on a large enough quantum computer. That's the maths behind RSA and elliptic curves. Anyone who sees a public key could then work out the secret key behind it, and sign in the owner's name. On a public blockchain, public keys don't stay hidden: they appear on chain when coins are spent.

**Hashes hold up much better.** The best known general quantum attack on a hash is Grover's search [2], which needs about the square root of the classical number of steps. That weakens a hash, but it doesn't break it the way Shor's algorithm breaks elliptic curves.

So the urgent part is the signatures.

In August 2024 NIST published three finished post-quantum standards [3]. Two of them are for signatures: ML-DSA (FIPS 204) [4] and SLH-DSA (FIPS 205) [5]. In October 2026 NIST published the final version of its report on moving from quantum-vulnerable algorithms to these standards, NIST IR 8547 [6].

## Why it's hard to add later

A chain that starts with elliptic curves can add new kinds of signature later. But that takes a change to its rules that every node must accept. And the coins already sitting behind old keys don't move by themselves: every owner has to send them to a new address in time. Coins whose owners have lost their keys, or never come back, stay behind the old keys.

Nostra has no such past. Its signatures have been post-quantum since block one, so there's nothing to move.

## Two signatures, two kinds of maths

Every payment on Nostra carries two signatures:

| | ML-DSA-65 | SLH-DSA-SHA2-128s |
|---|---|---|
| Standard | FIPS 204 [4] | FIPS 205 [5] |
| Built on | Lattices: hard problems in grids of points with hundreds of dimensions (Module-LWE and Module-SIS) | Nothing but a hash function |
| Public key | 1,952 bytes | 32 bytes |
| Signature | 3,309 bytes | 7,856 bytes |

A payment counts when both signatures are valid, and never with just one. Each signature also includes the network's name, so a payment made on the testnet can't be replayed on the main network.

**Why both?** Because they would fail in different ways.

- **ML-DSA** is compact and quick to check. It rests on lattice problems. These have been studied for decades and no fast quantum attack on them is known, but they're newer ground than hashes.
- **SLH-DSA** rests on nothing but the strength of its hash function, one of the best understood tools in cryptography. Its signatures are larger and slower to make.

To forge a Nostra payment, an attacker would have to break both: a weakness in lattices and a weakness in the hash, or two separate bugs in two separate pieces of code. One breakthrough isn't enough.

## The cost

Two post-quantum signatures are big. With both public keys, they add up to 13,149 bytes per payment. An Ed25519 signature is 64 bytes, with a 32-byte public key [7].

So a block holds fewer payments, and every node stores and sends more data. We think that's the right trade for a chain that's meant to last.

## Why proof of work

- **Making blocks takes nothing but hashes.** In proof of work, miners compete on a hash puzzle, the part of cryptography that holds up best against quantum computers. Signatures guard the coins. In proof of stake, the votes that choose each block are signatures too, so a break in signatures would reach the rules that make blocks as well.
- **Anyone can mine.** No one needs permission, and no one needs coins already to take part.

## Limits we say out loud

- Nobody outside the team has checked the design or the code yet.
- A new proof-of-work chain with few miners is easier to attack. Someone could rent enough computing power to rewrite recent blocks.
- A serious break of the hash functions it uses would hurt Nostra, as it would most blockchains.

## Follow along

- Website: [nostra.sh](https://nostra.sh)
- X: [@NostraPQ](https://x.com/NostraPQ)
- Contact: help@nostra.sh

## Sources

1. P. W. Shor, "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer", 1995. https://arxiv.org/abs/quant-ph/9508027
2. L. K. Grover, "A fast quantum mechanical algorithm for database search", 1996. https://arxiv.org/abs/quant-ph/9605043
3. NIST, "NIST Releases First 3 Finalized Post-Quantum Encryption Standards", 13 August 2024. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards
4. NIST, FIPS 204, "Module-Lattice-Based Digital Signature Standard", August 2024. https://csrc.nist.gov/pubs/fips/204/final
5. NIST, FIPS 205, "Stateless Hash-Based Digital Signature Standard", August 2024. https://csrc.nist.gov/pubs/fips/205/final
6. NIST, IR 8547, "Transition to Post-Quantum Cryptography Standards", final version, 2026. https://csrc.nist.gov/pubs/ir/8547/final
7. IETF, RFC 8032, "Edwards-Curve Digital Signature Algorithm (EdDSA)", 2017. https://www.rfc-editor.org/rfc/rfc8032

---

Released under the MIT licence. See [LICENSE](LICENSE).
