    ZIP: Unassigned
    Title: Ironwood Hybrid ML-KEM-768 Note Delivery
    Owners: Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Standards / Wallet
    Created: 2026-12-16
    License: MIT

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "SHOULD NOT" in this
document are to be interpreted as described in BCP 14 [^BCP14] when, and only
when, they appear in all capitals.

This ZIP uses the terminology of the Zcash Protocol Specification [^protocol],
the v7 transaction format of ZIP 248 [^zip-0248], and the Ironwood Opaque
Delivery Field ZIP [^delivery], which this ZIP depends on. In particular, the
terms "Ironwood delivery bundle", "delivery entry", `deliveryLen`, "ECDH-only
payment", "payment output", "non-payment output" and "wallet standard" are to be
interpreted as defined there. This ZIP is a wallet standard in that sense. The
term "*Ironwood pool*" is to be interpreted as described in ZIP 229
[^zip-0229]. The terms "seed", "coin type" and "account" are to be interpreted
as in ZIP 32 [^zip-0032].

The terms below are to be interpreted as follows:

ML-KEM-768

: The module-lattice-based key encapsulation mechanism (KEM) of FIPS 203
  [^fips-203] at its 768 parameter set. An encapsulation key `ek` is 1,184
  bytes, a ciphertext is 1,088 bytes, and a shared secret is 32 bytes.
  `ML-KEM.KeyGen_internal(d, z)`, `ML-KEM.Encaps(ek)` and
  `ML-KEM.Decaps(dk, c)` are the functions of that name in FIPS 203.

Hybrid spending key

: `sk_hybrid`, a 32-byte spending key of an account that is used only for the
  hybrid receivers of this ZIP, derived as in [Hybrid spending key]. It is not
  the account's ordinary spending key.

Hybrid full viewing key

: The full viewing key `(ak, nk, rivk)` of the hybrid spending key, with its
  external and internal scopes.

KEM seed

: The 64 bytes `d ‖ z` from which the account's ML-KEM-768 key pair is
  generated ([KEM key pair]).

Hybrid outgoing viewing key

: `ovk_hybrid`, a 32-byte outgoing viewing key of an account, derived from the
  hybrid spending key ([Hybrid outgoing viewing key]).

Hybrid viewing key

: The hybrid full viewing key, the KEM seed and the hybrid outgoing viewing key
  of an account, 192 bytes in all ([Hybrid viewing key]).

Hybrid receiver

: An Ironwood address of the hybrid full viewing key together with the
  account's ML-KEM-768 encapsulation key ([Receivers]).

ECDH-only receiver

: An Ironwood address without an encapsulation key. A payment to it is an
  ECDH-only payment.

Hybrid note

: A note whose note ciphertext is encrypted under the hybrid note key `K` of
  [Note encryption], which depends on an ML-KEM-768 shared secret as well as on
  the ECDH shared secret.

Refused note

: A note found under the hybrid full viewing key that only ordinary trial
  decryption opens, that is, an ECDH-only payment to an address of the hybrid
  full viewing key, outside the coinbase exemption of [Receiving]. A wallet does
  not credit it to the spendable balance.

Throwaway ciphertext

: A genuine ML-KEM-768 ciphertext encapsulated to a freshly generated key pair
  whose decapsulation key and shared secret are discarded at once.

The following notation is used. `||` and `‖` denote byte concatenation.
`BLAKE2b-256(p, x)` and `BLAKE2b-512(p, x)` denote the 32-byte and 64-byte
BLAKE2b hashes of `x` with the 16-byte personalization `p`. `[a]×n` denotes `n`
bytes of value `a`. `KA^Orchard`, `KDF^Orchard` and `PRF^ockOrchard` are as in
in-band secret distribution for Orchard [^protocol-inband], which Ironwood note
encryption uses.

# Abstract

This ZIP specifies a hybrid note encryption scheme for the Ironwood pool,
carried in the delivery entries of the Ironwood delivery bundle [^delivery]. The
note encryption key of a hybrid note depends on both the existing ECDH shared
secret and an ML-KEM-768 shared secret, so that an adversary who later breaks
the elliptic-curve key agreement cannot read the note without also breaking
ML-KEM-768. Every action of a bundle built under this ZIP carries one 1,088-byte
ML-KEM-768 ciphertext: a real encapsulation for each hybrid payment, and a
throwaway ciphertext for every other action.

An account derives its hybrid keys from the wallet seed in a separate ZIP 32
registered key tree: a hybrid spending key, its full viewing key and addresses,
an ML-KEM-768 key pair, and an outgoing viewing key, the last two from the
spending key rather than from the full viewing key. A hybrid receiver is an
address of that tree together with the account's encapsulation key. Because no
ordinary address comes from that tree, a recipient recognizes an ECDH-only
payment to a hybrid receiver without a stored list of the receivers it issued,
and refuses it: it shows the note and can sweep it but does not count it as
spendable. A sender recovers what it sent with the hybrid outgoing viewing key.

The ZIP states what stays confidential and against whom, and what does not: the
standard fields of every action, ECDH-only payments, and everything public
today. It also states the scheme's limits. Light clients cannot find hybrid
notes from compact data, a full or incoming viewing key alone cannot find or
read them, hybrid receivers of one account are linkable to each other, and only
wallets that implement this ZIP find hybrid funds.

# Motivation

An Ironwood note is encrypted to its recipient under a key derived from an ECDH
key agreement on the Pallas curve [^protocol-inband]. An adversary who records
the chain today and later becomes able to compute discrete logarithms, for
example with a quantum computer, can then recover the incoming viewing key of
any address it knows and read every note sent to it, including its value and
its memo. This is a harvest-now-decrypt-later attack. Spend authorization and
the integrity of value balances also rest on discrete logarithms; ZIP 2005
[^zip-2005] addresses recoverability of funds. Unlike those, the
confidentiality of a note already on chain cannot be restored after the fact.

The Ironwood delivery bundle [^delivery] gives each action an opaque entry that
consensus commits to but does not interpret, so that wallets can add a
post-quantum KEM to note encryption without a network upgrade for each scheme.
It deliberately leaves the scheme to wallet standards. This ZIP is such a
standard. It fixes one KEM, one entry length, one key derivation, and the rules
a sender and a recipient follow, so that wallets that implement it can pay each
other with hybrid notes and agree on what is credited.

ML-KEM-768 is standardized [^fips-203] and has no diversification: one
encapsulation key serves all of an account's hybrid receivers. The full
post-quantum privacy draft [^full-pq] and diversifiable constructions such as
Xiphos [^xiphos] aim at more, including unlinkable addresses, but depend on
cryptography whose security has not been established. This ZIP is meant to be
usable before they are, at the cost stated in [Threat Model].

# Threat Model

