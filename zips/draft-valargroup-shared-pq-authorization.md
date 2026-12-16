    ZIP: Unassigned
    Title: Shared Authorization for Post-Quantum Transparent Inputs
    Owners: Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Consensus
    Updates: ZIP 248, ZIP 273
    Created: 2026-12-12
    License: MIT

# Terminology

The key words "MUST" and "MUST NOT" in this document are to be interpreted
as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

This ZIP uses the terminology of the Zcash Protocol Specification [^protocol],
the transaction format of ZIP 248 [^zip-0248] and the post-quantum (PQ)
transparent protocol of ZIP 273 [^zip-0273].

* A **position** is a zero-based index in `pq_in_effecting`. It also indexes
  `pq_in_auth`. Legacy inputs do not affect these indices.
* An **individual authorization** is the existing variant 0 authorization of one
  PQ input.
* An **authorization group** is the set of PQ inputs in one transaction that
  explicitly reference the same position under the grouped signing variant.
* The **first member** has the lowest position in its group and carries its
  complete unlocking script (`scriptSig`). A **subsequent member** is any other
  member of that group.
* An **eligible body** is a spending script that exactly matches one of the two
  templates specified in [Eligible script bodies].
* `LE16(i)` encodes an unsigned integer in two bytes, least significant byte
  first. `CompactSize` denotes the canonical variable-length integer encoding
  used by ZIP 248. `||` denotes byte concatenation. Byte literals are hexadecimal.

# Abstract

This ZIP introduces an optional and backwards-compatible way for a  signature digest variant for PQ transparent
inputs in version 7 transactions. Inputs with identical eligible spending
conditions and sequence numbers can share one authorization. A single-key
group requires one signature. A $k$-of-$n$ multisignature group requires $k$
signatures in total, regardless of how many coins the group spends.

The first member carries the script and signatures. Each other member points
to it using the existing signing information field. Each signature commits to
the transaction effects, all spent transparent coins and the exact positions
in its group. A validator checks every coin and evaluates the shared script once.

Existing outputs, addresses, keys and individual authorizations remain usable.
Sharing reduces transaction size, signing work and verification work for repeated
payments to one address. It also makes address reuse less costly.

# Motivation

Each payment to a transparent address creates a separate coin. Spending ten
coins received at the same single-key PQ address requires ten distinct signing
messages under variant 0 because each message identifies one input. At 7,812
bytes per Bonsai signature [^zip-0274], the signatures alone occupy 78,120
bytes. This cost can make small coins uneconomical to consolidate.

Ten signing operations with a prepared key on a physical Ledger Nano S Plus
took 85.27 seconds in total, including USB transfer, in an earlier Bonsai build
[^ledger]. A separate single-threaded benchmark on an Apple M4 Max measured
a median of 61.3 microseconds per Bonsai verification [^verification].
These measurements isolate signing or verification. Neither measures a
complete grouped transaction.

A Mainnet sample from heights 3,195,288 through 3,615,768 contained 4,781,238
transparent signatures in 1,358,819 transactions with transparent spends.
Grouping inputs by transaction and spending address, using the funding script
address for script-hash spends, gives an estimated reduction of 37.8% of all
signatures for single-key spends alone or 55.2% including multisig. For each
set of $m$ inputs with $s$ signatures, the estimate retains $\lfloor s/m \rfloor$
signatures. These historical ECDSA data measure address reuse. The estimate
does not check sequences, exact script forms, key ordering or key counts.
It cannot predict the savings for PQ transparent users.

# Privacy Implications

The spent coins already expose their script commitments and amounts. An
explicit group also identifies which inputs the signers chose to authorize
together. A partition of coins with identical commitments can reveal wallet
policy or coordination between signers. A shared multisig script does not
establish that one person owns all the coins.

Lower consolidation costs give recipients an incentive to reuse addresses.
Wallets can continue to issue fresh addresses and group coins only when the
user has already received several payments at one address. The saving does
not require public key reuse across different addresses.

