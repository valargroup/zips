    ZIP: Unassigned
    Title: Ironwood Opaque Delivery Field
    Owners: Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Consensus / Wallet
    Updates: ZIP 248, ZIP 317
    Created: 2026-12-15
    License: MIT

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "SHOULD NOT" in this
document are to be interpreted as described in BCP 14 [^BCP14] when, and only
when, they appear in all capitals.

This ZIP uses the terminology of the Zcash Protocol Specification [^protocol]
and the v7 transaction format of ZIP 248 [^zip-0248]. The terms "Mainnet" and
"Testnet" are to be interpreted as defined in the Zcash Protocol Specification
[^protocol-networks]. The term "network upgrade" is to be interpreted as
described in ZIP 200 [^zip-0200]. The term "*Ironwood pool*" is to be
interpreted as described in ZIP 229 [^zip-0229]. A coinbase transaction is a
v7 transaction whose `mEffectBundles` map contains an entry with
`bundleType = CoinbaseBundleId`, as defined in ZIP 248.

The Orchard and Ironwood bundles of ZIP 248 share one encoding, whose fields
are named `nActionsOrchard`, `vActionsOrchard`, `flagsOrchard` and so on for
both bundle types. This ZIP uses those field names. As in ZIP 248, the logical
count $\mathtt{nActionsIronwood}$ is the `nActionsOrchard` field of the
Ironwood bundle.

The terms below are to be interpreted as follows:

Ironwood delivery bundle

: An Ironwood bundle (`bundleType = 4`) whose `bundleVariant` is
  $\mathsf{IronwoodDeliveryVariant}$, the variant registered by this ZIP. Its
  numeric value is TBD.

Delivery entry

: The bytes attached to one action of an Ironwood delivery bundle. Every entry
  of a bundle is `deliveryLen` bytes long, where `deliveryLen` is encoded once
  for the whole bundle. `vDelivery` is the sequence of delivery entries of a
  bundle.

Delivery bytes

: The bytes of delivery entries, excluding the encoding of `deliveryLen`.

Wallet standard

: A specification, outside consensus, that defines how wallets construct and
  interpret delivery bytes. This ZIP does not define any wallet standard.

Hybrid payment

: A payment whose note encryption key is derived from both the existing
  elliptic-curve Diffie-Hellman (ECDH) shared secret and a shared secret from a
  post-quantum key encapsulation mechanism (KEM), for example ML-KEM-768
  [^fips-203]. Used in this ZIP only as a motivating example.

ECDH-only payment

: A payment whose note encryption key is derived from the ECDH shared secret
  alone, as in variant 0 of the Ironwood bundle.

Legacy recipient

: A recipient whose address supports only ECDH note encryption.

Payment output

: An output that the transaction's author asked for, including change and any
  other output to the author's own addresses.

Non-payment output

: An output that the transaction builder adds without being asked: the output of
  a padding (dummy) action, or, in a bundle whose `enableCrossAddress` flag is
  0, the zero-valued dummy output of an action that spends a real note
  [^zip-2006].

The following notation is used. $\mathsf{MAX\_DELIVERY\_LEN} = 2048$.
`compactSize` is the variable-length integer encoding used by ZIP 248. `||`
denotes byte concatenation. `BLAKE2b-256(p, x)` denotes the 32-byte BLAKE2b
hash of `x` with the 16-byte personalization `p`, as in ZIP 248.

# Abstract

This ZIP registers a new variant of the ZIP 248 Ironwood bundle for v7
transactions, to activate in NU9. The variant appends one opaque byte string,
the delivery entry, to each Ironwood action. All entries of a bundle have the
same length, from 1 to 2,048 bytes, encoded once for the bundle. Consensus
checks only the encoding and the length bound and does not interpret the
contents. Each entry is hashed on its own into the transaction identifier, and
so is committed to by every signature in the transaction. The proof statement,
note commitments, nullifiers and value balance are unchanged. The ZIP 317
conventional fee counts each started 272 bytes of an entry as one more logical
action.

The purpose is to let wallets adopt new ways to encrypt and discover payments
without a network upgrade for each scheme. The first intended use is hybrid
payments, in which the note encryption key also depends on an ML-KEM
shared secret. The ZIP is agnostic to the scheme and permits arbitrary
wallet-defined contents.

The field provides no privacy by itself: what a scheme carried in it protects,
and what stays exposed, depends on a wallet standard and, for each payment, on
its sender following it. The bytes are public. Their length and structure can
fingerprint wallet software and distinguish hybrid from legacy recipients. Using
the variant at all separates its users from users of the existing Ironwood
variant and of v6 transactions, and a wallet that does not implement the variant
cannot read its actions. Senders gain a public metadata channel and can impose
decapsulation work on recipients. This ZIP states its threat model and documents
these costs, the wallet-level mitigations, and consensus-level alternatives that
remain open.

# Motivation

Ironwood notes are encrypted to their recipients with the in-band secret
distribution of the Orchard protocol [^protocol-inband]: the sender derives the
note encryption key from an ECDH shared secret over the Pallas curve. The
transaction carries a 32-byte `ephemeralKey`, a 580-byte `encCiphertext` and an
80-byte `outCiphertext` per action [^zip-0248]. These sizes are fixed by the
transaction format.

An adversary able to compute discrete logarithms, for example with a quantum
computer, and who knows one of a recipient's addresses can recover the incoming
viewing key behind it. That key decrypts the notes sent to every diversified
address derived from it, not only the address the adversary knows. Ciphertexts
on chain today can be stored and decrypted later ("harvest now, decrypt later").
ZIP 2005 [^zip-2005] makes Ironwood funds recoverable after such an adversary
appears, but it does not keep note contents private from an adversary who knows
one of the recipient's addresses.

A wallet can address this by also deriving the note key from a post-quantum KEM.
The KEM ciphertext has to reach the recipient with the transaction. An
ML-KEM-768 ciphertext is 1,088 bytes and an ML-KEM-1024 ciphertext is 1,568
bytes [^fips-203]. No field in the Ironwood action can carry it. A field
designed for one scheme would fix that scheme's sizes and semantics in consensus,
and every change of scheme, parameter set or discovery method would need another
network upgrade. Candidate designs differ in what they need on chain:

* standard ML-KEM with private information retrieval (PIR) lookup, using 32-byte
  tags, where later payments to the same recipient may omit the KEM ciphertext;
* diversified ML-KEM;
* ML-KEM with a 44-byte scanning hint, 1,132 bytes in total;
* Xiphos-768 [^xiphos], a diversifiable KEM with a 1,088-byte ciphertext;
* plain ML-KEM-768 with one encapsulation key per account and no tag or hint,
  a 1,088-byte ciphertext per action [^hybrid-mlkem768].

None of these designs has been analyzed to the point where its encoding should
be fixed in consensus. The last is specified as a wallet standard
[^hybrid-mlkem768], which can change without a network upgrade because of this
field.

Consensus does not need to understand note encryption to validate a transaction:
the Ironwood circuit checks note commitments and never decrypts notes. ZIP 2004
[^zip-2004] states the same principle and notes that it allows note encryption
to change outside network upgrades. The only consensus dependence on note
encryption that remains, the decryptability of shielded coinbase outputs
[^zip-0213], does not apply to non-coinbase transactions.

This ZIP therefore adds a bounded, opaque, per-action byte field that consensus
commits to but does not interpret. Wallet standards define what goes in it.
In the first intended use, hybrid payments [^hybrid-mlkem768], the note
encryption key is derived from both the ECDH and an ML-KEM-768 shared secret,
and the 1,088-byte KEM ciphertext is carried in the delivery entry. The design
aim is that breaking ECDH alone leaves note contents private. Payments to
legacy recipients remain ECDH-only. The length bound is sized for an
ML-KEM-1024 ciphertext (1,568 bytes) plus tags or metadata. [Threat Model]
states what such a scheme protects and what it leaves exposed.

# Threat Model

This section states what a hybrid scheme carried in delivery entries can
protect, against whom, and what this ZIP itself guarantees. It assumes a wallet
standard that specifies such a scheme, such as the hybrid ML-KEM-768 scheme of
[^hybrid-mlkem768].

## Adversaries

* A *future discrete-logarithm adversary* records the chain from now on, learns
  one or more of a recipient's addresses, and later becomes able to compute
  discrete logarithms on the Pallas curve, for example with a quantum computer.
  It can then break the ECDH key agreement of every note on chain.
* A *chain observer* sees every transaction today, including all delivery bytes.
* A *sender* chooses every byte of its own transactions, including the entries,
  and can pay any address it knows.
* A *light-client server* chooses what it serves to the clients that use it.

## What a hybrid scheme protects

Against the future discrete-logarithm adversary, a hybrid scheme whose KEM and
key derivation remain secure keeps the note plaintext of a hybrid payment
confidential: its value, memo, diversifier and note randomness. The other fields
of the action do not reveal them either:

* the value commitment `cv` is a Pedersen commitment, which hides the value
  perfectly;
* the note commitment `cmx` hides the note from anyone who does not know its
  randomness, which is in the encrypted plaintext;
* `ephemeralKey` is a point of a prime-order group, and every such point is a
  multiple of the recipient's diversified base, so it offers no test without the
  ephemeral secret, which is derived from the encrypted plaintext;
* `outCiphertext` is encrypted under a key derived from the sender's outgoing
  viewing key, a symmetric secret that an address does not reveal;
* the nullifier revealed when the note is spent is derived with the nullifier
  deriving key, which an address does not reveal either.

Whether the adversary can tell that an action pays an address it knows then
depends on whether the entry reveals the KEM public key it was made for. A
wallet standard needs to argue that it does not (key anonymity).

## What stays exposed

Even with a hybrid scheme, a future discrete-logarithm adversary that knows one
of a recipient's addresses can recover the incoming viewing key behind it, and
then learns:

* the contents of every ECDH-only payment to any address derived from that
  incoming viewing key, including addresses it never saw: payments received
  before the recipient adopted the scheme, and payments from senders that did
  not use it. A wallet standard can limit this by deriving hybrid addresses from
  a key that no ECDH-only address shares;
* which of the addresses it knows belong to the same incoming viewing key, since
  it can recover that key from each. Classical diversification does not make
  addresses unlinkable against this adversary. A scheme that puts one KEM public
  key in several addresses also makes them linkable today, to anyone
  ([Linkability across addresses and payments]);
* the contents of payments that the recipient sends to legacy recipients whose
  addresses the adversary knows;
* everything that is public today: transparent inputs and outputs, value
  balances, fees, the number of actions, timing, and the length and structure of
  delivery entries.