This section states what this scheme keeps confidential, against whom, and on
what basis, and what it leaves exposed. The adversaries are those of the
delivery ZIP's threat model [^delivery-threat]: a future discrete-logarithm
adversary, a chain observer, a sender, and a light-client server. This section
adds the holder of a viewing key, considered in [Capabilities of each key].

## What stays confidential

For a hybrid note, whether a payment or the sender's own change, the following
holds against a future discrete-logarithm adversary that knows the recipient's
address.

* The note plaintext stays confidential: value, memo, diversifier and note
  randomness. Basis: the note key `K` is a hash of the ECDH-derived key together
  with the ML-KEM-768 shared secret `ss` ([Note encryption]). Recovering `ss`
  from the entry needs the recipient's decapsulation key, or a break of
  ML-KEM-768. The decapsulation key is generated from the KEM seed, a hash of
  the hybrid spending key, which an address does not reveal. Without `ss`, `K`
  is unpredictable if BLAKE2b behaves as a pseudorandom function of its secret
  input.
* The adversary cannot tell which actions pay an address it knows from the
  standard fields of the action, for the reasons the delivery ZIP gives
  [^delivery-protects]. `cv`, `cmx` and `ephemeralKey` offer no test without the
  note plaintext, and the 52-byte prefix of `encCiphertext` that compact trial
  decryption reads is encrypted under `K` like the rest. Basis: the same as the
  previous item for `K`, and the hiding properties stated there for the other
  fields.
* The adversary cannot tell which actions pay an address it knows from the
  entry, provided that an ML-KEM-768 ciphertext does not reveal the
  encapsulation key it was made for (anonymity, also called key privacy).
  Anonymity results exist for Kyber, from which ML-KEM was derived [^gmp22]
  [^mx23]. That they carry over to ML-KEM exactly as FIPS 203 specifies is an
  assumption of this ZIP, not something it shows.
* The outgoing path reveals what the account sent only to holders of its hybrid
  outgoing viewing key: `outCiphertext` is encrypted under a key derived from
  `ovk_hybrid` ([Note encryption]), a hash of the hybrid spending key, which an
  address does not reveal. This closes the outgoing path for every payment and
  change output of a bundle the account builds under this ZIP. The contents of
  its outputs to ECDH-only receivers stay exposed through the recipient's key
  ([What stays exposed]).

These claims rest on the hybrid spending key, which enters no Ironwood spend
proof. Under the Recovery Protocol of ZIP 2005 [^zip-2005], keys from the
derivation this ZIP uses are proven to derive from the spending key, and the
spending key determines the KEM seed and `ovk_hybrid` of the whole account. Once
any note of the account is recovered that way, all of the account's hybrid notes
and sent outputs also rest on that protocol's zero knowledge.

Against a chain observer today:

* Every action of the bundle carries one genuine 1,088-byte ML-KEM-768
  ciphertext, whatever the action is ([Sending]). Entries do not distinguish
  hybrid payments from ECDH-only payments, change or non-payment outputs. Basis:
  the anonymity assumption above, which also implies that a ciphertext to a
  throwaway key looks like a ciphertext to any other key.
* An entry cannot be linked to the encapsulation key of the receiver it pays,
  on the same basis.

## What stays exposed

The scheme changes note encryption only. The following stay exposed.

* *ECDH-only payments to a hybrid receiver*, whether made by a careless or
  hostile sender, or from a coinbase transaction, which cannot carry the
  delivery bundle. A future discrete-logarithm adversary that knows the address
  computes its incoming viewing key and reads them. Refusing such a note
  ([Receiving]) does not hide it. A coinbase output also publishes the address
  it pays, because anyone can decrypt a shielded coinbase output [^zip-0213];
  mining to a hybrid receiver therefore gives such an adversary that scope's
  incoming viewing key without any other disclosure, and every refused note of
  that scope becomes readable. Hybrid notes stay protected. Because hybrid
  receivers come from a separate
  key tree, knowing a hybrid address does not expose ECDH-only payments to the
  account's ordinary addresses, and the reverse also holds.
* *What the account sends to ECDH-only receivers.* The note is encrypted to the
  recipient with ECDH alone, so a future discrete-logarithm adversary that knows
  the recipient's address reads it.
* *Linkability of hybrid receivers.* Every hybrid receiver of an account carries
  the same encapsulation key, so anyone who sees two of them, today, can tell
  that they belong to one account. Classical diversification of the addresses
  does not help ([One KEM key per account]).
* *That the transaction uses this scheme.* An Ironwood delivery bundle whose
  entries are 1,088 bytes long identifies, with high likelihood, a wallet that
  implements this ZIP, and separates it from the rest of the Ironwood anonymity
  set [^delivery-privacy].
* *Everything public today*: transparent inputs and outputs, value balances,
  fees, the number of actions, timing, and the nullifiers and randomized
  verification keys of spends.
* *Spend authorization, nullifier derivation, value commitments and the proof
  system*, which are as classical as before. They are outside the scope of this
  ZIP.

## Capabilities of each key

| Holder of | Finds and reads hybrid notes | Finds ECDH-only notes to hybrid receivers | Recovers what the account sent under this ZIP | Spends |
|---|---|---|---|---|
| Seed, or hybrid spending key | Yes | Yes | Yes | Yes |
| Hybrid viewing key | Yes | Yes | Yes | No |
| Hybrid full viewing key alone | No | Yes | No | No |
| Hybrid incoming viewing key alone | No | Yes, of its scope | No | No |
| Hybrid outgoing viewing key alone | No | No | Yes, payments and change | No |
| Ordinary keys of the account | No | No | No | No (of hybrid notes) |

A holder of only the hybrid full viewing key can derive the account's hybrid
addresses but not its hybrid receivers, because it cannot derive the
encapsulation key. It cannot read hybrid notes, because it lacks the KEM seed,
and it cannot recover outputs the account sent under this ZIP, because they are
encrypted under `ovk_hybrid`, not under the outgoing viewing keys of the full
viewing key. A payment processor that holds an incoming viewing key cannot
detect hybrid payments at all. This matters because a future
discrete-logarithm adversary can compute the incoming viewing key from any
address it knows: the capabilities of that key are the ones such an adversary
gains.

The hybrid outgoing viewing key covers both payments and change, whereas Orchard
keeps change under a separate internal outgoing viewing key. Nothing is lost
while the key is exported only inside the hybrid viewing key, whose internal
incoming viewing key already reveals change. A standalone export of the hybrid
outgoing viewing key would need a separate key for change ([Open Issues]).

# Privacy Implications

Beyond the threat model above, this ZIP has the following effects on privacy.

* A transaction built under this ZIP carries an Ironwood delivery bundle with
  1,088-byte entries, which distinguishes it from other Ironwood transactions
  today, whether or not it pays a hybrid receiver [^delivery-privacy].
