    ZIP: Unassigned
    Title: Ironwood Opaque Delivery Field
    Owners: Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Consensus / Wallet
    Updates: ZIP 248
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

: The bytes attached to one action of an Ironwood delivery bundle: a length
  `deliveryLen` and `deliveryLen` bytes of content. `vDelivery` is the
  sequence of delivery entries of a bundle.

Delivery bytes

: The content bytes of a delivery entry, excluding its length prefix.

Wallet standard

: A specification, outside consensus, that defines how wallets construct and
  interpret delivery bytes. This ZIP does not define any wallet standard.

Hybrid payment

: A payment whose note encryption key is derived from both the existing
  elliptic-curve Diffie-Hellman (ECDH) shared secret and a shared secret from a
  post-quantum key encapsulation mechanism (KEM), for example ML-KEM-768
  [^fips-203]. Used in this ZIP only as a motivating example.

Legacy recipient

: A recipient whose address supports only ECDH note encryption.

Non-payment action

: An action that pays no external recipient, such as a dummy action or an
  action whose output is change returned to the sender.

The following notation is used. $\mathsf{MAX\_DELIVERY\_LEN} = 2048$.
`compactSize` is the variable-length integer encoding used by ZIP 248. `||`
denotes byte concatenation. `BLAKE2b-256(p, x)` denotes the 32-byte BLAKE2b
hash of `x` with the 16-byte personalization `p`, as in ZIP 248.

# Abstract

This ZIP registers a new variant of the ZIP 248 Ironwood bundle for v7
transactions, to activate in NU9. The variant appends one opaque, length-prefixed
byte string, the delivery entry, to each Ironwood action. Each entry holds up to
2,048 bytes. Consensus checks only the encoding and the length bound and does
not interpret the contents. The entries are committed to by the transaction
identifier and therefore by every signature in the transaction. The proof
statement, note commitments, nullifiers and value balance are unchanged.

The purpose is to let wallets adopt new ways to encrypt and discover payments
without a network upgrade for each scheme. The first intended use is hybrid
payments, in which the note encryption key also depends on an ML-KEM
shared secret. The ZIP is agnostic to the scheme and permits arbitrary
wallet-defined contents.

The bytes are public. Their length and structure can fingerprint wallet
software, distinguish hybrid from legacy recipients, and distinguish payments
from non-payment actions. Using the variant at all separates its users from
users of the existing Ironwood variant and of v6 transactions. Senders gain a
public metadata channel and can impose decapsulation work on recipients. This
ZIP documents these costs, the wallet-level mitigations, and consensus-level
alternatives that remain open.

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
* Xiphos-768 [^xiphos], a diversifiable KEM with a 1,088-byte ciphertext.

None of these designs has been selected or analyzed to the point where its
encoding could be fixed in consensus.

Consensus does not need to understand note encryption to validate a transaction:
the Ironwood circuit checks note commitments and never decrypts notes. ZIP 2004
[^zip-2004] states the same principle and notes that it allows note encryption
to change outside network upgrades. The only consensus dependence on note
encryption that remains, the decryptability of shielded coinbase outputs
[^zip-0213], does not apply to non-coinbase transactions.

This ZIP therefore adds a bounded, opaque, per-action byte field that consensus
commits to but does not interpret. Wallet standards define what goes in it.
In the first intended use, hybrid payments, the note encryption key is derived
from both the ECDH and an ML-KEM-768 shared secret, and the 1,088-byte KEM
ciphertext is carried in the delivery entry. The design aim is that breaking
ECDH alone leaves note contents private. Payments to legacy recipients remain
ECDH-only. The length bound is sized for an ML-KEM-1024 ciphertext (1,568 bytes)
plus tags or metadata.

# Privacy Implications

Delivery bytes are public, unencrypted at the consensus layer, and permanently
stored by every full node. The privacy properties of any scheme carried in them
depend on the wallet standard. This section describes what the field can reveal
and what this ZIP leaves to wallet standards. Effects on recipients' resources
and on signers are described in [Security Considerations].

## Public length and structure

The length of each entry, any public type code, and any recognizable structure
can identify:

* the wallet software or wallet standard that created the transaction, and the
  scheme it uses;
* whether a payment is to a hybrid recipient or a legacy recipient;
* whether a payment is a first contact or a later payment, under designs such as
  PIR lookup in which later payments omit the KEM ciphertext;
* within one transaction, which action carries the payment and which are
  non-payment actions, when entries have different lengths.

Consensus permits any length from 0 to 2,048 bytes and so cannot prevent these
distinctions. The privacy of the field depends on wallets following a common
standard.

## Splitting the Ironwood anonymity set

