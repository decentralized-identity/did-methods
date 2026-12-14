# DID method recommendation proposal: did:julia

This is a proposal for `did:julia` to be considered for DIF-recommended status by the DID Methods WG.

## Description

`did:julia` is a DID method rooted in singleton coins on the [Chia blockchain](https://www.chia.net/). A `did:julia` identifier is the base58 encoding of a Chia singleton launcher ID:

```
did:julia:ArD2JyqfkVVbT9Liegqu4jcfBEXtHnPofmF2rsBuq1TX
```

The DID is created through a *prelauncher* coin whose puzzle embeds the DID's original BLS12-381 public key, so the launcher ID (the identifier itself) is a hash commitment to that key. Every later state change is a recorded spend of the singleton, so the full key history verifies from genesis with no registry, PKI, or key directory. A signature made under a retired key still verifies against the DID that made it.

The method has three properties that set it apart:

1. **Self-certification from genesis.** The identifier commits to the genesis key, and the chain records every rotation after it.
2. **No issuer or provider on the verification path.** Resolving a DID, checking its keys, and verifying a credential it presents are all reads of public Chia state. Any public Chia node, the verifier's own node, or an offline snapshot can answer. Julia Social, the method's originator, is not contacted.
3. **Whole-identity authorization.** A DID spend is authorized under the identity's ownership model: single key, multi-key, multi-class multisig, or custody by another DID. All signatures in a spend bundle aggregate into one fixed-size BLS12-381 signature.

The method supports routine key rotation, time-locked assisted recovery through recovery-participant DIDs, pre-rotated-key recovery, custodied DIDs, delegated credential issuance through issuer key singletons, and Merkleized-bitfield revocation. Credential claims map to W3C Verifiable Credentials 2.0, and resolution produces a DID 1.1 DID Document.

**Why recommend it.** `did:julia` is a ledger-anchored method for long-lived identifiers. Key history is verifiable from the identifier alone, recovery is built in, and verification does not phone home. It serves people, organizations, software agents, and objects through one model. It is registered in the W3C DID method registry, runs in production on Chia mainnet, and has a public, Apache 2.0 specification and implementations in three languages.

## Existing materials

- **Specification:** [did:julia DID Method Specification v1.0](https://github.com/julia-social/did-julia/blob/v1.0.0/spec/did-julia.md). It covers syntax (ABNF), the on-chain data model, CRUD, DID Document construction, the VC 2.0 mapping, and security and privacy considerations.
- **W3C DID method registry:** registered via [w3c/did-extensions#748](https://github.com/w3c/did-extensions/pull/748).
- **On-chain implementation (Chialisp, Apache 2.0):** [julia-social/julia_did_chialisp](https://github.com/julia-social/julia_did_chialisp)
- **Python reference resolver (Apache 2.0):** [`src/did_julia/`](https://github.com/julia-social/did-julia/tree/main/src/did_julia). It resolves live mainnet DIDs and checks the recomputed state against the on-chain singleton puzzle hash.
- **TypeScript resolver for the DIF [`did-resolver`](https://github.com/decentralized-identity/did-resolver) interface (Apache 2.0):** [`ts/`](https://github.com/julia-social/did-julia/tree/main/ts). It reaches the same state without a CLVM engine and runs in edge runtimes. Its results are byte-equivalent to the Python resolver's against committed mainnet fixtures.
- **Version-specific resolution** (`versionId`, `versionTime`): implemented in both resolvers, in review at [julia-social/did-julia#3](https://github.com/julia-social/did-julia/pull/3).
- **Production drivers and mobile app:** Rust drivers and the [not.bot](https://not.bot) app (proprietary).
- **Test suites:** both resolvers run in CI on every push (Python 3.10 to 3.13, Node 20 and 22). A weekly job resolves canary DIDs against live mainnet.
- **JSON-LD context:** <https://not.bot/ns/did-julia/v1>
- **Background documentation:** <https://not.bot/technology/>
- **Introductory presentation:** Identifiers & Discovery WG, September 2026.

Not yet done: a Universal Resolver driver, a W3C DID test suite submission, and a DID Traits evaluation. All three are planned. Publishing DID Document contents through Chia DataLayer is specified but not implemented (spec §7.2, §12). Until it ships, resolvers produce the default DID Document from on-chain state.

## Meeting the selection criteria

How `did:julia` meets the [DID method selection criteria](../selection-criteria/):

| **Criteria** | **Details** |
| ------------ | ----------- |
| **Alignment with DID Core specification** | Targets [DID 1.1](https://www.w3.org/TR/did-1.1/). Defines ABNF syntax, all four CRUD operations, DID Document construction with `Multikey` verification methods, resolution metadata, and the `versionId`/`versionTime` parameters. Includes the Security and Privacy Considerations sections DID 1.1 requires. |
| **Security and privacy features** | Self-certifying identifiers. Authorization is bound to state: a rekey invalidates every pre-signed operation. Operation routing is hash-enforced. A protocol namespace guard stops spoofed identity signals. Nonces on presentations close BLS signature subtraction. Recovery is time-locked and can be cancelled. No personal data is on chain: claims are salted commitments, and revocation bitfields carry no holder identifiers. Off-chain presentations cannot be replayed on chain. See spec §10 and §11. |
| **Scalability and performance** | Each DID is its own singleton, so DIDs never contend with each other. State-changing spends confirm within one Chia transaction block (about 52 seconds). Operations that do not change state are fast-forward compatible and can run concurrently. Off-chain and offline presentations use no chain capacity. |
| **Ease of implementation and use** | Resolution is a standard Chia singleton traversal that any full node or public RPC supports. The TypeScript resolver needs only SHA-256, and the Python resolver depends only on `requests` and `chia_rs`. Both plug into existing resolver interfaces. |
| **Community adoption and support** | Production deployment in [not.bot](https://not.bot). Specification, on-chain code, and resolvers are public under Apache 2.0. Builds on the Chia ecosystem and its public node network. **TODO: adoption figures.** |
| **Compliance with relevant regulations and best practices** | No personal data is written on chain, by design and by normative MUST (spec §11), so ledger permanence never applies to personal data. Supports per-context unlinkable DIDs. Verification never contacts the issuer. |
| **Global government-approved crypto** | SHA-256 is FIPS-approved. BLS12-381 signatures are not yet FIPS-approved. BLS is the only signature scheme at the identity layer because non-interactive aggregation is central to the design (spec §10.8). |
| **Privacy-preserving crypto** | BLS aggregation lets one presentation compose claims from many issuers under one signature. Claim values are salted hash commitments, which defeats frequency analysis and cross-credential matching. Authentication and recovery configurations are published as Merkle commitments, not participant lists. |
| **Digitally signed cryptographic log of changes to the DID Document** | Yes. Every state change is an authorized, signed singleton spend recorded on chain, and every generation stays resolvable by `versionId` or `versionTime`. |
| **Multi-factor binding to DNS** | Not applicable. `did:julia` is not web-based and does not depend on DNS. |
| **Specification with multiple implementers** | Three implementations in three languages: Python reference resolver, TypeScript resolver, and Rust production drivers, plus the Chialisp on-chain code. All are from Julia Social so far. The spec is written to be self-contained so others can implement it. |
| **Scope/domain of the types of entities/subjects addressed/named by a particular method** | People, organizations, software agents, and physical objects, through one model. The first production use is passport-anchored personal identity. |
| **Estimate of the daily transaction volume of each scope/domain** | **TODO: daily volume figures.** |
| **DID Methods that do not serve the needs of a particular company or government** | The method has no usage restriction (spec §13). Anyone can create, resolve, and verify `did:julia` DIDs with any Chia node and any XCH source, without Julia Social taking part. |
| **Governance: Clear frameworks for updates, dispute resolution, and decision-making** | The specification is versioned and pinned to tags, and the registry entry cites a tagged version. Changes go through public pull requests on [julia-social/did-julia](https://github.com/julia-social/did-julia). Chain-level governance is Chia's. |
| **Usability: Simple implementation for developers** | One identifier format, one key type, and one state layout. Both resolvers come with worked examples and shared language-neutral test fixtures. |
| **Sustainability: Energy efficiency and eco-friendly infrastructure** | Chia uses proof of space and time rather than proof of work, so its energy use is a small fraction of proof-of-work chains. |
| **Economic Feasibility: DIDs costs of use must be reasonable** | Creating a DID and changing its state cost a small amount of XCH for coins and fees. In production a faucet funds this, and the user never holds XCH. Resolution and verification are free reads. |
| **Legal Recognition: Cross-border frameworks for DID acceptance** | Not yet addressed. |
| **Revocation and Recovery: Decentralized mechanisms for key rotation and DID recovery** | Rekey at any time. Time-locked assisted recovery through recovery-participant DIDs, which those participants can cancel. Pre-rotated-key recovery that takes effect immediately. Merkleized-bitfield credential revocation, plus issuer-key melt to revoke everything an issuer key signed. |
| **Emerging Markets: Offline-friendly, low-bandwidth** | Verification works fully offline against a local snapshot of issuer state. Off-chain presentations need no network access at presentation time. |
| **Long-lived DIDs needed for long-lived VCs** | Yes. The launcher ID never changes, signatures survive key rotation, and the DID cannot be deleted. |
| **Low and predictable marginal cost at scale (millions of accounts)** | Each DID costs one small creation fee. Reads are free and need no state beyond the chain. |
| **Ability to create and update identifiers rapidly (within seconds)** | Creation and updates confirm in the next Chia transaction block, about 52 seconds on average. |
| **Support for key rotation** | Yes. See *Revocation and Recovery* above. |
| **Reliable and predictable-latency operation, for updating and resolving** | Updates confirm within Chia's block cadence. Resolution is a bounded traversal against any public node or the verifier's own. |
| **Resolution should not require additional state or context** | Yes. The identifier alone is enough to resolve against Chia chain state. |
| **DIDs are permanent and immutable account identifiers** | Yes. The method deliberately excludes the singleton melt operation (spec §7.4). |
| **Consider support for various DID Traits: <https://identity.foundation/did-traits/>** | Not yet evaluated. Planned. |
| **Consider categories defined by DID Rubric: <https://www.w3.org/TR/did-rubric/>** | Not yet evaluated. |
| **Who WANTS to standardize the DID method and commits to doing the work?** | Julia Social (Ken Griggs). |
| **Are there AT LEAST two WG members who support standardization of a DID method?** | **TODO: to be confirmed before the first deep dive.** |
| **Are there no trademark or IP issues?** | Specification and implementations are Apache 2.0. The method carries no usage restriction. Julia.Social, Inc. reserves only the `julia` and `notbot` credential property namespaces (spec §9.2, §13). |
| **What type of DID method is this?** | Decentralized (blockchain-anchored, Chia). |

## Is this DID method already involved in a standardization process? If so, where?

`did:julia` is registered in the [W3C DID method registry](https://www.w3.org/TR/did-extensions-methods/) ([w3c/did-extensions#748](https://github.com/w3c/did-extensions/pull/748)). It is not in any other standardization process. The method was introduced at the DIF Identifiers & Discovery WG in September 2026, and its first deep dive is on the DID Methods WG agenda for 14 December 2026.

## Supporting use cases

- **Personal identity anchored to a passport.** In [not.bot](https://not.bot), a user's identity is a set of `did:julia` DIDs derived independently from one secret. Credentials from a passport check prove facts such as personhood and age without revealing the underlying data. Separate DIDs per context keep the user's activity unlinkable.
- **Credentials that outlive key rotation.** Verification resolves the signer's key history from the launcher commitment. A credential issued years ago under a key since rotated out still verifies.
- **Multi-issuer presentations.** One aggregate BLS signature can carry claims from several independent issuers, so a verifier checks one compact presentation.
- **Organizational and custodied identities.** Multi-class multisig suits organizations (for example, 2-of-N founders plus 1-of-N operators). Custody lets a guardian DID operate a dependent's DID, with each command recorded and attributed.
- **Offline verification.** A verifier with a snapshot of issuer state can check presentations without connectivity, and the issuer is never contacted.