* Within such a bundle, entries do not distinguish hybrid payments, ECDH-only
  payments, change and non-payment outputs, under the anonymity assumption of
  [What stays confidential].
* Hybrid receivers of one account are linkable to each other by their common
  encapsulation key. A user who wants payers not to be linked needs separate
  accounts.
* A refused note reveals nothing new on chain, but a wallet that sweeps it
  links the refused note's spend to the sweeping transaction, as any spend
  does.
* A light client that fetches entries reveals to its server which transactions
  it fetches them for, unless it fetches all of them [^delivery-light].

# Requirements

* A sender and a recipient that both implement this ZIP can make and find a
  hybrid payment in the Ironwood pool, using only the delivery bundle and no
  other consensus change.
* A future discrete-logarithm adversary that knows the recipient's address
  cannot read a hybrid note without breaking ML-KEM-768, BLAKE2b or
  ChaCha20-Poly1305.
* Entries do not show which actions are hybrid payments.
* A recipient detects an ECDH-only payment to one of its hybrid receivers, and
  does not count it as spendable, without keeping a list of the receivers it
  issued.
* A sender recovers what it sent with its hybrid outgoing viewing key, which
  the seed determines, and without any KEM secret.
* Every key of the scheme is derived from the wallet seed, so a restore from the
  seed recovers hybrid funds in a wallet that implements this ZIP.

# Specification

## Applicability

This ZIP applies to Ironwood delivery bundles [^delivery] whose `deliveryLen` is
1,088. A wallet that implements this ZIP builds such bundles as [Sending]
specifies and scans them as [Receiving] specifies. It scans actions of other
Ironwood bundles, and of Ironwood delivery bundles with other entry lengths,
with the same keys, but only ordinary trial decryption can succeed for them.

## Constants

* `ENTRY_LEN` = 1,088, the length of an ML-KEM-768 ciphertext.
* `HybridContext` = `"ironwood-hybrid-mlkem768-v1"`, 27 ASCII bytes.
* `HybridKeyContext` = `"Zakura Ironwood hybrid ML-KEM-768 note delivery"`,
  47 ASCII bytes, the ZIP 32 context string of hybrid spending keys.
* `HybridZipNumber` = 65535, a placeholder for the number of this ZIP.

The personalizations used are:

| Personalization | Use |
|---|---|
| `"ZakuraIwHybKemSd"` | KEM seed |
| `"ZakuraIwHybOvk__"` | Hybrid outgoing viewing key |
| `"ZTxIdIrnDlvEHash"` | Entry hash, as in the delivery ZIP's per-entry digest [^delivery-digest] |
| `"ZcashIwDlvHybCtx"` | Context hash |
| `"ZcashIwDlvHybKDF"` | Hybrid note key `K` |
| `"ZcashIwDlvHybOck"` | Hybrid outgoing cipher key `ock'` |

## Keys

### Hybrid spending key

Given a seed `S` that meets the requirements of ZIP 32 for wallet seeds (32 to
252 bytes), a coin type `coin_type` below $2^{31}$ and an account index
`account` below $2^{31}$:

* Let $(\mathsf{sk}, \mathsf{c}) = \mathsf{RegKD}(\mathsf{HybridKeyContext},
  S, \mathsf{HybridZipNumber})$, the registered subtree root of ZIP 32
  [^zip-0032-registered].
* Let $(\mathsf{sk}, \mathsf{c}) = \mathsf{CKDreg}((\mathsf{sk}, \mathsf{c}),
  \mathsf{coin\_type} + 2^{31}, [\,])$.
* Let $(\mathsf{sk}, \mathsf{c}) = \mathsf{CKDreg}((\mathsf{sk}, \mathsf{c}),
  \mathsf{account} + 2^{31}, [\,])$.
* `sk_hybrid` = $\mathsf{sk}$, 32 bytes.

`sk_hybrid` is used as an Orchard spending key, which Ironwood uses
[^zip-0229-keys]. If it is not a valid spending key under the rules for Orchard
key components [^protocol-orchardkeycomponents], the account has no hybrid keys
and the wallet cannot offer hybrid receivers for it. This happens with
negligible probability.

The derivation uses the same seed, coin type and account as the account's
ordinary Orchard key at `m_Orchard / 32' / coin_type' / account'`, but in a
separate registered tree. A wallet MUST NOT derive addresses for ordinary
(ECDH-only) use from `sk_hybrid`.

### Hybrid full viewing key and addresses

The hybrid full viewing key `(ak, nk, rivk)`, its external and internal scopes,
their incoming viewing keys and their diversified addresses are derived from
`sk_hybrid` as for any Orchard spending key [^protocol-orchardkeycomponents]
[^zip-0032], and MUST be derived with $\mathsf{use\_qsk} = \mathsf{false}$:
`ak`, `nk` and `rivk` all come directly from `sk_hybrid`, as in versions of the
protocol specification before 2026.8.0. With $\mathsf{use\_qsk} =
\mathsf{true}$, `rivk`, and with it every address, would differ ([Hybrid full
viewing key and address vectors]). Every address of the hybrid full viewing
key, of either scope, is an address of a hybrid receiver.

### KEM key pair

* `d ‖ z` = `BLAKE2b-512("ZakuraIwHybKemSd", sk_hybrid)`, where `d` and `z` are
  32 bytes each.
* `(ek, dk)` = `ML-KEM.KeyGen_internal(d, z)` [^fips-203].

An account has one KEM key pair, used for both the external and the internal
scope.

### Hybrid outgoing viewing key

* `ovk_hybrid` = `BLAKE2b-256("ZakuraIwHybOvk__", sk_hybrid)`.

An account has one hybrid outgoing viewing key, used for every output of every
bundle it builds under this ZIP, payment and change alike. It replaces the
outgoing viewing keys of the external and internal scopes of the hybrid full
viewing key for those outputs, and for recovering them.

### Hybrid viewing key

The hybrid viewing key is `(ak, nk, rivk, d ‖ z, ovk_hybrid)`. Its raw encoding
is

    ak ‖ nk ‖ rivk ‖ d ‖ z ‖ ovk_hybrid

of 96 + 64 + 32 = 192 bytes, where `ak ‖ nk ‖ rivk` is the 96-byte raw encoding
of an Orchard full viewing key. It holds every capability a wallet needs to
find, read and recover hybrid notes without spending them. It is secret.

The parts of the raw encoding are not bound to one another: a KEM seed or
`ovk_hybrid` that does not belong to the full viewing key is not detected when
the key is imported. The user-facing encoding is listed in [Open Issues].

A wallet SHOULD clear `sk_hybrid`, the KEM seed, `dk`, `ovk_hybrid`, KEM shared
secrets and the encoding of the hybrid viewing key from memory when it no longer
needs them.

## Receivers

