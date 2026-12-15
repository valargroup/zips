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

Padding action

: An action that a wallet adds to a bundle for privacy or protocol reasons and
  that pays no external recipient, including dummy actions and change outputs.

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
software, distinguish hybrid from legacy recipients, and distinguish real
outputs from padding. Using the variant at all separates its users from users
of the existing Ironwood variant. This ZIP documents these costs, the
wallet-level mitigations, and consensus-level alternatives that remain open.

# Motivation

Ironwood notes are encrypted to their recipients with the in-band secret
distribution of the Orchard protocol [^protocol-inband]: the sender derives the
note encryption key from an ECDH shared secret over the Pallas curve. The
transaction carries a 32-byte `ephemeralKey`, a 580-byte `encCiphertext` and an
80-byte `outCiphertext` per action [^zip-0248]. These sizes are fixed by the
transaction format.

An adversary able to compute discrete logarithms, for example with a quantum
computer, and who knows a recipient's address can recover that address's
incoming viewing key and decrypt the notes sent to it. Ciphertexts on chain
today can be stored and decrypted later ("harvest now, decrypt later"). ZIP 2005
[^zip-2005] makes Ironwood funds recoverable after such an adversary appears,
but it does not keep note contents private from an adversary who knows the
recipient's address.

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

Consensus does not need to understand note encryption to validate a transaction.
The current Ironwood circuit, and the proposed Hinoki proof statement, check note
commitments and never decrypt notes. ZIP 2004 [^zip-2004] states the same
principle and notes that it allows note encryption to change outside network
upgrades. The only consensus dependence on note encryption that remains, the
decryptability of shielded coinbase outputs [^zip-0213], does not apply to
non-coinbase transactions.

This ZIP therefore adds a bounded, opaque, per-action byte field that consensus
commits to but does not interpret. Wallet standards define what goes in it.
In the first intended use, hybrid payments, the note encryption key is derived
from both the ECDH and an ML-KEM-768 shared secret, and the 1,088-byte KEM
ciphertext is carried in the delivery entry. The design aim is that breaking
ECDH alone leaves note contents private. Payments to legacy recipients remain
ECDH-only. The length bound is sized for an ML-KEM-1024 ciphertext (1,568 bytes)
plus tags or metadata.

A regtest prototype has recovered and spent notes that were sent with a fixed
1,132-byte field of this kind and the existing Ironwood circuit.

# Privacy Implications

Delivery bytes are public, unencrypted at the consensus layer, and permanently
stored by every full node. The privacy properties of any scheme carried in them
depend on the wallet standard. This section describes what the field can reveal
and what this ZIP leaves to wallet standards.

## Public length and structure

The length of each entry, any public type code, and any recognizable structure
can identify:

* the wallet software or wallet standard that created the transaction, and the
  scheme it uses;
* whether a payment is to a hybrid recipient or a legacy recipient;
* whether a payment is a first contact or a later payment, under designs such as
  PIR lookup in which later payments omit the KEM ciphertext;
* within one transaction, which action carries the real payment and which are
  change or padding actions, when entries have different lengths.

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

## Wallet-level mitigations and their costs

A wallet standard can reduce these signals at a cost in bandwidth and storage:

* Use one standard length for every entry of every action, including change,
  padding and legacy-recipient actions. Every action then pays for the largest
  payload the standard supports, for example 1,123 or 1,603 encoded bytes.
* Carry no public type code. Scheme identifiers or versions, if needed, go inside
  encrypted data.
* For legacy recipients and padding actions, place a genuine KEM ciphertext
  encapsulated to a freshly generated throwaway key, with any tag fields filled
  as the standard specifies. Payments to legacy recipients remain ECDH-only; the
  throwaway ciphertext only hides which actions are hybrid.