# Requirements

* Let a single-key owner or a threshold of cosigners authorize a specified
  set of eligible inputs once, including inputs with different values.
* Bind every signature to the full payment, all spent transparent coins and
  the exact group of inputs whose spending conditions it satisfies.
* Preserve existing output commitments, individual spending paths and
  independent authorization of other inputs in the same transaction.
* Bound signature verification work and account for every byte and coin.

# Non-requirements

This proposal does not aggregate signatures from distinct keys, share an
authorization across transactions or different commitments, or allow arbitrary
scripts to share an execution. It does not change Bonsai, the transaction
format version, fee weights, expiry rules or consensus branch binding.

# Specification

## Applicability

This ZIP takes effect at the activation of the network upgrade that adopts it.
Before activation, the existing rules apply unchanged and the grouped variant
MUST be rejected. From the activation height, the following amendments apply only to
PQ inputs of the v7 transparent bundle with `bundleType = 0` and
`bundleVariant = 0`. The grouped variant MUST NOT be used for other inputs,
signatures or bundles. All rules of ZIPs 248 and 273 continue to apply except
where explicitly amended below.

The creation height of a spent coin is immaterial to grouping. Grouping is
optional. An eligible input may use individual authorization even when another
input in the transaction spends a coin with the same commitment.

## Changes to ZIP 248

### Variant selection and encoding

In “Bundle-local rules” and “Transparent Sighash Algorithms”, replace the
restriction to variant 0 for PQ inputs with the choice of variant 0 or the
grouped variant 1 (`01`). In “Variant 0 Signature Digest”, the description of
variant 0 as the only v7 variant no longer applies. Its algorithm is unchanged.

The variant number 1 (`01`) is provisional pending assignment by the ZIP
Editors.

Each PQ input retains one `TransparentInputAuth` record in positional order.
The `associatedData` of variant 0 remains empty. For variant 1 it MUST consist
of exactly `LE16(f)`, where $f$ is the first member's position. The complete
`TransparentSighashInfo` encodings, including `sizeSighashInfo`, are as follows.

| Input | Encoded signing information | Length-prefixed `scriptSig` |
|-------|----------------------------|-----------------------------|
| Individual | `01 00` | Existing ZIP 273 encoding |
| First member at position $f$ | `03 01` followed by `LE16(f)` | Complete ZIP 273 encoding |
| Subsequent member | `03 01` followed by `LE16(f)` | `00` |

The length byte `03` counts the variant and the two reference bytes. The
empty script is a zero byte length followed by no script bytes. A one-byte
script containing `OP_0` is a different encoding.

### Deriving the groups

For each record at position $i$ selecting variant 1, decode $f$ and require
$0 \leq f \leq i$. The record at $f$ MUST select variant 1 and encode $f$
itself. The group for $f$ consists of **all** records selecting variant 1 and
encoding $f$, in increasing position order, including the record at $f$. A
group MUST have at least two members. Forward, out-of-range, chained and
individual references are invalid. No separate list of members appears on the
wire.

Groups may interleave. Distinct groups may use the same commitment. Neither
matching commitments nor adjacency adds an input to a group. A validator MUST
derive the entire membership before checking a group signature.

### Group signature digest

Add the following digest algorithm for variant 1. For a group with positions
$i_0 = f < i_1 < \ldots < i_{N-1}$, define the group context by concatenation.

```
ASCII("ZTxPqGroupContext") || CompactSize(N) ||
LE16(i_0) || LE16(i_1) || ... || LE16(i_(N-1))
```

The first term is exactly 17 ASCII bytes, without a terminator or length
prefix. The count is the number of positions, including the first. Each
position appears once. No outer length prefix precedes this context.

Compute the 32-byte BLAKE2b-256 hash of the following concatenated fields
with the same 16-byte personalization `ZcashSigHash_v7_` as variant 0.