Spend authorization and the integrity of value balances also rest on discrete
logarithms. They are outside the scope of this ZIP; ZIP 2005 [^zip-2005]
addresses recoverability of funds.

## Protection depends on each sender

An address that identifies a hybrid scheme still contains a classical
diversified transmission key, because the note commitment and the Action circuit
use it. Anyone who has the address can encrypt a note to that key with ECDH
alone, and consensus accepts the result, because it does not interpret note
encryption. Each payment is protected only if its own sender used the hybrid
scheme. A careless sender exposes the payments it makes, not those made by other
senders. A recipient can decline to credit such a payment ([Wallet guidance]),
but cannot prevent it, and declining does not hide the note from the adversary.

## No privacy from the field alone

This field provides no privacy by itself. It carries bytes. Whether those bytes
protect anything, and against whom, depends on the wallet standard that defines
them, on that standard's cryptography, and on senders and recipients following
it.

## What consensus guarantees

Consensus guarantees that:

* every action of an Ironwood delivery bundle has exactly one entry, and every
  entry of the bundle has the same length, from 1 to 2,048 bytes;
* the entries are bound into the transaction identifier and into every signature
  of the transaction, so that no party without the signing keys can alter,
  remove, add or reorder entries, or turn the bundle into a variant 0 bundle,
  without invalidating the transaction.

Consensus does not guarantee that an entry is a well-formed ciphertext, that it
was made for the recipient of its action, that the recipient can use it, that
the action's note encryption depends on it, or that a sender used a hybrid
scheme for an address that identifies one. It does not check that
`encCiphertext` can be decrypted either. What a light-client server delivers is
outside consensus.

# Privacy Implications

Delivery bytes are public, unencrypted at the consensus layer, and stored by
every full node that does not prune them. The privacy properties of any scheme
carried in them depend on the wallet standard. This section describes what the
field can reveal and what this ZIP leaves to wallet standards. Effects on
recipients' resources and on signers are described in [Security Considerations].

## Public length and structure

Consensus requires every entry of a bundle to have the same length, so length
does not distinguish the actions of one transaction. Lengths can still differ
between transactions: consensus permits any length from 1 to 2,048 bytes. The
length of a bundle's entries, any public type code, and any recognizable
structure can identify:

* the wallet software or wallet standard that created the transaction, and the
  scheme it uses;
* whether a transaction pays hybrid recipients or only legacy recipients;
* whether a transaction contains only later payments, under designs such as PIR
  lookup in which later payments omit the KEM ciphertext;
* within one transaction, which entries are real ciphertexts and which are
  filler, if their contents differ in structure
  ([Wallet-level mitigations and their costs]).

Consensus cannot prevent these distinctions. The privacy of the field depends on
wallets following a common standard.

## Splitting the Ironwood anonymity set

The `bundleVariant` of each bundle is public. A transaction using the Ironwood
delivery bundle is distinguishable from one using variant 0 of the Ironwood
bundle, whatever its entries contain. Until adoption is uniform across
wallets, use of the variant divides Ironwood transactions into two groups and
reveals which group a wallet belongs to. ZIP 248 notes that additive bundle
introductions can avoid making support for unused features visible on chain
[^zip-0248]; that holds only while the new variant is unused.

## Transaction version as a distinguisher

ZIP 248 recommends that a wallet use the oldest transaction format that is
valid and supports every feature the transaction requires [^zip-0248]. Variant 0
Ironwood actions can be sent in v6 transactions [^zip-0229], which remain valid
alongside v7. The Ironwood delivery bundle exists only in v7. Wallets that
follow ZIP 248's recommendation therefore send ordinary Ironwood payments as v6
and delivery-bundle payments as v7, so the transaction version alone separates
the two groups.

A wallet standard that asks wallets to use the delivery variant for every
payment, including transactions that pay only legacy recipients, so that hybrid
payments do not stand out, implies using v7 and the delivery variant for
transactions that do not otherwise need them. That departs from ZIP 248's
recommendation, and hides those payments from wallets that have not implemented
the variant ([Deployment]). Which of the two a wallet standard should prefer is
open.

## Wallet-level mitigations and their costs

A wallet standard can reduce these signals at a cost in bandwidth, storage and
fees:

* Use one standard `deliveryLen` for every bundle, so that length does not
  distinguish transactions. Every action, including non-payment outputs and
  payments to legacy recipients, then carries the largest payload the standard
  supports, for example 1,120 or 1,600 bytes.
* Carry no public type code. The recipient's address identifies the scheme: the
  sender learns it from the address, which is shared off chain, so no identifier
  needs to appear in the transaction. How a recipient that accepts several
  schemes tells them apart is listed in [Open Issues].
* For legacy recipients and non-payment outputs, place a genuine KEM ciphertext
  encapsulated to a freshly generated throwaway key, with any tag fields filled
  as the standard specifies. Payments to legacy recipients remain ECDH-only; the
  throwaway ciphertext only hides which actions are hybrid.

Filling every entry also costs fees. Under [Changes to ZIP 317], every action of
the bundle, filler included, counts as
$1 + \mathsf{ceiling}(\mathtt{deliveryLen} / 272)$ logical actions, which is 5
at 1,088 bytes, against 1 in variant 0. A wallet therefore has a fee incentive
to send ECDH-only payments in variant 0, which is the split described in
[Splitting the Ironwood anonymity set]. Whether wallet standards should use the
variant for every Ironwood transaction is listed in [Open Issues]. The fee
examples in this ZIP assume the marginal fee of 1,000 zatoshis per logical
action from Revision 2 of ZIP 317, whose status ZIP 317 gives as Proposed
[^zip-0317]. At the earlier marginal fee of 5,000 zatoshis, a transaction with
two Ironwood actions carrying 1,088-byte entries would pay 50,000 zatoshis.

Filling entries with uniformly random bytes instead of a genuine ciphertext is
cheaper but may not be indistinguishable. In ML-KEM, each ciphertext coefficient
is a value modulo $q = 3329$ rounded to $d$ bits [^fips-203]. For ML-KEM-768,
the 768 coefficients of the first ciphertext component use $d = 10$. Because
3,329 is not a multiple of 1,024, 257 of the 1,024 possible 10-bit values each
have 4 preimages and the remaining 767 have 3. Assume, as the security
assumption suggests, that each value before rounding is close to uniform modulo
$q$. Then the rounded coefficients are not uniform. By our calculation the
statistical distance per coefficient is about 0.058. The Bhattacharyya
coefficient between the rounded distribution and the uniform distribution is,
per coefficient,
$(257\sqrt{4} + 767\sqrt{3}) / \sqrt{3329 \cdot 1024} = (514 + 767\sqrt{3}) / \sqrt{3329 \cdot 1024} \approx 0.997922$,
and over the 768 coefficients about $0.997922^{768} \approx 0.2024$. Since the
total variation distance is at least one minus the Bhattacharyya coefficient,
the distance between one real ciphertext and one uniform string is at least
about $1 - 0.2024 \approx 0.80$. Under the stated assumption, a single entry
suffices in practice to tell random filler from a real ML-KEM-768 ciphertext.

A simple count shows this. Since $3{,}329 = 3 \cdot 1{,}024 + 257$, a
coefficient of a real ciphertext takes one of the 257 values with 4 preimages
with probability $1{,}028 / 3{,}329 \approx 0.309$, and a uniformly random
10-bit value does so with probability $257 / 1{,}024 \approx 0.251$. Over the
768 coefficients, the number of such values has a mean of about 237 for a real
ciphertext and about 193 for random bytes, each with a standard deviation of
about 12 to 13. A test that decides "real" when the count is at least 215 is
right about 96 percent of the time on one entry, when real and random entries
are equally likely. We computed this exactly from the two binomial
distributions, choosing the threshold that maximizes the success rate.

The argument applies to any scheme that rounds values modulo a $q$ that is not
divisible by $2^d$, where $d$ is the number of bits kept, and a wallet standard
needs to check the distribution of its
own ciphertexts before using random filler. Encodings that map KEM ciphertexts
to uniform strings may avoid the issue. Xiphos builds on Kopis, a derivative of
Saber [^xiphos], whose rings R10 and R13 have the power-of-two moduli $2^{10}$
and $2^{13}$ [^kopis]. With a power-of-two modulus, rounding a uniform residue
to fewer bits gives uniform output, so the count above does not apply to Xiphos.
Whether Xiphos ciphertexts are indistinguishable from uniform bytes is not
established here.

## Silent fallback and legacy exposure

A sender that makes an ECDH-only payment to a recipient whose address identifies
a hybrid scheme removes the protection the recipient asked for. [Wallet
guidance] forbids this. Consensus cannot enforce the prohibition, because it
interprets neither delivery bytes nor note encryption, so a recipient can at
most detect such a payment and decline to credit it ([Protection depends on each
sender]). How it detects one is left to the wallet standard: the hybrid
ML-KEM-768 draft derives hybrid addresses from a separate spending key
[^hybrid-mlkem768], and [Open Issues] lists the methods. Payments to legacy
recipients, and all Ironwood notes created before a wallet adopts a hybrid
scheme, remain exposed to harvest-now-decrypt-later attacks ([What stays
exposed]). Tags derived from a recipient's public key let anyone who knows that
key recognize the first payment to it, which defeats the purpose of the tag for
an adversary who has the recipient's address.

## Linkability across addresses and payments

Standard ML-KEM has no diversification. If a recipient publishes one KEM public
key in several addresses, those addresses become linkable to anyone who sees
them, and a tag or hint derived from that key can link payments across them.
Diversifiable constructions such as Xiphos aim to avoid this, but their
security has not been established [^xiphos].

Designs that establish a shared secret in a first payment and reuse it for later
payments, such as the PIR-lookup design in which later payments omit the KEM
ciphertext, make all payments under that secret linkable to anyone who learns
it, whether from either party's device or from a later break of the scheme.

This field makes such schemes possible; it does not solve linkability, which is
a wallet design concern.

## Sender-chosen metadata and reactions

The sender chooses every delivery byte, and the bytes stay public for the life
of the chain. The recipient cannot refuse or remove them. They form a public
metadata channel attached to each output, which a sender can use to tag outputs
for later recognition. A malicious or faulty wallet can do the same without the
user's knowledge, for example by using non-random filler, reusing a throwaway
KEM key across transactions, or exposing a recognizable random number generator.

If a recipient's wallet reacts to an entry, for example by fetching a full entry
for a candidate match or by sending a PIR query, then an attacker who knows the
recipient's KEM public key or tag rule can create actions that trigger those
reactions. A server that colludes with the attacker can then link the network
identity that made the request to the targeted address.