The `bundleVariant` of each bundle is public. A transaction using the Ironwood
delivery bundle is distinguishable from one using variant 0 of the Ironwood
bundle, even when every entry is empty. Until adoption is uniform across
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

A wallet standard that asks wallets to fill every entry, including those for
legacy recipients, so that hybrid payments do not stand out, implies using v7
and the delivery variant for transactions that do not otherwise need them. That
departs from ZIP 248's recommendation. Which of the two a wallet standard
should prefer is open.

## Wallet-level mitigations and their costs

A wallet standard can reduce these signals at a cost in bandwidth and storage:

* Use one standard length for every entry of every action, including
  non-payment and legacy-recipient actions. Every action then pays for the
  largest payload the standard supports, for example 1,123 or 1,603 encoded
  bytes.
* Carry no public type code. The recipient's address identifies the scheme: the
  sender learns it from the address, which is shared off chain, so no identifier
  needs to appear in the transaction. How a recipient that accepts several
  schemes tells them apart is listed in [Open Issues].
* For legacy recipients and non-payment actions, place a genuine KEM ciphertext
  encapsulated to a freshly generated throwaway key, with any tag fields filled
  as the standard specifies. Payments to legacy recipients remain ECDH-only; the
  throwaway ciphertext only hides which actions are hybrid.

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
about $1 - 0.2024 \approx 0.80$. Under the stated assumption, a single entry would usually suffice
to tell random filler from a real ML-KEM-768 ciphertext. We have not verified
this experimentally.

Encodings that map KEM ciphertexts to uniform strings may avoid the issue. The
Xiphos draft describes Kopis as a derivative of Saber, and names its rings R10
and R13 [^xiphos]. We infer from these names, without having checked the Kopis
specification, that it uses power-of-two moduli. With a power-of-two modulus,
rounding a uniform residue to fewer bits gives uniform output, so the argument
above would not carry over to Xiphos directly. Whether Xiphos ciphertexts are
indistinguishable from uniform bytes is not established here.

## Silent fallback and legacy exposure

A sender that uses ECDH-only encryption for a recipient whose address identifies
a hybrid scheme removes the protection the recipient asked for. [Wallet guidance]
forbids this. Consensus cannot enforce the prohibition, because it interprets
neither delivery bytes nor note encryption, so enforcement falls to recipients: a
wallet standard needs to let a recipient detect or refuse such a payment. How it
does so is listed in [Open Issues]. Payments to legacy recipients, and all Ironwood
notes created before a wallet adopts a hybrid scheme, remain exposed to
harvest-now-decrypt-later attacks. Tags derived from a recipient's public key let
anyone who knows that key recognize the first payment to it, which defeats the
purpose of the tag for an adversary who has the recipient's address.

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
  about 8.4 times its current size with 1,088-byte entries and about 14.9 times
  with 2,048-byte entries; or
* download only small parts (tags or hints) for every action and fetch full
  entries for candidate matches, which reveals the candidates to the server
  unless the fetch uses PIR or a similarly private method.

ZIP 218 chose its block action limits so that, in its words, the
"worst-case daily bandwidth for lightweight wallet syncing does not increase
relative to the current protocol" [^zip-0218-bandwidth]. Its worst case is
$330 \times 148 \times 3{,}456 = 168{,}791{,}040$ bytes of action data per day
(169.10 MB including compact block headers). A client that downloads every
entry would face up to 2.51 GB per day at the maximum entry size, as shown in
[Sizes and resource growth]. A wallet standard that requires clients to
download every entry undoes that bound.

A server that serves delivery entries learns at least which blocks and
transactions a client requests, as today. A PIR server learns the volume and
timing of queries; what else it learns depends on the PIR scheme. A server can
also withhold or alter delivery entries it serves, causing the client to miss
payments. Clients can detect alteration only by fetching enough data to check
the entries against the transaction identifier, or by binding the entry into the
note key as described in [Integrity of delivery bytes]. The light-client
protocol extension that carries delivery entries is not specified by this ZIP.

# Requirements

* Wallets can introduce, change and retire schemes for encrypting and discovering
  Ironwood payments without a network upgrade, provided the per-action data fits
  within the length bound.
* Each piece of per-action data is unambiguously associated with one action.
* The data is committed to by the transaction identifier and by every signature,
  so that no party other than the signers can alter it.
* Consensus validation of the data is cheap, linear in its size, and independent
  of any wallet scheme.
* The proof statement, note commitments, nullifiers, value balance and the
  existing Ironwood bundle variant remain unchanged.
* A client that does not understand the new variant can still parse the
  transaction, identify the affected pool, and compute the transaction identifier
  given the bundle's effects digest, as ZIP 248 provides.