```
S.1    01                         1 byte, sighashVariant
S.2    txid_digest               32 bytes
S.3    amounts_sig_digest        32 bytes
S.4    scriptpubkeys_sig_digest  32 bytes
S.4b   pq_spent_outputs_digest   32 bytes
S.5    CompactSize(0)             1 byte, bundleType
S.6    CompactSize(0)             1 byte, bundleVariant
S.7    group context              as defined above
```

Fields S.2 through S.6 are identical to those of variant 0 for this bundle.
S.2 retains the consensus branch ID, expiry height and transaction effects,
including outpoints, sequences and outputs. S.3 and S.4 cover all spent legacy
coins as specified in ZIP 248, including the empty-list cases. S.4b occurs
once and covers **all** spent PQ coins in input order, including other groups
and individual inputs. S.7 replaces the entire individual transparent
signature context. It is the same for every signature in this group.

The transaction identifier and authorizing digest algorithms are unchanged.
In particular, A.1.0c includes every record's exact `TransparentSighashInfo`
and length-prefixed `scriptSig`, including each `00` empty script. Changing
only the grouping preserves the transaction identifier and changes the
authorizing digest.

## Changes to ZIP 273

### Eligible script bodies

Apply the following restrictions only when spending with variant 1. Output
creation is unchanged. Each group MUST spend distinct outpoints of format 0,
scheme 1 (Bonsai) with identical 32-byte commitments and identical input
`nSequence` values. The spent amounts may differ. The revealed body MUST match
exactly one of the two forms below, with no extra bytes. Compare the original
bytes without reordering, normalizing or executing them.

**Single key.** Use the 42-byte body in “Single-key body” of ZIP 273.

```
28 <40-byte public key> ba
```

Here `28` pushes the public key directly and `ba` is `OP_CHECKPQSIG`.
There MUST be exactly one argument, a nonempty signature.

**Sorted multisig.** For $2 \leq n \leq 20$ and $1 \leq k \leq n$, use
the following body.

```
28 <key_1> ba
28 <key_2> bc
...
28 <key_n> bc
<encoded k> 9c
```

There are exactly $n$ key pushes. The first is followed by `OP_CHECKPQSIG`
and each of the remaining $n-1$ pushes by `OP_CHECKPQSIGADD` (`bc`).
Each key is 40 bytes. Keys MUST be strictly increasing in lexicographic
order on unsigned bytes. Duplicate keys are invalid. Encode $k$ from 1 to
16 as the single opcode `OP_1` through `OP_16` (`51` through `60`).
Encode 17 through 20 as `01` followed by the one-byte value (`11` through
`14`). The last byte is `OP_NUMEQUAL` (`9c`).

There MUST be exactly $n$ arguments, pushed in reverse key order, with the
argument for the first key on top when evaluation begins. Exactly $k$
arguments MUST be nonempty signatures. Every other argument MUST be the
empty item, pushed by `OP_0` (`00`). Any subset of $k$ keys may sign.

In both forms, all argument and body pushes in the first member's input
script obey the shortest-encoding and size rules of ZIP 273. Each nonempty
signature MUST verify for its corresponding key as specified below.

### Spending and validation

Amend “Input script”, “Digests”, “Signed message”, “Spending a PQ output”
and rule 3 of “Consensus rules” as follows. An individual input satisfies
those sections without modification. A grouped input satisfies the spending
requirement exactly when its entire group passes the following procedure.

1. Resolve every spent coin and enforce all transaction and per-coin rules
   independently of grouping. This includes coin kinds, duplicate outpoints
   across both input lists, maturity, finality, lock time, value limits and
   the combined transparent value pool delta. Count each amount separately.
2. Check the variants and their encodings and derive the groups as specified
   in [Deriving the groups]. Require the common format, scheme, commitment
   and sequence specified in [Eligible script bodies].
3. Require the complete input script on the first member. Each subsequent
   member MUST have a zero-length input script. This is the only exception
   to the minimum push count in “Input script”. Do not evaluate an empty
   script or substitute a script into the transaction serialization.
