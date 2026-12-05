    ZIP: Unassigned
    Title: Bonsai: A Post-Quantum Transparent Signature Scheme
    Owners: Dev Ojha <dev@valargroup.dev>
            Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Consensus / Wallet
    Created: Pending submission
    License: MIT


# Terminology

The key words "MUST", "MUST NOT" and "SHOULD" in this document are to be
interpreted as described in BCP 14 [^BCP14] when, and only when, they
appear in all capitals.

* **SLH-DSA**: the stateless hash-based signature standard specified in
  FIPS 205 [^FIPS205], derived from SPHINCS+ [^SPHINCS+].
* **Randomizer**: a pseudorandom value hashed together with the message to
  form the message digest.
* **Position**: the bottom-layer one-time key, and the FORS instance under
  it, that the message digest selects.
* **FORS instance**: the k small hash trees of height a at one position,
  which together sign a message digest. FORS is a few-time signature
  scheme.
* **One-time key**: a Winternitz key that signs exactly one value.
* **XMSS tree**: a hash tree whose leaves are one-time keys.
* **Hypertree**: d layers of XMSS trees, in which each one-time key signs
  the root of a tree in the layer below, or a FORS public key in the bottom
  layer. The root of the single top tree is the public key.
* **Total height (h)**: the sum of the hypertree's layer heights. The
  hypertree has 2ʰ positions.
* **Hypertree pruning**: a signer-side choice to sign only from a fixed
  subset of positions, retrying the randomizer until the message digest
  selects one. Verifiers accept both kinds of signature the same way (see
  "Hypertree pruning").
* **Regular profile**: the pruned signer, for hardware wallets and phones.
* **High-volume profile**: the unpruned signer, for exchanges, mining pools
  and other very active servers.
* **Public seed**: the first half of a public key. Every tree and chain
  hash of the key takes it as input.
* **Lifetime**: the number of signatures after which a key's modeled FORS
  security falls below 160 bits. It differs per profile.
* **Signing budget**: the number of signatures a key may make: 2²¹ for a
  regular key and 2²⁸ for a high-volume key, each below its lifetime.


# Abstract

This ZIP proposes Bonsai, a stateless hash-based signature scheme derived
from SPHINCS+, for authorizing spends of Zcash transparent outputs once
ECDSA can no longer be trusted. It uses SHA-2 truncated to 160-bit internal
values, and 18 FORS trees of height 10 under a three-layer hypertree of
heights 16, 8 and 8, for 7,812-byte signatures and 40-byte public keys.

One signature format serves two kinds of signer. A regular signer, for regular users that prunes the hypertree so that key setup and
signing is faster. A high-volume signer, for exchanges,
mining pools that builds the whole hypertree and gets a
larger signing budget. Verifiers treat both the same.

These parameters were chosen to keep
signatures small enough to relay and to produce on a hardware wallet while
allowing repeated use of a key. This draft gives the evidence for those
choices and the limits of the security analysis.


# Motivation

Transparent Zcash spends use ECDSA. A sufficiently capable quantum computer
could derive an ECDSA private key from its public key and sign a spend. An
address can conceal a public key until spending, but a spend can expose the
key while another output remains locked to it. A recipient needs a way to
custody funds whose spending authority survives that exposure.

Hash-based signatures are the conservative choice for this. Their security
rests only on properties of hash functions, and Zcash already relies on
SHA-2 for its block hashes and transparent addresses. Lattice signatures
such as ML-DSA are smaller, but rest on newer assumptions, and the
stateful hash-based schemes XMSS and LMS are unsafe when a wallet is
restored from its seed onto a second device, which wallets do routinely.
A stateless scheme in the SPHINCS+ family needs no record of past
signatures.

The standard SLH-DSA parameter sets do not fit Zcash's constraints. They
plan for 2⁶⁴ signatures per key, far more than any wallet makes. The small
sets take minutes to sign on a hardware wallet, and the fast sets at the
128- and 192-bit levels produce signatures of 17 to 36 kilobytes that every
node would relay and store.
This proposal sizes a SPHINCS+ variant for the signing counts that Zcash
and Ethereum keys have actually shown, and for signing on a hardware wallet
in under 15 seconds (see "Rationale").


# Privacy Implications

* **Profile.** A regular signer uses only positions whose 9 fixed bits are
  zero, and a high-volume signer uses all positions. After a few
  signatures from one key, an observer can tell which profile it uses, and
  so whether it more likely belongs to a hardware wallet or phone or to a
  service. A single signature has a 1 in 512 chance of looking regular when
  it is not.

# Requirements

* A signature can be forged, by a classical or quantum attacker, only by
  breaking a property of SHA-2, with a margin of 160 bits for hash values
  against the classical attacker modeled in "Why 160-bit internal hash
  values?".
* A signer keeps no state: a key restored from its seed on any number of
  devices signs safely.
* A key keeps that security for at least 2²¹ signatures made by a hardware
  wallet or phone, and at least 2²⁸ made by a server.
* On a Ledger Nano S Plus, key setup and 90% of signatures each take at most
  15 seconds, including transfer over USB.
* A key generated on a phone can be imported into a hardware wallet.
* A signature is under 8,500 bytes, and every valid signature costs the
  verifier the same amount of hashing.

# Non-Requirements