Filling entries with uniformly random bytes instead of a genuine ciphertext is
cheaper but may not be indistinguishable. In ML-KEM, each ciphertext coefficient
is a value modulo $q = 3329$ rounded to $d$ bits [^fips-203]. For ML-KEM-768,
the 768 coefficients of the first ciphertext component use $d = 10$. Because
3,329 is not a multiple of 1,024, 257 of the 1,024 possible 10-bit values each
have 4 preimages and the remaining 767 have 3. If the value before rounding is
close to uniform modulo $q$, as the security assumption implies, the rounded
coefficients are not uniform: by our calculation the statistical distance per
coefficient is about 0.058. Uniform random bytes give uniform coefficients.
This suggests that random filler could be distinguished from real ML-KEM-768
ciphertexts, possibly from a single entry. We have not verified this
experimentally. Encodings that map KEM ciphertexts to uniform strings may avoid
the issue. Xiphos builds on Kopis, a derivative of Saber, whose rings (named
R10 and R13 in the Xiphos draft) indicate power-of-two moduli. Rounding a
uniform residue modulo a power of two to fewer bits gives uniform output, so the
argument above does not carry over to Xiphos directly. Whether Xiphos
ciphertexts are indistinguishable from uniform bytes is not established here.
The question is listed in [Open Issues].

## Silent fallback and legacy exposure

A sender that supports a hybrid scheme but quietly uses ECDH-only encryption for
a recipient that advertises hybrid support removes the protection the recipient
asked for, and the recipient cannot tell from the note alone. Payments to legacy
recipients, and all Ironwood notes created before a wallet adopts a hybrid
scheme, remain exposed to harvest-now-decrypt-later attacks. Tags derived from a
recipient's public key let anyone who knows that key recognize the first payment
to it, which defeats the purpose of the tag for an adversary who has the
recipient's address.

## Linkability across addresses

Standard ML-KEM has no diversification. If a recipient publishes one KEM public
key in several addresses, those addresses become linkable to anyone who sees
them, and a tag or hint derived from that key can link payments across them.
Diversifiable constructions such as Xiphos aim to avoid this, but their
security has not been established [^xiphos]. This field makes such schemes
possible; it does not solve linkability, which is a wallet design concern.

## Light clients

Light clients scan compact blocks served by a server [^zip-0307]. Today the
compact data per Ironwood action is about 148 bytes: the nullifier, `cmx`,
`ephemeralKey` and first 52 bytes of `encCiphertext`. To trial-decrypt a hybrid
note, a client needs the KEM ciphertext of that action. A client can either:

* download every delivery entry, about 8.4 times the compact data per action for
  1,088-byte entries and about 14.9 times for 2,048-byte entries; or
* download only small parts (tags or hints) for every action and fetch full
  entries for candidate matches, which reveals the candidates to the server
  unless the fetch uses PIR or a similarly private method.

A server that serves delivery entries learns at least which blocks and
transactions a client requests, as today. A PIR server learns the volume and
timing of queries; what else it learns depends on the PIR scheme. A server can
also withhold or alter delivery entries it serves, causing the client to miss
payments. Clients can detect alteration only by fetching enough data to check
the entries against the transaction identifier, as discussed in
[Rationale for the digest shape]. The light-client protocol extension that carries delivery
entries is not specified by this ZIP.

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
* It does not change ZIP 317 fees.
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

| Bytes                  | Name               | Data Type                                 | Description                                                         |
|------------------------|--------------------|-------------------------------------------|---------------------------------------------------------------------|
| varies                 | `nActionsIronwood` | `compactSize`                             | The number of Ironwood Action descriptions.                         |
| 820 \* nActionsIronwood | `vActionsIronwood` | `OrchardActionEffecting[nActionsIronwood]` | Effecting data for each Ironwood Action.                            |
| 1                      | `flagsIronwood`    | `byte`                                    | Flags, with the same bits and per-pool rules as variant 0.          |
| varies                 | `vDelivery`        | `DeliveryEntry[nActionsIronwood]`         | One delivery entry for each action, in action order.                |

The first three fields are byte-identical in encoding and meaning to the
effecting data of variant 0 of the Ironwood bundle. ZIP 248 names them
`nActionsOrchard`, `vActionsOrchard` and `flagsOrchard` in the encoding that the
Orchard and Ironwood bundles share; this ZIP uses the names `nActionsIronwood`,
`vActionsIronwood` and `flagsIronwood` for the same fields.

Each `DeliveryEntry` is:

| Bytes        | Name          | Data Type            | Description                                  |
|--------------|---------------|----------------------|----------------------------------------------|
| varies       | `deliveryLen` | `compactSize`        | The number of delivery bytes in this entry.  |
| deliveryLen  | `delivery`    | `byte[deliveryLen]`  | The delivery bytes. Not interpreted by consensus. |

There is no separate count of delivery entries. `vDelivery` has exactly
`nActionsIronwood` entries, and `vDelivery[i]` belongs to `vActionsIronwood[i]`
for $0 \leq i < \mathtt{nActionsIronwood}$.