4. Parse the first member's arguments and body under ZIP 273. Hash the body
   using BLAKE2b-256 with personalization `ZcashIP273Script` and require
   equality with every member's commitment. Check the exact template,
   argument count and layout before signature verification.
5. Compute the [Group signature digest]. Use it as the message $M$ for all
   checks in the group. Pass the unchanged six-byte ASCII context `ZcashT`
   to Bonsai as in ZIP 273. Apply ZIP 273 evaluation to the first member's
   script once, with the limits below. Every required signature check and
   the final script evaluation MUST succeed.
6. Apply that result to all members. Reject the transaction if any check
   fails. A validator MUST NOT retry a failed group as individual inputs.

These steps describe the required result. Independent groups and individual
inputs may be verified in any order.

### Verification and signature operation accounting

In “Check budget” and “Signature operation count”, treat the first member
as a single PQ input. Let $L$ be the length of its input script in bytes,
excluding the length prefix. Its check budget is
$\min(\lfloor L / 7812 \rfloor, 20)$. Apply the limit to the whole group.
Count the smaller of this budget and the number of PQ checking opcodes in
the body once toward the block signature operation limit, using the ZIP 273
counting rules. Each subsequent member contributes zero budget and zero
signature operations. No member can borrow a budget from another group.

### Fee calculation

This subsection concerns conventional fee policy only. In “Fees”, replace
the constant two-byte contribution of `TransparentSighashInfo` with its actual
encoded length $H$, including `sizeSighashInfo`. Each PQ input contributes
$36 + 4 + H + \mathsf{CompactSizeLen}(L) + L$ bytes to $P$, where $L$ is
that input's own script length. For individual inputs $H=2$. For both kinds
of group member $H=4$. For subsequent members $L=0$.

Revision 3 of ZIP 317 [^zip-0317] still uses $\lceil(5T+P)/800\rceil$ for
the v7 transparent input term, where $T$ is the total legacy input size and
$P$ is the total PQ input size. Round once after summing. The output term,
other bundles, minimum fee and all transaction and block size limits are
unchanged.

# Rationale

## One execution for two templates

Each permitted body checks a fixed key or a fixed threshold over a fixed
key list. All members supply the same arguments and message to that body.
Neither form can branch, inspect an individual coin or select another path.
Consequently evaluating the same authorization for each member would give
the same result. The ordinary transaction lock-time and sequence checks
still apply to every input.

Matching commitments alone would also admit signature-free scripts and
conditional spending paths. Requiring one successful signature check would
make eligibility depend on the executed path. Exact templates let a validator
decide eligibility before execution. They exclude timelocks, hashlocks,
recovery branches and other custom scripts while retaining individual spends.
Limiting the initial rule to single keys would leave threshold wallets paying
for repeated signatures. The sorted form gives cosigners one representation
of a key set and bounds the number of positions they need to review. A later
network upgrade can extend the eligible set.

## Explicit and optional groups

An explicit reference lets signers choose a subset of matching coins, keep
separate groups or use independent signing devices. Inferring groups from
commitments would couple these choices, and requiring contiguous groups would
prevent input shuffling. Sharing across distinct commitments would require
authenticating different spending conditions and could link otherwise separate
addresses.

A direct reference costs two bytes per grouped input and requires no new
bundle, effects field or output type. One byte would cap anchor positions at
255, whereas a transaction can contain thousands of grouped inputs. As in
ZIP 248's `pq_input_index`, 40 bytes of effecting data per input and the
2,000,000-byte block size limit bound every position below $2^{16}$, and a
fixed width avoids variable-length parsing in `TransparentSighashInfo`.
Encoding $f$ on the first member as well gives variant 1 a single
`associatedData` format across all members, identifies the anchor by $i = f$,
and rejects chained or displaced anchors before script evaluation.

A fee discount alone leaves signatures in the block and repeats work for
signers and validators. Requiring grouping would prevent incremental adoption.