A hybrid receiver is an address of the hybrid full viewing key together with the
account's encapsulation key `ek`. The address identifies the scheme: a sender
that has a hybrid receiver knows that the recipient expects a hybrid note.

The raw encodings of receivers are

    ECDH-only receiver = 0x00 ‖ address              (44 bytes)
    hybrid receiver    = 0x01 ‖ address ‖ ek         (1,228 bytes)

where `address` is the 43-byte raw Ironwood address and `ek` the 1,184-byte
ML-KEM-768 encapsulation key. A parser reads the first byte, then requires the
exact length of that kind of receiver. A hybrid encoding that is cut short is
invalid; it is never read as an ECDH-only receiver. The raw encodings have no
checksum and are not meant to be shown to people ([Open Issues]).

A wallet gives payers hybrid receivers of the external scope. It pays its own
change to the hybrid receiver of the internal scope at diversifier index 0.

## Note encryption

For an output of an action whose delivery entry is `entry`, with ephemeral key
`ephemeralKey`, note commitment `cmx`, net value commitment `cv_net`, and, for a
hybrid note, ML-KEM-768 shared secret `ss`:

    native_key   = KDF^Orchard(sharedSecret, ephemeralKey)
    ock          = PRF^ockOrchard(ovk_hybrid, cv_net, cmx, ephemeralKey)
    entry_hash   = BLAKE2b-256("ZTxIdIrnDlvEHash", entry)
    context_hash = BLAKE2b-256("ZcashIwDlvHybCtx", HybridContext)
    K    = BLAKE2b-256("ZcashIwDlvHybKDF", native_key ‖ ephemeralKey ‖ ss ‖ cmx
                                           ‖ entry_hash ‖ context_hash)
    ock' = BLAKE2b-256("ZcashIwDlvHybOck", ock ‖ entry_hash ‖ context_hash)

where `sharedSecret` is `KA^Orchard.Agree(esk, pk_d)` for the sender and
`KA^Orchard.Agree(ivk, epk)` for the recipient, as in ordinary note encryption
[^protocol-inband]. `ephemeralKey` and `cmx` are their 32-byte encodings as they
appear in the action, `ss` is 32 bytes, and `entry` is the full 1,088 bytes of
the entry.

A hybrid note is encrypted as follows.

* `encCiphertext` is the ordinary note plaintext encrypted under `K`, with the
  authenticated encryption, nonce and layout of ordinary note encryption.
* If the sender has `ovk_hybrid`, `outCiphertext` is the 64-byte plaintext
  `pk_d ‖ K` encrypted under `ock'`, in place of the ordinary `pk_d ‖ esk`
  under `ock`, again with the authenticated encryption and nonce of ordinary
  note encryption. Otherwise `outCiphertext` is random, as ordinary note
  encryption makes it without an outgoing viewing key.

Every other output of the bundle is encrypted as ordinary Ironwood note
encryption encrypts it. A payment output to an ECDH-only receiver uses
`ovk_hybrid` as its outgoing viewing key if the sender has one. A non-payment
output has no outgoing viewing key, so its `outCiphertext` is random, as
ordinary note encryption makes it.

## Sending

A sender that pays a hybrid receiver MUST do so in an Ironwood delivery bundle
with `deliveryLen` = 1,088, and MUST give every action of that bundle an entry
as follows.

* For an output that pays a hybrid receiver: `(ss, c)` = `ML-KEM.Encaps(ek)`
  with the receiver's `ek`; the entry is `c`, and the note is a hybrid note
  under `ss` ([Note encryption]).
* For every other output, including payments to ECDH-only receivers, padding
  outputs, and the zero-valued outputs that the builder pairs with spends: a
  throwaway ciphertext. The note is encrypted as an ordinary note. The
  zero-valued output paired with a spend in a bundle whose `enableCrossAddress`
  flag is 0 keeps the random note ciphertext of ZIP 2006 [^zip-2006].

The following rules apply to a sender.

* A sender MUST NOT send an ECDH-only payment to a hybrid receiver. In
  particular, it MUST NOT pay the address of a hybrid receiver as an ECDH-only
  receiver in the same bundle in which it pays that receiver with a hybrid note.
* A sender MUST check the encapsulation key of a hybrid receiver as FIPS 203
  requires before encapsulating to it [^fips-203], and MUST refuse the receiver
  if the check fails.
* A sender MUST perform a fresh encapsulation for every hybrid output, and MUST
  generate a fresh key pair for every throwaway ciphertext.
* A sender MUST draw the randomness of every encapsulation and every throwaway
  key pair from a cryptographically secure random number generator.
* A sender MUST NOT put anything in an entry other than a genuine ML-KEM-768
  ciphertext: not random bytes, and no type code, cleartext marker or other
  data.
* A sender SHOULD use `ovk_hybrid` of the account it spends from as the outgoing
  viewing key of every payment output of the bundle, change included, so that
  it can recover them ([Sender recovery]). Non-payment outputs have no outgoing
  viewing key ([Note encryption]).
* A sender SHOULD pay its change as a hybrid note to its own internal hybrid
  receiver, so that the change is protected like the payments it receives.
* A sender MUST NOT encrypt the same note, with the same entry and context,
  more than once with different shared secrets ([Outgoing cipher key and the
  fixed nonce]).

A coinbase transaction cannot contain an Ironwood delivery bundle [^delivery].
A miner that pays a hybrid receiver's address from a coinbase transaction makes
an ECDH-only payment. Anyone can decrypt a shielded coinbase output with the
all-zero outgoing viewing key [^zip-0213], so such a payment also publishes the
address, and with it, to a later discrete-logarithm adversary, the incoming
viewing key of that scope ([What stays exposed]).

Under the conventional fee of the delivery ZIP [^delivery-fee], each action of a
bundle with 1,088-byte entries counts as $1 + \mathsf{ceiling}(1088 / 272) = 5$
logical actions.

## Receiving

A wallet that holds the hybrid viewing key of an account scans each Ironwood
action as follows, given the action, its delivery entry `entry` if the bundle is
an Ironwood delivery bundle, and whether the transaction is a coinbase
transaction.

1. If `entry` is present and is 1,088 bytes long, let
   `ss` = `ML-KEM.Decaps(dk, entry)`. Otherwise there is no `ss`.
2. For the external scope, then the internal scope, with the incoming viewing
   key of that scope:
   1. If there is an `ss`, attempt hybrid decryption: derive `K` as in [Note
      encryption] from the recipient's `native_key`, decrypt `encCiphertext`
      under `K`, and apply to the result the checks of ordinary trial
      decryption: the note is addressed to an address of this incoming viewing
      key, and it re-derives the action's `cmx` and `ephemeralKey`. If this
      succeeds, the note is a hybrid note: report it and credit it to the
      spendable balance, and stop.
   2. If no note has been found by ordinary trial decryption yet, attempt
      ordinary trial decryption with this incoming viewing key, and keep the
      note it finds, if any.
