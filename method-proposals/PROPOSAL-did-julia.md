# DID method recommendation proposal: did:julia

This is a proposal for `did:julia` to be considered for DIF-recommended status by the DID Methods WG.

## Description

`did:julia` is a DID method rooted in singleton coins on the [Chia blockchain](https://www.chia.net/). The identifier is the base58 encoding of the singleton's launcher ID:

```
did:julia:ArD2JyqfkVVbT9Liegqu4jcfBEXtHnPofmF2rsBuq1TX
```

A *prelauncher* coin embeds the DID's genesis BLS12-381 key, so the launcher ID is a hash commitment to that key. Every later state change is a signed spend of the singleton, recorded on chain. A DID's whole key history therefore verifies from the identifier alone, and a signature made under a retired key still verifies against the DID that made it.

Many ledger-anchored methods record keys and leave policy to the application. `did:julia` puts the policy in the method. The singleton's on-chain code enforces who may control the DID, how control is recovered, and how authority is delegated. The credential and presentation model is part of the method too, so the properties below hold for every implementation, not only for one product.

### Verification: no phone home, online or offline

- **Nobody is contacted.** Resolving a DID and verifying a presentation are reads of public chain state from any Chia node, including the verifier's own. Neither the issuer nor Julia Social learns when, where, or to whom a credential is shown. Revocation is checked against chain state, not an issuer endpoint.
- **Three modes, one proof.** The same presentation verifies on chain (a public record, atomic with a payment if wanted), online off chain (no fee, no transaction, no record that the interaction happened), and fully offline (against a snapshot of issuance keys and revocation state, with no network at all). An off-chain presentation is a well-formed Chia spend carrying one deliberately impossible condition: the verifier replays all of it, and it can never land on chain.
- **Many issuers, one signature.** The presenter's authentication and claims from any number of independent issuers aggregate into one nonce-bound BLS12-381 signature. A verifier, or anyone who later obtains the presentation, cannot extract a claim and replay it elsewhere, so collected presentations never become a stockpile of reusable credentials.
- **Selective disclosure without ZK machinery.** Every credential carries one claim, so disclosure is a list operation: present the claims a request needs and omit the rest.
- **Private by construction.** No personal data goes on chain: claims are salted hash commitments, and revocation bitfields carry no holder identifiers. One holder can keep many unlinkable DIDs, one per context.

### Presentations that carry a payload

Signing is presenting. The envelope that presents credentials also carries a signed message: the content rides as the message element, the credential claims ride beside it, and one aggregate signature binds them. Nothing can be stripped off the payload or lifted onto other content. A document is a structured payload: its hash and the metadata that scopes it are encoded as dCBOR, and the verifier replays the encoding to check the commitment. The result is a signature that states *who* signed, *what* they are qualified to sign it as, and *what* they signed, with one trust model to audit. When a verifier's request prompts the signature, the presentation can embed a signed copy of that request, so over-asking is visible in the artifact itself.

### Authority that travels as credentials

- **Holder presentation.** A credential can be presented by anyone who holds it, not only by its subject. The holder presents it as supporting context, without claiming to be the subject. One presenter can carry a whole chain of authority, for example their own ticket, the seller's authorization from the event organizer, and the organizer's proof of domain ownership. Aggregation and the presentation nonce mean that receiving a presentation never yields a credential the receiver can present again. An issuer can mark a credential non-delegatable, so only its subject can present it.
- **Delegation by the subject.** A credential's subject can delegate it natively to another DID, and the delegate can subdelegate it further. A delegation is itself a credential, so it inherits the whole credential lifecycle. It can be time-bounded and scoped by issuer, by property, and even by value ("present my job title, never my salary"). It is walked link by link at presentation and can be revoked at any link, cutting off everyone downstream at once.
- **Delegated issuance.** A DID holder can delegate VC issuance to a key pair: to a branch, a staff member, a service, or itself for routine signing. The chain enforces the delegation's scope: its validity window, the maximum lifetime of credentials it signs, and the properties it may issue. The DID holder can revoke individual credentials (up to 512 in one transaction), or retire the delegated key, which invalidates everything it ever signed.
- **Antecedents.** A credential can name other credentials as antecedents and is valid only when they are presented with it and are themselves valid. Antecedents can come from issuers who never coordinated, and the dependent issuer learns only that they exist and stand unrevoked, not their values. Revoking an antecedent cascades: the next presentation of every dependent credential fails, with no notification step and no action from its issuer. Antecedents can name a different subject, which turns two-person rules into pure cryptography: two paired claims that each require the other present only when both holders merge their presentations.

### Control: enforced by the chain, not by convention

- **Multi-class multisig.** Keys are grouped into classes, each with its own M-of-N quorum, and a spend must satisfy a quorum of classes. Julia Social's own corporate DID requires two of three executives *and* one of three air-gapped hardware signers. One policy governs every operation the DID performs, from key rotation to delegation. Keys are Merkle-committed on chain and revealed only when used.
- **Multi-class, multi-participant recovery.** Recovery participants are DIDs, not raw keys, under the same multi-class quorum model, for example "two family members and one professional recovery agent." Recovery is time-locked, locks normal operations while pending so a compromised key cannot race it, and the owner can cancel a malicious attempt.
- **Pre-rotated keys.** A DID commits in advance to a successor key configuration. On compromise, the successor takes over immediately, cancels any recovery in flight, and commits the next pre-rotation. It works alongside assisted recovery, not in place of it.
- **Custodians.** One DID can operate another, as in guardianship, power of attorney, enterprise custody, or keyless DIDs for devices. Each custodian command is attributed on chain. A custodian cannot rotate the owner's keys, cannot join recovery, and cannot extend custody to a third identity. This is the DID Core controller idea, with limits on what a controller can do.
- **No deletion.** The method has no melt operation, so someone who seizes a DID temporarily cannot destroy it.

### DID Documents through Chia DataLayer: stored, mirrored, and served without a single host

- **Stored under the DID's control.** Each DID owns one DataLayer store, whose root hash commits the DID Document's contents and is anchored on chain. The DID points to the store from its own state. Only the DID can change the store's owner or delegates, or retire it. Writers the DID delegates can update the document and nothing else.
- **Mirrored by anyone.** Any party can announce on chain that it serves a store, backing the announcement with locked XCH. Because the data proves itself, a stranger's mirror is as good as the owner's. Hosts propagate new roots to each other, so a document stays available when its original host goes away.
- **Served without trust or tracking.** A resolver picks among announced hosts at random and checks every byte against the on-chain root, so a host can withhold a document but cannot alter one. Hosts can be reached through Oblivious HTTP, so a host serving a document need not learn who is looking it up.

This is built in the Rust driver and its DataLayer host, which are to be open-sourced soon. The published spec (v1.0, §7.2 and §12) still lists document publication as not implemented, and will be updated with the release. Verification never depends on the document: resolvers without DataLayer support build the default DID Document from on-chain state.

### Why recommend it

`did:julia` gives the group a ledger-anchored method whose credential layer is part of the method:
- verification that works offline and reveals nothing to the issuer,
- presentations that bind a signed payload to the signer's credentials,
- authority chains with cascade revocation,
- rotation, recovery, and custody enforced on chain.

It is registered in the W3C DID method registry and runs in production on Chia mainnet. Its specification and resolvers are public under Apache 2.0, with implementations in three languages.

## Existing materials

- **Specification:** [did:julia DID Method Specification v1.0](https://github.com/julia-social/did-julia/blob/v1.0.0/spec/did-julia.md). It covers syntax (ABNF), the on-chain data model, CRUD, DID Document construction, the VC 2.0 mapping, and security and privacy considerations.
- **W3C DID method registry:** registered via [w3c/did-extensions#748](https://github.com/w3c/did-extensions/pull/748).
- **On-chain implementation (Chialisp, Apache 2.0):** [julia-social/julia_did_chialisp](https://github.com/julia-social/julia_did_chialisp)
- **Python reference resolver (Apache 2.0):** [`src/did_julia/`](https://github.com/julia-social/did-julia/tree/main/src/did_julia). It resolves live mainnet DIDs and checks the recomputed state against the on-chain singleton puzzle hash.
- **TypeScript resolver for the DIF [`did-resolver`](https://github.com/decentralized-identity/did-resolver) interface (Apache 2.0):** [`ts/`](https://github.com/julia-social/did-julia/tree/main/ts). It reaches the same state without a CLVM engine and runs in edge runtimes. Its results are byte-equivalent to the Python resolver's against committed mainnet fixtures.
- **Version-specific resolution** (`versionId`, `versionTime`): implemented in both resolvers, in review at [julia-social/did-julia#3](https://github.com/julia-social/did-julia/pull/3).
- **Rust driver:** the production driver used by not.bot, covering DID operations, presentations, offline verification, and DataLayer document hosting. It is to be open-sourced soon.
- **Mobile app:** [not.bot](https://not.bot) (proprietary).
- **Universal resolver drivers:** a did:julia driver for DIF's [ThisDID](https://github.com/decentralized-identity/thisdid) resolver, in review at [decentralized-identity/thisdid#2](https://github.com/decentralized-identity/thisdid/pull/2). A driver for the DIF Universal Resolver, with Danube Tech, is in progress.
- **Test suites:** both resolvers run in CI on every push (Python 3.10 to 3.13, Node 20 and 22). A weekly job resolves canary DIDs against live mainnet.
- **JSON-LD context:** <https://not.bot/ns/did-julia/v1>
- **Background documentation:** <https://not.bot/technology/>
- **Introductory presentation:** Identifiers & Discovery WG, September 2026.

Not yet done: a W3C DID test suite submission and a DID Traits evaluation. Both are planned. DataLayer document publication is built and awaits the Rust driver's release (see above).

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
| **Specification with multiple implementers** | Three implementations in three languages: Python reference resolver, TypeScript resolver, and the Rust production driver (to be open-sourced), plus the Chialisp on-chain code. All are from Julia Social so far. The spec is written to be self-contained so others can implement it. |
| **Scope/domain of the types of entities/subjects addressed/named by a particular method** | People, organizations, software agents, and physical objects, through one model. The first production use is passport-anchored personal identity. |
| **Estimate of the daily transaction volume of each scope/domain** | **TODO: daily volume figures.** |
| **DID Methods that do not serve the needs of a particular company or government** | The method has no usage restriction (spec §13). Anyone can create, resolve, and verify `did:julia` DIDs with any Chia node and any XCH source, without Julia Social taking part. |
| **Governance: Clear frameworks for updates, dispute resolution, and decision-making** | The specification is versioned and pinned to tags, and the registry entry cites a tagged version. Changes go through public pull requests on [julia-social/did-julia](https://github.com/julia-social/did-julia). Chain-level governance is Chia's. |
| **Usability: Simple implementation for developers** | One identifier format, one key type, and one state layout. Both resolvers come with worked examples and shared language-neutral test fixtures. |
| **Sustainability: Energy efficiency and eco-friendly infrastructure** | Chia uses proof of space and time rather than proof of work, so its energy use is a small fraction of proof-of-work chains. |
| **Economic Feasibility: DIDs costs of use must be reasonable** | Creating a DID and changing its state cost a small amount of XCH for coins and fees. In production a faucet funds this, and the user never holds XCH. Resolution and verification are free reads. |
| **Legal Recognition: Cross-border frameworks for DID acceptance** | Not yet addressed. |
| **Revocation and Recovery: Decentralized mechanisms for key rotation and DID recovery** | Rekey at any time. Time-locked assisted recovery through recovery-participant DIDs, which those participants can cancel. Pre-rotated-key recovery that takes effect immediately. Merkleized-bitfield credential revocation, plus retiring a delegated issuance key to revoke everything it signed. |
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