## Size and fee effects

A single-key script is 7,858 bytes and its length takes three bytes. A
first member therefore occupies 7,905 bytes. Each additional member adds
45 bytes. For ten eligible inputs with no legacy inputs, this saves 70,720
bytes, or 89.5% of the encoded inputs.

| Quantity | Individual | Grouped |
|----------|-----------:|--------:|
| Signatures | 10 | 1 |
| Bonsai verifications | 10 | 1 |
| Encoded input bytes | 79,030 | 8,310 |
| Input actions under ZIP 317 Revision 3 | 99 | 11 |

For comparison, the earlier estimate using 160 bytes per action for all
transparent inputs gives 494 and 52 input actions respectively. Revision 3
uses that weight for legacy inputs only. Neither comparison gives the total
transaction fee. Savings depend on the output term and other bundles.
Wallets receiving a single coin per address see no benefit.

# Security Considerations

## Authorization boundaries

A transaction coordinator can propose any ordering or partition of inputs.
The signer needs authenticated spent coins, the complete payment and the
positions it intends to authorize. Given binding script and transaction
commitments and unforgeable signatures, changing the outpoints, sequences,
amounts, recipients, expiry height or consensus branch invalidates the
existing group signatures. S.1 separates this digest from individual signing.
The tag, count and fixed-width positions make S.7 unambiguous.

Adding or removing a member changes the digest for that group even when
the transaction effects stay fixed. Repartitioning unrelated groups alone
does not invalidate this group's signatures. No signature promises a
particular partition of other inputs. The authorizing digest covers the
actual partition included in the transaction.

## Validation cost

A node can build the ordered lists in a single pass, prepare the shared
digest fields once and verify each group once. Repeatedly scanning all inputs
for each reference would waste work. Cache a result only for the checked
transaction, its authorization data, resolved coins and applicable rules.
The transaction identifier alone cannot identify a valid authorization.

Smaller records allow more inputs per block. UTXO lookups, duplicate checks
and state updates still scale with input count. Before deployment, measure
time and memory near transaction and block limits for one large group and
for many small groups, including invalid transactions.

# Deployment

NU9 is the proposed activation point. The activation height and branch ID
belong to the deployment specification. The variant number 1 (`01`) is
provisional pending assignment by the ZIP Editors, and the proposed context
bytes above remain subject to review before vectors are frozen.

An NU8 validator rejects the new variant. Nodes need consistent activation
checks in block validation, mempool admission and mining, including
revalidation after a reorganization across activation. A transaction reader
that only accepts variant 0 can miss incoming payments. Indexers can resolve
a subsequent member through its first member while retaining one spent
outpoint and amount per input.

Wallets can keep their keys, addresses, derivation paths and recovery
procedures. A wallet checks signer support before estimating fees and
freezes the input order and group membership before signing. In a partially
created Zcash transaction (PCZT), signers and combiners need to verify the
covered coins, script policy, recipients, change, fee and group assignments.
Conflicting assignments or partial signatures on subsequent members are
errors. If a signer lacks support, the wallet can rebuild and quote an
individually authorized payment before collecting signatures. PCZT encoding
and hardware signing interfaces are separate wallet specifications.

# Test Vectors

These are worked encoding examples and conformance cases using the provisional
variant byte `01`. Complete signed transactions and expected digest bytes
remain to be published after variant assignment and review of the context.

## Two interleaved single-key groups

Alice spends three coins from one address and Bob spends two from another.
They use identical sequences within each group. Let `A` and `B` denote the
respective 7,858-byte scripts including the signature and body pushes.
The three bytes `fd b2 1e` encode the length 7,858.

| Position | Owner | `TransparentSighashInfo` | Length-prefixed script |
|---------:|-------|---------------------------|------------------------|
| 0 | Alice | `03 01 00 00` | `fd b2 1e` then `A` |
| 1 | Bob | `03 01 01 00` | `fd b2 1e` then `B` |
| 2 | Alice | `03 01 00 00` | `00` |
| 3 | Bob | `03 01 01 00` | `00` |
| 4 | Alice | `03 01 00 00` | `00` |