## Light clients

Light clients scan compact blocks served by a server [^zip-0307]. ZIP 218
[^zip-0218] counts 148 bytes of compact data per Ironwood action: the
nullifier, `cmx`, `ephemeralKey` and first 52 bytes of `encCiphertext`. To
trial-decrypt a hybrid note, a client needs the KEM ciphertext of that action.
A client can either:

* download every delivery entry, so that the total per-action download becomes
  about 8.4 times its current size with 1,088-byte entries and about 14.8 times
  with 2,048-byte entries; or
* download only small parts (tags or hints) for every action and fetch full
  entries for candidate matches, which reveals the candidates to the server
  unless the fetch uses PIR or a similarly private method. Consensus does not
  know where such a part ends, so a client cannot authenticate it without the
  rest of its entry ([Rationale for the digest shape]).

ZIP 218 chose its block action limits so that, in its words, the
"worst-case daily bandwidth for lightweight wallet syncing does not increase
relative to the current protocol" [^zip-0218-bandwidth]. Its worst case is
$330 \times 148 \times 3{,}456 = 168{,}791{,}040$ bytes of action data per day
(169.10 MB including compact block headers). A client that downloads every
entry would face about 1.41 GB per day with 1,088-byte entries and 2.50 GB per
day with 2,048-byte entries, as shown in [Sizes and resource growth]: about 8.4
and 14.8 times ZIP 218's worst case. Whether ZIP 218's limits should account for
clients that fetch every entry is a decision for those limits, and this ZIP does
not make it.

A server that serves delivery entries learns at least which blocks and
transactions a client requests, as today. A PIR server learns the volume and
timing of queries; what else it learns depends on the PIR scheme. A server can
also withhold or alter delivery entries it serves, causing the client to miss
payments. A client can check one entry against the transaction identifier given
the hashes of the other entries of its bundle ([Rationale for the digest shape]),
and binding the entry into the note key, as described in
[Integrity of delivery bytes], makes an altered entry fail decryption. The
light-client protocol extension that carries delivery entries is not specified
by this ZIP.

# Requirements

* Wallets can introduce, change and retire schemes for encrypting and discovering
  Ironwood payments without a network upgrade, provided the per-action data fits
  within the length bound.
* Each piece of per-action data is unambiguously associated with one action.
* The data is committed to by the transaction identifier and by every signature,
  so that no party other than the signers can alter it.
* Each entry can be authenticated against the transaction identifier, and
  dropped by a node that has validated it, without the other entries of its
  bundle.
* The conventional fee charges for the data in proportion to its length.
* Consensus validation of the data is cheap, linear in its size, and independent
  of any wallet scheme.
* The proof statement, note commitments, nullifiers, value balance and the
  existing Ironwood bundle variant remain unchanged.
* A client that does not understand the new variant can still parse the
  transaction, identify the affected pool, and compute the transaction identifier
  given the bundle's effects digest, as ZIP 248 provides. It cannot read the
  bundle's actions ([Deployment]).
* The length bound accommodates an ML-KEM-1024 ciphertext together with a tag or
  other metadata.

# Non-requirements

* This ZIP does not specify an encryption scheme, KEM, key derivation, address
  or receiver format, tag or hint format, scanning method, PIR protocol, or
  wallet type-code registry.
* It does not by itself provide privacy against quantum adversaries, change
  spend authorization, or protect existing notes.
* It does not add a delivery field to the Orchard or Sapling bundles.
* It does not change the ZIP 218 action limits.
* It does not define a pruning policy for delivery entries.
* It does not change the compact block format or the light-client protocol.
* It does not address wallet recovery from seed or handling of missed payments.

# Specification

## Applicability

This ZIP applies to v7 transactions [^zip-0248] from the activation of NU9 on
Mainnet and Testnet. It registers $\mathsf{IronwoodDeliveryVariant}$, a new
`bundleVariant` of the Ironwood bundle type (`bundleType = 4`). Its numeric
value is TBD and is requested from the ZIP Editors.

Variant 0 of the Ironwood bundle remains valid and unchanged after NU9. v7
remains the transaction version. All rules of ZIP 248 continue to apply except
where amended by this ZIP. This ZIP does not change the Ironwood circuit, note
commitments, nullifiers or value balance.

## Bundle registration

* Entries for $(4, \mathsf{IronwoodDeliveryVariant})$ are permitted in
  `mValuePoolDeltas`, `mEffectBundles` and `mAuthBundles`.
* The bundle affects the *Ironwood pool*, the same value pool as variant 0.
* As required by ZIP 248, all entries for `bundleType = 4` in the three maps of
  one transaction encode the same `bundleVariant`, and each map holds at most one
  entry per `bundleType`. A transaction therefore contains at most one Ironwood
  bundle, of either variant.

## Effecting data

The effecting data of an Ironwood delivery bundle is:

| Bytes                    | Name              | Data Type                                   | Description                                                  |
|--------------------------|-------------------|---------------------------------------------|--------------------------------------------------------------|
| varies                   | `nActionsOrchard` | `compactSize`                               | The number of Action descriptions.                           |
| 820 \* nActionsOrchard   | `vActionsOrchard` | `OrchardActionEffecting[nActionsOrchard]`   | Effecting data for each Action.                              |
| 1                        | `flagsOrchard`    | `byte`                                      | Flags, with the same bits and per-pool rules as variant 0.   |
| varies                   | `deliveryLen`     | `compactSize`                               | The length in bytes of every delivery entry of the bundle.   |
| deliveryLen \* nActionsOrchard | `vDelivery` | `byte[deliveryLen][nActionsOrchard]`        | One delivery entry for each action, in action order. Not interpreted by consensus. |

The first three fields are byte-identical in encoding and meaning to the
effecting data of variant 0 of the Ironwood bundle.

As `flagsOrchard` is in ZIP 248, the fields `flagsOrchard`, `deliveryLen` and
`vDelivery` are present if and only if $\mathtt{nActionsOrchard} > 0$. Effecting
data whose `nActionsOrchard` is 0 therefore consists of that count alone, and
such a bundle is invalid, because an entry in `mEffectBundles` must contain at
least one action ([Consensus rules], rule 6).

Entries have no length prefix of their own and there is no separate count of
entries. `vDelivery` consists of exactly `nActionsOrchard` entries of
`deliveryLen` bytes each, and `vDelivery[i]`, the bytes at offsets
$i \cdot \mathtt{deliveryLen}$ to $(i + 1) \cdot \mathtt{deliveryLen} - 1$ of
`vDelivery`, belongs to `vActionsOrchard[i]` for
$0 \leq i < \mathtt{nActionsOrchard}$.

## Authorizing data

The authorizing data of an Ironwood delivery bundle has the same encoding,
meaning and correspondence rules as the authorizing data of variant 0 of the
Ironwood bundle: `anchorOrchard`, `sizeProofsOrchard`, `proofsOrchard`,
`vSpendAuthSigsOrchard` and `bindingSigOrchard`, with
`vSpendAuthSigsOrchard[i]` and the proof at index $i$ corresponding to
`vActionsOrchard[i]`. The proof's public inputs are those of variant 0 and do
not include delivery bytes.

## Consensus rules

Rules 1, 2 and 6 to 8 are rules for full validators. Rule 2 is also a
bundle-local rule in the sense of ZIP 248. Rules 3 to 5 are bundle-aware
parsing rules in the sense of ZIP 248: any parser that decodes the effecting
data of an Ironwood delivery bundle MUST reject a transaction that violates
them. A full validator decodes every payload and therefore enforces them.

1. A transaction that contains an entry with `bundleType = 4` and
   `bundleVariant` = $\mathsf{IronwoodDeliveryVariant}$ in any of
   `mValuePoolDeltas`, `mEffectBundles` or `mAuthBundles` MUST NOT be included
   in a block whose height is below the NU9 activation height.
2. A coinbase transaction MUST NOT contain an entry for
   $(4, \mathsf{IronwoodDeliveryVariant})$ in any of the three maps.
3. `deliveryLen` MUST be encoded as a canonical `compactSize`: a single
   byte for values from 0 to 252, and the byte `0xFD` followed by the value as a
   2-byte little-endian integer for values from 253 to 65535. Any other encoding
   of the value, including any encoding with a leading byte of `0xFE` or `0xFF`,
   is invalid.
4. When present, `deliveryLen` MUST satisfy
   $1 \leq \mathtt{deliveryLen} \leq \mathsf{MAX\_DELIVERY\_LEN}$. A parser
   MUST reject the transaction if $\mathtt{deliveryLen} = 0$ or
   $\mathtt{deliveryLen} > 2048$ without reading `vDelivery`.
5. If $\mathtt{nActionsOrchard} > 0$, the effecting data MUST contain
   `deliveryLen` after `flagsOrchard`, followed by exactly
   $\mathtt{nActionsOrchard} \cdot \mathtt{deliveryLen}$ bytes of `vDelivery`,
   with no bytes remaining after them. As under ZIP 248's
   bundle-aware parsing rule 1, a missing `deliveryLen`, a missing or truncated
   entry, or any trailing byte makes the transaction invalid.
6. An entry for this variant in `mValuePoolDeltas` MUST have a corresponding
   entry in `mEffectBundles`. An entry in `mEffectBundles` MUST have a
   corresponding entry in `mAuthBundles`, and MUST contain at least one action,
   as for variant 0.
7. Every rule that ZIP 248 and the Zcash Protocol Specification apply to the
   actions, flags, anchor, proofs, signatures, nullifiers, note commitments and
   value balance of variant 0 of the Ironwood bundle applies identically to an
   Ironwood delivery bundle. This includes the bundle-local rules on
   `flagsOrchard`, the limit on the number of actions in a transaction, the
   Ironwood chain value pool balance, and the block limits of ZIP 218 [^zip-0218]:
   the actions of Ironwood delivery bundles count toward
   $\mathsf{OrchardProtocolBlockActionLimit}$ (330 Ironwood actions per block)
   and toward $\mathsf{GlobalShieldedBudget}$ (330 units per block, shared by all
   shielded pools) exactly as actions of variant 0 do.
8. A full validator MUST NOT make the validity of a transaction depend on the
   content of delivery bytes, other than through rules 3 to 5, the digests
   specified in [Digests], and the existing transaction and block size limits.
   In particular, any content of the entries, including all-zero bytes, is
   acceptable in a transaction that is otherwise valid.