## Authorizing data

The authorizing data of an Ironwood delivery bundle has the same encoding,
meaning and correspondence rules as the authorizing data of variant 0 of the
Ironwood bundle: `anchorOrchard`, `sizeProofsOrchard`, `proofsOrchard`,
`vSpendAuthSigsOrchard` and `bindingSigOrchard`, with
`vSpendAuthSigsOrchard[i]` and the proof at index $i$ corresponding to
`vActionsIronwood[i]`. The proof's public inputs are those of variant 0 and do
not include delivery bytes.

## Consensus rules

Full validators MUST enforce the following rules.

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
   $0 \leq \mathtt{deliveryLen} \leq \mathsf{MAX\_DELIVERY\_LEN}$.
5. The effecting data MUST contain exactly `nActionsIronwood` delivery entries
   after `flagsIronwood`, each complete, with no bytes remaining after the last
   entry. Under ZIP 248's bundle-aware parsing rule 1, a missing, truncated or
   extra entry, or any trailing byte, makes the transaction invalid.
6. An entry for this variant in `mValuePoolDeltas` MUST have a corresponding
   entry in `mEffectBundles`. An entry in `mEffectBundles` MUST have a
   corresponding entry in `mAuthBundles`, and MUST contain at least one action,
   as for variant 0.
7. Every rule that ZIP 248 and the Zcash Protocol Specification apply to the
   actions, flags, anchor, proofs, signatures, nullifiers, note commitments and
   value balance of variant 0 of the Ironwood bundle applies identically to an
   Ironwood delivery bundle. This includes the bundle-local rules on
   `flagsIronwood`, the limit on the number of actions, and the Ironwood chain
   value pool balance.
8. Apart from rules 3 to 5, the delivery bytes MUST NOT affect the validity of
   the transaction. In particular, a transaction in which every entry has
   `deliveryLen = 0` is valid if it is otherwise valid.

For the purposes of the Zcash Protocol Specification and of ZIP 317
[^zip-0317], $\mathtt{nActionsIronwood}$, $\mathtt{enableSpendsIronwood}$ and
$\mathtt{enableOutputsIronwood}$ of a transaction containing an Ironwood
delivery bundle are its `nActionsIronwood` field and the `enableSpends` and
`enableOutputs` bits of its `flagsIronwood` field, as for variant 0.

## Digests

### Delivery digest

`ironwood_delivery_digest` is a BLAKE2b-256 hash of the concatenation of all
delivery entries of the bundle, in action order, each in its wire encoding
(the `compactSize` encoding of `deliveryLen` followed by the delivery bytes):

```
ironwood_delivery_digest = BLAKE2b-256("ZTxIdIrnDlvrHash",
    vDelivery[0] || vDelivery[1] || ... || vDelivery[nActionsIronwood - 1])
```

The personalization is the 16-byte ASCII string `ZTxIdIrnDlvrHash`. Since a
bundle has at least one action, the input is never empty. If every entry is
empty, the input consists of `nActionsIronwood` zero bytes.

### Effects digest of the Ironwood delivery bundle

The `bundle_effects_digest` of an Ironwood delivery bundle, used as T.3c in
`effects_bundles_digest`, is `ironwood_delivery_effects_digest`, a BLAKE2b-256
hash of the following values:

```
T.3.4-delivery: ironwood_delivery_effects_digest
   a: ironwood_actions_compact_digest     (32-byte hash)
   b: ironwood_actions_memos_digest       (32-byte hash)
   c: ironwood_actions_noncompact_digest  (32-byte hash)
   d: flagsIronwood                       (1 byte)
   e: ironwood_delivery_digest            (32-byte hash)
```

with the personalization `ZTxIdIronwd_Hash`. Fields a to d are computed exactly
as for variant 0 of the Ironwood bundle (ZIP 248, T.3.4), over
`vActionsIronwood` and `flagsIronwood`, with the personalizations
`ZTxIdIrnActCH_v6`, `ZTxIdIrnActMH_v6` and `ZTxIdIrnActNH_v6` for fields a, b
and c. This is the variant 0 construction with one 32-byte leaf appended.

### Authorizing digest of the Ironwood delivery bundle