The complete S.7 byte strings, in Alice then Bob order, are

```
5a 54 78 50 71 47 72 6f 75 70 43 6f 6e 74 65 78 74 03 00 00 02 00 04 00
5a 54 78 50 71 47 72 6f 75 70 43 6f 6e 74 65 78 74 02 01 00 03 00
```

There are five spent coins, two signatures and two signature operations.
The five inputs occupy 15,945 bytes, compared with 39,515 individually.

## Five inputs with a 2-of-3 policy

Let the keys be $K_1 < K_2 < K_3$ in byte order. All five inputs reference
position 0. Keys 1 and 3 sign the digest for positions 0 through 4.
The 128-byte body and the complete script before its length prefix are

```
body    = 28 <K1> ba 28 <K2> bc 28 <K3> bc 52 9c
script  = 4d 84 1e <sig3> 00 4d 84 1e <sig1> 4c 80 <body>
```

The script occupies 15,761 bytes. Its check budget is two. The three
checking opcodes contribute two signature operations after applying this
budget. Each subsequent member encodes `03 01 00 00 00` as its entire
authorization record. The group needs two signatures instead of ten.

## Conformance cases

* Accept sorted 1-of-2, 2-of-3 and 20-of-20 groups and both threshold
  encodings at the 16 to 17 boundary. Cover different amounts, multiple
  groups with the same commitment, individually authorized PQ inputs,
  legacy inputs and shielded bundles. Verify that legacy inputs do not
  shift PQ positions. Check the count transition at 252 and 253 members.
* Reject malformed lengths, unknown or inactive variants, singleton groups,
  invalid references, empty first scripts, nonempty subsequent scripts,
  duplicate outpoints, mismatched commitments or sequences and unsupported
  formats or schemes.
* Reject unsorted or duplicate keys, more than 20 keys, invalid thresholds,
  nonminimal pushes, missing or extra arguments, wrong signature positions
  and failed checks. Reject grouping for otherwise valid custom bodies,
  including signature-free scripts, timelocks, hashlocks and recovery paths.
  Confirm that valid individual spends of those bodies remain valid.
* Hold signatures fixed while changing membership, order, a spent coin,
  payment, expiry height or branch ID. Check the affected digests and
  rejection of invalid authorizations. Compare valid individual and grouped
  encodings of identical effects for equal transaction identifiers and
  distinct authorizing digests.
* Check per-group budgets and block counts, including requests to verify a
  subsequent member first. Spend pre-activation coins on both sides of
  activation and test reorganization across the boundary.

# Reference Implementation

A reference implementation is pending. Common would encode authorization
records, recognize eligible bodies, derive groups, construct digests and
verify scripts. Zakura would resolve the spent coins, enforce activation,
schedule one check per group or individual input and account for the results.
Wallets would construct groups and coordinate signing. These implementation
boundaries are illustrative.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification.](protocol/protocol.pdf)

[^zip-0248]: [ZIP 248. Extensible Transaction Format.](zip-0248.rst)

[^zip-0273]: [ZIP 273. Post-Quantum Transparent Protocol.](zip-0273.md)

[^zip-0274]: [ZIP 274. Bonsai, a Post-Quantum Transparent Signature Scheme.](zip-0274.md)

[^zip-0317]: [ZIP 317. Proportional Transfer Fee Mechanism.](zip-0317.rst)

[^ledger]: [Bonsai. Ledger Nano S Plus signing measurements, messages 130 through 139.](https://github.com/valargroup/bonsai/blob/55798ebb147b4293c4d7708e15b458645a407941/docs/ledger-parents-blake2s-stream.csv)

[^verification]: [Bonsai. Signature verification per input byte, 6 December 2026.](https://bonsai.zakura.com/integration#verification)