For the purposes of the Zcash Protocol Specification, ZIP 218 and ZIP 317
[^zip-0317], the logical values $\mathtt{nActionsIronwood}$,
$\mathtt{enableSpendsIronwood}$ and $\mathtt{enableOutputsIronwood}$ of a
transaction containing an Ironwood delivery bundle are that bundle's
`nActionsOrchard` field and the `enableSpends` and `enableOutputs` bits of its
`flagsOrchard` field, as for variant 0.

## Digests

### Delivery digest

Each delivery entry is hashed on its own, and `ironwood_delivery_digest` is a
BLAKE2b-256 hash of the encoded `deliveryLen` followed by the entry hashes, in
action order:

```
entry_hash[i] = BLAKE2b-256("ZTxIdIrnDlvEHash", vDelivery[i])
    for 0 <= i < nActionsOrchard

ironwood_delivery_digest = BLAKE2b-256("ZTxIdIrnDlvrHash",
    compactSize(deliveryLen) || entry_hash[0] || ... || entry_hash[nActionsOrchard - 1])
```

The personalizations are the 16-byte ASCII strings `ZTxIdIrnDlvEHash` and
`ZTxIdIrnDlvrHash`. `compactSize(deliveryLen)` is the canonical encoding of
`deliveryLen` as it appears in the effecting data: 1 byte for values below 253
and 3 bytes otherwise. Since a bundle has at least one action, the input to
`ironwood_delivery_digest` is $1 + 32 \cdot \mathtt{nActionsOrchard}$ or
$3 + 32 \cdot \mathtt{nActionsOrchard}$ bytes long.

### Effects digest of the Ironwood delivery bundle

ZIP 248 numbers the bundle effects digests by bundle type: T.3.0 for the
transparent bundle through T.3.4 for the Ironwood bundle. This ZIP therefore
labels the effects digest of the Ironwood delivery bundle as part of T.3.4,
rather than with a new number such as T.3.5 that would suggest bundle type 5.

The `bundle_effects_digest` of an Ironwood delivery bundle, used as T.3c in
`effects_bundles_digest`, is `ironwood_delivery_effects_digest`, a BLAKE2b-256
hash of the following values:

```
T.3.4a: ironwood_actions_compact_digest     (32-byte hash)
T.3.4b: ironwood_actions_memos_digest       (32-byte hash)
T.3.4c: ironwood_actions_noncompact_digest  (32-byte hash)
T.3.4d: flagsOrchard                        (1 byte)
T.3.4e: ironwood_delivery_digest            (32-byte hash)
```

with the personalization `ZTxIdIronwd_Hash`. Fields T.3.4a to T.3.4d are
computed exactly as for variant 0 of the Ironwood bundle (ZIP 248, T.3.4), over
`vActionsOrchard` and `flagsOrchard`, with the personalizations
`ZTxIdIrnActCH_v6`, `ZTxIdIrnActMH_v6` and `ZTxIdIrnActNH_v6` for T.3.4a,
T.3.4b and T.3.4c. This is the variant 0 construction with one 32-byte leaf,
T.3.4e, appended.

### Authorizing digest of the Ironwood delivery bundle

A.1.4 of ZIP 248 covers both variants of the Ironwood bundle. The
`bundle_auth_digest` of an Ironwood delivery bundle is computed exactly as
`ironwood_auth_digest` for variant 0, with the personalization
`ZTxAuthIrnwdHash`. Delivery bytes are not part of it.

### Binding of delivery bytes

ZIP 248 tags each bundle effects digest with its `bundleType` and
`bundleVariant` in `effects_bundles_digest` (T.3), which is part of
`txid_digest`. Every variant 0 signature digest includes `txid_digest` (S.2)
and the `bundleType` and `bundleVariant` of the bundle containing the signature
(S.5 and S.6). Consequently:

* the delivery bytes are bound into the transaction identifier;
* every signature in the transaction, of any bundle, commits to the delivery
  bytes;
* every Ironwood spend authorization signature and binding signature in an
  Ironwood delivery bundle commits to $\mathsf{IronwoodDeliveryVariant}$.

### Pruning delivery entries

ZIP 248 lets a full node that has validated a transaction prune its authorizing
data [^zip-0248]. Delivery entries are effecting data, but they reach the
transaction identifier only through `ironwood_delivery_digest`, so a node that
has validated a transaction can also drop entries and still recompute the
transaction identifier, as ZIP 231 allows for memo chunks [^zip-0231]:

* a node that drops every entry of a bundle must keep `ironwood_delivery_digest`,
  32 bytes per bundle;
* a node that drops some entries of a bundle and keeps others must keep
  `deliveryLen`, and `entry_hash[i]` of each dropped entry, 32 bytes per
  dropped entry. It can then recompute `ironwood_delivery_digest`, and serve each
  retained entry together with the hashes a client needs to authenticate it.

A node that has dropped entries can no longer serve them, serve the full
transaction, or validate the transaction again from its own copy. This ZIP does
not specify a pruning policy or how a pruned transaction is represented in the
network protocol.

## Sighash variants

The Ironwood delivery bundle defines sighash variant 0 only, with empty
`associatedData`, as for variant 0 of the Ironwood bundle. A signature made
with it commits to the digest defined in ZIP 248, 'Variant 0 Signature Digest',
with `bundleType = 4` and `bundleVariant` = $\mathsf{IronwoodDeliveryVariant}$.
The `signature_context` of `vSpendAuthSigsOrchard[i]` is the two-byte unsigned
little-endian encoding of $i$, and the `signature_context` of
`bindingSigOrchard` is the empty byte string, as for variant 0. ZIP 248's
bundle-aware parsing rule 3 applies to this bundle.

## Wallet guidance

The rules in this subsection apply to wallets and wallet standards and do not
affect consensus.

* A wallet that receives Ironwood payments SHOULD support parsing the Ironwood
  delivery bundle by the time NU9 activates. Because the first three fields are
  identical to variant 0, a wallet that parses the bundle can trial-decrypt its
  actions with its existing keys while ignoring the delivery entries. A wallet
  that does not parse it cannot read its actions at all ([Deployment]).
* A wallet SHOULD NOT create an Ironwood delivery bundle unless a wallet
  standard it implements specifies the contents of every entry in that bundle.
* A wallet that follows a wallet standard SHOULD fill every entry of the bundle,
  including entries for non-payment outputs and payments to legacy recipients,
  with the content that standard specifies, so that entries do not distinguish
  actions.
* In a bundle whose `enableCrossAddress` flag is 0, the zero-valued dummy
  output of an action that spends a real note has random bytes in place of its
  note ciphertext [^zip-2006]. A wallet standard SHOULD specify the entry such an
  output carries.
* In ECDH-only note encryption, `outCiphertext` carries the recipient's
  diversified transmission key and the ephemeral secret, which let the holder
  of the sender's outgoing viewing key recover the note. For a hybrid payment
  they do not suffice, because the note key also depends on the KEM shared
  secret. A wallet standard for a hybrid scheme SHOULD specify how a sender
  recovers the notes it sent, for example by placing the note key in
  `outCiphertext` in place of the ephemeral secret, or by placing an encrypted
  value in the entry, or state that it cannot.
* A wallet standard SHOULD NOT place a public type code or other cleartext
  identifier of the scheme in delivery bytes. The scheme SHOULD instead be
  identified by the recipient's address.
* A wallet standard SHOULD NOT place information meant to be confidential in
  delivery bytes unless it is encrypted, because delivery bytes are public.
* A sender MUST NOT send an ECDH-only payment to a recipient address that
  identifies a hybrid scheme, as defined by the wallet standard. Consensus does
  not enforce this rule. A wallet standard that defines a hybrid scheme SHOULD
  specify how a recipient detects and refuses such a payment. The note of such a
  payment is valid and the recipient's keys can spend it; refusing it means not
  crediting it to the recipient's balance. Such a standard SHOULD therefore
  specify how refused notes are shown to the user and how they can be swept. It
  SHOULD also exempt outputs of coinbase transactions, which are ECDH-only
  because coinbase transactions cannot contain an Ironwood delivery bundle
  ([Consensus rules]).
* A wallet standard SHOULD bind the full bytes of the delivery entry, or their
  hash, together with the action's `ephemeralKey` and `cmx`, into the
  derivation of the note encryption key, so that a copied or misdelivered entry
  causes decryption to fail rather than being attributed to a different action.
* A wallet standard SHOULD use a KEM that is IND-CCA secure as the standard uses
  it. A recipient's observable behaviour, such as fetches, queries and their
  timing, SHOULD NOT depend on whether decryption of an entry succeeded, beyond
  what scanning reveals today.
* A receiving wallet SHOULD treat delivery bytes as untrusted input.
* A wallet SHOULD fix all delivery entries before producing any signature,
  because a change to an entry invalidates every signature in the transaction.
* A wallet standard SHOULD specify how a signer that did not construct the
  delivery entries, such as a hardware wallet or a co-signer, can check them,
  or state that it cannot. The partially created transaction (PCZT) format that
  such signers use has no field for delivery entries yet ([Open Issues]).

## Changes to ZIP 248

### Registry entry

In 'v7 Transaction Bundle Type Registry', add the following row:

| BundleType | BundleVariant | `mValuePoolDeltas` | `mEffectBundles` | `mAuthBundles` | Defining ZIP | Bundle kind                      |
|------------|---------------|--------------------|------------------|----------------|--------------|----------------------------------|
| 4          | TBD           |✅                  |✅                |✅              | This ZIP     | Ironwood with delivery field     |

The provisional assignment of Ironwood variant 1 to ZIP 231 in 'Potential
Future Bundle Types' is unchanged.

### Statements about the shared encoding

In 'Orchard Protocol Bundles', change "Both bundle types use the encoding
defined in this section." to:

> Variant 0 of both bundle types uses the encoding defined in this section. The
> Ironwood delivery bundle extends that encoding as specified in
> 'Ironwood Delivery Bundle'.

In 'T.3.4: ironwood_effects_digest', change "The Ironwood bundle uses the same
effecting data encoding as the Orchard bundle" to "Variant 0 of the Ironwood
bundle uses the same effecting data encoding as variant 0 of the Orchard
bundle", and add at the end of that section the definition of
`ironwood_delivery_effects_digest` given in
[Effects digest of the Ironwood delivery bundle].

In 'A.1.4: ironwood_auth_digest', change "The Ironwood bundle uses the same
authorizing data encoding as the Orchard bundle" to "Both variants of the
Ironwood bundle use the same authorizing data encoding as variant 0 of the
Orchard bundle".

### Parsing and bundle-local rules