3. If ordinary trial decryption found a note:
   * if the transaction is a coinbase transaction and the action has no delivery
     entry, the note is credited;
   * otherwise it is a refused note.
4. Otherwise the action holds nothing for this account.

ML-KEM decapsulation does not fail: for a ciphertext not made for `dk` it
returns an unrelated value (implicit rejection), and hybrid decryption then
fails. An entry of another length is not this scheme's and is not
decapsulated.

Because every address of the hybrid full viewing key is a hybrid receiver, a
note that only ordinary trial decryption opens is an ECDH-only payment to a
hybrid receiver. A wallet recognizes it without a list of the receivers it
issued, including after a restore from the seed alone.

The following rules apply to a recipient.

* A wallet MUST NOT count a refused note as spendable balance.
* A wallet SHOULD show a refused note to the user, distinctly from credited
  notes, and SHOULD let the user sweep it, that is, spend it with the hybrid
  spending key, for example to a hybrid receiver of the same account. The note
  is valid and the hybrid spending key can spend it.
* A wallet MUST NOT give the hybrid viewing key, or the hybrid full or
  incoming viewing key it contains, to a scanner that does not implement this
  section, because such a scanner would credit refused notes.
* A wallet SHOULD implement ML-KEM decapsulation so that its timing does not
  depend on the decapsulation key or the ciphertext. Anything observable outside
  the device, such as network requests, their timing and size, and any response
  to the sender, SHOULD NOT depend on whether hybrid decryption of an entry
  succeeded, beyond what scanning reveals today. Local scan time may differ:
  the steps above stop at the first hybrid match, as ordinary trial decryption
  stops at the first match.

## Sender recovery

The holder of `ovk_hybrid` recovers an output of a bundle it built as follows,
given the action and its delivery entry `entry`, if any.

1. If `entry` is present: derive `ock` and `ock'` as in [Note encryption],
   decrypt `outCiphertext` under `ock'` to obtain `pk_d ‖ K`, decrypt
   `encCiphertext` under `K`, and check that the note has transmission key
   `pk_d` and re-derives the action's `cmx` and `ephemeralKey`. If this
   succeeds, the output is a hybrid note.
2. Otherwise, or if step 1 fails, attempt ordinary recovery with `ovk_hybrid`.
   If it succeeds, the output is an ordinary note.

No KEM secret and nothing about the recipient's encapsulation key is needed.
Recovery of a hybrid note reads `K` from `outCiphertext` and does not show that
the recipient can derive the same `K`. A wallet MUST NOT present the recovery of
a hybrid note as proof that the recipient can decrypt it.

## Changes to ZIP 32

When this ZIP is assigned a number, that number replaces `HybridZipNumber`, and
the table of registered subtrees in ZIP 32 [^zip-0032-subtrees] gains a row for
it, with $\mathsf{ContextString}$ = `HybridKeyContext` and the use "Hybrid
ML-KEM-768 note delivery keys for the Ironwood pool".

## Limitations

* *Light clients.* Compact trial decryption uses the native note key, and
  compact blocks carry no delivery entries [^zip-0307]. A light client finds
  hybrid notes only from full transactions.
* *Viewing keys.* An incoming viewing key alone cannot detect hybrid payments,
  and a full viewing key alone cannot read hybrid notes or recover what the
  account sent under this ZIP ([Capabilities of each key]).
* *Portability.* Hybrid funds belong to the hybrid spending key, which only a
  wallet that implements this derivation, with the same ZIP number and context
  string, derives. Restoring the seed in any other wallet shows none of them,
  and no existing account export, such as a unified full viewing key, includes
  them.
* *Other pools.* The scan of [Receiving] covers only Ironwood actions. Since
  ZIP 2006, no value enters the Orchard pool and every Orchard-pool action sends
  its output to the expanded receiver of the note it spends [^zip-2006], so a
  third party cannot pay the address of a hybrid receiver there.
* *Hybrid notes to ordinary addresses.* A hybrid note sent to an ordinary
  address of the account, for example by a sender that pairs that address with
  the account's encapsulation key, is lost in practice: the scan of [Receiving]
  tries only the hybrid full viewing key, and an ordinary scanner has no KEM
  secret.
* *Signers that do not build the bundle.* No support for partially created
  transactions (PCZTs), hardware wallets or multi-party signing is specified.
  The PCZT format has no field for delivery entries [^delivery]. A signer that
  did not build the bundle cannot check the entries, as the delivery ZIP's
  guidance asks a wallet standard to state [^delivery-guidance]: checking that
  an entry encapsulates to a receiver's key would need the encapsulation
  randomness, which this ZIP does not pass to signers, and a throwaway
  ciphertext cannot be checked at all.

# Rationale

## KEM seed from the spending key

The full viewing key is what wallets export and share: with viewing-only
wallets, auditors and services. Its parts `ak`, `nk` and `rivk` are bound
together by commitments whose binding rests on discrete logarithms, and they
are witnesses of every Ironwood spend proof. Deriving the post-quantum secrets
from the spending key keeps them independent of both.

The part of this argument about proof witnesses adds little. As its
documentation claims [^halo2-zk], the proof system's zero knowledge is perfect
for an honest verifier and does not rest on discrete logarithms; to that
extent, proofs do not expose `ak`, `nk` or `rivk` to a later discrete-logarithm
adversary. This ZIP does not analyse the non-interactive form of the proofs.
What remains is independence from a key that is exported and shared, and from
commitments whose binding rests on discrete logarithms.

The spending key never enters an Ironwood spend proof. Under ZIP 2005's
Recovery Protocol it is a witness for keys from the derivation this ZIP uses
[^zip-2005], so once any note of the account is recovered that way, all of the
account's hybrid notes and sent outputs also rest on that protocol's zero
knowledge. Recovering the
spending key from the KEM seed would need a preimage of BLAKE2b.

The cost is certain: the full viewing key alone neither finds nor reads hybrid
notes, and a viewing-only wallet needs the 192-byte hybrid viewing key, which no
existing export carries. The main alternative is to derive from the full viewing
key, as the full post-quantum privacy draft does for its KEM key [^full-pq],
which keeps viewing keys as they are. The choice should be settled before the
derivation is fixed ([Open Issues]).

## Outgoing viewing key from the spending key

The ordinary outgoing viewing key is derived from `rivk`, `ak` and `nk`, and
`ock'` needs only the outgoing viewing key and public data. If `ovk_hybrid` were
the ordinary outgoing viewing key, what an account sends would be readable by
anyone holding the full viewing key it exports and shares, and would depend on
commitments whose binding rests on discrete logarithms, even though what it
receives would not. Deriving `ovk_hybrid` from the spending key puts both on the
same footing, for the reasons, and with the limits, in [KEM seed from the
spending key]. Using it for every payment
output of the bundle, including ECDH-only outputs and change, means that the
holder of the full viewing key cannot recover any of them either.