* The length bound accommodates an ML-KEM-1024 ciphertext together with a tag or
  other metadata.

# Non-requirements

* This ZIP does not specify an encryption scheme, KEM, key derivation, address
  or receiver format, tag or hint format, scanning method, PIR protocol, or
  wallet type-code registry.
* It does not by itself provide privacy against quantum adversaries, change
  spend authorization, or protect existing notes.
* It does not add a delivery field to the Orchard or Sapling bundles.
* It does not change ZIP 317 fees or the ZIP 218 action limits.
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
| varies                   | `vDelivery`       | `DeliveryEntry[nActionsOrchard]`            | One delivery entry for each action, in action order.         |

The first three fields are byte-identical in encoding and meaning to the
effecting data of variant 0 of the Ironwood bundle.

Each `DeliveryEntry` is:

| Bytes        | Name          | Data Type            | Description                                       |
|--------------|---------------|----------------------|---------------------------------------------------|
| varies       | `deliveryLen` | `compactSize`        | The number of delivery bytes in this entry.       |
| deliveryLen  | `delivery`    | `byte[deliveryLen]`  | The delivery bytes. Not interpreted by consensus. |

There is no separate count of delivery entries. `vDelivery` has exactly
`nActionsOrchard` entries, and `vDelivery[i]` belongs to `vActionsOrchard[i]`
for $0 \leq i < \mathtt{nActionsOrchard}$.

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
3. Each `deliveryLen` MUST be encoded as a canonical `compactSize`: a single
   byte for values from 0 to 252, and the byte `0xFD` followed by the value as a
   2-byte little-endian integer for values from 253 to 65535. Any other encoding
   of the value, including any encoding with a leading byte of `0xFE` or `0xFF`,
   is invalid.
4. Each `deliveryLen` MUST satisfy
   $0 \leq \mathtt{deliveryLen} \leq \mathsf{MAX\_DELIVERY\_LEN}$. A parser
   MUST reject an entry with $\mathtt{deliveryLen} > 2048$ without reading its
   content.
5. The effecting data MUST contain exactly `nActionsOrchard` delivery entries
   after `flagsOrchard`, each complete, with no bytes remaining after the last
   entry. As under ZIP 248's bundle-aware parsing rule 1, a missing, truncated
   or extra entry, or any trailing byte, makes the transaction invalid.
6. An entry for this variant in `mValuePoolDeltas` MUST have a corresponding
   entry in `mEffectBundles`. An entry in `mEffectBundles` MUST have a
   corresponding entry in `mAuthBundles`, and MUST contain at least one action,
   as for variant 0.
7. Every rule that ZIP 248 and the Zcash Protocol Specification apply to the
   actions, flags, anchor, proofs, signatures, nullifiers, note commitments and
   value balance of variant 0 of the Ironwood bundle applies identically to an
   Ironwood delivery bundle. This includes the bundle-local rules on
   `flagsOrchard`, the limit on the number of actions in a transaction, the
   Ironwood chain value pool balance, and the block limits of ZIP 218
   [^zip-0218]: the actions of Ironwood delivery bundles count toward
   $\mathsf{OrchardProtocolBlockActionLimit}$ (330 Ironwood actions per block)
   and toward $\mathsf{GlobalShieldedBudget}$ (330 units per block, shared by all
   shielded pools) exactly as actions of variant 0 do.
8. A full validator MUST NOT make the validity of a transaction depend on the
   content of delivery bytes, other than through rules 3 to 5, the digests
   specified in [Digests], and the existing transaction and block size limits.
   In particular, a transaction in which every entry has `deliveryLen = 0` is
   valid if it is otherwise valid.

For the purposes of the Zcash Protocol Specification, ZIP 218 and ZIP 317
[^zip-0317], the logical values $\mathtt{nActionsIronwood}$,
$\mathtt{enableSpendsIronwood}$ and $\mathtt{enableOutputsIronwood}$ of a
transaction containing an Ironwood delivery bundle are that bundle's
`nActionsOrchard` field and the `enableSpends` and `enableOutputs` bits of its
`flagsOrchard` field, as for variant 0.

## Digests

### Delivery digest

`ironwood_delivery_digest` is a BLAKE2b-256 hash of the concatenation of all
delivery entries of the bundle, in action order, each in its wire encoding
(the `compactSize` encoding of `deliveryLen` followed by the delivery bytes):

```
ironwood_delivery_digest = BLAKE2b-256("ZTxIdIrnDlvrHash",
    vDelivery[0] || vDelivery[1] || ... || vDelivery[nActionsOrchard - 1])
```