In 'Bundle-aware parsing rules', change rule 3 to:

> 3. The transparent, Sapling, Orchard, and Ironwood bundles at
>    `bundleVariant = 0`, and the Ironwood bundle at
>    `bundleVariant = IronwoodDeliveryVariant`, define sighash variant 0 with
>    empty `associatedData`. A parser that decodes the authorizing data of one
>    of these bundles MUST reject the transaction if a `sighashInfo` field in
>    that data specifies sighash variant 0 with nonempty `associatedData`.

and add rules 3 to 5 of [Consensus rules] as a further bundle-aware parsing rule
for the Ironwood delivery bundle.

In 'Bundle-local rules', change "variant 0 of the transparent, coinbase,
Sapling, Orchard, or Ironwood bundle" to "variant 0 of the transparent,
coinbase, Sapling, Orchard, or Ironwood bundle, or the Ironwood delivery
bundle", and add:

> * A coinbase transaction MUST NOT contain an entry with `bundleType = 4` and
>   `bundleVariant = IronwoodDeliveryVariant` in any map.

In 'Transaction inputs and outputs', after the list, add:

> For the Ironwood delivery bundle, $\mathtt{nActionsIronwood}$,
> $\mathtt{enableSpendsIronwood}$ and $\mathtt{enableOutputsIronwood}$ are
> obtained from its effecting data as for variant 0 of the Ironwood bundle.

### Bundle definition and digest trees

In 'Orchard Protocol Bundles', after 'A.1.4: ironwood_auth_digest', add a
subsection 'Ironwood Delivery Bundle' containing the [Effecting data],
[Authorizing data], [Consensus rules], [Digests] and [Sighash variants]
subsections of this ZIP. In 'Orchard Protocol Sighash Algorithms', add a
sentence stating that the Ironwood delivery bundle defines its sighash
variants as specified in that subsection.

In the tree diagram of 'TxId Digest', add after the Ironwood entry the
following entry, and note that a transaction contains at most one of the two
Ironwood entries:

```
        ├─ (bundle_type_id || bundle_variant || ironwood_delivery_effects_digest)
        │   ├── ironwood_actions_compact_digest
        │   ├── ironwood_actions_memos_digest
        │   ├── ironwood_actions_noncompact_digest
        │   └── ironwood_delivery_digest
        │       ├── deliveryLen
        │       └── entry_hash (one for each action)
```

In the tree diagram of 'Authorizing Data Commitment', note that the
`ironwood_auth_digest` entry is tagged with the `bundleVariant` of whichever
Ironwood bundle is present, so it covers both variants.

## Changes to ZIP 317

Add Revision 4 to ZIP 317 [^zip-0317]. ZIP 317 currently defines Revisions 0
to 3, of which Revision 1 took effect at NU6.3, Revision 2 applies from
$\mathsf{FEE\_REDUCTION\_HEIGHT}$, and Revision 3 applies from NU8. Revision 4
applies from NU9, and its $\mathit{logical\_actions}$ sum additionally includes
a contribution for delivery entries:

$$\mathit{contribution}_{\,\mathsf{IronwoodDelivery}} = \begin{cases} \mathtt{nActionsIronwood} \cdot \mathsf{ceiling}\big(\mathtt{deliveryLen} / 272\big), &\textsf{if the transaction contains an Ironwood delivery bundle}, \\ 0, &\textsf{otherwise.} \end{cases}$$

where $\mathtt{nActionsIronwood}$ and $\mathtt{deliveryLen}$ are the
`nActionsOrchard` and `deliveryLen` fields of that bundle. This is in addition
to the Ironwood contribution of Revision 1 of ZIP 317, which counts each action
once. 272 bytes is the size of a memo chunk in ZIP 231 [^zip-0231]: the
ciphertext of 256 bytes of memo plaintext. For example, an action with a
1,088-byte entry counts as $1 + 4 = 5$ logical actions, and an action with a
2,048-byte entry as $1 + 8 = 9$.

In ZIP 317, add Revision 4 after Revision 3 in 'Revisions'; add the contribution
above, introduced by "As of Revision 4", after the Ironwood contribution of
Revision 1 in 'Fee calculation'; add "Revision 4 applies from NU9." after the
sentence on Revision 3 in 'Deployment'; and add "[Revision 4: NU9] Draft" to its
`Status` field. Where ZIP 317 lists the transaction fields its calculation
reads, add `deliveryLen`. If ZIP 231's memo contribution is enacted in the same
network upgrade, both contributions belong to the same revision.

# Rationale

## Opaque field rather than a scheme-specific field

Every candidate design needs some per-action bytes on chain, but the designs
disagree on how many and what they mean. A field that consensus does not
interpret serves all of them and lets wallet standards change without a network
upgrade. Consensus only needs to bound the size, fix the association with an
action, and commit to the bytes. This keeps post-quantum cryptography and its
parameter choices out of consensus, in line with ZIP 2004 [^zip-2004]. The cost
is that consensus can enforce only properties of the shape of the bytes, such as
equal lengths within a bundle, and none of their content, which is discussed
below.

## Bounded variable length versus a fixed length

The upstream draft for full post-quantum privacy [^full-pq] adds a fixed
1,088-byte `ct_x` field to every action of its new variants, sized for
Xiphos-768. A fixed length removes length as a fingerprint within and across
transactions that use the variant, at the cost of fixing the scheme's size in
consensus. A move to ML-KEM-1024, a scheme with tags or hints, or a design that
omits the ciphertext on later payments would each need a new variant and a
network upgrade.

This ZIP chooses a length bound for agility: the length is fixed within a bundle
and may differ between transactions. Length uniformity across transactions is
left to wallet standards. If wallets agree on one length, the on-chain result
resembles a fixed-length field; if they do not, lengths fingerprint them.
Whether to fix one length in consensus instead is listed in [Open Issues].

## Consensus options that reduce fingerprinting

This ZIP adopts two restrictions and leaves a third open.

* **Equal lengths within a bundle (adopted).** One `deliveryLen` for the whole
  bundle prevents length from distinguishing the actions of one transaction,
  such as a payment output from a non-payment output. It forces every action to the
  largest entry in its bundle and prevents a transaction from mixing, for
  example, a first-contact payment and a later payment under a PIR-lookup design
  without padding. For the same reason, one transaction cannot pay recipients
  of two wallet standards whose entry lengths differ: padding the shorter
  entries to the longer length stops the recipients of the first standard from
  recognizing them, unless that standard defines such padding. It does not
  prevent fingerprinting across transactions.
* **No zero length (adopted).** Variant 0 already expresses "no delivery data",
  and a bundle of this variant whose entries were all empty would carry one
  public bit, the sender's choice of variant, and nothing else. Wallets fill
  every entry with content a wallet standard defines. A combined Ironwood
  variant with ZIP 231's encoding, in which every Ironwood transaction carries
  the field ([Relationship to other proposals]), would need to allow
  `deliveryLen = 0` again, since it would be the only way to send Ironwood
  actions without entries.
* **Allowed lengths or buckets (open).** Restricting `deliveryLen` to a small set
  (for example 32, 1,120, 1,600 and 2,048) would reduce the number of distinct
  fingerprints. Each new size would need a network upgrade, and payloads between
  buckets would be padded.

A weaker option, which this ZIP does not propose, is relay policy: nodes could
relay only transactions whose `deliveryLen` is one that a wallet standard uses.
Miners could still include other lengths, so this would make a deviation
deliberate rather than impossible.

## Separate bundle type rather than a variant

The delivery entries could instead form a new effecting-only bundle type, with
no value pool delta and no authorizing data, whose entry $i$ belongs to action
$i$ of the transaction's Ironwood bundle. This ZIP does not take that approach.

ZIP 248 uses a bundle type to identify the protocol or value pool a bundle
operates on, and a bundle variant to identify a version of that protocol that
evolves it while affecting the same value pool [^zip-0248]. This ZIP changes
what each Ironwood action carries, which is a new version of the Ironwood
encoding, so it is a variant of the Ironwood bundle type.

A separate bundle type would fit poorly:

* Each entry has meaning only beside one Ironwood action. A separate bundle would
  split each action's data across two bundles, linked by position.
* It would need a rule spanning two bundles: the number of entries equals the
  number of Ironwood actions, and an Ironwood bundle is present whenever the
  delivery bundle is. ZIP 248 otherwise validates bundles largely on their own.
  ZIP 231's Memos bundle, the closest precedent, has no such rule, because memos
  are located by a key in the note plaintext rather than by position.
* The Ironwood effects digest would no longer cover all of its actions' data,
  and signers or PCZT tooling reviewing the Ironwood bundle would need to read a
  second bundle to see each action's entry.
* Extending the field to another pool would need another bundle type, or a pool
  selector inside this one.

Its main benefit would be composition: because each map is keyed by
`bundleType` alone, the field could accompany any Ironwood variant, so
independent changes to the Ironwood action encoding would not need combined
variants. A wallet that does not recognize the new type could also still decode
variant 0 Ironwood actions. Both benefits become small only once ZIP 231's
Ironwood encoding is deployed, since ZIP 231 changes the action encoding itself
([Relationship to other proposals]). Until wallets upgrade, the cost of the
variant is the one [Deployment] describes: wallets and light-client servers that
have not implemented it do not see even ECDH-only payments in its bundles. A
further cost is that every spend authorization signature and binding signature
in the bundle commits to $\mathsf{IronwoodDeliveryVariant}$
([Binding of delivery bytes]), so every signer needs new code to sign for it. A
separate bundle type would share this cost unless signers could treat its digest
as opaque, because signatures commit to the delivery bytes through the
transaction identifier under either design.
The anonymity set split and the light-client consequences would be the same as
for the variant.

## Rationale for the digest shape

The delivery entries are hashed into a separate leaf appended after the flags,
rather than inserted into each action and into the compact digest as in the
upstream draft [^full-pq]. As a result the three action digests are
computed identically for both variants, the first three fields of the effecting
data are byte-identical to variant 0, and a parser written for variant 0 can
read the actions of this variant by stopping before `deliveryLen`.

ZIP 248's compact digest lets a light client verify the compact part of each
action against the transaction identifier given the other digests. In the
upstream draft the KEM ciphertext is in the compact digest, so a client verifying
compact data receives it as part of that data. Under this ZIP, a client that
needs an entry to trial-decrypt a hybrid note receives it separately. Each entry
is therefore hashed on its own, and the leaf hashes the entry hashes, as ZIP 231
does for memo chunks [^zip-0231]. A client can authenticate one entry given
`deliveryLen`, the 32-byte hashes of the other entries of its bundle and the
digests ZIP 248 already uses for compact data, without fetching the other
entries. A node can drop entries one at a time and keep their hashes
([Pruning delivery entries]). With a flat hash over all entries, either would
need every entry of the bundle.
The cost is about one extra BLAKE2b compression per action: each entry's hash is
finalized separately, and the outer hash reads 32 more bytes per action. The leaf
also hashes the encoded `deliveryLen`, so that it commits to every field of the
effecting data even when entries have been dropped.