The `bundle_auth_digest` of an Ironwood delivery bundle is computed exactly as
`ironwood_auth_digest` for variant 0 (ZIP 248, A.1.4), with the personalization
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

The rules in this subsection apply to wallets and do not affect consensus.

* A wallet that receives Ironwood payments SHOULD support parsing the Ironwood
  delivery bundle by the time NU9 activates. Because the first three fields are
  identical to variant 0, such a wallet can trial-decrypt actions with its
  existing keys while ignoring the delivery entries.
* A wallet SHOULD NOT create an Ironwood delivery bundle unless a wallet
  standard it implements specifies the contents of every entry in that bundle.
* A wallet that follows a wallet standard SHOULD fill every entry of the bundle,
  including entries for change, padding and legacy-recipient actions, as that
  standard specifies, so that entries do not distinguish actions.
* A wallet standard SHOULD NOT place a public type code or other cleartext
  identifier of the scheme in delivery bytes.
* A sender that supports a hybrid scheme SHOULD NOT send an ECDH-only payment to
  a recipient address that advertises hybrid support without informing the user.
* A wallet standard SHOULD NOT place information meant to be confidential in
  delivery bytes unless it is encrypted, because delivery bytes are public.
* A receiving wallet SHOULD treat delivery bytes as untrusted input.
* A wallet SHOULD fix all delivery entries before producing any signature,
  because a change to an entry invalidates every signature in the transaction.

## Changes to ZIP 248

### Registry entry

In 'v7 Transaction Bundle Type Registry', add the following row:

| BundleType | BundleVariant | `mValuePoolDeltas` | `mEffectBundles` | `mAuthBundles` | Defining ZIP | Bundle kind                      |
|------------|---------------|--------------------|------------------|----------------|--------------|----------------------------------|
| 4          | TBD           |✅                  |✅                |✅              | This ZIP     | Ironwood with delivery field     |

The provisional assignment of Ironwood variant 1 to ZIP 231 in 'Potential
Future Bundle Types' is unchanged.

### Parsing and bundle-local rules

In 'Bundle-aware parsing rules', change rule 3 to:

> 3. The transparent, Sapling, Orchard, and Ironwood bundles at
>    `bundleVariant = 0`, and the Ironwood bundle at
>    `bundleVariant = IronwoodDeliveryVariant`, define sighash variant 0 with
>    empty `associatedData`. A parser that decodes the authorizing data of one
>    of these bundles MUST reject the transaction if a `sighashInfo` field in
>    that data specifies sighash variant 0 with nonempty `associatedData`.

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

### Bundle definition

In 'Orchard Protocol Bundles', after 'A.1.4: ironwood_auth_digest', add a
subsection 'Ironwood Delivery Bundle' containing the [Effecting data],
[Authorizing data], [Consensus rules], [Digests] and [Sighash variants]
subsections of this ZIP. In 'Orchard Protocol Sighash Algorithms', add a
sentence stating that the Ironwood delivery bundle defines its sighash
variants as specified in that subsection.

In the tree diagram of 'TxId Digest', add after the Ironwood entry:

```
        ├─ (bundle_type_id || bundle_variant || ironwood_delivery_effects_digest)
        │   ├── ironwood_actions_compact_digest
        │   ├── ironwood_actions_memos_digest
        │   ├── ironwood_actions_noncompact_digest
        │   └── ironwood_delivery_digest
```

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
1,088-byte `ct_x` field to every action of its new variant, sized for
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
extension would need to decide. That extension is open.

Placing delivery bytes in authorizing data was also considered. It would let
nodes prune them with the rest of the authorizing data, but the bytes would no
longer be part of the transaction identifier or committed to by signatures, and
a relaying party could replace them without invalidating the transaction,
causing recipients to miss payments.

The effects digest of this variant reuses the personalization `ZTxIdIronwd_Hash`
of variant 0. The two preimages have different lengths (129 and 97 bytes), and
T.3 commits to the `bundleVariant` alongside each digest, so the reuse does not
allow one digest to be confused with the other.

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

Ignoring per-transaction and per-bundle overhead, a 2,000,000-byte block holds
about 633 Ironwood actions of variant 0, about 470 with 1,088-byte entries and
about 383 with 2,048-byte entries. Validation adds one BLAKE2b pass over the
entries; the main costs are bandwidth and storage.

## Choice of the length bound