* Zcash protocol integration, to be covered by a separate ZIP: transaction
  formats, scripts or address encodings, fees and limits, and derivation of
  keys from a wallet's seed phrase. The exceptions are the Unified Address
  receiver typecode and its Unified Incoming Viewing Key item (see "Unified
  Address receiver").

# Overview of the construction

This section is non-normative.

The scheme keeps the structure of SLH-DSA (SPHINCS+), as specified in
FIPS 205: a few-time signature at the bottom, and a stack of
one-time-signature trees above it that ties each signature back to the
public key. It departs from SLH-DSA in four ways. Every hash value except
the message digest is truncated to 20 bytes (see "Why 160-bit internal
hash values?" and "Choice of SHA-2"). The one-time signatures use a fixed
digit sum instead of checksum chains (see "Fixed digit sum"). The sizes
are its own (see "Parameter selection"). And a signer may prune the
hypertree, which verifiers do not see (see "Hypertree pruning").

To sign a message, the scheme hashes it into a digest with a randomizer
and uses FORS to sign the digest. A hypertree of one-time-signature XMSS
trees then binds that FORS public key to the public key.

```mermaid
flowchart BT
  MSG["Message + randomizer"]
  FORS["FORS instance"]
  HT["Hypertree of XMSS trees"]
  PK["Public key"]
  MSG -->|"digest"| FORS
  FORS -->|"FORS public key"| HT
  HT -->|"top root"| PK
```

**FORS signs the message.** The message, the randomizer and the public key
are hashed into a digest. The digest is used in two ways:

1. It selects the position: which bottom-layer one-time key, and which
   FORS instance under it, signs.
2. It selects one leaf in each of the instance's 18 FORS trees.

The signature reveals the leaf secrets with the neighbouring hashes needed
to rebuild each tree's root, and the roots hash together into the
instance's FORS public key. FORS is a few-time scheme: an instance stays
safe for a handful of signatures and weakens gradually with more.

**The hypertree authenticates the FORS public key to the root public
key.** It is built from one-time signatures. A one-time key may sign only
one value: signing a second, different value exposes enough of its secret
to forge. So every one-time key in the hypertree has a single fixed job.
In the bottom layer it signs the FORS public key at its position, and in
each layer above it signs the root of one tree below. All of these values
come from the secret seeds, so using a position again produces the same
signature and reveals nothing new. The one-time keys are grouped into XMSS
trees stacked in layers. This lets a single top root, the public key,
cover every FORS instance while signing rebuilds only a few small trees.

**The verifier walks up from the message to the public key.** It rebuilds
the FORS public key from the revealed leaves, recovers the one-time public
key from its signature, rebuilds that tree's root from its neighbouring
hashes, and repeats up the layers until it reaches the public key. It
follows one path per tree and never rebuilds a whole tree. A signature
therefore contains the randomizer, then for each FORS tree the revealed
leaf secret and its neighbouring hashes, then for each layer from the
bottom up one one-time signature with its counter and the neighbouring
hashes of that layer's tree (see "Encoding").

**The scheme is stateless.** Every secret and tree is derived from the
key's secret seeds, and the message digest chooses the position, so the
signer keeps no record of what it has signed. The price is that a busy key
eventually uses some positions more than once, and each extra use reveals
more leaves of that FORS instance (see "Measuring FORS reuse").


# Specification

## Notation

All values are byte sequences unless stated otherwise. $\mathbb{B}^{\mathbb{Y}[n]}$
is the type of byte sequences of length $n$, and $\mathbb{B}^{\mathbb{Y}}$ the type
of byte sequences of any length.

* $x \,\|\, y$ is the concatenation of $x$ and $y$.
* $\mathsf{first20}(x)$ is the first 20 bytes of $x$.
* $\mathsf{be32}(i)$ is the integer $i$, with $0 \leq i < 2^{32}$, as 4 bytes in
  big-endian order. $\mathsf{be64}(i)$ is likewise 8 bytes.
* $\mathsf{zeros}(n)$ is $n$ zero bytes.
* $\mathsf{SHA256}$ and $\mathsf{SHA512}$ are the hash functions of FIPS 180-4
  [^FIPS180], with outputs of 32 and 64 bytes.
* $\mathsf{HMAC}(K, x)$ is HMAC [^FIPS198] with $\mathsf{SHA512}$, key $K$ and
  message $x$, with a 64-byte output.
* An ASCII label is its literal bytes, without a terminator or length.
* Bits of a byte sequence are numbered from 0, most significant bit of
  each byte first. Bit 0 is the most significant bit of the first byte.
* Integers read from bits are unsigned and most significant bit first.

## Parameters

| Name | Value | Meaning |
|------|-------|---------|
| $n$ | 20 | Bytes in every hash value, secret and seed |
| $k$ | 18 | FORS trees per instance |
| $a$ | 10 | Height of each FORS tree |
| $d$ | 3 | Hypertree layers. Layer 0 is the bottom and layer 2 the top. |
| $h_0, h_1, h_2$ | 8, 8, 16 | Height of the XMSS trees in each layer |
| $h$ | 32 | Total height, $h_0 + h_1 + h_2$ |
| $g_0, g_1, g_2$ | 7, 7, 9 | Live height of each layer for a regular key |
| $\ell$ | 53 | Chains per one-time key, each carrying a digit from 0 to 7 |
| $\sigma$ | 232 | Required sum of the 53 digits |

The labels are the following ASCII strings:

| Label | Value | Length |
|-------|-------|-------:|
| $\mathsf{msgLabel}$ | `ZPQ-SHA2-160/FORS/v1` | 20 |
| $\mathsf{dgstLabel}$ | `ZPQ-SHA2-160/DGST/v1` | 20 |
| $\mathsf{digitLabel}$ | `ZPQ-SHA2-160/WOTS/v1` | 20 |
| $\mathsf{siblingLabel}$ | `ZPQ-SHA2-160/pruned-node/v1` | 27 |
| $\mathsf{keyLabel}$ | `ZPQ-SHA2-160/key/v1` | 19 |

A key has one of two modes, encoded as a byte: $\mathsf{mode} = 0$ for the
regular profile and $\mathsf{mode} = 1$ for the high-volume profile.

## Addresses

An address $A : \mathbb{B}^{\mathbb{Y}[22]}$ names the role of one hash call
within a key:

$A = \mathsf{layer} \,\|\, \mathsf{be64}(\mathsf{tree}) \,\|\, \mathsf{type} \,\|\, \mathsf{be32}(w_1) \,\|\, \mathsf{be32}(w_2) \,\|\, \mathsf{be32}(w_3)$

where $\mathsf{layer}$ and $\mathsf{type}$ are single bytes. This is the
compressed address of FIPS 205 [^FIPS205], with the same type numbers:

| Type | Used for | $(w_1, w_2, w_3)$ |
|-----:|----------|-------------------|
| 0 | One-time chain step, and the digit hash | (leaf, chain, step) |
| 1 | Compressing one-time chain ends into a one-time public key | (leaf, 0, 0) |
| 2 | Hypertree node | (0, height, index) |
| 3 | FORS leaf or node | (hypertree leaf, height, index) |
| 4 | Compressing FORS roots into a FORS public key | (hypertree leaf, 0, 0) |
| 5 | One-time secret | (leaf, chain, 0) |
| 6 | FORS secret | (hypertree leaf, 0, index) |

For types 3, 4 and 6, $\mathsf{layer}$ is 0, $\mathsf{tree}$ and "hypertree leaf"
name the bottom-layer one-time key at the signature's position, and FORS
indices count across all 18 trees: the node at height $j$ and position $i$
of tree $t$ has index $t \cdot 2^{a - j} + i$.

## Hash functions

Let $S : \mathbb{B}^{\mathbb{Y}[20]}$ be the key's public seed.

* $\mathsf{F}(A, X) = \mathsf{first20}(\mathsf{SHA256}(S \,\|\, \mathsf{zeros}(44) \,\|\, A \,\|\, X))$
  for $X : \mathbb{B}^{\mathbb{Y}[20]}$. Its input is 106 bytes.
* $\mathsf{T}(A, X) = \mathsf{first20}(\mathsf{SHA512}(S \,\|\, \mathsf{zeros}(108) \,\|\, A \,\|\, X))$
  for $X$ of 2, 18 or 53 values of 20 bytes. Its input is 190, 510 or
  1,210 bytes.
* The node at height $j \geq 1$ and index $i$ of a hash tree is
  $\mathsf{T}(A, L \,\|\, R)$, where $L$ and $R$ are the nodes at height
  $j - 1$ with indices $2i$ and $2i + 1$, and $A$ has words
  $(0, j, i)$ for a hypertree node or (hypertree leaf, $j$, index) for a
  FORS node.

**Root from a path.** Given a node $N$ at height 0 and index $x$ of a hash
tree, and its sibling nodes $P_1, \ldots, P_m$ from the bottom up, the node
above it at height $m$ is computed as follows. For each $j$ from 1 to $m$,
the pair is $N \,\|\, P_j$ if $x$ is even and $P_j \,\|\, N$ otherwise; then $x$
becomes $x \gg 1$, and $N$ becomes $\mathsf{T}$ of the pair at the address of
the node at height $j$ and index $x$.

**Message digest.** For a public key $\mathsf{PK} : \mathbb{B}^{\mathbb{Y}[40]}$,
a randomizer $R : \mathbb{B}^{\mathbb{Y}[20]}$ and a message
$M : \mathbb{B}^{\mathbb{Y}}$:

* $I = \mathsf{SHA512}(\mathsf{msgLabel} \,\|\, R \,\|\, \mathsf{PK} \,\|\, M)$,
  with an input of $80 + |M|$ bytes;
* $D = \mathsf{SHA512}(\mathsf{dgstLabel} \,\|\, R \,\|\, S \,\|\, I \,\|\, \mathsf{zeros}(4))$,
  with an input of exactly 128 bytes.

Bits $[10t, 10t + 10)$ of $D$, for $t$ from 0 to 17, are the FORS leaf index
$i_t$ of tree $t$. Bits $[180, 212)$ are the position $J$, an integer with
$0 \leq J < 2^{32}$. The remaining 300 bits are not used.

**Position.** At layer $\lambda$ with height $h_\lambda$, an index $J_\lambda$
names tree $J_\lambda \gg h_\lambda$ and leaf $J_\lambda \bmod 2^{h_\lambda}$.
$J_0 = J$, and $J_{\lambda+1} = J_\lambda \gg h_\lambda$, so that layer 2 has
the single tree 0.

**Digit hash.** For the value $V : \mathbb{B}^{\mathbb{Y}[20]}$ signed by the
one-time key at a layer, tree and leaf, and a counter $c$ with
$0 \leq c < 2^{32}$:

$G = \mathsf{first20}(\mathsf{SHA256}(\mathsf{digitLabel} \,\|\, S \,\|\, A \,\|\, V \,\|\, \mathsf{be32}(c)))$

where $A$ has that layer and tree, type 0 and words (leaf, 0, 0). Its input
is 86 bytes. $G$ is *valid* when its bit 0 is zero and its digits sum to
$\sigma$. Its digits $m_0, \ldots, m_{52}$ are bits $[1, 160)$ read as 53
three-bit integers, $m_i$ being bits $[1 + 3i, 4 + 3i)$.

**Pseudorandom functions.**

* Randomizer candidate $c$:
  $\mathsf{first20}(\mathsf{HMAC}(\mathsf{SK.prf},\ S \,\|\, \mathsf{msgLabel} \,\|\, M \,\|\, \mathsf{be32}(c)))$.
* Derived sibling at address $A$:
  $\mathsf{first20}(\mathsf{HMAC}(\mathsf{SK.prf},\ S \,\|\, \mathsf{siblingLabel} \,\|\, A))$.

<details>
<summary>

### Rationale for the hash inputs
</summary>

No two hash calls can share an input. The calls are:

| Call | Hash | Input, in order | Bytes |
|------|------|-----------------|------:|
| $\mathsf{F}$ | $\mathsf{SHA256}$ | $S$, 44 zero bytes, $A$, one value | 106 |
| Digit hash | $\mathsf{SHA256}$ | $\mathsf{digitLabel}$, $S$, $A$, $V$, counter | 86 |
| $\mathsf{T}$ | $\mathsf{SHA512}$ | $S$, 108 zero bytes, $A$, then 2, 18 or 53 values | 190, 510 or 1,210 |
| $I$ | $\mathsf{SHA512}$ | $\mathsf{msgLabel}$, $R$, $\mathsf{PK}$, $M$ | 80 + length of $M$ |
| $D$ | $\mathsf{SHA512}$ | $\mathsf{dgstLabel}$, $R$, $S$, $I$, 4 zero bytes | 128 |
| Parameter block | $\mathsf{SHA512}$ | $P$ | 167 |
| Secret seeds | HMAC keyed by $K_1$ and $K_2$ | $\mathsf{keyLabel}$, mode, role, $\mathsf{SHA512}(P)$ | 85 |
| Randomizer | HMAC keyed by $\mathsf{SK.prf}$ | $S$, $\mathsf{msgLabel}$, $M$, counter | 44 + length of $M$ |
| Derived sibling | HMAC keyed by $\mathsf{SK.prf}$ | $S$, $\mathsf{siblingLabel}$, $A$ | 69 |

The two $\mathsf{SHA256}$ calls differ in length. Within $\mathsf{F}$, and within
$\mathsf{T}$, the address differs in type or words, and the three uses of
$\mathsf{T}$ also differ in length. The digit hash shares its address with the
first step of the first chain of the same one-time key, so only its label
and length set it apart from $\mathsf{F}$.

An HMAC call hashes its key, padded to 128 bytes, before its message. $I$
and $D$ begin with different labels, and $P$ with the bytes 0, 0, 0, 20.
$\mathsf{T}$, $P$ and every HMAC call are longer than $D$. Bytes 40 to 127
are all zero in $\mathsf{T}$, all 0x36 or 0x5c in an HMAC call, and neither
in $P$. For $I$ to share an input with $\mathsf{T}$ or an HMAC call, its
bytes 60 to 79, which hold the root of the public key, would have to equal
those fixed bytes, which needs a preimage of $\mathsf{T}$. The two HMAC
messages under $\mathsf{SK.prf}$ start with $S$ and then differ in their
labels. The seed derivation has a different key, and its message has the
role byte, 0 or 1, at offset 20, where the other two have the first byte
of a label.

The randomizer comes before the message in $I$, so two messages whose hash
states collide partway through do not stay collided under a new randomizer.
The public key enters $I$, so one message gets unrelated digests under
different keys. The four zero bytes in $D$ are a digest-grinding counter
fixed at zero, since this parameter set does no grinding (see "Motivation
for each parameter").
They make the input of $D$ exactly one $\mathsf{SHA512}$ block before padding.

$\mathsf{F}$ pads the public seed to one $\mathsf{SHA256}$ block, and $\mathsf{T}$ to one
$\mathsf{SHA512}$ block, so a signer and a verifier compute the hash state after
that block once per key.
</details>

## Key generation

Key generation takes two secret inputs $K_1, K_2 : \mathbb{B}^{\mathbb{Y}[20]}$,
the public seed $S : \mathbb{B}^{\mathbb{Y}[20]}$ and a mode.

$K_1$ and $K_2$ MUST be kept secret. Together they MUST be either chosen
uniformly at random for each key, or derived from the wallet's secrets by a
pseudorandom function under a derivation path used for no other key.

$S$ MUST be either chosen uniformly at random for each key, independently of
every other key, or derived from the wallet's secrets by a pseudorandom
function under a derivation path used for no other key. No party other than
the key's owner may choose or influence it. A wallet MUST retain the mode
with the secrets from which the key was generated, since the same inputs
give a different key in the other mode.

**Parameter block.** $P : \mathbb{B}^{\mathbb{Y}[167]}$ lists every value that
decides which value a one-time key signs and which digits it reveals. Every
integer is $\mathsf{be32}$, and every label is $\mathsf{be32}$ of its length followed
by its bytes. Heights are listed bottom layer first.

| Offset | Bytes | Field | Value |
|-------:|------:|-------|------:|
| 0 | 4 | Hash value size in bytes | 20 |
| 4 | 4 | FORS trees | 18 |
| 8 | 4 | FORS tree height | 10 |
| 12 | 4 | Grinding bits | 0 |
| 16 | 4 | Hypertree layers | 3 |
| 20 | 4 | Layer 0 height | 8 |
| 24 | 4 | Layer 0 live height for a regular key | 7 |
| 28 | 4 | Layer 1 height | 8 |
| 32 | 4 | Layer 1 live height for a regular key | 7 |
| 36 | 4 | Layer 2 height | 16 |
| 40 | 4 | Layer 2 live height for a regular key | 9 |
| 44 | 4 | Bits per digit | 3 |
| 48 | 4 | Chains per one-time key | 53 |
| 52 | 4 | Required digit sum | 232 |
| 56 | 4 | Leading digit-hash bits required to be zero | 1 |
| 60 | 4 | Counter bytes | 4 |
| 64 | 24 | Message label | $\mathsf{msgLabel}$ |
| 88 | 24 | Digest label | $\mathsf{dgstLabel}$ |
| 112 | 24 | Digit label | $\mathsf{digitLabel}$ |
| 136 | 31 | Derived sibling label | $\mathsf{siblingLabel}$ |

$\mathsf{SHA512}(P)$ is
`37098baae7b6f8107f3a801069d7f031bb9a922adc615360d71fe2eda8d2835341992a48f998278f3dd3a5d804cc5c40aafa7497bf506830d8718fa76b875b2b`.

**Secret seeds.** For $\mathsf{role} = 0$ and $\mathsf{role} = 1$:

$\mathsf{first20}(\mathsf{HMAC}(K_1 \,\|\, K_2,\ \mathsf{keyLabel} \,\|\, \mathsf{mode} \,\|\, \mathsf{role} \,\|\, \mathsf{SHA512}(P)))$

where $\mathsf{mode}$ and $\mathsf{role}$ are single bytes. Role 0 gives
$\mathsf{SK.seed}$ and role 1 gives $\mathsf{SK.prf}$, each of type
$\mathbb{B}^{\mathbb{Y}[20]}$.

A change to any value in $P$ gives unrelated secret seeds from the same
inputs. A change to the construction that $P$ does not describe, such as
the hash functions, the address layout or how digits are read, MUST change
$\mathsf{keyLabel}$.

<details>
<summary>

### Rationale for the secret seeds
</summary>

Several values in $P$, such as the digit sum and the live heights, change
no byte of a signature. Without $P$ in the derivation, a parameter set
retuned in one of them would make the same one-time keys sign different
values or reveal different digits, which breaks a one-time key (see "Fixed
digit sum"). With it, a retuned parameter set has different keys.

Both secret inputs enter both secret seeds. Every one-time secret comes
from $\mathsf{SK.seed}$, but a regular key's derived siblings come from
$\mathsf{SK.prf}$ and enter the tree roots that the one-time keys of layers 1
and 2 sign. If each seed came from one input alone, reusing $K_1$ with
another $K_2$ would make those one-time keys sign two different roots.
Here a change to either input gives unrelated seeds, and so a different
key.
</details>

**One-time keys.** The secret of chain $i$ of a one-time key is
$\mathsf{F}(A, \mathsf{SK.seed})$, with $A$ of type 5 at that key's layer and
tree and words (leaf, $i$, 0). Chain step $s$, for $s$ from 0 to 6, applies
$\mathsf{F}$ with type 0 and words (leaf, $i$, $s$). The end of a chain is its
secret after all seven steps. The one-time public key, a leaf of the
hypertree, is $\mathsf{T}$ over the 53 chain ends in order, with type 1 and
words (leaf, 0, 0).

**Derived siblings.** A regular key does not build the right half of the
hash tree above its live height in any layer. In its place it uses the
derived sibling at the address of type 2, at that layer and tree, with
words $(0, j, 1)$, for each height $j$ from $g_\lambda$ to $h_\lambda - 1$. Its
own nodes at those heights all have index 0.

**Public key.** The top tree is layer 2, tree 0.

* For a high-volume key, the root $\mathsf{PK.root}$ is the root of the full
  top tree of $2^{16}$ leaves.
* For a regular key, build leaves 0 to 511 and fold them into the node at
  height 9 and index 0. Then for each height $j$ from 9 to 15, combine the
  current node, as the left child, with the derived sibling at words
  $(0, j, 1)$, into the node at height $j + 1$ and index 0. The node at
  height 16 is $\mathsf{PK.root}$.

The public key is $\mathsf{PK} = S \,\|\, \mathsf{PK.root}$, of type
$\mathbb{B}^{\mathbb{Y}[40]}$.

## Signing

A signature is computed from $\mathsf{SK.seed}$, $\mathsf{SK.prf}$, $\mathsf{PK}$,
the mode and a message $M : \mathbb{B}^{\mathbb{Y}}$.

The message is signed as given. It is not hashed beforehand, and no
context string or length is added to it. A protocol that uses this scheme
defines $M$, and is responsible for keeping the messages it signs for
different purposes distinct.

1. **Randomizer and position.** For $c$ from 0 upward, let $R$ be randomizer
   candidate $c$, and compute $D$, the indices $i_t$ and the position $J$.
   A high-volume signer takes candidate 0. A regular signer takes the first
   candidate for which $J \mathbin{\&} \mathtt{0xFE008080} = 0$, that is, bits
   25 to 31, 15 and 7 of $J$ are zero, counting from the least significant
   bit. If no $c < 2^{32}$ qualifies, signing fails.
2. **FORS.** At the bottom-layer tree $J \gg 8$ and leaf $J \bmod 256$, for each
   tree $t$ from 0 to 17, let $x = 1024t + i_t$. The secret is
   $\mathsf{F}(A, \mathsf{SK.seed})$ with type 6 and words (hypertree leaf, 0, $x$),
   and its leaf is $\mathsf{F}$ of the secret with type 3 and the same words.
   Output the secret and its 10 sibling nodes from the leaf up. Compute the
   18 roots and compress them, in order, with $\mathsf{T}$ at type 4. The result
   is the first signed value $V$.
3. **Hypertree.** For each layer $\lambda$ from 0 to 2, take the tree and leaf
   from $J_\lambda$. Find the smallest counter $c$ for which the digit hash of
   $V$ is valid; if there is none below $2^{32}$, signing fails. Output
   $\mathsf{be32}(c)$, then chain $i$'s secret advanced by $m_i$ steps for each
   $i$, then the $h_\lambda$ sibling nodes from the leaf up. A regular signer
   builds the live subtree of each tree and uses derived siblings above it;
   a high-volume signer builds every tree in full. Set $V$ to the root of
   the tree.

A signer MUST use the smallest qualifying counter in step 3, at every layer
of every signature. A parallel search MUST return the smallest qualifying
counter, not the first one any worker finds, and an interrupted search MUST
NOT resume past a counter it has not checked. Verifiers do not check this
rule (see "Fixed digit sum").

A signer MUST compute $R$ itself as specified in step 1, and MUST NOT sign
with a randomizer chosen by another party.

A signer that keeps a cache of tree nodes, including one held by another
device, MUST check every node it reads from the cache against its own
$\mathsf{PK.root}$ before releasing any part of a signature that depends on it.

**Signing budget.** A signer MUST NOT make more than $2^{21}$ signatures with
a regular key or $2^{28}$ with a high-volume key. The budget covers all
copies of a key together. Nothing in a signature shows how many signatures
its key has made, so no verifier can enforce it. A signer that could
exceed the regular budget SHOULD use a high-volume key. A signer that could
exceed the high-volume budget MUST count its signatures in storage that
survives restarts, update the count before releasing each signature, and
stop at the budget or move to a new key. Concurrent signers with one key
MUST reserve signatures from one count, or from disjoint allocations whose
sum fits the budget. Recovery from a backup MUST preserve the signatures
already reserved, including those reserved since the backup was made. A
signer that cannot establish how much of an allocation remains MUST stop
using that allocation or move to a new key.

## Verification

Given a public key, a message $M$ and a signature, a verifier:

1. Rejects unless the public key is exactly 40 bytes and the signature
   exactly 7,812 bytes, and splits the public key into $S$ and
   $\mathsf{PK.root}$.
2. Computes $D$ with the signature's first 20 bytes as $R$, the public key
   as given and the exact message $M$, and reads the indices $i_t$ and the
   position $J$.
3. Recovers the FORS public key. Every address in this step has layer 0,
   tree $J \gg 8$ and, as its hypertree leaf, $J \bmod 256$. For each tree
   $t$ from 0 to 17, in order, it reads a secret and 10 siblings. With
   $x = 1024t + i_t$, the leaf is $\mathsf{F}$ of the secret at type 3 with
   words (hypertree leaf, 0, $x$), and the root of tree $t$ is the root
   from the path of that leaf, at index $x$, with those siblings. $V$ is
   $\mathsf{T}$ of the 18 roots in order, at type 4.
4. Recovers each layer's root. For each layer $\lambda$ from 0 to 2, with
   the tree and leaf that $J_\lambda$ names (see "Position"), it reads the
   4-byte counter and rejects unless the digit hash of $V$ is valid. For
   each chain $i$ from 0 to 52, in order, it reads a chain value and
   applies chain steps $m_i$ to 6 to it; a chain value with $m_i = 7$ is
   left as it is. The one-time public key is $\mathsf{T}$ of the 53 results
   in order, at type 1. The new $V$ is the root from the path of that key,
   at the leaf's index, with the layer's $h_\lambda$ siblings.
5. Accepts if and only if the final $V$ equals $\mathsf{PK.root}$.

A verifier MUST NOT reject a signature because its position lies outside a
regular signer's slice, or because its counter is not the smallest
qualifying one.

Every valid signature costs the verifier 139 chain steps and one digit hash
per layer, $53 \cdot 7 - 232 = 139$.

## Encoding

A public key is $S \,\|\, \mathsf{PK.root}$, 40 bytes. A signature is 7,812
bytes, laid out as follows, with offsets zero-based and the end excluded.
There are no headers, length prefixes, optional fields or trailing bytes.

| Bytes | Field |
|-------|-------|
| 0–20 | Randomizer $R$ |
| 20–3,980 | 18 FORS proofs of 220 bytes: the secret, then 10 siblings |
| 3,980–5,044 | Layer 0: counter, then 53 chain values |
| 5,044–5,204 | Layer 0: 8 siblings |
| 5,204–6,268 | Layer 1: counter, then 53 chain values |
| 6,268–6,428 | Layer 1: 8 siblings |
| 6,428–7,492 | Layer 2: counter, then 53 chain values |
| 7,492–7,812 | Layer 2: 16 siblings |

The size is $20 + 20k(a + 1) + d(4 + 20\ell) + 20h = 20 + 3{,}960 + 3{,}192 + 640 = 7{,}812$.

## Unified Address receiver

This section assigns a ZIP 316 [^zip-0316] typecode to a Bonsai receiver, so
that a Unified Address can name a Bonsai destination. ZIP 316 takes
additions to its typecode registry from 2xxx-series ZIPs. The ZIP Editors
add the entry below to that registry when this ZIP reaches Proposed status;
until then the typecode is provisional.

| Typecode | Description                                           | R0   | R2 zu | R2 tu |
|----------|-------------------------------------------------------|------|-------|-------|
| 0x04     | Post-quantum transparent, Bonsai (format 0, scheme 1) | open | ❌    | ✅    |

The R0 and R2 columns cover Unified Addresses. Typecode 0x04 is also
permitted in a Revision 2 UIVK (see "Incoming viewing key item"). It is not
permitted in a UFVK until a follow-up proposal defines UFVK semantics.

When a sender selects provisional UA typecode `0x04`, it MUST write format
byte `0x00` and scheme byte `0x01` (Bonsai) into the post-quantum output, as
specified in the outputs integration ZIP [^pq-outputs-zip]. It MUST copy the
receiver's 32-byte script commitment into the output unchanged:

```text
Decoded UA receiver item   04 | 20 | commitment[32]
Serialized PQ output       value[8, little-endian] | 00 | 01 | commitment[32]
```

Here `20` (hexadecimal) is the 32-byte receiver data length, and the sender
supplies the 8-byte little-endian payment value.

* **Data.** The data is the 32-byte commitment of the post-quantum output
  that pays the receiver: SHA-256 of the output's spending script, as the
  integration ZIP defines it. Consumers MUST reject a receiver whose data
  is any other length.
* **It is a transparent Item.** A Revision 2 Unified Address that contains
  it MUST use the `tu` prefix, and it may be the only receiver there. A
  `zu` address MUST NOT contain it.
* **Viewing keys.** A Revision 2 Unified Incoming Viewing Key (UIVK) may
  carry Bonsai receiver commitments under typecode 0x04 (see "Incoming
  viewing key item"). Unified Full Viewing Key (UFVK) semantics, including
  change receivers and deriving a UIVK from a UFVK, are left to a follow-up
  proposal.
* **Allowed receivers.** A Unified Address that contains a Bonsai receiver
  (0x04) MUST contain exactly one Bonsai receiver. It may also contain one
  Orchard-protocol receiver (0x03), which pays into the Ironwood pool
  [^zip-2005] after NU6.3. Consumers that recognize Bonsai MUST reject a
  Bonsai-bearing Unified Address containing any other receiver item,
  including P2PKH (0x00), P2SH (0x01), Sapling (0x02), or an unrecognized
  non-metadata receiver item. Permitted ZIP 316 metadata items are evaluated
  independently under ZIP 316.
* **Preference order.** Sapling, P2SH, and P2PKH cannot accompany a Bonsai
  receiver and are excluded. For a valid mixed address containing both a
  Bonsai receiver and an Orchard-protocol (Ironwood) receiver, the proposed
  sender priority is Bonsai first when the sender supports both, with
  senders that support only one paying the receiver they support; this
  priority remains open for review.

Open questions for the ZIP Editors:

* May a Revision 0 Unified Address carry this receiver beside an
  Orchard-protocol receiver? Revision 0 lists its transparent typecodes by
  number (0x00 and 0x01). If the answer is no, a Unified Address with this
  receiver is always a Revision 2 `tu` address.
* Rejecting unrecognized receiver items alongside Bonsai requires an
  explicit exception to ZIP 316's rule in "Requirements for both Unified
  Addresses and Unified Viewing Keys" (*"With the exception of
  MUST-understand Metadata Items, Consumers MUST ignore constituent Items
  with Typecodes they do not recognise"*). Should ZIP 316 record a Bonsai
  exception in that section, or should Consumers ignore unrecognized
  non-MUST-understand items for forward compatibility and reject only
  recognized forbidden receivers (P2PKH, P2SH, Sapling, and other
  transparent receiver types)?

### Incoming viewing key item

To support watch-only wallets, a Revision 2 Unified Incoming Viewing Key
(UIVK) [^zip-0316] may include one item with provisional typecode `0x04`.
Its payload is $N \ge 1$ concatenated 32-byte Bonsai script commitments
$[c_0, c_1, \dots, c_{N-1}]$, framed using ZIP 316's CompactSize typecode
and payload length fields with no separate count field. Consumers MUST
reject an empty payload or any payload whose byte length is not a multiple
of 32.

A UIVK that contains the Bonsai item MAY also contain one Orchard IVK item
(0x03) and metadata items. It MUST NOT contain any other data item,
including P2PKH (0x00), P2SH (0x01), Sapling (0x02), or an unrecognized
data item. Consumers that recognize Bonsai MUST reject a UIVK that violates
this rule. ZIP 316 derives one receiver from each item of a UIVK, so this
rule ensures that every Unified Address derived from it satisfies "Allowed
receivers". The unrecognized-item question under "Unified Address receiver"
applies here as well.

When deriving a Unified Address from a UIVK at diversifier index $j$ (see
ZIP 316, "Deriving a Unified Address from a UIVK" [^zip-0316]):

* **Index mapping.** A diversifier index $j$ is valid for the Bonsai UIVK
  item if and only if $0 \le j < N$, in which case derivation selects the
  32-byte commitment $c_j$ as the Bonsai receiver item (`04 | 20 | c_j`).
* **List exhaustion.** Any diversifier index $j \ge N$ is invalid for the
  Bonsai UIVK item. Consumers MUST NOT derive a Bonsai receiver (or a
  Unified Address containing one) at $j \ge N$ until the signer exports an
  updated list covering index $j$.
* **Append-only re-exports.** Because Bonsai key derivation is
  all-hardened, an importing watch-only wallet can monitor and derive only
  the exported commitments and cannot derive subsequent receivers. When a
  signer exports an updated UIVK for the same account with additional
  receivers, it MUST preserve all earlier commitments at their existing
  indices and append new commitments at the end. On reimport for the same
  account, a wallet MUST verify that the existing prefix matches (rejecting
  an import that changes a commitment at an already-known index) and SHOULD
  append any new commitments while continuing to watch earlier ones.
  Reimporting the same list is idempotent.

**Worked example.** Let $A$, $B$, and $C$ be three distinct 32-byte script
commitments (for example, `0x11`, `0x22`, and `0x33` each repeated 32
times). Before ZIP 316 wrapping, two independent wallets importing the
initial export (`40` hex = 64 bytes) and then the updated export (`60` hex
= 96 bytes) derive identical Bonsai receiver items at every index:

```text
Initial export  (N = 2):  04 | 40 | A | B
  diversifier index 0  -> 04 | 20 | A
  diversifier index 1  -> 04 | 20 | B
  diversifier index 2  -> invalid (list exhausted; MUST fail)

Updated export  (N = 3):  04 | 60 | A | B | C
  diversifier index 0  -> 04 | 20 | A   (unchanged)
  diversifier index 1  -> 04 | 20 | B   (unchanged)
  diversifier index 2  -> 04 | 20 | C
```

Open question: Unified Full Viewing Key (UFVK) semantics, including change
receivers and deriving a UIVK from a UFVK, are tracked separately.


# Deployment

This ZIP specifies a signature scheme only. Its deployment will be
specified by the ZIP that integrates it into the transparent protocol.


# Rationale

## Custom parameters

No standard parameter set fits a hardware wallet (see "Motivation").
leanSPHINCS [^leanSPHINCS], Ethereum's most recent design, plans for fewer
signatures per key as we do, but optimizes for the cost of proving
signatures in aggregate.

We compared the NIST parameter sets and leanSPHINCS with Bonsai on
a Ledger Nano S Plus, an iPhone 16e and an x86-64 server without SHA-NI.

| Parameter set | Hash bits | Bytes | Ledger signing | Mobile signing | Server signing | Verifier work |
|---------------|----------:|------:|---------------:|---------------:|---------------:|--------------:|
| Bonsai (regular / high-volume) | 160 | 7,812 | 13.1 s | 0.03 / 0.04 s | 0.14 s | 1× |
| leanSPHINCS, SHA-256 in place of Keccak-256 | 128 | 7,740 | 76.0 s | 0.16 s | 0.51 s | 0.6× |
| SHA2-128s | 128 | 7,856 | 332.4 s | 0.10 s | 0.97 s | 2.8× |
| SHA2-192s | 192 | 16,224 | 651.9 s | 0.17 s | 1.7 s | 4.0× |
| SHA2-128f | 128 | 17,088 | 16.7 s | 0.004 s | 0.05 s | 7.7× |
| SHA2-192f | 192 | 35,664 | 29.6 s | 0.007 s | 0.08 s | 11.3× |

Ledger and server signing are 90th percentiles, except the SLH-DSA sets on
the Ledger, which signed once each [^evidence-site-benchmarks]
[^evidence-bonsai-hardware-wallets] [^evidence-ledger-slh-dsa-sha2]
[^evidence-ledger-hash-alternatives]. Verifier work is modeled
[^evidence-bonsai-model].

The 128-bit sets and leanSPHINCS fall below our hash-width requirement
(see "Why 160-bit internal hash values?"). At the 192-bit level, the
available option is either impractical to sign on a hardware wallet (192s,
about 11 minutes) or more than four times Bonsai's size (192f,
35,664 bytes), which would strain the bandwidth every node spends on
relaying and storing transactions. We therefore trade some hash width for
size and signing speed, and size the scheme for the signature counts that
keys have actually made (see "Signer profiles and per-key lifetime").

## Security analysis

The goal is existential unforgeability under chosen-message attack: an
attacker who sees signatures on messages of its choice cannot sign any
other message, while the key stays within its signing budget. The target
is 160 bits against a classical attacker: a forger's single guess succeeds
with probability about 2⁻¹⁶⁰, a 1 in 2.4 trillion chance a year against the
attacker assumed in "Why 160-bit internal hash values?".

SPHINCS+ is proven unforgeable, including against quantum attackers, from
a few properties of its hash functions and of the pseudorandom function
that derives its secrets [^SPHINCS+] [^HK22]. No proof yet covers this
construction as a whole; the design goal is that a forgery requires
breaking one of the same properties. Three of them set the parameters, and
each is sized to cost 160 bits:

* **Output width (second-preimage resistance).** To forge, an attacker
  must find a new input that hashes to one of the values in a key's trees.
  With 160-bit outputs, that takes about $2^{160}$ tries. Every hash input
  starts with the key's public seed and the hash's own address, so one try
  can only hit one target, however many targets exist [^HRS16]. FIPS 205
  makes the same assumption about truncated SHA-2 [^FIPS205]. The best
  published attacks on SHA-2 work only on reduced versions: 45 of
  SHA-256's 64 rounds and 50 of SHA-512's 80 [^KRS12].
* **Internal state (DM-SPR).** SHA-2 reads a long input one block at a
  time and carries a running internal state between blocks. If an
  attacker's input reaches the same state as the target's partway
  through, the attacker can append the target's remaining blocks and get
  the same output [^PKC22]. A collision in a $c$-bit state costs about
  $2^{c/2}$: $2^{128}$ for SHA-256, below our $2^{160}$ target. We
  therefore use SHA-512 for every hash whose input would take more than
  one SHA-256 block after the public seed's block: the tree nodes and the
  compression of FORS and one-time public keys. SHA-512's 512-bit state
  puts a collision at $2^{256}$, 96 bits above the target. The margin is
  deliberate: collision attacks gained about 46 bits on SHA-0 [^MP08] and
  19 bits on SHA-1 [^SHAmbles], and the SHA-256 SPHINCS+ parameter sets
  for NIST category 5 lost about 40 bits through their internal state
  [^PKC22], which is why FIPS 205 also uses SHA-512 there [^FIPS205].
  SHA-256 remains in the chain steps, FORS leaves, secret derivation and
  digit hash. For all but the digit hash, the input fits in one block
  after the public seed's block, so the only internal state before the
  output is fixed by the public seed, and the attacker cannot change it.
  The digit hash's first block holds a label, the public seed, the address
  and only the first two bytes of the signed value, so an attacker can
  reach at most 2¹⁶ states there, too few to find a collision.
* **Interleaved target subset resilience (ITSR) of the message digest.**
  Each signature reveals one leaf in each FORS tree at the position its
  digest selects. The attacker wins by finding a message whose digest
  selects a position and leaves that are all already revealed, possibly by
  different earlier signatures for different trees ("interleaved")
  [^SPHINCS+]. Unlike the other two properties, this one weakens as the
  key signs. The FORS layout keeps it at 160 bits up to each profile's
  lifetime, and lets it fall gradually after that (see "Measuring FORS
  reuse").

The scheme is as strong as the weakest of these. Every tree and chain hash
takes the key's public seed, and the digest takes the public key, so one
hash call can aim at only one key. The per-key figure is therefore also
roughly the chance that some key on the chain is forged, provided every
key's public seed is its own and unpredictable and every key stays within
its signing budget (see "Specification"). Secret values come from the
secret seeds through SHA-256 used as a pseudorandom function, and the
secret seeds and randomizers through HMAC-SHA-512, so guessing them also
costs 2¹⁶⁰.

**The message digest.** It is the one hash not truncated to 20 bytes. It
follows the layout of SLH-DSA with SHA-2 [^FIPS205]: the randomizer comes
before the message, and the public key is hashed with it. A chosen-message
attacker therefore cannot predict which FORS leaves a signature will
reveal, and cannot prepare two messages in advance that share a digest. A
forger needs a fresh digest whose 212 bits land on revealed leaves, which
is the ITSR bound above, not a collision.

**What is not claimed.** Properties against a dishonest key owner, such as
one signature verifying for only one message [^BUFF]. A key owner can make
one signature valid for two messages by finding two whose digests agree in
the 212 bits that verification reads, about 2¹⁰⁶ work by generic collision
search, however wide the digest's first stage is. ECDSA, which transparent
outputs use today, lacks these properties too, and a transparent spend
does not need them: its output commits to the hash of the key or script
that may spend it, and the signed message is a digest of the whole
transaction.

**Quantum attackers.** The figures above are classical. Grover's algorithm
finds a 160-bit preimage in about 2⁸⁰ hash evaluations, but they must run
in sequence, so a search limited to depth D costs about max(2⁸⁰, 2¹⁶⁰/D)
evaluations in total. FIPS 205 rates its parameter sets with 16-byte hash
values at NIST's category 1 [^FIPS205]. Bonsai's 20-byte values
cost more to invert generically, but it claims no category: the
construction, its pruning and its one-time-signature rules have not been
analysed against the category definitions.

The construction departs from SLH-DSA in its fixed digit sum (see "Fixed
digit sum") and in pruning (see "Hypertree pruning").

## Why 160-bit internal hash values?

We use 160-bit internal hash values. The analyzed alternatives are 128 and
192 bits.

Based on published data on Bitcoin mining, a yearly expenditure of about
\$10 billion produces about 2⁹⁵·⁶ SHA-2 invocations: about \$8 billion of
electricity and \$2 billion of replacement ASIC manufacturing. The cost of
electricity and of ASIC manufacturing are both expected to fall
substantially over the coming decades. Budgeting an aggressive 100,000-fold
cost improvement, and an attacker spending \$1 trillion a year in today's
dollars, gives about 2¹¹⁸·⁹ SHA-2 invocations a year. As a physical ceiling
we also consider 2¹³³·⁸ a year: all sunlight reaching Earth, spent at the
minimum energy a bit operation can cost [^evidence-attacker-models].

Against the assumed attacker, 128-bit values leave about a 1 in 550 chance
per year, which we consider inappropriate once a margin for cryptanalysis
is added. 160-bit values leave a 1 in 2.4 trillion chance per year against
the assumed attacker, and 1 in 76 million against the physical ceiling
[^evidence-attacker-models].

Using 192-bit values adds 32 bits of ideal fixed-target preimage margin,
but grows the signature faster than the width: every hash value gets 20%
longer, and each one-time signature also needs more chains to sign the
longer value. In an earlier candidate profile, the signature grew 31%,
from 8,536 to 11,200 bytes [^evidence-ledger-width-18x9].

## Choice of SHA-2

SHA-512 serves wherever security depends on DM-SPR (see "Security
analysis"), and also for the message digest, the randomizer and the
derivation of the secret seeds, the last two as HMAC-SHA-512. SHA-256
serves everywhere else. SLH-DSA makes the same split at its 192- and
256-bit levels [^FIPS205]. We compared SHA-2 with the alternatives:

| Hash option | Ledger signing, relative to SHA-2 | In FIPS 205 | In Zcash today | Conclusion |
|-------------|-----------------------------------|-------------|----------------|------------|
| **SHA-2 (selected)** | 1.00× | Used by the 192- and 256-bit SLH-DSA sets | Block hashes, transparent addresses, Sprout signatures [^protocol] | Selected. |
| SHAKE256 | 4.47×: 74.6 s against 16.7 s with 128f parameters [^evidence-ledger-hash-alternatives] | Standardized alternative | None | Rejected. It does guarantee its internal state against collisions, but it is far slower on the device. |
| BLAKE2b | 1.33×: 32.45 s against 24.41 s, on an earlier 24-byte pruned 15×10 prototype [^evidence-ledger-hash-alternatives] | Outside | Transaction digests | Rejected. Its 512-bit state has no rated collision resistance beyond the hash as a whole, and it signs more slowly. |
| BLAKE3 | 0.95×: 23.20 s against the same control and prototype [^evidence-ledger-hash-alternatives] | Outside | ZIP 2005 key derivation [^zip-2005] | Rejected. Its 256-bit state caps DM-SPR at 128 bits, so it could only stand in for SHA-256 in the chains and leaves. |
| BLAKE2s | 0.84× only as hand-written assembly; 1.04–1.09× compiled from Rust [^evidence-blake2s-vs-sha256] | Outside | Sapling nullifiers, viewing keys | Rejected. Same 256-bit state limit, and any gain depends on hand-written code and the verifier's hardware. |
| Keccak-256 | Not measured | Outside | None | Rejected. Built on the same permutation as SHAKE256, the slowest option we measured. |

SHA-2 is also believed to be cheaper than Keccak inside zero-knowledge
proofs, which matters if signatures are later proved in a SNARK (see
"Pricing bandwidth against verification").

## Fixed digit sum

Each one-time signature turns the value it signs into digits from 0 to 7,
and each digit says how many steps along its own hash chain the signature
reveals. Anyone can take a revealed value and hash it further, so an
attacker could raise a digit without knowing the secret. Standard SLH-DSA
prevents this with 3 extra checksum chains that move the other way. We use
a different rule: the signer hashes the value with a 4-byte counter and
retries until the digits sum to exactly 232. An attacker who raises one
digit must then lower another, which means inverting a hash. It is the
checksum held at a constant, so the checksum chains are dropped.

The counter also forces the top bit of the hashed value to zero, so 53
chains of 3 bits carry the 160-bit value instead of 54. About one counter
in 4,141 meets both conditions, roughly 1.2 s per signature across the 3
layers at an assumed 0.1 ms per try [^evidence-bonsai-model]. In exchange,
each layer is 76 bytes smaller, and the verifier hashes 140 times per
layer instead of about 202, because a sum above the average leaves fewer
steps to finish each chain.

This construction is WOTS+C from SPHINCS+C [^SPHINCS+C], which proves it
as secure as standard WOTS+. leanSPHINCS uses it as its one-time signature
too. It was presented in NIST's standardization process but is not part of
FIPS 205.

## Signer profiles and per-key lifetime

Most keys sign rarely: 99% of Zcash transparent keys have signed at most
321 times [^evidence-zcash-key-usage]. The keys that sign the most, up to
about 2²⁶ times, belong to exchanges, mining pools and funds, which run
servers [^evidence-zcash-key-usage] [^evidence-ethereum-key-usage]. We
therefore define two signer profiles over one signature format. A regular
signer, for hardware wallets and phones, prunes the hypertree. A
high-volume signer, for exchanges, mining pools and other very active
servers, builds every tree.

Each profile has a lifetime: the number of signatures up to which a key
keeps 160 bits of FORS security. NIST's additional SLH-DSA parameter sets
limit a key in the same way, to 2²⁴ signatures [^SP800-230]. We require at
least 2²¹ signatures for a regular key and 2²⁸ for a high-volume key, which
are the signing budgets in the Specification. The chosen layout reaches
2²¹·⁵, about 2.9 million, and 2²⁸·⁸, about 462 million
[^evidence-bonsai-model]. Past its lifetime a key loses security gradually
rather than failing.

We set each lifetime by the busiest key within its profile, rather than
the busiest across all wallets. Labelled keys are attributed to a known
organization, such as an exchange, mining pool or fund. Unlabelled keys
are not, so the busiest of them stands for the busiest ordinary wallet.

| Key | Signatures | Regular bits | High-volume bits |
|-----|-----------:|-------------:|-----------------:|
| Zcash, median key | 1 | 212 | 212 |
| Zcash, 99th percentile | 321 | 201 | 204 |
| Zcash, 99.99th percentile | 9,280 | 191 | 198 |
| Zcash, busiest key in the last 12 months | 414,148 | 174 | 190 |
| Zcash, busiest unlabelled key, whole history | 467,719 | 173 | 189 |
| Zcash, busiest key ever (development fund) | 4,171,794 | 157 | 182 |
| Ethereum, busiest unlabelled sender, whole history | 2,539,805 | 161 | 184 |
| Ethereum, busiest sender in the last 12 months (OKX Hot Wallet 5) | 7,367,942 | 151 | 180 |
| Ethereum, Ethermine mining pool | 45,658,997 | 127 | 173 |

The regular lifetime covers every unlabelled Zcash key, the busiest about
6 times over. Only labelled keys, such as the development fund's, go past
it, and those belong on the high-volume profile. Per-address keys and
shared authorization of same-address inputs should keep real usage far
below either limit.

Signature counts come from a full Zcash mainnet scan to height 3,615,768
(2026-11-27), covering 9,306,377 public keys [^evidence-zcash-key-usage],
and from Ethereum mainnet senders over the whole history, covering 328.4
million keys [^evidence-ethereum-key-usage]. The bits are computed with the
formula in "Measuring FORS reuse" [^evidence-bonsai-model].

**Phones share the hardware-wallet profile.** A phone could afford a
larger slice, but we give hardware wallets and phones the same regular
profile by default, unlike leanSPHINCS. A different slice would prevent a
key generated on a phone from being imported into a hardware wallet.

### Hypertree pruning

The top tree's 2¹⁶ one-time keys take about 3 s to build on four server
vCPUs [^evidence-site-benchmarks] but an estimated 24 minutes on a Ledger
Nano S Plus, scaled from the measured setup of a 2⁹ slice
[^evidence-bonsai-hardware-wallets]. A regular signer therefore fixes some
bits of the position and signs only from positions that have them. It
builds only the parts of the trees those positions use, and retries the
randomizer until the message digest selects one of them.

| Layer | Height | Pruned bits | Keys built | Saves |
|-------|-------:|------------:|-----------:|-------|
| Top | 16 | 7 | 2⁹ of 2¹⁶ | Key setup: 11.1 s instead of about 24 minutes |
| Middle | 8 | 1 | 2⁷ of 2⁸ | Signing time |
| Bottom | 8 | 1 | 2⁷ of 2⁸ | Signing time |

FORS is not pruned. The 9 fixed bits take 2⁹ = 512 randomizer tries per
signature on average, under a second on a Ledger. Pruning has four
consequences:

* **Verification is unchanged.** The result is an ordinary signature.
* **The root commits to derived nodes.** A regular signer cannot compute
  the nodes of the subtrees it does not build. It derives each sibling it
  needs on the path to the root, seven in the top tree and one in each
  lower tree, from its secret with a pseudorandom function (see
  "Specification"). A forger whose message lands outside the slice must
  authenticate a position under one of these nodes, which no one can
  compute from below. The one-time keys of the upper layers sign roots
  that include them. No published proof covers this step.
* **The lifetime is shorter.** The key's own signatures fall on only 2²³
  positions, so its FORS instances are reused sooner: a regular key keeps
  160 bits to 2²¹·⁵ signatures, against 2²⁸·⁸ unpruned.
* **The signing device must choose the randomizer itself.** A host that
  chose it could search for a harmless and a malicious transaction whose
  digests select the same position and leaves, about 2¹⁰⁶ work by
  collision search, and have the device sign the harmless one. The 512
  tries are cheap enough for the device to make itself.

**Regular and high-volume keys are different keys.** Key generation hashes
the profile into the secret seeds, and a regular key's root commits to
derived nodes, so one seed gives a different public key in each profile. A
wallet must record the profile with its seed in order to recover the key.
Giving both profiles one key would require a regular signer to build the
whole top tree, which is what pruning avoids. We accept this because the
high-volume profile serves different products from the regular one.

### Measuring FORS reuse

As a key signs, some of its FORS instances are picked more than once and
expose more of their secrets, and a forger needs a message that lands on
an instance whose needed secrets are all public.

We express it in bits: 160 bits means a forger's single guess succeeds
with probability 2⁻¹⁶⁰. We average over signing randomness, as the
SPHINCS+ specification does when choosing its parameters [^SPHINCS+spec]:
the figure is the expected forgery probability across the signing
histories a key could have had.

Let h be the hypertree's total height, k the number of FORS trees in one
instance, and a the height of each of those trees. For a key that has
signed N messages, let rᵢ be the number of signatures that used position
i, out of 2ʰ positions. A position used r times has revealed each tree's
chosen leaf with probability 1 − (1 − 2⁻ᵃ)ʳ, and a forger's message
landing there needs all k trees revealed. So

**bits = −log₂ E[ 2⁻ʰ · Σᵢ (1 − (1 − 2⁻ᵃ)^rᵢ)ᵏ ]**

For an unpruned signer this is the FORS term of the bit security that the
SPHINCS+ specification uses to choose its parameters [^SPHINCS+spec]
(Section 7.1.1). An unpruned signer spreads its signatures uniformly over
all 2ʰ positions. A signer that prunes p bits uses only 2ʰ⁻ᵖ of them, so
the same N signatures pile up on fewer positions while a forger's message
still lands anywhere. Each used rᵢ is then binomial with N trials and
probability 2⁻⁽ʰ⁻ᵖ⁾, and the others are zero.

For the chosen layout (18 trees of height 10, h = 32), with yearly forgery
odds per key against the two attackers from "Why 160-bit internal hash
values?" [^evidence-bonsai-model] [^evidence-attacker-models]:

| Profile, signatures | Bits | Assumed attacker | Physical ceiling |
|---------------------|-----:|-----------------:|-----------------:|
| Regular, 2²¹·⁵ (lifetime) | 160 | 1 in 2.4 trillion | 1 in 76 million |
| Regular, 2²⁴ | 141.6 | 1 in 7.2 million | 1 in 226 |
| Regular, 2²⁶ | 121.0 | 1 in 5 | Broken in about 75 minutes |
| High-volume, 2²⁸·⁸ (lifetime) | 160 | 1 in 2.4 trillion | 1 in 76 million |
| High-volume, 2³⁰ | 153.8 | 1 in 32 billion | 1 in 1.0 million |

Security falls fastest past the regular lifetime: that is the price of its
pruned layout. Against the assumed attacker, a regular key stays below a
1 in 10 million chance a year up to about 2²³·⁹ signatures, five times its
lifetime.

At the signing budgets, 2²¹ and 2²⁸ signatures, the average key holds
162.8 bits (regular) and 163.5 bits (high-volume). These are averages over
keys, and each key's history differs: positions that happen to be used
more often dominate a forger's chance. In a simulation of 100,000 keys per
row, the weakest 0.1% of keys hold 158.0 bits (regular) and 161.2 bits
(high-volume) at the budget, and 155.0 and 157.8 bits at the lifetime.
Past the lifetimes the keys converge on the average [^Bonsai-security].

## Parameter selection

We fixed these limits, then picked among the layouts no other layout
beats:

1. A signature under 8,500 bytes and a message digest of at most 512 bits.
2. 160 bits of FORS security up to 2²¹ signatures for a regular signer and
   2²⁸ for a high-volume signer.
3. On a Ledger Nano S Plus, regular key setup within 15 s and 90% of
   signatures within 15 s, including the USB transfer.
4. On a 4-vCPU x86-64 server without SHA-NI, high-volume key setup within
   10 s and signing within 1 s.

Among the layouts that pass, we pick by a fixed rate between signature
size and verifier work.

### Pricing bandwidth against verification

With the security targets fixed and hardware-wallet key setup and signing
near their limits, the remaining trade-off is between signature size and
verifier work. A wider Winternitz chain, for example, makes signatures
smaller but costs the verifier more hashing.

We weight bandwidth more heavily, because everyone pays for it. Every node
relays and stores every signature. Every hardware wallet transfers the
full signature over USB or QR. Verifier work matters in only two
situations, and neither is close to a limit today:

* **The worst case per block.** Each signature check is charged against
  the bytes of the spend that carries it, so a block can require at most
  its size divided by the signature size in checks. Even an 8 MB block of
  signatures verifies in roughly 20–30 ms on a laptop with 8 cores.
  The worst case can also be bounded.
* **A future proof of signature verification.** A later protocol could
  replace a batch of signatures with one succinct proof. In an SP1
  experiment comparing two profiles that make exactly this trade-off,
  proving cost showed no meaningful difference. The proving cost and
  break-even batch for Bonsai's signature have not been measured
  [^evidence-sp1-aggregation].

Rather than weighting the two equally, we use a 2:1 rate: a signature 10%
smaller is worth up to 20% more verifier hashing. A layout's cost against
another is its relative change in bytes plus half its relative change in
verifier hashes; below zero, it is the better layout. Verifier work is
counted in hash blocks, a SHA-512 block weighing 1.7 SHA-256 blocks. The
chosen layout needs 849 such blocks, 4.0 times fewer than SHA2-192s
[^evidence-bonsai-model].

Earlier measurements rejected Winternitz width 16 at this rate. On a
previous four-layer layout, width 16 made signatures 11.8% smaller but
needed 33–36% more verifier work.

### Motivation for each parameter

Each limit pins different settings, and within them each remaining choice
trades bytes against signing time and verifier work:

| Parameter | Value | What sets it |
|-----------|-------|--------------|
| Hash value size | 20 bytes | Second-preimage and DM-SPR margin; see "Why 160-bit internal hash values?" |
| Top layer height | 16 | High-volume lifetime and key setup: all 2¹⁶ one-time keys build in about 3.1 s on four vCPUs, within 10 s. A Ledger builds a 2⁹ slice in 11.1 s. |
| Number of layers | 3 | Size: each layer adds a 1,064-byte one-time signature plus its authentication path. |
| Lower layer heights | 8, 8 | Signing time. A regular signer keeps 2⁷ of each lower tree's 2⁸ keys. |
| FORS | 18 trees of height 10 | With h = 32, meets both lifetime targets, at 3,960 bytes. |
| Pruning (regular only) | 7 bits of the top layer, 1 bit of each lower layer | Ledger key setup and signing time, for 512 randomizer tries (under a second) per signature. |
| Grinding | None | The search allowed 0 to 12 bits; the chosen layout meets its targets without it. |
| One-time signatures | Winternitz width 8, 53 chains, digit sum 232, 4-byte counter | See "Fixed digit sum". |

**Search.** We searched 611 million settings, each a layout (2 to 4
layers, top height 6 to 19, lower heights 3 to 9, 10 to 40 FORS trees of
height 6 to 12) at one grinding level (0 to 12 bits) and one digit sum
(188 to 252), at Winternitz width 8 and 160-bit hashes. A regular signer
may also prune up to 2 bits of each lower layer. 38,592 settings pass
every limit, spanning 291 layouts. A layout is on the frontier when no
other is at least as good on bytes, verifier work, regular lifetime and
regular signing time, and better on one. 23 layouts are on the frontier,
from 7,792 to 8,496 bytes, and the 2:1 rate ranks the chosen one first.
Its neighbours, all with 53 chains:

| Bytes | Layers · FORS | Setting | Signing, 90th percentile (model) | Regular lifetime | High-volume lifetime | Verifier hashes | 2:1 cost against the chosen layout |
|------:|---------------|---------|---------------------------------:|-----------------:|---------------------:|----------------:|-----------------------------------:|
| 7,792 | 16, 7, 8 · 18×10 | lower prune 0, 1 · grinding 2 · digit sum 227 | 24.9 s | 2²¹·⁶ | 2²⁸·² | 863 | +0.53% |
| **7,812 (chosen)** | 16, 8, 8 · 18×10 | lower prune 1, 1 · grinding 0 · digit sum 232 | 24.8 s | 2²¹·⁵ | 2²⁸·⁸ | 849 | |
| 7,852 | 16, 8, 8 · 20×9 | lower prune 0, 1 · grinding 1 · digit sum 230 | 24.9 s | 2²¹·⁶ | 2²⁸·¹ | 859 | +1.08% |

The search runs in the Bonsai workbench [^Bonsai-workbench] from the same
model that gives the figures above [^evidence-bonsai-model]. The
implementation is published separately [^Bonsai-code].

## Why choose a custom scheme over leanSPHINCS, SPHINCS-G or BLINCS?

**leanSPHINCS.** Its appeal is a published specification and security
analysis [^leanSPHINCS]. But its parameter sets use 128-bit hash values,
which our attacker model rules out (see "Why 160-bit internal hash
values?"), and it is tuned for signatures aggregated into a proof
[^leanVM-aggregation] rather than sent individually, so it optimizes
verifier work over signature size. Adapted to our 160-bit width at its
2²⁶ setting, over 30 signatures each including the USB transfer
[^evidence-ledger-lean160]:

| 160-bit values | Signature | Key setup | Signing, 90th percentile |
|----------------|----------:|----------:|-------------------------:|
| Bonsai, regular profile | 7,812 bytes | 20.3 s | 23.96 s |
| leanSPHINCS | 8,388 bytes | 34.3 s | 20.57 s |
| leanSPHINCS, FORS instead of its WOTS forest | 9,908 bytes | 33.9 s | 18.89 s |

All three rows use the earlier signer's assembly hashing. With the current
plain-Rust hashing, Bonsai takes 11.10 s to set up and 13.08 s to
sign at the 90th percentile; leanSPHINCS has not been rerun with it.

Even at equal width, leanSPHINCS is 7% larger and takes 69% longer to set
up, although it signs somewhat faster. Its WOTS forest also relies on a
hash-function property that FIPS 205 does not cover, a new security
argument, while FORS is standardized [^FIPS205]. Its FORS variant is 27%
larger and also slower to set up. leanSPHINCS counts its lifetime
with its own model, so the rows compare cost, not an identical security
level.

**SPHINCS-G.** Project Eleven's SPHINCS-G prepares signing positions in
advance, and at signing time searches randomizers until the message hash
lands on one of them [^SPHINCS-G]. On a Nano S Plus this cut signing to
0.94 s at the median, whereas Bonsai's regular signer takes
13.08 s at the 90th percentile with its current hashing [^evidence-ledger-sphincs-g].
We do not adopt it because:

* **It keeps state.** Each prepared position must be used once and then
  retired, so the wallet, and every device restored from the same seed,
  must track which positions are spent.
* **The work moves rather than shrinks.** Preparing a position takes about
  22 s on the device, so the pool only hides the cost during a burst of
  signatures.
* **The search needs a proof.** The search is too slow for the device, so
  the host computer runs it. A host that chooses the randomizer can find a
  harmless and a malicious transaction with the same message hash for
  about 2⁹⁸ to 2¹⁰² work, below a 128-bit target. SPHINCS-G closes this
  with a STARK that the device checks, which at a 2³⁰ lifetime takes
  15.06 s and a 167 KB proof per signature [^SPHINCS-G]. The security
  analysis of this step is not yet published.

Its measured signature, 10,165 bytes, is also 30% larger than
Bonsai's.

**BLINCS.** BLINCS is a SPHINCS-style scheme built on BLAKE3 [^BLINCS].
Its BLINCS-48-X suite produces 3,990-byte signatures, about half
Bonsai's size, and targets 128 bits up to 2⁴⁸ signatures per key. Like
Bonsai, it uses one-time signatures with a fixed digit sum
[^SPHINCS+C], so its verifier work is constant. It also keeps almost every
hash call within a single compression keyed by the public seed. We do not
adopt it because:

* **Its smaller size comes from the lower security target.** It uses
  128-bit hash values, below what our attacker model allows (see "Why
  160-bit internal hash values?"). It also uses Winternitz width 64, which
  trades hashing for bytes: one of its one-time keys takes 1,323 hash
  steps, and one of ours takes 371.
* **BLAKE3 limits DM-SPR to 128 bits.** BLAKE3 carries a 256-bit chaining
  value between blocks, and compressing a 352-byte one-time public key
  spans six blocks. A collision in that chaining value therefore costs
  about 2¹²⁸, with no margin above its own target (see "Choice of SHA-2").
* **Its verifier does about four times the hashing.** A verification takes
  about 3,400 BLAKE3 compressions, against 849 hash blocks for
  Bonsai. At our 2:1 rate, halving the signature does not pay for that
  much extra hashing (see "Pricing bandwidth against verification").


# Reference implementation

The Bonsai repository [^Bonsai-code] holds a Rust implementatin with reference test vectors.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2025.6.2 [NU6.1] or later](protocol/protocol.pdf)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^pq-outputs-zip]: [Post-Quantum Transparent Outputs (draft ZIP, valargroup/zips PR #26)](https://github.com/valargroup/zips/pull/26)

[^FIPS205]: [FIPS 205: Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology, August 2024.](https://csrc.nist.gov/pubs/fips/205/final)

[^FIPS180]: [FIPS 180-4: Secure Hash Standard (SHS). National Institute of Standards and Technology, August 2015.](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)

[^FIPS198]: [FIPS 198-1: The Keyed-Hash Message Authentication Code (HMAC). National Institute of Standards and Technology, July 2008.](https://csrc.nist.gov/pubs/fips/198-1/final)

[^SPHINCS+]: [Daniel J. Bernstein, Andreas Hülsing, Stefan Kölbl, Ruben Niederhagen, Joost Rijneveld and Peter Schwabe. "The SPHINCS+ Signature Framework". ACM CCS 2019.](https://eprint.iacr.org/2019/1086)

[^SPHINCS+spec]: [Jean-Philippe Aumasson, Daniel J. Bernstein, Ward Beullens, Christoph Dobraunig, Maria Eichlseder, Scott Fluhrer, Stefan-Lukas Gazdag, Andreas Hülsing, Panos Kampanakis, Stefan Kölbl, Tanja Lange, Martin M. Lauridsen, Florian Mendel, Ruben Niederhagen, Christian Rechberger, Joost Rijneveld, Peter Schwabe and Bas Westerbaan. "SPHINCS+: Submission to the NIST post-quantum project, v.3.1". June 2022.](https://sphincs.org/data/sphincs+-r3.1-specification.pdf)

[^SP800-230]: [NIST SP 800-230 (Initial Public Draft): Additional SLH-DSA Parameter Sets for Limited Signature Use Cases. National Institute of Standards and Technology, 2026.](https://csrc.nist.gov/pubs/sp/800/230/ipd)

[^SPHINCS+C]: [Andreas Hülsing, Mikhail Kudinov, Eyal Ronen and Eylon Yogev. "SPHINCS+C: Compressing SPHINCS+ With (Almost) No Cost". IEEE Symposium on Security and Privacy 2023.](https://eprint.iacr.org/2022/778)

[^HK22]: [Andreas Hülsing and Mikhail Kudinov. "Recovering the Tight Security Proof of SPHINCS+". ASIACRYPT 2022.](https://eprint.iacr.org/2022/346)

[^HRS16]: [Andreas Hülsing, Joost Rijneveld and Fang Song. "Mitigating Multi-Target Attacks in Hash-based Signatures". PKC 2016.](https://eprint.iacr.org/2015/1256)

[^PKC22]: [Ray Perlner, John Kelsey and David Cooper. "Breaking Category Five SPHINCS+ with SHA-256". PQCrypto 2022.](https://eprint.iacr.org/2022/1061)

[^KRS12]: [Dmitry Khovratovich, Christian Rechberger and Alexandra Savelieva. "Bicliques for Preimages: Attacks on Skein-512 and the SHA-2 family". FSE 2012.](https://eprint.iacr.org/2011/286)

[^MP08]: [Stéphane Manuel and Thomas Peyrin. "Collisions on SHA-0 in One Hour". FSE 2008.](https://iacr.org/archive/fse2008/50860017/50860017.pdf)

[^SHAmbles]: [Gaëtan Leurent and Thomas Peyrin. "SHA-1 is a Shambles: First Chosen-Prefix Collision on SHA-1 and Application to the PGP Web of Trust". USENIX Security 2020.](https://eprint.iacr.org/2020/014)

[^BUFF]: [Cas Cremers, Samed Düzlü, Rune Fiedler, Marc Fischlin and Christian Janson. "BUFFing signature schemes beyond unforgeability and the case of post-quantum signatures". IEEE Symposium on Security and Privacy 2021.](https://eprint.iacr.org/2020/1525)

[^leanSPHINCS]: [leanSPHINCS specification. leanVM repository, doc/lean_sphincs/main.tex, commit e92bc93.](https://github.com/leanEthereum/leanVM/blob/e92bc9308e08a8aeca361c4b10c29153d168264f/doc/lean_sphincs/main.tex)

[^leanVM-aggregation]: [leanVM: leanSPHINCS aggregation. leanVM repository, README, commit e92bc93.](https://github.com/leanEthereum/leanVM/blob/e92bc9308e08a8aeca361c4b10c29153d168264f/README.md#leansphincs-aggregation)

[^SPHINCS-G]: [Project Eleven. "Benchmarking SPHINCS-like signatures on hardware wallets and MPC".](https://research.projecteleven.com/articles/sphincs-g-benchmarks)

[^BLINCS]: [BLINCS: stateless hash-based signatures on BLAKE3. Specification of BLINCS-48-X, draft 0.6.0. servil-software-factory/blincs repository, SPEC.md, commit b348a51.](https://github.com/servil-software-factory/blincs/blob/b348a51aa387896d6179d0b14c11d142db7a6a4b/SPEC.md)

[^Bonsai-code]: [Bonsai: specification and reference implementation. valargroup/bonsai repository, commit 995e708.](https://github.com/valargroup/bonsai/tree/995e708f43a783520e0f7beb462ad314f01eabf3)

[^Bonsai-workbench]: [Bonsai workbench: layout search and timing model.](https://bonsai.zakura.com/lab/#search)

[^Bonsai-security]: [Bonsai security notes: what is proven, signing lifetimes and unlucky keys. valargroup/bonsai repository, docs/security.md, commit 995e708.](https://github.com/valargroup/bonsai/blob/995e708f43a783520e0f7beb462ad314f01eabf3/docs/security.md)

[^Bonsai-measurements]: [Bonsai: measurements and vectors. valargroup/bonsai repository, docs/measurements.md, commit 995e708.](https://github.com/valargroup/bonsai/blob/995e708f43a783520e0f7beb462ad314f01eabf3/docs/measurements.md)

[^evidence-bonsai-model]: [Bonsai model figures: lifetimes, security of real keys, Ledger timing model and verifier work. valargroup/sphincs-evidence repository, bonsai-model/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/bonsai-model)

[^evidence-attacker-models]: [Attacker models: yearly forgery odds per key. valargroup/sphincs-evidence repository, attacker-models/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/attacker-models)

[^evidence-bonsai-hardware-wallets]: [Bonsai on hardware wallets: Ledger Nano S Plus, Ledger Flex and Keystone 3. valargroup/sphincs-evidence repository, bonsai-hardware-wallets/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/bonsai-hardware-wallets)

[^evidence-site-benchmarks]: [Bonsai, SLH-DSA and leanSPHINCS signing on a Ledger Nano S Plus and an x86-64 server. valargroup/sphincs-evidence repository, site-benchmarks/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/site-benchmarks)

[^evidence-ledger-slh-dsa-sha2]: [SLH-DSA-SHA2-192f and SHA2-128s signing on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-slh-dsa-sha2/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-slh-dsa-sha2)

[^evidence-ledger-hash-alternatives]: [BLAKE2b, BLAKE3 and SHAKE256 against SHA-2 on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-hash-alternatives/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-hash-alternatives)

[^evidence-blake2s-vs-sha256]: [BLAKE2s against SHA-256 on a Ledger Nano S Plus, QEMU, x86-64 and Apple M4 Max. valargroup/sphincs-evidence repository, blake2s-vs-sha256/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/blake2s-vs-sha256)

[^evidence-ledger-width-18x9]: [192-bit against 160-bit hash values at an 18×9 layout on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-width-18x9/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-width-18x9)

[^evidence-zcash-key-usage]: [Zcash transparent key lifetime usage: a full mainnet scan to height 3,615,768. valargroup/sphincs-evidence repository, key-lifetime-usage/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/key-lifetime-usage)

[^evidence-ethereum-key-usage]: [Ethereum sending key lifetime usage: every mainnet transaction to 2026-11-30. valargroup/sphincs-evidence repository, ethereum-key-usage/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ethereum-key-usage)

[^evidence-fors-sizing]: [Ledger timing model fitted to device runs. valargroup/sphincs-evidence repository, fors-sizing/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/fors-sizing)

[^evidence-sp1-aggregation]: [SP1 signature aggregation: the bandwidth crossover. valargroup/sphincs-evidence repository, sp1-aggregation/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/sp1-aggregation)

[^evidence-ledger-lean160]: [leanSPHINCS at 160-bit hash values on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-lean160/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-lean160)

[^evidence-ledger-sphincs-g]: [SPHINCS-G online signing and slot refill on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-sphincs-g/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-sphincs-g)