How much this matters depends on whether light clients authenticate the data
they receive against transaction identifiers, which the light-client protocol
extension would need to decide. That extension is open. Binding each entry into
the note key, as recommended in [Wallet guidance], makes an altered entry fail
decryption even when it is not authenticated.

No digest shape lets a client authenticate part of an entry, such as a discovery
tag at its start, without the rest of that entry, because consensus does not
know where the part ends. A scheme in which clients download a short tag for
every action and fetch the rest only for candidate matches therefore gets no
authenticated tag from this design. A consensus-visible split of each entry into
a short fixed-size hint and a body, hashed separately, would provide one, at the
cost of fixing the hint's size in consensus. Since it changes the encoding,
adding it later would need another variant. It is listed in [Open Issues].

Placing delivery bytes in authorizing data was also considered. Its advantage,
that nodes could prune them, is available without it ([Pruning delivery entries]).
In authorizing data the bytes would no longer be part of the transaction
identifier or committed to by signatures, and a relaying party could replace
them without invalidating the transaction, causing recipients to miss payments.

The effects digest of this variant reuses the personalization `ZTxIdIronwd_Hash`
of variant 0 intentionally: the construction is the variant 0 construction with
one leaf appended, so implementations can share code. Domain separation does
not rely on the personalization, because T.3 commits to the `bundleVariant`
alongside each digest and the two preimages have different lengths (129 and 97
bytes).

## Sizes and resource growth

The table below shows example entry lengths. The examples are illustrative; this
ZIP does not define their contents. Besides `deliveryLen` bytes per action, a
bundle carries one `compactSize` encoding of `deliveryLen`, which is 3 bytes for
every length from 253 to 2,048.

| `deliveryLen` | Example content |
|--------------:|-----------------|
| 32 | A 32-byte tag alone, for example a later payment under a PIR-lookup design |
| 1,088 | An ML-KEM-768 ciphertext [^fips-203] or a Xiphos-768 ciphertext [^xiphos] |
| 1,120 | An ML-KEM-768 ciphertext and a 32-byte tag |
| 1,132 | An ML-KEM-768 ciphertext and a 44-byte scanning hint |
| 1,568 | An ML-KEM-1024 ciphertext |
| 1,600 | An ML-KEM-1024 ciphertext and a 32-byte tag |
| 2,048 | The maximum, $\mathsf{MAX\_DELIVERY\_LEN}$ |

An Ironwood action of variant 0 occupies 3,158 bytes, excluding per-bundle
fields: 820 bytes of effecting data, 2,272 bytes of proof and a 66-byte spend
authorization signature including its `sighashInfo`. ZIP 248 lets a node prune
the proof and signature after validation while it keeps the effecting data
[^zip-0248], so the 820 bytes are what a node cannot prune. A node that keeps
the delivery entries ([Pruning delivery entries]) adds `deliveryLen` bytes to
them: 2.3 times as much data per action with a 1,088-byte entry and 3.5 times
with a 2,048-byte entry. The next table shows this, the smaller increase relative
to a whole action including its proof and signature, and the compact data per
action if the entry is sent with the 148 bytes that compact blocks carry today.

| `deliveryLen` | Effecting data per action (bytes) | Relative to 820 bytes | Increase of a whole action (3,158 bytes) | Compact data per action (bytes) | Relative to 148 bytes |
|------:|------:|------:|------:|------:|------:|
| 32 | 852 | 1.04 times | 1.0% | 180 | 1.2 times |
| 1,088 | 1,908 | 2.33 times | 34.5% | 1,236 | 8.4 times |
| 1,120 | 1,940 | 2.37 times | 35.5% | 1,268 | 8.6 times |
| 1,132 | 1,952 | 2.38 times | 35.8% | 1,280 | 8.6 times |
| 1,568 | 2,388 | 2.91 times | 49.7% | 1,716 | 11.6 times |
| 1,600 | 2,420 | 2.95 times | 50.7% | 1,748 | 11.8 times |
| 2,048 | 2,868 | 3.50 times | 64.9% | 2,196 | 14.8 times |

The ZIP 218 action limits [^zip-0218] bound Ironwood data per block. A block
holds at most 330 Ironwood actions ($\mathsf{OrchardProtocolBlockActionLimit}$),
and those actions also use up the global shielded budget of 330 units shared
with the Orchard and Sapling pools. At the 25-second block target spacing there
are $86{,}400 / 25 = 3{,}456$ blocks per day, so at most
$330 \times 3{,}456 = 1{,}140{,}480$ Ironwood actions per day. The worst cases,
excluding per-transaction and per-bundle overhead (for delivery entries, at most
3 bytes per bundle), are:

| `deliveryLen` | Ironwood actions per block (bytes) | Added delivery bytes per day | Light-client download per day if every entry is fetched |
|--------------:|-----------------------------------:|-----------------------------:|--------------------------------------------------------:|
| none (variant 0) | $330 \times 3{,}158 = 1{,}042{,}140$ | 0 | $330 \times 148 \times 3{,}456 \approx 168.79$ MB |
| 1,088 | $330 \times 4{,}246 = 1{,}401{,}180$ | $330 \times 1{,}088 \times 3{,}456 \approx 1.241$ GB | $330 \times 1{,}236 \times 3{,}456 \approx 1.410$ GB |
| 2,048 | $330 \times 5{,}206 = 1{,}717{,}980$ | $330 \times 2{,}048 \times 3{,}456 \approx 2.336$ GB | $330 \times 2{,}196 \times 3{,}456 \approx 2.504$ GB |

These figures are upper bounds, reached with few, large transactions. The
2,000,000-byte block size limit can also bind for blocks of small transactions,
because each bundle also carries a 2,720-byte proof base, an anchor, a binding
signature and its map entries: 165 two-action transactions with 2,048-byte
entries would need at least
$165 \times (2 \times 5{,}206 + 2{,}720) = 2{,}166{,}780$ bytes, and one-action
transactions reach the limit with entries of under about 180 bytes. At the maximum entry
size, the chain can grow by about 2.34 GB of delivery bytes per day, or about
853 GB per year ($2{,}335{,}703{,}040 \times 365$ bytes), for nodes that keep
the entries. The light-client figures exclude compact block headers, which ZIP
218 counts at about 0.31 MB per day. Validation hashes each entry once and the
entry hashes once more; the main costs are bandwidth and storage.

## Choice of the length bound

2,048 bytes holds an ML-KEM-1024 ciphertext (1,568 bytes) with 480 bytes left for
tags, hints or other metadata, so a wallet standard can move from ML-KEM-768 to
ML-KEM-1024 without a network upgrade. The value is an engineering proposal. It
needs a resource analysis of mempool memory, relay bandwidth, storage and
light-client bandwidth before it is fixed. Through the ZIP 218 action limits, the
entries in a block are bounded by $330 \times 2{,}048 = 675{,}840$ bytes, plus at
most 3 bytes of encoded `deliveryLen` for each bundle. This ZIP adds no separate
limit on delivery bytes per transaction or per bundle; whether one is needed is
open.

The bound does not cover every candidate scheme. HQC, the code-based KEM that
NIST selected for standardization in 2025 [^nist-ir-8545], has a 4,433-byte
ciphertext at its lowest security level [^hqc]. Moving to such a scheme would
need a new variant and a network upgrade, so the agility this ZIP argues for
extends only to lattice-based KEMs of the sizes in [Sizes and resource growth].

Smaller bounds trade that agility for a lower worst case. Under the ZIP 218
action limits:

| $\mathsf{MAX\_DELIVERY\_LEN}$ | Largest content it holds | Delivery bytes per block, worst case | Added delivery bytes per day, worst case |
|------:|------------------------------------------|--------:|----------------------------:|
| 1,120 | An ML-KEM-768 or Xiphos-768 ciphertext and a 32-byte tag | 369,600 | about 1.277 GB (45% less) |
| 1,600 | An ML-KEM-1024 ciphertext and a 32-byte tag | 528,000 | about 1.825 GB (22% less) |
| 2,048 | An ML-KEM-1024 ciphertext and 480 further bytes | 675,840 | about 2.336 GB |

Most of the space above the length that wallets use is idle. If wallets agree on
one length ([Wallet-level mitigations and their costs]), for example 1,088 or
1,120 bytes for an ML-KEM-768 scheme, the bytes between that length and the
bound buy only the option of a later migration, while a
sender that fills them pays one logical action for each started 272 bytes per
action ([Rationale for the fee]).

The value 2,048 has no meaning in the encoding: every length from 253 to 65,535
takes the same 3-byte `compactSize` encoding.

## Rationale for excluding coinbase transactions

ZIP 213 requires that shielded coinbase outputs can be decrypted with the
all-zero outgoing viewing key [^zip-0213], which makes coinbase notes readable
by anyone. A validator checks this using the ECDH-based note encryption. If a
coinbase action's note key depended on a KEM secret, the check would fail, and a
hybrid scheme would in any case add no confidentiality to a note that consensus
requires to be publicly decryptable. Excluding the variant from coinbase
transactions keeps consensus independent of delivery bytes in the one place
where consensus still decrypts notes. The cost is that miners cannot receive
coinbase outputs through a hybrid scheme or use delivery bytes in coinbase
transactions, for example to help a hybrid-only wallet discover a coinbase
output, and that a recipient that declines ECDH-only payments at hybrid
addresses has to make an exception for coinbase outputs ([Wallet guidance]). If
ZIP 2004 [^zip-2004] is deployed, this exclusion could be reconsidered.

## No change to the proof statement

The proof's public inputs do not include delivery bytes, so a change to the
delivery bytes does not require a new proof. It does change the transaction
identifier and therefore every signature digest, so every signature must be
produced again. A proposed future proof statement, referred to as Hinoki, has no
public specification yet. If that statement or another one is bound to the
signature digest, it would need to be regenerated when delivery bytes change,
even though it has no constraints that depend on encryption.

## Rationale for the fee