The cost is the same as for the KEM seed: a full viewing key alone can neither
read nor recover hybrid notes. One key per account, rather than one per scope,
suffices because `ovk_hybrid` is never published and the outputs of a bundle are
all sent by one account.

## Separate spending key

Hybrid receivers come from their own spending key, in a ZIP 32 registered tree,
rather than from the account's ordinary key. This has three consequences.

* Every address of the hybrid key is a hybrid receiver, so an ECDH-only note
  that the hybrid incoming viewing key opens is, by construction, an ECDH-only
  payment to a hybrid receiver. The recipient detects it without a stored list
  of issued receivers, which a restore from seed would lose. The delivery ZIP
  lists this as one way to detect such payments [^delivery-open].
* A future discrete-logarithm adversary that learns a hybrid address can compute
  only the hybrid incoming viewing key, which does not expose ECDH-only payments
  to the account's ordinary addresses, and the reverse also holds
  [^delivery-exposed].
* Wallets that do not implement this ZIP do not find hybrid funds
  ([Limitations]).

It also has two costs.

* An account has two Ironwood balances, ordinary and hybrid, and moving value
  between them is an on-chain payment.
* A hardware wallet or other separate signer must implement the registered
  derivation and hold a second spend authority.

## Fixed context label

`HybridContext` names the scheme and its version, and is the same for every
output and every recipient. It separates the keys of this scheme from those of
any other scheme that uses the same hybrid derivation with a different context.
The same context enters both `K` and `ock'`. `ock'` must be computable from
`ovk_hybrid` and public data, because the sender recovers its outputs with
nothing else, and that is why the context is fixed rather than tied to the
recipient. `K` does not need to bind the recipient's encapsulation key through
the context, because the shared secret already depends on a hash of it
([Binding of ephemeralKey, cmx and the entry hash]).

## Note key in the outgoing ciphertext

For a hybrid note, `pk_d ‖ esk` no longer lets the sender decrypt, because `K`
also depends on `ss`. Placing `K` in `outCiphertext`, in place of `esk`, lets
the sender recover the note with `ovk_hybrid` alone, without any KEM secret,
and keeps `outCiphertext` the same length. The alternative, encrypting `ss` or
`K` into the entry, would lengthen every entry, filler included. The
consequence is that recovery does not prove delivery ([Sender recovery]).

## Genuine throwaway ciphertexts

Every action carries a genuine ciphertext so that entries do not tell hybrid
payments from other actions. Random bytes of the same length are not used,
because they can be told apart from a real ML-KEM-768 ciphertext with high
probability from a single entry: by the count in the delivery ZIP, a test on
how many of the 768 ten-bit coefficients take one of the 257 values that have
four preimages modulo 3,329 is right about 96 percent of the time
[^delivery-mitigations]. A genuine ciphertext to a throwaway key is
distinguishable from a payment only if ciphertexts reveal their key, which the
anonymity assumption excludes.

## One KEM key per account

With one key pair per account, a recipient decapsulates each scanned action once
per account. The alternatives are one key pair per address index, which costs
one decapsulation per issued receiver for every scanned action and does not
survive a restore from seed without a bound on the number of receivers, or a
diversifiable KEM, which ML-KEM is not. The cost of one key per account is that
the hybrid receivers of an account are linkable ([What stays exposed]).

## Binding of ephemeralKey, cmx and the entry hash

`K` binds the action's `ephemeralKey` and `cmx` and the hash of its full entry,
as the delivery ZIP recommends [^delivery-guidance]. An entry copied to another
action, or attached to the wrong action, makes decryption fail rather than
attributing a note to the wrong action. The encapsulation key is not hashed
separately: ML-KEM derives `ss` from a hash of it [^fips-203], so `ss` already
depends on it. The entry hash is the per-entry hash of the delivery ZIP's digest
[^delivery-digest], so a wallet computes it once for both purposes.

## Refusal rather than silence

A recipient cannot prevent an ECDH-only payment to a hybrid receiver, and the
note is valid. Ignoring it would hide funds from the user. Crediting it would
let a careless sender remove the protection the recipient asked for without the
recipient noticing. Refusing it, showing it, and allowing a sweep keeps the
funds reachable and makes the exposure visible. The coinbase exemption exists
because a coinbase transaction cannot carry the delivery bundle; it requires
that the action have no entry, so an action of a delivery bundle is never
treated as a coinbase output.

# Security Considerations

## Outgoing cipher key and the fixed nonce

`ock'` does not depend on `ss`, because the sender recovers the note without
it. If the same note, value commitment, entry and context were encrypted twice
with different shared secrets, `ock'` would encrypt two different plaintexts
under the fixed all-zero nonce of note encryption. [Sending] therefore forbids
re-encrypting a note under this scheme with a different `ss`. A fresh
encapsulation for each output ties `ss` to its entry, and drawing a fresh note
for each build keeps `native_key` and `ock` unique per output. For this
scheme the case cannot arise: for a given encapsulation key, a ciphertext
determines its shared secret, and a ciphertext made for one encapsulation key
equals one made for another only with negligible probability. A different
shared secret therefore comes with a different ciphertext, and so with a
different entry hash and a different `ock'`.

Each key is used once: `native_key` and `ock` are unique to the output because
its ephemeral secret key is fresh, so `K` and `ock'` are too, even if two
outputs had the same entry and shared secret. `K` and `ock'` are hashes of
different secrets under different personalizations, so they do not coincide.

## Randomness

The secrecy of `ss` rests on the randomness of `ML-KEM.Encaps`, and the
indistinguishability of throwaway ciphertexts rests on the randomness of their
key pairs and encapsulations. Predictable randomness in either lets an observer
recompute ciphertexts and tell filler from payments, or recover `ss`. [Sending]
requires a cryptographically secure generator for both.

## Decapsulation cost and chosen ciphertexts

A recipient decapsulates every 1,088-byte entry it scans, once per account. A
sender can therefore make every recipient that scans its transactions do one
decapsulation per action, as the delivery ZIP notes [^delivery-scan].
ML-KEM-768 is IND-CCA secure, and decapsulation uses implicit rejection: it
returns a value for any ciphertext, so its result does not reveal whether the
ciphertext was made for the key. A decapsulation whose timing depends on the
key or the ciphertext, or a wallet whose fetches and their timing depend on
whether hybrid decryption succeeded, would give the sender the oracle that
implicit rejection avoids; [Receiving] addresses both.

## Key anonymity