The personalization is the 16-byte ASCII string `ZTxIdIrnDlvrHash`. Since a
bundle has at least one action, the input is never empty. If every entry is
empty, the input consists of `nActionsOrchard` zero bytes.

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
  identical to variant 0, such a wallet can trial-decrypt actions with its
  existing keys while ignoring the delivery entries.
* A wallet SHOULD NOT create an Ironwood delivery bundle unless a wallet
  standard it implements specifies the contents of every entry in that bundle.
* A wallet that follows a wallet standard SHOULD fill every entry of the bundle,
  including entries for non-payment and legacy-recipient actions, as that
  standard specifies, so that entries do not distinguish actions.
* A wallet standard SHOULD NOT place a public type code or other cleartext
  identifier of the scheme in delivery bytes. The scheme SHOULD instead be
  identified by the recipient's address.
* A wallet standard SHOULD NOT place information meant to be confidential in
  delivery bytes unless it is encrypted, because delivery bytes are public.
* A sender MUST NOT send an ECDH-only payment to a recipient address that
  identifies a hybrid scheme, as defined by the wallet standard. Consensus does
  not enforce this rule. A wallet standard that defines a hybrid scheme SHOULD
  specify how a recipient detects or refuses such a payment.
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
  or state that it cannot.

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
```

In the tree diagram of 'Authorizing Data Commitment', note that the
`ironwood_auth_digest` entry is tagged with the `bundleVariant` of whichever
Ironwood bundle is present, so it covers both variants.

# Rationale

## Opaque field rather than a scheme-specific field

Every candidate design needs some per-action bytes on chain, but the designs
disagree on how many and what they mean. A field that consensus does not
interpret serves all of them and lets wallet standards change without a network
upgrade. Consensus only needs to bound the size, fix the association with an
action, and commit to the bytes. This keeps post-quantum cryptography and its
parameter choices out of consensus, in line with ZIP 2004 [^zip-2004]. The cost
is that consensus cannot enforce any property that would reduce fingerprinting,
which is discussed below.

## Bounded variable length versus a fixed length

The upstream draft for full post-quantum privacy [^full-pq] adds a fixed
1,088-byte `ct_x` field to every action of its new variants, sized for
Xiphos-768. A fixed length removes length as a fingerprint within and across
transactions that use the variant, at the cost of fixing the scheme's size in
consensus. A move to ML-KEM-1024, a scheme with tags or hints, or a design that
omits the ciphertext on later payments would each need a new variant and a
network upgrade.

This ZIP chooses a bounded variable length for agility, and leaves length
uniformity to wallet standards. If wallets agree on one length, the on-chain
result resembles a fixed-length field; if they do not, lengths fingerprint them.
Which choice is better depends on whether the ecosystem is expected to converge
on one scheme before NU9. This remains open.

## Consensus options that reduce fingerprinting

The following restrictions are possible within this design. Each is an open
choice.

* **Equal lengths within a bundle.** Requiring every entry of a bundle to have
  the same `deliveryLen` would prevent length from distinguishing actions within
  a transaction. It would force every action to the largest entry in its bundle
  and prevent a transaction from mixing, for example, a first-contact payment
  and a later payment under a PIR-lookup design without padding. It does not
  prevent fingerprinting across transactions.
* **Allowed lengths or buckets.** Restricting `deliveryLen` to a small set (for
  example 0, 32, 1,120, 1,600 and 2,048) would reduce the number of distinct
  fingerprints. Each new size would need a network upgrade, and payloads between
  buckets would be padded.
* **Forbidding zero length.** Variant 0 already expresses "no delivery data".
  Forbidding `deliveryLen = 0` would remove a second, larger encoding of the same
  thing and would push wallets toward filling every entry. It would require
  wallets to fill entries for actions that carry nothing, which a wallet
  standard can define, and it rules out an empty entry as a deliberate signal.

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
variant 0 Ironwood actions. Both benefits are small once ZIP 231's Ironwood
encoding is deployed, since ZIP 231 changes the action encoding itself
([Relationship to other proposals]). The anonymity set split and the
light-client consequences would be the same as for the variant.

## Rationale for the digest shape

The delivery entries are hashed into a separate leaf appended after the flags,
rather than inserted into each action and into the compact digest as in the
upstream draft [^full-pq]. As a result the three action digests are
computed identically for both variants, the first three fields of the effecting
data are byte-identical to variant 0, and a parser written for variant 0 can
read the actions of this variant by stopping before `vDelivery`.

The cost concerns light clients. ZIP 248's compact digest lets a client verify
the compact part of each action against the transaction identifier given the
other digests. In the upstream draft the KEM ciphertext is in the compact digest,
so a client verifying compact data receives it as part of that data. Under this
ZIP, a client that needs an entry to trial-decrypt a hybrid note receives it
separately. With a flat hash over all entries, the client can authenticate one
entry against the transaction identifier only by fetching every entry of the
bundle. A hash of per-action hashes would let a compact block carry one action's
entry plus 32-byte hashes of the others, at the cost of one more hash per action.
How much this matters depends on whether light clients authenticate the data
they receive against transaction identifiers, which the light-client protocol
extension would need to decide. That extension is open. Binding each entry into
the note key, as recommended in [Wallet guidance], makes an altered entry fail
decryption even when it cannot be authenticated on its own.

Placing delivery bytes in authorizing data was also considered. It would let
nodes prune them with the rest of the authorizing data, but the bytes would no
longer be part of the transaction identifier or committed to by signatures, and
a relaying party could replace them without invalidating the transaction,
causing recipients to miss payments.

The effects digest of this variant reuses the personalization `ZTxIdIronwd_Hash`
of variant 0 intentionally: the construction is the variant 0 construction with
one leaf appended, so implementations can share code. Domain separation does
not rely on the personalization, because T.3 commits to the `bundleVariant`
alongside each digest and the two preimages have different lengths (129 and 97
bytes).

## Sizes and resource growth

The table below shows example entry sizes. The examples are illustrative; this
ZIP does not define their contents.

| `deliveryLen` | Encoded entry (bytes) | Example content |
|--------------:|----------------------:|-----------------|
| 0 | 1 | No delivery bytes |
| 32 | 33 | A 32-byte tag alone, for example a later payment under a PIR-lookup design |
| 1,088 | 1,091 | An ML-KEM-768 ciphertext [^fips-203] or a Xiphos-768 ciphertext [^xiphos] |
| 1,120 | 1,123 | An ML-KEM-768 ciphertext and a 32-byte tag |
| 1,132 | 1,135 | An ML-KEM-768 ciphertext and a 44-byte scanning hint |
| 1,568 | 1,571 | An ML-KEM-1024 ciphertext |
| 1,600 | 1,603 | An ML-KEM-1024 ciphertext and a 32-byte tag |
| 2,048 | 2,051 | The maximum, $\mathsf{MAX\_DELIVERY\_LEN}$ |

An Ironwood action of variant 0 occupies 3,158 bytes, excluding per-bundle
fields: 820 bytes of effecting data, 2,272 bytes of proof and a 66-byte spend
authorization signature including its `sighashInfo`. The next table shows the
added storage for one million actions, the increase relative to that action
size, and the compact data per action if the entry is included with the
148 bytes that compact blocks carry today.

| Encoded entry (bytes) | Added per 10^6 actions | Increase per action | Compact data per action (bytes) |
|----------------------:|-----------------------:|--------------------:|--------------------------------:|
| 1 | 1 MB | 0.03% | 149 |
| 33 | 33 MB | 1.0% | 181 |
| 1,091 | 1.091 GB | 34.5% | 1,239 |
| 1,123 | 1.123 GB | 35.6% | 1,271 |
| 1,135 | 1.135 GB | 35.9% | 1,283 |
| 1,571 | 1.571 GB | 49.7% | 1,719 |
| 1,603 | 1.603 GB | 50.8% | 1,751 |
| 2,051 | 2.051 GB | 64.9% | 2,199 |

The ZIP 218 action limits [^zip-0218], not the 2,000,000-byte block size limit,
bound Ironwood data per block. A block holds at most 330 Ironwood actions
($\mathsf{OrchardProtocolBlockActionLimit}$), and those actions also use up the
global shielded budget of 330 units shared with the Orchard and Sapling pools.
At the 25-second block target spacing there are $86{,}400 / 25 = 3{,}456$
blocks per day, so at most $330 \times 3{,}456 = 1{,}140{,}480$ Ironwood actions
per day. The worst cases, excluding per-transaction and per-bundle overhead,
are:

| Encoded entry (bytes) | Ironwood actions per block (bytes) | Added delivery bytes per day | Light-client download per day if every entry is fetched |
|----------------------:|-----------------------------------:|-----------------------------:|--------------------------------------------------------:|
| none (variant 0) | $330 \times 3{,}158 = 1{,}042{,}140$ | 0 | $330 \times 148 \times 3{,}456 \approx 168.79$ MB |
| 1,091 | $330 \times 4{,}249 = 1{,}402{,}170$ | $330 \times 1{,}091 \times 3{,}456 \approx 1.244$ GB | $330 \times 1{,}239 \times 3{,}456 \approx 1.413$ GB |
| 2,051 | $330 \times 5{,}209 = 1{,}718{,}970$ | $330 \times 2{,}051 \times 3{,}456 \approx 2.339$ GB | $330 \times 2{,}199 \times 3{,}456 \approx 2.508$ GB |

Ironwood actions with maximum entries occupy about 1.72 MB of a block, below the
2,000,000-byte limit. At the maximum entry size, the chain can grow by about
2.34 GB of delivery bytes per day, or about 854 GB per year
($2{,}339{,}124{,}480 \times 365$ bytes). The light-client figures exclude
compact block headers, which ZIP 218 counts at about 0.31 MB per day.
Validation adds one BLAKE2b pass over the entries; the main costs are bandwidth
and storage.

## Choice of the length bound

2,048 bytes holds an ML-KEM-1024 ciphertext (1,568 bytes) with 480 bytes left for
tags, hints or other metadata, so a wallet standard can move from ML-KEM-768 to
ML-KEM-1024 without a network upgrade. The value is an engineering proposal. It
needs a resource analysis of mempool memory, relay bandwidth, storage and
light-client bandwidth before it is fixed. Through the ZIP 218 action limits, the
delivery bytes in a block are bounded by $330 \times 2{,}051 = 676{,}830$ bytes.
This ZIP adds no separate limit on delivery bytes per transaction or per bundle;
whether one is needed is open.

The bound does not cover every candidate scheme. HQC, the code-based KEM that
NIST selected for standardization in 2025 [^nist-ir-8545], has a 4,433-byte
ciphertext at its lowest security level [^hqc]. Moving to such a scheme would
need a new variant and a network upgrade, so the agility this ZIP argues for
extends only to lattice-based KEMs of the sizes in [Sizes and resource growth].

Smaller bounds trade that agility for a lower worst case. Under the ZIP 218
action limits:

| $\mathsf{MAX\_DELIVERY\_LEN}$ | Largest content it holds | Delivery bytes per block, worst case | Added delivery bytes per day, worst case |
|------:|------------------------------------------|--------:|----------------------------:|
| 1,120 | An ML-KEM-768 or Xiphos-768 ciphertext and a 32-byte tag | 370,590 | about 1.281 GB (45% less) |
| 1,600 | An ML-KEM-1024 ciphertext and a 32-byte tag | 528,990 | about 1.828 GB (22% less) |
| 2,048 | An ML-KEM-1024 ciphertext and 480 further bytes | 676,830 | about 2.339 GB |

Most of the space above the length that wallets use is idle. This ZIP
recommends that wallets agree on one length
([Bounded variable length versus a fixed length]), which is 1,088 bytes for
ML-KEM-768. Until a wallet standard moves to a larger scheme, the bytes between
that length and the bound buy only the option of a later migration, while any
sender can fill them at no extra fee ([Fees]).

The value 2,048 has no meaning in the encoding: every length from 253 to 65,535
takes the same 3-byte `compactSize` prefix.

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
output. If ZIP 2004 [^zip-2004] is deployed, this exclusion could be
reconsidered.

## No change to the proof statement

The proof's public inputs do not include delivery bytes, so a change to the
delivery bytes does not require a new proof. It does change the transaction
identifier and therefore every signature digest, so every signature must be
produced again. A proposed future proof statement, referred to as Hinoki, has no
public specification yet. If that statement or another one is bound to the
signature digest, it would need to be regenerated when delivery bytes change,
even though it has no constraints that depend on encryption.

## Fees

ZIP 317 [^zip-0317] charges Ironwood by the number of actions, not by bytes.
Under this ZIP, two transactions with the same number of Ironwood actions can
differ by up to 2,050 bytes per action, about 65% of the size of an action of
variant 0.

Actions already carry about 660 sender-chosen bytes: consensus does not check
that `encCiphertext` (580 bytes) and `outCiphertext` (80 bytes) of a
non-coinbase action are encryptions of anything. This ZIP adds up to 2,048 more
per action at the same price.

For comparison, with the marginal fee of 1,000 zatoshis per logical action set
by Revision 2 of ZIP 317 (proposed in ZIP 2009 [^zip-2009]):

* a variant 0 Ironwood action costs about $1{,}000 / 3{,}158 \approx 0.32$
  zatoshis per byte, and an action with a 2,048-byte entry about
  $1{,}000 / 5{,}209 \approx 0.19$, with the delivery bytes themselves free;
* Revision 3 of ZIP 317 (Draft) counts transparent input bytes as
  $\mathsf{ceiling}((5T + P) / 800)$ logical actions, about 6.25 zatoshis per
  legacy input byte and 1.25 per PQ input byte;
* ZIP 231 [^zip-0231] (Draft) charges one marginal fee for each 272-byte memo
  chunk beyond two free chunks, about 3.68 zatoshis per byte, a precedent for a
  per-chunk charge.

The options are to leave the fee unchanged, to add a per-byte term, or to count
delivery bytes as additional logical actions in chunks. This ZIP leaves fees
unchanged pending measurement.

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
transactions. With the flat digest, an entry delivered separately from its
transaction, for example by a light-client server, cannot be authenticated on its
own. If the note key derivation does not bind the entry to its action, a copied
or misdelivered entry could be attributed to the wrong action. The upstream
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
each entry has a canonical length prefix of at most three bytes and at most 2,048
content bytes, and an oversize length is rejected before its content is read.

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
so the signer approves whatever the host constructed.

## Public data on chain

Delivery bytes are public and permanently stored. Unlike memos, which are
encrypted and limited to 512 bytes per action, they can carry up to 2,048
unencrypted bytes per action, and they cannot be pruned with authorizing data.
Together with the roughly 660 unchecked bytes already in each action, this makes
it cheaper to store arbitrary data, including unwanted content, in every full
node's copy of the chain. The fee rules discussed in [Fees] affect how cheap
this is.

# Deployment

This ZIP is proposed for activation in NU9, on Mainnet and Testnet, together with
or after ZIP 248. Activation heights and the NU9 consensus branch ID are defined
by the NU9 deployment specification. Before activation, transactions using the
variant are invalid. Nodes need consistent activation checks in block validation,
mempool admission and block template construction, including after a chain
reorganization across the activation height.

Wallets and other clients need to parse the variant by NU9 activation. A client
that does not recognize the variant can still parse the transaction and identify
the affected pool, as ZIP 248 provides, but cannot read its actions without
support for this variant and needs a supplied effects digest to compute the
transaction identifier.

# Reference implementation

A reference implementation is in progress. It uses two placeholder values that
this ZIP does not propose for assignment: the `bundleVariant` value 2, because
ZIP 248 provisionally assigns Ironwood variant 1 to ZIP 231, and the NU9
consensus branch ID `0x3d9f4c21`, on regtest only. No Mainnet or Testnet
activation heights are defined.

# Test Vectors

## Delivery digest

Each row hashes the concatenation of the delivery entries in their wire encoding,
with the personalization `ZTxIdIrnDlvrHash`. Values are hexadecimal, in the byte
order BLAKE2b outputs them.

| Entries | Hashed input | `ironwood_delivery_digest` |
|---|---|---|
| one empty entry | `00` | `b71baed486acb35efd4766a0b3a13584ca320bdce9329c54b013c51351cbdccc` |
| two empty entries | `0000` | `530b125073bcc892c37f6bd382e74d040a40483126e3aaedffe4562fc0908da2` |
| entries of 0, 1 and 3 bytes | `0001ab03000102` | `94f034a4814396f250f554b0cf144d44c81d86a5ce4129d442ba498ac0db4874` |

## Whole transactions

The reference implementation freezes three v7 transactions that carry this
variant, each with two Ironwood actions, under the placeholder consensus branch
ID `0x3d9f4c21`. The first also carries transparent, Sapling and Orchard bundles;
the other two carry a transparent bundle. For each transaction it records the
transaction ID, the authorizing data commitment and every signature digest,
23 signature digests in all.

| | Entry lengths | `ironwood_delivery_digest` | Ironwood effects digest | Transaction ID digest |
|---|---|---|---|---|
| 1 | 253, 2,048 | `294fd3513a30a4554e6ffbd4365ac5ef893abfc1d5f20ba9733b8a53c2c54f9a` | `cf30c9d154161cbff621ce5d59050ebc125ef53bb25a223f8f9c6e2264cad534` | `7dc63e0049f84165c096207a12d1c885456ff7a7b3a2d8107263909126f0f049` |
| 2 | 0, 0 | `530b125073bcc892c37f6bd382e74d040a40483126e3aaedffe4562fc0908da2` | `5174085575619d311829270293b175822cf594522ef51105427383ecd0e4eaa3` | `e07ef85b842db29e7e6feb9f2ecb0ea38b086ae76432ed5bd14f251d52c1d793` |
| 3 | 32, 1,600 | `13c0ff53ddeaa93a61c06f418a3e831b30a9d7b345785d593289724a3b11fdc5` | `1bbe303c7b7bbd0ae00b919d30ecdce99a4b8d3d82adff54bddf410769d1ff60` | `578bf2b82bc8b48e20b79cd46ed7588c8a9bbad9f7bc72423fe233f33200b80c` |

The transaction bytes are between 9,873 and 23,699 bytes long and are not
reproduced here. These vectors exercise encoding and digests only: their proofs
and signatures do not verify. They were generated by the reference
implementation and checked by an independent Python implementation of this
specification. They will change when the variant number and the consensus branch
ID are assigned.

The reference implementation also tests bundles with entries whose `deliveryLen`
is 0, 32, 252, 253, 1,088, 1,120, 1,568, 1,600 and 2,048, and rejection of a
non-canonical `compactSize`, a `deliveryLen` of 2,049, missing, extra and
truncated entries, trailing bytes, use in a coinbase transaction, and use before
activation.

# Open Issues

* Fixed length versus bounded variable length: whether agility is worth the
  fingerprinting risk
  ([Bounded variable length versus a fixed length]).
* Whether to require equal entry lengths within a bundle, restrict lengths to an
  allowed set, or forbid zero length
  ([Consensus options that reduce fingerprinting]).
* Whether wallet standards should use v7 and this variant for every Ironwood
  transaction, departing from ZIP 248's oldest-format recommendation
  ([Transaction version as a distinguisher]).
* Whether uniformly random filler is distinguishable from real ML-KEM or Xiphos
  ciphertexts, including whether Kopis uses power-of-two moduli as inferred
  here, and whether wallet standards need an encoding to uniform strings
  ([Wallet-level mitigations and their costs]).
* Without a public type code, how a recipient that accepts several schemes
  determines which one an entry uses: one trial per accepted scheme for each
  action, an identifier inside encrypted data, or another method
  ([Wallet-level mitigations and their costs]).
* How a recipient enforces the prohibition on ECDH-only payments to addresses
  that identify a hybrid scheme, which consensus cannot enforce: for example by
  refusing ECDH-only notes received at addresses it issued as hybrid, or by
  deriving hybrid addresses from keys that ECDH-only decryption does not use,
  and what happens to funds sent in violation
  ([Silent fallback and legacy exposure]).
* Whether an identifier of the scheme should be an input to the derivation of
  the note encryption key, so that a sender and recipient that assume different
  schemes fail to decrypt rather than misinterpret an entry.
* Whether entries should be masked under a key that the recipient can derive
  before interpreting them, for example from the ECDH shared secret, so that
  entries of every scheme and filler look alike, and what such masking reveals
  to an adversary who later breaks ECDH.
* Digest placement and shape: a separate flat leaf, a hash of per-action hashes,
  or inclusion in the compact digest, and the effect on compact blocks
  ([Rationale for the digest shape]).
* Authentication of entries delivered separately from their transaction
  ([Integrity of delivery bytes]).
* Whether the ZIP Editors prefer a distinct personalization for the effects
  digest of this variant ([Rationale for the digest shape]).
* Resource analysis for $\mathsf{MAX\_DELIVERY\_LEN} = 2048$, including whether
  a smaller bound such as 1,120 or 1,600 suffices, and whether a per-bundle or
  per-transaction limit is needed ([Choice of the length bound]).
* Recipient scanning cost at the ZIP 218 limits, and decapsulation benchmarks on
  desktop and mobile devices ([Recipient scanning cost]).
* Arbitrary public data on chain and the associated content and spam concerns
  ([Public data on chain]).
* Fees for delivery bytes: unchanged, per byte, or per chunk ([Fees]).
* Block size, bandwidth and storage growth ([Sizes and resource growth]).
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
* Whether a wallet-level type-code registry should exist, and where. It is out
  of scope for consensus, and public type codes harm privacy.
* The light-client protocol extension for delivery entries, and which servers
  learn what ([Light clients]).
* Recovery from seed and handling of missed payments, which wallet standards
  need to address and this field does not.
* Viewing-key delegation for schemes that add a secret: a KEM decapsulation key
  is not derivable from an existing incoming viewing key, so a holder of only
  that viewing key cannot find notes sent under a hybrid scheme. Wallet
  standards need to define what a viewing key carries.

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

[^zip-2009]: [ZIP 2009: Reduce Marginal Fee to 1000 Zatoshis and Raise the Weight Ratio Cap to 10](zip-2009.md)

[^fips-203]: [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard. August 2024.](https://doi.org/10.6028/NIST.FIPS.203)

[^nist-ir-8545]: [NIST IR 8545: Status Report on the Fourth Round of the NIST Post-Quantum Cryptography Standardization Process. March 2025.](https://doi.org/10.6028/NIST.IR.8545)

[^hqc]: [HQC: Hamming Quasi-Cyclic. Sizes table, parameter set HQC-1.](https://pqc-hqc.org/)

[^full-pq]: [Draft ZIP: Full Post-Quantum Privacy. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-full-pq-privacy.md)

[^xiphos]: [Draft ZIP: Xiphos: Diversifiable Kopis. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-xiphos.md)