ZIP 317 [^zip-0317] charges Ironwood by the number of actions, not by bytes.
Without a change, two transactions with the same number of Ironwood actions
could differ by up to 2,048 bytes per action, about 65% of the size of an action
of variant 0, at the same price. Actions already carry about 660 sender-chosen
bytes: consensus does not check that `encCiphertext` (580 bytes) and
`outCiphertext` (80 bytes) of a non-coinbase action are encryptions of anything.
Free delivery bytes would let each action carry up to 2,708 such bytes, about
4.1 times as many, for one marginal fee.

[Changes to ZIP 317] therefore counts each started 272 bytes of an entry, per
action, as one logical action, the unit in which ZIP 231 charges for memo chunks
[^zip-0231]. With the marginal fee of 1,000 zatoshis per logical action set by
Revision 2 of ZIP 317 (proposed in ZIP 2009 [^zip-2009]):

* delivery bytes cost about $1{,}000 / 272 \approx 3.68$ zatoshis per byte when
  they fill whole chunks, the same as ZIP 231 memo chunks, against about
  $1{,}000 / 3{,}158 \approx 0.32$ zatoshis per byte for a whole variant 0
  action;
* an action with a 1,088-byte entry, exactly 4 chunks, counts as 5 logical
  actions, 5,000 zatoshis, instead of 1;
* filling every block with 330 actions carrying 2,048-byte entries, 9 logical
  actions each, costs about
  $330 \times 9 \times 3{,}456 \times 1{,}000 = 10{,}264{,}320{,}000$ zatoshis,
  about 102.6 ZEC per day, against about 11.4 ZEC per day to fill every block
  with variant 0 actions.

The contribution has no free allowance, unlike the two free memo chunks of ZIP
231: every action of this variant carries an entry, and variant 0 remains
available, at the old price, for transactions that need none. ZIP 317's minimum
of $\mathit{grace\_actions} = 2$ logical actions absorbs it in one case: a
transaction whose only logical action is one Ironwood action, with an entry of
at most 272 bytes, counts as $1 + 1 = 2$ logical actions and pays the same fee
as with variant 0. The contribution changes only the conventional fee and the
ZIP 317 relay and block-production rules that use logical actions. The ZIP 218
action limits count actions, not logical actions, and are unchanged.

## Relationship to other proposals

* **ZIP 231.** ZIP 231 [^zip-0231] defines an Ironwood encoding with a 100-byte
  `encCiphertext` and leaves its variant number TBD; ZIP 248's table of potential
  future bundle types lists it provisionally as variant 1. ZIP 248 allows one
  variant per bundle type in a transaction, so a transaction cannot use both ZIP
  231's Ironwood encoding and this ZIP's delivery field unless a combined variant
  is defined. Independent changes to the Ironwood action encoding that remain
  separately selectable can double the number of variants; a single cumulative
  variant per network upgrade avoids that. If both are deployed in the same
  network upgrade, the delivery field could be defined as part of the post-ZIP
  231 encoding, as one combined Ironwood variant in which every action carries
  an entry. Every wallet using that variant would then carry the field, so its
  use would no longer divide the variant's users, at the cost of tying the two
  proposals' schedules together.
* **ZIP 2004.** ZIP 2004 [^zip-2004] removes consensus dependence on note
  encryption for coinbase outputs. This ZIP follows the same principle for the
  new field.
* **ZIP 2005.** ZIP 2005 [^zip-2005] keeps Ironwood funds recoverable after a
  discrete-logarithm-breaking attack. It does not hide note contents from an
  adversary who knows the recipient's address. Hybrid payments carried in this
  field address that gap and are complementary to ZIP 2005.
* **Full post-quantum privacy draft.** The upstream draft [^full-pq] specifies
  hybrid note encryption with Xiphos [^xiphos] and new variants with a fixed
  field for both the Sapling bundle (type 2) and the Ironwood bundle. Its
  1,088-byte Ironwood ciphertext fits in a delivery entry, so its Ironwood scheme
  could be carried in this field by a wallet standard, with the differences in
  length policy and digest placement described above. Its hybrid Sapling
  payments cannot be carried here, since this field exists only for Ironwood.
  Its approach of filling conventional outputs with random bytes corresponds to
  filler entries under this ZIP, subject to the indistinguishability question in
  [Wallet-level mitigations and their costs].

# Security Considerations

## Integrity of delivery bytes

Delivery bytes are effecting data. A party that does not hold the signing keys
cannot change them without changing the transaction identifier and invalidating
every signature. This protects recipients from a relaying party that replaces
the bytes to make a payment undiscoverable.

Entries are public and can be copied verbatim into other actions or other
transactions. An entry delivered separately from its transaction, for example by
a light-client server, can be authenticated only if the client also receives the
hashes of the other entries of its bundle and the other digests of the
transaction identifier, and checks them against a transaction identifier it
trusts. If the note key derivation does not bind the entry to its action, a
copied or misdelivered entry could be attributed to the wrong action. The upstream
draft's hybrid KDF hashes the ECDH shared secret, `ephemeralKey` and the KEM
shared secret, but not the ciphertext [^full-pq]; Xiphos derives its shared
secret from a hash of the ciphertext [^xiphos], so that construction binds the
ciphertext indirectly and the action through `ephemeralKey`, but not other entry
bytes such as tags. The wallet guidance therefore recommends binding the full
entry, `ephemeralKey` and `cmx` into the note key.

## Consensus independence and parsing

Consensus performs no cryptographic operation on delivery bytes. The security of
consensus therefore does not depend on the security of any wallet scheme, and a
broken wallet scheme cannot make an invalid transaction valid. Parsing is bounded:
each bundle has one canonical length of at most three bytes, each entry has 1 to
2,048 bytes, and a zero or oversize length is rejected before any entry is read.

## Capabilities given to senders

A sender could already send a note that the recipient cannot decrypt. This field
gives a sender three further capabilities against recipients:

* forcing decapsulation work on every recipient that scans with a KEM key, as
  described in [Recipient scanning cost];
* triggering network reactions, such as fetches or PIR queries, from recipients
  whose key or tag rule the sender knows, as described in
  [Sender-chosen metadata and reactions];
* attaching public metadata to its outputs that the recipient cannot remove.

## Recipient scanning cost

A recipient wallet using a hybrid scheme performs a KEM decapsulation for each
action, for each KEM secret key it scans with, unless the scheme lets it skip
actions cheaply. The upstream draft requires this for every output: in its
words, "Neither success nor failure of conventional decryption permits skipping
a hybrid trial" [^full-pq]. Any sender can fill actions with entries that a
recipient must process. At the ZIP 218 limits, at most 1,140,480 Ironwood actions
per day ($330 \times 3{,}456$) can reach a recipient, which gives at most
1,140,480 decapsulations per day per scanning key, or 2,280,960 for a wallet that
scans with an external and an internal key, as ZIP 218 assumes for trial
decryption. Schemes with short tags or hints can reduce the number of
decapsulations to the candidates, at a cost that depends on their false-positive
rate. Decapsulation time on desktop and mobile devices needs benchmarking before
this cost can be judged.

## Chosen-ciphertext behaviour

Senders choose the ciphertexts that recipients decapsulate. A KEM that is not
secure against chosen-ciphertext attacks, or a recipient whose fetches, queries
or timing reveal whether decapsulation and decryption succeeded, could leak
information about the recipient's secret key to the sender. Constructions that
defer the Fujisaki-Okamoto re-encryption check until after the note is decrypted,
such as diversified ML-KEM designs and Xiphos [^xiphos], need this argued
explicitly; the Xiphos draft states that the security of its composition,
including chosen-ciphertext behaviour, has not been established.

## Signers that do not construct entries

A hardware wallet, or a co-signer in a multi-party flow, signs a transaction
whose delivery entries were constructed by another device. Such a signer cannot
check that an entry is a correct encapsulation to the intended recipient. A
compromised host can make a payment undiscoverable, or encapsulate to a key the
attacker controls, which restores the harvest-now-decrypt-later exposure that the
hybrid scheme was meant to remove. The signature still commits to the entries,
so the signer approves whatever the host constructed. The PCZT format that such
signers use has no field for delivery entries yet ([Open Issues]).

## Public data on chain

Delivery bytes are public and remain on chain. Unlike memos, which are encrypted
and limited to 512 bytes per action, they can carry up to 2,048 unencrypted bytes
per action. A node can drop them after validation ([Pruning delivery entries]),
but nodes that serve full transactions keep them. Together with the roughly 660
unchecked bytes already in each action, this makes it cheaper to store arbitrary
data, including unwanted content, in the copies of the chain that full nodes keep.
The fee in [Changes to ZIP 317] charges for delivery bytes at the rate ZIP 231
charges for memo chunks ([Rationale for the fee]).

# Deployment

This ZIP is proposed for activation in NU9, on Mainnet and Testnet, after ZIP
248, which introduces v7 transactions in NU8. Activation heights and the NU9
consensus branch ID are defined by the NU9 deployment specification. Before
activation, transactions using the variant are invalid. Nodes need consistent
activation checks in block validation, mempool admission and block template
construction, including after a chain reorganization across the activation
height.

Wallets, light-client servers and other clients need to parse the variant by NU9
activation. A client that does not recognize the variant can still parse the
transaction and identify the affected pool, as ZIP 248 provides, and needs a
supplied effects digest to compute the transaction identifier. It cannot read
the bundle's actions at all, because ZIP 248 parsers treat the payload of an
unrecognized variant as opaque bytes. That includes ordinary ECDH-only payments
carried in an Ironwood delivery bundle: a wallet that has not implemented this
variant does not see them until it does. A light-client server that cannot parse
the variant cannot produce compact data for its actions, so the light wallets
that use it miss even ECDH-only payments in such bundles. A wallet standard that
asks senders to use the variant for every payment, including payments to legacy
recipients ([Transaction version as a distinguisher]), has this cost while
wallets upgrade.

Older transaction formats, and variant 0 of the Ironwood bundle, remain valid
for the Ironwood pool after NU9. Use of this variant is therefore itself visible
([Splitting the Ironwood anonymity set]). Retiring the older formats for the pool
at a later network upgrade would remove that distinguisher; it is a separate
decision that this ZIP does not make.

# Reference implementation

Placeholder values for testing, which this ZIP does not propose for assignment:
the `bundleVariant` value 2, because ZIP 248 provisionally assigns Ironwood
variant 1 to ZIP 231, and the NU9 consensus branch ID `0x3d9f4c21`, on regtest
only. No Mainnet or Testnet activation heights are defined.

# Test Vectors

## Delivery digest vectors

Each vector gives `deliveryLen`, the entries in action order, and the digests
computed as in [Delivery digest]. Entries and digests are hexadecimal; digests
are in the byte order BLAKE2b outputs them.