That entries do not link to their recipients, and that throwaway ciphertexts
look like payments, both rest on ML-KEM-768 ciphertexts not revealing the
encapsulation key they were made for. This ZIP cites anonymity results for
Kyber [^gmp22] [^mx23] and assumes, without showing it, that they hold for
ML-KEM as specified in FIPS 203. FIPS 203 changed the Fujisaki-Okamoto step
relative to Kyber: the shared key and the encryption randomness are derived as
$(K, r) = G(m \,\|\, H(\mathsf{ek}))$, and the ciphertext is no longer hashed
into the shared key. These changes to the Fujisaki-Okamoto step are where the
cited proofs may not carry over.

## Recovery is not proof of delivery

Sender recovery reads `K` from `outCiphertext` and cannot check that the
recipient derives the same `K`. A sender, or anyone holding `ovk_hybrid`, that
recovers a hybrid note has not shown that the recipient can open it. Ordinary
recovery does show this, through `esk`. [Sender recovery] forbids presenting
hybrid recovery as proof of delivery.

## Wrong or substituted encapsulation keys

Nothing in a hybrid receiver binds `ek` to the address. If `ek` is wrong,
through corruption or through substitution by whoever relays the receiver, the
sender builds a note that the recipient cannot open, and the sender's recovery
still succeeds. The recipient can then spend the funds only if the sender hands
over the recovered note. After a discrete-logarithm break, whoever holds the
substituted key's decapsulation key reads the note. A checksum in a user-facing
encoding would catch corruption, not substitution.

## Refusal depends on the recipient's wallet

Consensus does not interpret note encryption, so it accepts ECDH-only payments
to hybrid receivers. Refusal happens only in wallets that implement [Receiving].
An ordinary scanner given the hybrid incoming viewing key would decrypt and
credit such a note.

## Imported hybrid viewing keys

Nothing in the raw encoding ties the KEM seed or `ovk_hybrid` to the full
viewing key. A viewing-only wallet that imports a hybrid viewing key with a
wrong KEM seed would hand out receivers with an encapsulation key whose
payments it cannot find, and with a wrong `ovk_hybrid` would fail to recover
outputs. Only the holder of the hybrid spending key or the seed can check the
parts against each other.

## Secrets in memory

`sk_hybrid`, the KEM seed, `dk`, `ovk_hybrid`, shared secrets and the hybrid
viewing key encoding are secret. A copy left in memory is exposed to anything
that can read the wallet's memory later; [Keys] asks wallets to clear them.

# Test Vectors

All values are hexadecimal, in the byte order BLAKE2b outputs them, or in the
raw encodings of the protocol specification. None of them needs an
implementation of ML-KEM.

## Hybrid spending key vectors

With the seed `[01]×32`, `HybridKeyContext` and `HybridZipNumber` = 65535:

* coin type 1, account 0: `sk_hybrid` =
  `501e91d17db00d17b140177d70873f60e83b46d72480fc53d22ed3514bd8ae4f`
* coin type 133, account 2: `sk_hybrid` =
  `1b3366901025c55c97af2d3b2b5b0d5be538ef1341c09c66364477a6a24f70e1`

## Hybrid full viewing key and address vectors

For the `sk_hybrid` of seed `[01]×32`, coin type 1, account 0, given above, with
$\mathsf{use\_qsk} = \mathsf{false}$:

* hybrid full viewing key `ak ‖ nk ‖ rivk` =
  `f58f1b0e3011f93d66e5876cc4b4d17dad8fb84513e67b9d278878dc83a19735`
  `a9f5042bcb8f4050e14f9d2323e47025a8d8cd39de60bbc86a827d7e2a44082c`
  `94650c2b52918a847286d22ac3852a4bcc1dd804f3c177b394aaa7671af8590b`
* raw external-scope address at diversifier index 0 =
  `906537a46daa8de3266bb3e214d5b22d72b438d2be8c535f0a0fbce53b7b7fdc466ba624773012e2cb741d`
* raw internal-scope address at diversifier index 0, the change receiver's
  address = `99d56c3bd6eeae08c350bca3807692f273597b9b66d114f6379d2691f73a22ec31d39e42444741bf611ca2`

## KEM seed and outgoing viewing key vectors

* `sk_hybrid` = `[01]×32`:
  * `d ‖ z` =
    `cf83da5a0f7d74cb695b1049196dd7713cb9ad21cb39b0771527301033fadb95`
    `51f7865e294e0c757ab90130a1bd4a2cae530f5f1eddd40c1b907a3c00357c50`
  * `ovk_hybrid` =
    `15d9e029836bb52ccc8e801a1a4195f0385806d8cbf38b92e5a9867428a419bf`
* `sk_hybrid` of seed `[01]×32`, coin type 1, account 0, given above:
  * `d ‖ z` =
    `6b7662a4106674e915f088ca8b6f4f0527b253f7cad07763750ead667cb3021e`
    `adbafc1646fc48ac913ebf85a0f0fe2931f1f548091c5b59cbb800aaef27a538`
  * `ovk_hybrid` =
    `e329553ad30210330661f01c0fa117bab1659db05d727b203eb7d73037e7004f`

## Context hash vector

* `context_hash` of `HybridContext` =
  `8d4558b61b4931bf854d687bb130f9c78d26b09b0db2060187be02f5764995f4`

## Note key derivation vectors

With `native_key` = `[01]×32`, `ephemeralKey` = `[02]×32`, `ss` = `[03]×32`,
`cmx` = `[04]×32`, `entry` = `050505`, the context `0606` in place of
`HybridContext`, and `ock` = `[07]×32`:

* `entry_hash` = `5f4685d69e66fb030bf4122e59c01fc3c6717d58353def629206bb6e344d7d48`
* `context_hash` = `18fc7ebf4068117970f42b8dc62d09697e30b4a1d9f1b591730f66117e760a77`
* `K` = `845f2a92807ebdb0b4f88067c23d9c0978ab2aebce467b605f401aa68699fd53`
* `ock'` = `ecad8a2f801fa49a9d9df102f13e07e9b558dd226fc2b15906daa458ac5460da`

These inputs exercise the hash structure only; a real entry is 1,088 bytes long.

# Open Issues

* The ZIP number, which is the placeholder 65535 in the derivation of hybrid
  spending keys, and the context string `HybridKeyContext`. Changing either
  changes every hybrid key and receiver.
* The personalization strings and `HybridContext` are placeholders until this
  ZIP is accepted. The context string `HybridKeyContext` and the
  personalizations `"ZakuraIwHybKemSd"` and `"ZakuraIwHybOvk__"` name a project
  while the other three begin with "Zcash"; all of them should become neutral
  names when the final values are fixed, which changes every test vector.