2,048 bytes holds an ML-KEM-1024 ciphertext (1,568 bytes) with 480 bytes left for
tags, hints or other metadata, so a wallet standard can move from ML-KEM-768 to
ML-KEM-1024 without a network upgrade. The value is an engineering proposal. It
needs a resource analysis of worst-case blocks, mempool memory, relay bandwidth
and light-client bandwidth before it is fixed. There is no per-bundle or
per-transaction limit other than the existing transaction and block size limits.

## Rationale for excluding coinbase transactions

ZIP 213 requires that shielded coinbase outputs can be decrypted with the
all-zero outgoing viewing key [^zip-0213], which makes coinbase notes readable
by anyone. A validator checks this using the ECDH-based note encryption. If a
coinbase action's note key depended on a KEM secret, the check would fail, and a
hybrid scheme would in any case add no confidentiality to a note that consensus
requires to be publicly decryptable. Excluding the variant from
coinbase transactions keeps consensus independent of delivery bytes in the one
place where consensus still decrypts notes. The cost is that miners cannot
receive coinbase outputs through a hybrid scheme or use delivery bytes in
coinbase transactions, for example to help a hybrid-only wallet discover a
coinbase output. If ZIP 2004 [^zip-2004] is deployed, this exclusion could be
reconsidered.

## No change to the proof statement

The proof's public inputs do not include delivery bytes, so a change to the
delivery bytes does not require a new proof. It does change the transaction
identifier and therefore every signature digest, so every signature must be
produced again. A future proof statement bound to the signature digest, such as
the proposed Hinoki statement, would need to be regenerated when delivery bytes
change, even though it has no constraints that depend on encryption.

## Fees

ZIP 317 [^zip-0317] charges Ironwood by the number of actions, not by bytes.
Under this ZIP, two transactions with the same number of Ironwood actions can
differ by up to 2,050 bytes per action, about 65% of the size of an action of
variant 0. The options are to leave the fee unchanged, to add a per-byte term,
or to count delivery bytes as additional logical actions in chunks. This ZIP
leaves fees unchanged pending measurement. The reference implementation will
report measured worst-case sizes and validation costs.

## Relationship to other proposals

* **ZIP 231.** ZIP 231 [^zip-0231] provisionally takes Ironwood variant 1 for
  an encoding with a 100-byte `encCiphertext`. ZIP 248 allows one variant per
  bundle type in a transaction, so a transaction cannot use both ZIP 231's
  Ironwood encoding and this ZIP's delivery field unless a combined variant is
  defined. Each independent change to the Ironwood action encoding can double the
  number of variants. If both are deployed together, the delivery field could be
  defined as part of the post-ZIP 231 encoding instead.
* **ZIP 2004.** ZIP 2004 [^zip-2004] removes consensus dependence on note
  encryption for coinbase outputs. This ZIP follows the same principle for the
  new field.
* **ZIP 2005.** ZIP 2005 [^zip-2005] keeps Ironwood funds recoverable after a
  discrete-logarithm-breaking attack. It does not hide note contents from an
  adversary who knows the recipient's address. Hybrid payments carried in this
  field address that gap and are complementary to ZIP 2005.
* **Full post-quantum privacy draft.** The upstream draft [^full-pq] specifies
  hybrid note encryption with Xiphos [^xiphos] and its own variant with a fixed
  field. Its 1,088-byte ciphertext fits in a delivery entry, so its scheme could
  be carried in this field by a wallet standard, with the differences in length
  policy and digest placement described above. Its approach of filling
  conventional outputs with random bytes corresponds to filler entries under this
  ZIP, subject to the indistinguishability question in [Privacy Implications].

# Security Considerations

Delivery bytes are effecting data. A party that does not hold the signing keys
cannot change them without changing the transaction identifier and invalidating
every signature. This protects recipients from a relaying party that replaces
the bytes to make a payment undiscoverable.

Consensus performs no cryptographic operation on delivery bytes. The security of
consensus therefore does not depend on the security of any wallet scheme, and a
broken wallet scheme cannot make an invalid transaction valid. Parsing is bounded:
each entry has a canonical length prefix of at most three bytes and at most 2,048
content bytes.

A sender can put any bytes in an entry. This is no new capability against the
recipient, since a sender can already send a note that the recipient cannot
decrypt. Wallets need to handle malformed entries without failing to process the
rest of the transaction.