* `deliveryLen` = 1, one entry `ab`:
  * `entry_hash[0]` = `b8d271ecacce6799b1253cee23fe8701771853a92df0c954bd0a9d028dac609e`
  * `ironwood_delivery_digest` = `3f34e9506914b36b396c41323e00c2517383266491ee12c0277a88c615e2416d`
* `deliveryLen` = 3, entries `000102` and `030405`:
  * `ironwood_delivery_digest` = `bf56ab306f1f3984a3668d490a7a6471d85b29d080f2bf7fd5049dbd58bbe1d6`
* `deliveryLen` = 1,088, one entry of 1,088 bytes of `01` and one of 1,088 bytes of `02`:
  * `ironwood_delivery_digest` = `5b7ce30209d3db918e8caa262edfcf80ead3c5bc5790017663f34d6aded9c9b1`

## Whole-transaction vectors

Four v7 transactions carry this variant, each with two Ironwood actions, under
the placeholder consensus branch ID `0x3d9f4c21`. Vectors 1 and 4 also carry
transparent, Sapling and Orchard bundles; vectors 2 and 3 carry a transparent
bundle. Digests are hexadecimal, in the byte order BLAKE2b outputs them.

| | `deliveryLen` | `ironwood_delivery_digest` | Ironwood effects digest | Transaction ID digest |
|---|---|---|---|---|
| 1 | 2,048 | `27ebb3ef7c5882cfc56dfaefa599ee27642ecf7a758f1d2d76304bfe91464485` | `56e97af427b77764103f2255dbc726af5a4c91b95e8277b3bbe50c71945102f1` | `c4f39e8a1fb0926573f382e9e91641b2d678c4bf6c6298da64ae19efba987e36` |
| 2 | 1 | `af6a77af2eda61c87c6651f6bd4ef8598892ae1e0de4df0794fab61cd26adbd3` | `d0daff304d855553f8ebbbcf64502538cb764439c7e5e8a05e96d8212fb9b1f0` | `b6a1f0cc578b8615a43205527fa666f2eed111d856ea25e57e5c8536da07dd5b` |
| 3 | 253 | `f27e8932fd8d6dc085abbe6c076cfe6ffa5ad452a9720eb3ee5ead1787269790` | `349d764118b06839deb4acbea33805f007c157b5778fcfb76e86008abe1f607e` | `74288e8a3de876b52b96e6479083b7d542179ebc399f8f5f76f28311084d0f01` |
| 4 | 1,088 | `5d96ae9f301e3604af4b56f97eeb68524ab59107dfac1f441e233d69992d56fe` | `3232bfc2182cfa7e03d6d6ffb42fe4db40a4ca76d3bad22677bd0c383a08e90b` | `13e431f3049f5a64071c9ad566c5c512ff3e512468637d8f2671ea0c3e9b5be0` |

The transactions are between 9,874 and 25,491 bytes long and are not reproduced
here. These vectors exercise encoding and digests only: their proofs and
signatures do not verify. They will change when the variant number and the
consensus branch ID are assigned.

# Open Issues

* Whether to fix one length, or a small set of allowed lengths, in consensus
  instead of a bound, and whether agility is worth the fingerprinting risk
  ([Bounded variable length versus a fixed length],
  [Consensus options that reduce fingerprinting]).
* Whether wallet standards should use v7 and this variant for every Ironwood
  transaction, departing from ZIP 248's oldest-format recommendation and paying
  the fee of filled entries on transactions that pay only legacy recipients
  ([Transaction version as a distinguisher],
  [Wallet-level mitigations and their costs]).
* Whether wallet standards should require genuine ciphertexts as filler, which
  cost a key generation and an encapsulation per filler entry, or define an
  encoding of ciphertexts to uniform strings so that random bytes can serve as
  filler. Random filler is distinguishable from ML-KEM-768 ciphertexts; whether
  it is distinguishable from Xiphos ciphertexts is not established
  ([Wallet-level mitigations and their costs]).
* Without a public type code, how a recipient that accepts several schemes
  determines which one an entry uses: one trial per accepted scheme for each
  action, an identifier inside encrypted data, or another method
  ([Wallet-level mitigations and their costs]).
* How a recipient detects ECDH-only payments to addresses that identify a hybrid
  scheme, which consensus cannot prevent: for example by checking a stored list
  of the addresses it issued as hybrid, which a restore from seed loses, or by
  deriving hybrid addresses from keys that ECDH-only decryption does not use
  ([Silent fallback and legacy exposure]).
* Whether an identifier of the scheme should be an input to the derivation of
  the note encryption key, so that a sender and recipient that assume different
  schemes fail to decrypt rather than misinterpret an entry.
* Whether entries should be masked under a key that the recipient can derive
  before interpreting them, for example from the ECDH shared secret, so that
  entries of every scheme and filler look alike, and what such masking reveals
  to an adversary who later breaks ECDH.
* Whether to split each entry, in consensus, into a short fixed-size hint and a
  body hashed into separate leaves, so that a client can authenticate a hint
  without fetching the body ([Rationale for the digest shape]).
* Whether the ZIP Editors prefer a distinct personalization for the effects
  digest of this variant ([Rationale for the digest shape]).
* Resource analysis for $\mathsf{MAX\_DELIVERY\_LEN} = 2048$, including whether
  a smaller bound such as 1,120 or 1,600 suffices, and whether a per-bundle or
  per-transaction limit is needed ([Choice of the length bound]).
* Recipient scanning cost at the ZIP 218 limits, and decapsulation benchmarks on
  desktop and mobile devices ([Recipient scanning cost]).
* Arbitrary public data on chain and the associated content and spam concerns
  ([Public data on chain]).
* Whether the fee for delivery bytes should use a chunk size other than ZIP 231's
  272 bytes, or a free allowance ([Rationale for the fee]).
* Block size, bandwidth and storage growth ([Sizes and resource growth]).
* A pruning policy for delivery entries, and how a pruned transaction is
  represented in the network protocol ([Pruning delivery entries]).
* The variant number, and whether the delivery field should be a standalone
  Ironwood variant or part of one combined variant with ZIP 231's Ironwood
  encoding if both are deployed in the same network upgrade
  ([Relationship to other proposals]).
* Whether the scheme of the full post-quantum privacy draft should be carried in
  this field ([Relationship to other proposals]).
* The cost of excluding coinbase transactions, and whether ZIP 2004 changes it
  ([Rationale for excluding coinbase transactions]).
* Regeneration of a future proof bound to the signature digest when delivery
  bytes change, including the proposed statement referred to as Hinoki, which
  has no public specification yet ([No change to the proof statement]).
* Who decides which wallet standards exist and how many may be in use at once.
  More standards let wallets move between schemes, but each distinct entry
  length splits the Ironwood anonymity set
  ([Wallet-level mitigations and their costs],
  [Consensus options that reduce fingerprinting]).
* Whether a wallet-level type-code registry should exist, and where. It is out
  of scope for consensus, and public type codes harm privacy.
* The light-client protocol extension for delivery entries, which servers learn
  what, and whether ZIP 218's action limits should account for clients that fetch
  every entry ([Light clients]).
* The PCZT format, which hardware wallets and multi-party signing use, has no
  field for delivery entries. Wallet tooling
  needs to add one before such signers can produce transactions with this
  variant ([Signers that do not construct entries]).
* Recovery from seed and handling of missed payments, which wallet standards
  need to address and this field does not.
* Viewing keys for schemes that add a secret: a KEM decapsulation key cannot be
  derived from the incoming viewing key alone, so a holder of only that key
  cannot find notes sent under a hybrid scheme. A standard can derive the KEM key
  from the full viewing key, as the full post-quantum privacy draft does in its
  section 'PQ-private key trees' [^full-pq], or from the spending key, as the
  hybrid ML-KEM-768 draft does [^hybrid-mlkem768]; the first keeps viewing keys
  as they are, and the second keeps the KEM key independent of the full viewing
  key that wallets share, at the cost that the full viewing key alone no longer
  finds or reads hybrid notes. The open question is what each kind
  of viewing key carries, including how a holder of an outgoing viewing key
  recovers hybrid notes the wallet sent ([Wallet guidance]).

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later](protocol/protocol.pdf)

[^protocol-networks]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3]. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^protocol-inband]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3]. In-band secret distribution (Sapling and Orchard)](protocol/protocol.pdf#saplingandorchardinband)

[^zip-0200]: [ZIP 200: Network Upgrade Mechanism](zip-0200.rst)

[^zip-0213]: [ZIP 213: Shielded Coinbase](zip-0213.rst)

[^zip-0218]: [ZIP 218: 25-second Block Target Spacing. Section 'Shielded pool action limits'.](zip-0218.md)

[^zip-0218-bandwidth]: [ZIP 218: 25-second Block Target Spacing. Section 'Shielded sync bandwidth analysis'.](zip-0218.md)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0231]: [ZIP 231: Memo Bundles](zip-0231.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0307]: [ZIP 307: Light Client Protocol for Payment Detection](zip-0307.rst)

[^zip-0317]: [ZIP 317: Proportional Transfer Fee Mechanism](zip-0317.rst)

[^zip-2004]: [ZIP 2004: Remove the dependency of consensus on note encryption](zip-2004.rst)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^zip-2006]: [ZIP 2006: Restricting Transfers into the Orchard Pool](zip-2006.md)

[^zip-2009]: [ZIP 2009: Reduce Marginal Fee to 1000 Zatoshis and Raise the Weight Ratio Cap to 10](zip-2009.md)

[^fips-203]: [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard. August 2024.](https://doi.org/10.6028/NIST.FIPS.203)

[^nist-ir-8545]: [NIST IR 8545: Status Report on the Fourth Round of the NIST Post-Quantum Cryptography Standardization Process. March 2025.](https://doi.org/10.6028/NIST.IR.8545)

[^hqc]: [HQC: Hamming Quasi-Cyclic. Sizes table, parameter set HQC-1.](https://pqc-hqc.org/)

[^full-pq]: [Draft ZIP: Full Post-Quantum Privacy. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-full-pq-privacy.md)

[^hybrid-mlkem768]: [Draft ZIP: Ironwood Hybrid ML-KEM-768 Note Delivery](draft-valargroup-ironwood-hybrid-mlkem768.md)

[^kopis]: [C2SP: Kopis KEM, version 1.0.0](https://c2sp.org/kopis@v1.0.0)

[^xiphos]: [Draft ZIP: Xiphos: Diversifiable Kopis. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-xiphos.md)