* Whether hybrid keys should use the $\mathsf{use\_qsk} = \mathsf{true}$
  derivation of Orchard key components instead. With
  $\mathsf{use\_qsk} = \mathsf{false}$, as this ZIP requires, `sk_hybrid` is a
  witness of a ZIP 2005 recovery proof ([What stays confidential]); with
  $\mathsf{use\_qsk} = \mathsf{true}$, the recovery statement is about the
  quantum spending key $\mathsf{qsk}$ instead [^zip-2005], so `sk_hybrid` would
  not be one. The false setting also excludes the branch that ZIP 2005 describes
  for FROST keys and for lighter recovery with hardware wallets. The
  true setting changes `rivk` and so every hybrid address, so the choice must be
  settled before any receiver is issued.
* A user-facing encoding of hybrid receivers, with a checksum, for example as a
  receiver type of a unified address [^zip-0316] with its own typecode, and a
  user-facing encoding of the hybrid viewing key. The raw encodings of this ZIP
  have no checksum, and the hybrid viewing key encoding has nothing that binds
  its parts to one another ([Imported hybrid viewing keys]). Such an encoding
  should carry no ECDH-only receiver for the same pool beside a hybrid
  receiver, because a sender that falls back to it defeats the scheme.
* Linkability under one KEM key per account, and a migration path to a
  diversifiable KEM such as Xiphos [^xiphos] once its security is established.
* Whether to derive the KEM seed and the outgoing viewing key from the full
  viewing key instead, as the full post-quantum privacy draft does for its KEM
  key [^full-pq]. The cost of the current choice is certain: a full viewing key
  alone neither finds nor reads hybrid notes, and a 192-byte key is needed that
  no existing export carries. Its benefit is independence from a key that is
  exported and shared, and from commitments whose binding rests on discrete
  logarithms; as the proof system's documentation claims, its zero knowledge
  does not rest on discrete logarithms, so proof witnesses add little to that
  benefit ([KEM seed from the spending key]). This should be settled before the
  derivation is fixed. A further alternative is to derive the KEM seed and
  `ovk_hybrid` from one intermediate 32-byte secret, which would shorten the
  hybrid viewing key to 128 bytes and bind those two parts to each other.
* A standalone export of the hybrid outgoing viewing key, which would need a
  separate key for change, as Orchard has an internal outgoing viewing key
  ([Capabilities of each key]).
* Light clients: how they obtain the entries they need without revealing which
  actions interest them [^delivery-light].
* Hardware wallets and multi-party signing, which need PCZT support for
  delivery entries and a way for a signer that did not build the bundle to check
  them.
* Whether a wallet should sweep refused notes automatically, and to which
  receiver.
* Whether to bind `encCiphertext`, or its authentication tag, into `ock'`. That
  would make `ock'` unique per note key and remove the rule that the same note,
  entry and context must not be encrypted twice with different shared secrets,
  which nobody can check. Under this ZIP the case cannot arise, so the question
  matters for other schemes that use the same key derivation. It has not been
  analysed ([Outgoing cipher key and the fixed nonce]).
* The relation of this ZIP to the full post-quantum privacy draft [^full-pq],
  and the migration path for hybrid funds if that draft or a successor is
  adopted.
* Test vectors that need ML-KEM-768: the encapsulation key of a given KEM seed,
  and the encryption and scanning of whole actions.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later](protocol/protocol.pdf)

[^protocol-inband]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3]. In-band secret distribution (Sapling and Orchard)](protocol/protocol.pdf#saplingandorchardinband)

[^protocol-orchardkeycomponents]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3]. Orchard Key Components](protocol/protocol.pdf#orchardkeycomponents)

[^delivery]: [Draft ZIP: Ironwood Opaque Delivery Field](draft-valargroup-ironwood-delivery-field.md)

[^delivery-threat]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'Threat Model'.](draft-valargroup-ironwood-delivery-field.md#threatmodel)

[^delivery-protects]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'What a hybrid scheme protects'.](draft-valargroup-ironwood-delivery-field.md#whatahybridschemeprotects)

[^delivery-exposed]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'What stays exposed'.](draft-valargroup-ironwood-delivery-field.md#whatstaysexposed)

[^delivery-privacy]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'Privacy Implications'.](draft-valargroup-ironwood-delivery-field.md#privacyimplications)

[^delivery-mitigations]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'Wallet-level mitigations and their costs'.](draft-valargroup-ironwood-delivery-field.md#wallet-levelmitigationsandtheircosts)

[^delivery-light]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'Light clients'.](draft-valargroup-ironwood-delivery-field.md#lightclients)

[^delivery-digest]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'Delivery digest'.](draft-valargroup-ironwood-delivery-field.md#deliverydigest)

[^delivery-guidance]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'Wallet guidance'.](draft-valargroup-ironwood-delivery-field.md#walletguidance)

[^delivery-fee]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'Changes to ZIP 317'.](draft-valargroup-ironwood-delivery-field.md#changestozip317)

[^delivery-scan]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'Recipient scanning cost'.](draft-valargroup-ironwood-delivery-field.md#recipientscanningcost)

[^delivery-open]: [Draft ZIP: Ironwood Opaque Delivery Field. Section 'Open Issues'.](draft-valargroup-ironwood-delivery-field.md#openissues)

[^zip-0032]: [ZIP 32: Shielded Hierarchical Deterministic Wallets](zip-0032.rst)

[^zip-0032-registered]: [ZIP 32: Shielded Hierarchical Deterministic Wallets. Section 'Specification: Registered key derivation'.](zip-0032.rst#specification-registered-key-derivation)

[^zip-0032-subtrees]: [ZIP 32: Shielded Hierarchical Deterministic Wallets. Section 'Registered subtrees'.](zip-0032.rst#registered-subtrees)

[^zip-0213]: [ZIP 213: Shielded Coinbase](zip-0213.rst)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0229-keys]: [ZIP 229: Version 6 Transaction Format. Section 'Motivation'.](zip-0229.md#motivation)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0307]: [ZIP 307: Light Client Protocol for Payment Detection](zip-0307.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^zip-2006]: [ZIP 2006: Restricting Transfers into the Orchard Pool](zip-2006.md)

[^fips-203]: [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard. August 2024.](https://doi.org/10.6028/NIST.FIPS.203)

[^gmp22]: [Paul Grubbs, Varun Maram and Kenneth G. Paterson. "Anonymous, Robust Post-Quantum Public Key Encryption". EUROCRYPT 2022.](https://eprint.iacr.org/2021/708)

[^mx23]: [Varun Maram and Keita Xagawa. "Post-Quantum Anonymity of Kyber". PKC 2023.](https://eprint.iacr.org/2022/1696)

[^halo2-zk]: [The halo2 Book: Protocol Description. Section 'Zero-knowledge and Completeness'.](https://zcash.github.io/halo2/design/protocol.html)

[^full-pq]: [Draft ZIP: Full Post-Quantum Privacy. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-full-pq-privacy.md)

[^xiphos]: [Draft ZIP: Xiphos: Diversifiable Kopis. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-xiphos.md)