Delivery bytes are public and permanently stored. Unlike memos, which are
encrypted and limited to 512 bytes per action, they can carry up to 2,048
unencrypted bytes per action. This makes it cheaper to store arbitrary data,
including unwanted content, in every full node's copy of the chain, and they
cannot be pruned with authorizing data. The fee rules discussed in [Fees] affect
how cheap this is.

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

A reference implementation is in progress; links will be added. It uses two
placeholder values that this ZIP does not propose for assignment: the
`bundleVariant` value 2, because ZIP 248 provisionally assigns Ironwood variant 1
to ZIP 231, and the NU9 consensus branch ID `0x3d9f4c21`, on regtest only. No
Mainnet or Testnet activation heights are defined. The implementation will
report measured worst-case transaction sizes and validation costs.

# Test Vectors

## Placeholder for generated vectors

Test vectors have not yet been published. They will be generated by the
reference implementation's independent Python oracle and will cover:

* single-action bundles with `deliveryLen` of 0, 32, 252, 253, 1,088, 1,120,
  1,568, 1,600 and 2,048;
* bundles with multiple actions and mixed entry lengths;
* a transaction with both transparent and shielded parts.

This ZIP also proposes rejection cases for a non-canonical `compactSize`, a
`deliveryLen` of 2,049, missing, extra and truncated entries, trailing bytes, use
in a coinbase transaction, and use before activation.

# Open Issues

* Fixed length versus bounded variable length: whether agility is worth the
  fingerprinting risk
  ([Bounded variable length versus a fixed length]).
* Whether to require equal entry lengths within a bundle, restrict lengths to an
  allowed set, or forbid zero length
  ([Consensus options that reduce fingerprinting]).
* Whether uniformly random filler is distinguishable from real ML-KEM or Xiphos
  ciphertexts, and whether wallet standards need an encoding to uniform strings
  ([Wallet-level mitigations and their costs]).
* Digest placement and shape: a separate flat leaf, a hash of per-action hashes,
  or inclusion in the compact digest, and the effect on compact blocks
  ([Rationale for the digest shape]).
* Resource analysis for $\mathsf{MAX\_DELIVERY\_LEN} = 2048$, including whether
  a per-bundle limit is needed ([Choice of the length bound]).
* Arbitrary public data on chain and the associated content and spam concerns
  ([Security Considerations]).
* Fees for delivery bytes: unchanged, per byte, or per chunk ([Fees]).
* Block size, bandwidth and storage growth ([Sizes and resource growth]).
* The variant number, and whether a combined variant with ZIP 231 is needed
  ([Relationship to other proposals]).
* Whether the scheme of the full post-quantum privacy draft should be carried in
  this field ([Relationship to other proposals]).
* The cost of excluding coinbase transactions, and whether ZIP 2004 changes it
  ([Rationale for excluding coinbase transactions]).
* Regeneration of a future sighash-bound proof, such as Hinoki, when delivery
  bytes change ([No change to the proof statement]).
* Whether a wallet-level type-code registry should exist, and where. It is out
  of scope for consensus, and public type codes harm privacy.
* The light-client protocol extension for delivery entries, and which servers
  learn what ([Light clients]).
* Recovery from seed and handling of missed payments, which wallet standards
  need to address and this field does not.
* A public reference for the proposed Hinoki statement.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later](protocol/protocol.pdf)

[^protocol-networks]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3]. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^protocol-inband]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3]. In-band secret distribution (Sapling and Orchard)](protocol/protocol.pdf#saplingandorchardinband)

[^zip-0200]: [ZIP 200: Network Upgrade Mechanism](zip-0200.rst)

[^zip-0213]: [ZIP 213: Shielded Coinbase](zip-0213.rst)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0231]: [ZIP 231: Memo Bundles](zip-0231.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0307]: [ZIP 307: Light Client Protocol for Payment Detection](zip-0307.rst)

[^zip-0317]: [ZIP 317: Proportional Transfer Fee Mechanism](zip-0317.rst)

[^zip-2004]: [ZIP 2004: Remove the dependency of consensus on note encryption](zip-2004.rst)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^fips-203]: [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard. August 2024.](https://doi.org/10.6028/NIST.FIPS.203)

[^full-pq]: [Draft ZIP: Full Post-Quantum Privacy. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-full-pq-privacy.md)

[^xiphos]: [Draft ZIP: Xiphos: Diversifiable Kopis. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-xiphos.md)
