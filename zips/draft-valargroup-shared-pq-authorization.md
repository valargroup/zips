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

* **Individual authorization** uses signing variant 0 for each PQ input.
* **Shared authorization** uses signing variant 1 for all transparent inputs
  of one transaction. The **first input** is the first entry in
  `pq_in_effecting`, with its authorization in the first entry of `pq_in_auth`.
* Byte literals are hexadecimal. `CompactSize` denotes the canonical
  variable-length integer encoding used by ZIP 248.

# Abstract

This ZIP lets a version 7 transaction spend 2 to 512 PQ transparent coins
with one authorization. Every transparent input must spend a PQ coin with
the same script commitment, and all inputs must have the same sequence
number. The coins may have different values. The transaction may include
shielded bundles and pay any permitted recipients.

The first input carries the unlocking script and signatures. The remaining
inputs carry empty scripts. Each signature covers the full transaction
effects and all spent transparent coins. A validator checks every coin and
evaluates the script once. A single-key spend needs one signature, and a
$k$-of-$n$ spend needs $k$ signatures, regardless of the number of coins.

Sharing is optional. Existing addresses, keys, outputs and individual
authorizations remain usable. Sharing reduces the cost of spending repeated
payments to one address, which can encourage address reuse.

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
complete transaction with shared authorization.

# Privacy Implications

Spending several coins together already reveals their script commitments.
Shared authorization reveals that the signers chose one spending path for
all of them. A shared multisig script does not establish common ownership.

Lower consolidation costs can encourage address reuse. Wallets can continue
to issue fresh addresses and share authorization only for coins already
received at the same address.

# Requirements

* Allow one authorization for all transparent inputs when they spend PQ
  coins with identical commitments and sequences, even if their values differ.
* Bind each signature to the full payment and every spent transparent coin.
* Preserve individual authorization for all existing spending paths.
* Bound signature verification work and account for every byte and coin.

# Non-requirements

This proposal does not aggregate signatures from distinct keys, authorize
a subset of the transparent inputs, share an authorization across transactions
or cover spending paths that verify no signature. It does not change Bonsai,
the transaction format version, fee weights, expiry rules or consensus branch
binding.

# Specification

## Applicability

This ZIP takes effect at the activation of the network upgrade that adopts
it. Before activation, validators MUST reject the shared variant. From
activation, it is available only for PQ inputs of the v7 transparent bundle
with `bundleType = 0` and `bundleVariant = 0`, regardless of when the coins
were created. All other rules of ZIPs 248 and 273 continue to apply.

## Changes to ZIP 248

### Variant selection and encoding

Amend “Bundle-local rules” and “Transparent Sighash Algorithms” to allow
signing variant 1 (`01`) for PQ inputs. The number is provisional pending
assignment by the ZIP Editors. Variant 0 and its digest algorithm are
unchanged.

If any PQ input selects variant 1, the transaction MUST contain 2 to 512
PQ inputs inclusive and no legacy transparent inputs. Every PQ input then
MUST select variant 1 and satisfy [Shared spending rules]. The shared variant
MUST NOT be used for other inputs or bundles. Shielded bundles and outputs
are unaffected.

Each PQ input retains one `TransparentInputAuth` record in input order.
For both variants `associatedData` MUST be empty. The following encodings
include `sizeSighashInfo` and the `scriptSig` length prefix.

| Input | `TransparentSighashInfo` | Length-prefixed `scriptSig` |
|-------|--------------------------|-----------------------------|
| Individual | `01 00` | Complete ZIP 273 encoding |
| First shared input | `01 01` | Complete ZIP 273 encoding |
| Each later shared input | `01 01` | `00` |

The first `01` encodes the length of the variant byte alone. The empty
script is a zero length followed by no bytes. A script containing `OP_0`
has length one and is invalid on a later shared input.

### Shared signature digest

For variant 1, use the “Variant 0 Signature Digest” construction of ZIP 248
with S.1 set to `01` and S.7 set to the empty byte string. S.7 contributes
no bytes, including no length prefix. The complete 131-byte preimage of
BLAKE2b-256 with personalization `ZcashSigHash_v7_` is

```
S.1    01                         1 byte, sighashVariant
S.2    txid_digest               32 bytes
S.3    amounts_sig_digest        32 bytes
S.4    scriptpubkeys_sig_digest  32 bytes
S.4b   pq_spent_outputs_digest   32 bytes
S.5    00                         1 byte, CompactSize(bundleType)
S.6    00                         1 byte, CompactSize(bundleVariant)
```

S.2 commits to the consensus branch ID, expiry height and transaction
effects, including the ordered outpoints, sequences and outputs. S.3 and
S.4 are the ZIP 248 hashes of the empty legacy lists. S.4b covers the value,
format, scheme and commitment of every spent PQ coin in input order.
All signatures in the shared script use the same digest.

The transaction identifier and authorizing digest algorithms are unchanged.
A.1.0c includes every input's exact `TransparentSighashInfo` and
length-prefixed `scriptSig`, including each `00` empty script.

## Changes to ZIP 273

### Shared spending rules

Amend “Input script”, “Digests”, “Signed message”, “Spending a PQ output”
and rule 3 of “Consensus rules” for variant 1 only. A validator MUST reject
the transaction if any of the following checks fails. It MUST NOT retry a
failed shared authorization as individual authorizations.

1. Resolve every spent coin and enforce the transaction and per-coin rules,
   including coin kinds, distinct unspent outpoints, maturity, finality,
   lock time and value limits. Count each amount separately in the
   transparent value pool delta.
2. Check [Variant selection and encoding]. Every spent transparent coin MUST
   have format 0, scheme 1 (Bonsai) and the same 32-byte commitment.
   All PQ inputs MUST have the same `nSequence`. Amounts may differ.
3. Parse the first input's arguments and body under ZIP 273. Hash the body
   with BLAKE2b-256 personalized by `ZcashIP273Script` and check it against
   every spent coin's commitment. Every later input MUST have a zero-length
   script. This is the only exception to the minimum push count. Do not
   evaluate the empty scripts or replace them during serialization.
4. Evaluate the first script once under ZIP 273 with the transaction's
   `lock_time`, the common `nSequence` and the [Shared signature digest] as
   the message $M$. Retain the six-byte ASCII context `ZcashT` for Bonsai.
   Evaluation MUST execute at least one check with a nonempty signature.
   Every executed check with a nonempty signature and the final script
   evaluation MUST succeed. The result applies to all transparent inputs.

### Verification and signature operation accounting

Apply “Check budget” and “Signature operation count” once to the first
input. For a script of $L$ bytes excluding its length prefix, the budget
is $\min(\lfloor L / 7812 \rfloor, 20)$. Count the smaller of this budget
and the number of PQ checking opcodes in the body once toward the block
signature operation limit. Each later input contributes zero budget and
zero signature operations.

# Rationale

## One execution for identical commitments

Under ZIP 273, a format 0 script cannot inspect the spent outpoint, coin
amount, input position or transaction outputs. Aside from the arguments pushed
by `scriptSig`, active opcodes read only the transaction's `lock_time` and the
input's `nSequence` (through `OP_CHECKLOCKTIMEVERIFY`) and the signature
digest $M$ (through the PQ checking opcodes). With a common commitment,
unlocking script, sequence and digest, evaluating the script for each input
would repeat exactly the same operations. The ordinary transaction lock-time
and per-input rules still apply to every coin.

Single-key and threshold forms are wallet conventions under ZIP 273.
Restricting variant 1 to fixed script templates would add template-parsing
and key-ordering rules to consensus while excluding timelocks, recovery
branches and threshold scripts that choose a different key order.
Wallets and hardware signers can still restrict which
policies they construct or sign (for example, supporting single-key policies
first) without consensus enforcing a template list.

Requiring at least one executed check with a nonempty signature prevents
signature-free scripts (such as `OP_TRUE`, pure hashlocks, or an
unauthenticated branch of a conditional script) from using variant 1 without
binding the transaction to $M$. The ZIP 273 check budget already tracks
these checks. Any future upgrade that lets a script inspect per-coin state
would need to revisit whether a single execution suffices.

## Whole-transaction authorization

Independent groups could share signatures within each address even when a
transaction spends coins from several addresses. They would require rules
for identifying group members, validating references and binding signatures
to each group. Using the entire transparent input list makes membership
implicit.

The Mainnet sample from heights 3,195,288 through 3,615,768 includes 372
sweeps of the former Zcash Community Grants (ZCG) funding address. Each
spent 1,000 coins from that address and one coin from a second address.
Independent groups could share authorization for the 1,000 coins. The
extra input made the entire transaction ineligible for whole-transaction
sharing.

The table estimates signature savings from address reuse alone, before
applying size or input limits. The last column divides the savings from
whole-transaction sharing by the savings from independent groups [^sample].

| Mainnet sample | Whole-transaction | Independent groups | Savings retained |
|----------------|------------------:|-------------------:|-----------------:|
| Including ZCG sweeps | 30.6% | 55.2% | 55.5% |
| Excluding ZCG sweeps | 36.3% | 46.9% | 77.3% |

ZIP 2008 [^zip-2008] changed the ZCG funding address. At NU8 activation,
ZIP 1018 [^zip-1018] redirects ZCG's 8% share of the block subsidy to the
Future Dev and Legal Defense Fund Lockbox. Consensus credits the lockbox balance
directly without creating spendable coinbase outputs. Previously issued
coins remain spendable, but the stream creates no new coins to consolidate.

Excluding ZCG sweeps, the 512-input cap retains 69.3% of the estimated
savings from independent groups if wallets keep the original input sets.
If wallets can split larger spends into batches of up to 512 inputs,
that figure rises to 77.2% [^sample]. Historical ECDSA spends cannot
predict future PQ transparent wallet behavior.

## Exchange consolidation

Independent groups help exchanges that sweep deposits from several
addresses into one hot wallet.
With whole-transaction sharing, an exchange can sweep each address holding
multiple coins separately and batch the remaining single coins using
individual signatures. If the sweeps pay the same hot-wallet script, the
wallet can share authorization when it later spends those coins together.

Across 4,829 historical exchange-linked sweeps, both strategies would have
saved an estimated 63,255 signatures. Splitting the sweeps would have added
about 0.055 ZEC (0.5%) in conventional fees under ZIP 317 Revision 3
[^zip-0317]. At an illustrative USD 643 per ZEC, the difference is
about USD 35 across the entire sample [^sweeps].

The trade-off was 4.5 times as many sweep transactions. The model excludes
operational costs and the cost of spending the resulting coins. Exchanges
can reduce transaction count by reserving separate sweeps for addresses with
more coins. This ZIP leaves that choice to wallets.

## Size and fee effects

The ZIP 273 fee formula applies unchanged. Both signing variants use two
bytes for `TransparentSighashInfo`. A single-key input with a 7,858-byte
script and three-byte length prefix occupies 7,903 bytes. Each later shared
input occupies 43 bytes, including one byte for the empty script's length.

For ten single-key inputs at one address, sharing saves 70,740 bytes,
or 89.5% of the encoded inputs.

| Quantity | Individual | Shared |
|----------|-----------:|-------:|
| Signatures | 10 | 1 |
| Bonsai verifications | 10 | 1 |
| Encoded input bytes | 79,030 | 8,290 |
| Input actions under ZIP 317 Revision 3 | 99 | 11 |

The input term rounds up once per transaction at 800 bytes per PQ input
action. The output term and other bundles also affect the total fee.

## Initial limit on shared inputs

Each additional shared input occupies only 43 bytes but still requires
a coin lookup and a state update. A limit of 512 inputs bounds this work
per transaction. Excluding ZCG sweeps, 213,219 of the 213,384 single-address
spends with at least two inputs fit within this limit (99.92%).
If wallets can split the remaining 165 spends, they retain 99.98% of the
estimated signature savings of uncapped whole-transaction sharing [^sample].

At the limit, 512 shared single-key inputs occupy 29,876 bytes and count
as 38 input actions. The cap is independent of local relay settings.
Full-block benchmarks of validation time and peak memory will help
determine whether to keep, adjust or remove the cap.

# Open questions

The [deferred broadcast draft](draft-nuttycom-deferred-broadcast-sighash.md)
also proposes `0x01` for transparent signatures, with a different digest.
The two proposals need distinct variant assignments from the ZIP Editors.

# Security Considerations

## Authorization boundaries

A coordinator can propose any input list. Signers need authenticated spent
coins for every input and the complete transaction effects. They must check
that every input satisfies the shared policy before signing.

S.1 separates shared and individual signing. Under the binding and signature
security assumptions of ZIPs 248 and 273, changing an outpoint, input order,
sequence, spent amount, commitment, recipient, fee, expiry height or consensus
branch invalidates the shared signatures. S.2 binds the entire ordered input
list and S.4b binds the corresponding coins. Since variant 1 always covers
the entire list, there is no subset to identify in S.7.

Switching between valid shared and individual authorizations for the same
effects preserves the transaction identifier and changes the authorizing
digest. A validator cannot cache authorization results by transaction
identifier alone.

## Validation cost

Validators can check eligibility in one pass and evaluate the script once.
The 512-input limit applies per transaction. Several shared transactions
can fit in one block. Before deployment, compare validation time and peak
memory for full blocks of shared spends and ordinary transparent
consolidations, including the cost of coin lookups and state updates.
Also measure transactions whose last input fails an eligibility check.

# Deployment

NU9 is the proposed activation point. The activation height and branch ID
belong to the deployment specification. The variant number 1 (`01`) is
provisional pending assignment by the ZIP Editors.

An NU8 validator rejects the new variant. Nodes need consistent activation
checks in block validation, mempool admission and mining, including
revalidation after a reorganization across activation. Readers that accept
only variant 0 can miss incoming payments. Indexers can associate the first
script with each input while retaining its own spent outpoint and amount.

Wallets can keep their keys, addresses, derivation paths and recovery
procedures. Before quoting a fee, check signer support and eligibility.
Wallets can initially support sharing only for single-key policies.
If sharing is unavailable, construct and price an individually authorized
transaction before collecting signatures.

In a partially created Zcash transaction (PCZT), freeze the input order
and signing variant before signing. Signers and combiners check all spent
coins, the common script policy, recipients, change and fee. For shared
authorization, collect signatures only on the first input and reject
conflicting variants or signatures attached to later inputs. PCZT encoding
and hardware signing interfaces are separate wallet specifications.

# Test Vectors

These worked examples use the provisional variant byte `01`. Complete
signed transactions and expected digest bytes remain to be published
after variant assignment and review.

## Three inputs at one single-key address

Three coins have the same commitment and their inputs have equal sequences.
Let `A` be the complete 7,858-byte single-key script. Its length encodes
as `fd b2 1e`.

| Input | `TransparentSighashInfo` | Length-prefixed script |
|------:|--------------------------|------------------------|
| 0 | `01 01` | `fd b2 1e` then `A` |
| 1 | `01 01` | `00` |
| 2 | `01 01` | `00` |

The three inputs occupy 7,989 bytes, compared with 23,709 individually.
There is one signature and one signature operation.

## Five inputs with a 2-of-3 policy

Let the keys be $K_1, K_2, K_3$. Keys 1 and 3 sign the shared digest for
all five inputs. Only the first input carries the script.

The 128-byte body and the complete script before its length prefix are

```
body    = 28 <K1> ba 28 <K2> bc 28 <K3> bc 52 9c
script  = 4d 84 1e <sig3> 00 4d 84 1e <sig1> 4c 80 <body>
```

The script occupies 15,761 bytes. Its check budget is two. The three
checking opcodes contribute two signature operations after applying this
budget. Each later input encodes `01 01 00` as its entire authorization
record. The five inputs require two signatures instead of ten.

## Conformance cases

* Accept single-key, `OP_CHECKPQSIGADD` threshold (including 1-of-2, 2-of-3,
  20-of-20 and unsorted keys), `OP_CHECKLOCKTIMEVERIFY` timelocked and
  conditional recovery scripts when evaluation verifies at least one
  nonempty signature. Cover two inputs, unequal amounts, different output
  recipients and shielded bundles.
* Accept 512 shared inputs and reject 513, counting the first input.
  Cover the input count encoding transition at 252 and 253 inputs.
  Accept two otherwise valid 512-input shared transactions in one block.
  Check that the limit does not apply to variant 0.
* Reject variant 1 with a single input, any legacy input, mixed signing
  variants, unequal commitments or sequences, duplicate outpoints, unsupported
  formats or schemes, nonempty `associatedData`, malformed lengths, an empty
  first script or a nonempty later script. Retain valid variant 0 spends
  including mixed legacy and PQ inputs.
* Reject shared spends that execute no check with a nonempty signature,
  including `OP_TRUE`, pure hashlocks, 0-of-$n$ scripts and signature-free
  conditional branches. Confirm that valid individual spends of those
  bodies remain valid. Reject nonminimal pushes, failed signature checks,
  exceeded budgets and other ZIP 273 script violations.
* Hold signatures fixed while adding, removing or reordering inputs, or
  changing a spent coin, payment, fee, expiry height or branch ID. Check
  rejection. Compare valid individual and shared encodings of identical
  effects for equal transaction identifiers and distinct authorizing digests.
* Check the single budget and block count even when a validator encounters
  a later input first. Reject unknown and inactive variants. Spend coins
  created before activation on either side of the boundary and test a
  reorganization across activation.

# Reference Implementation

A reference implementation is pending. Common would encode the records,
construct the digest and verify the shared script. Zakura would resolve
every spent coin, enforce activation and account for one script execution.
Wallets would select the signing variant and coordinate signing.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification.](protocol/protocol.pdf)

[^zip-0248]: [ZIP 248. Extensible Transaction Format.](zip-0248.rst)

[^zip-0273]: [ZIP 273. Post-Quantum Transparent Protocol.](zip-0273.md)

[^zip-0274]: [ZIP 274. Bonsai, a Post-Quantum Transparent Signature Scheme.](zip-0274.md)

[^zip-0317]: [ZIP 317. Proportional Transfer Fee Mechanism.](zip-0317.rst)

[^zip-2008]: [ZIP 2008. Update to the ZCG funding address list.](zip-2008.md)

[^zip-1018]: [ZIP 1018. Future Dev and Legal Defense Fund Lockbox.](zip-1018.md)

[^sample]: The full sample contains 4,781,238 transparent signatures.
    Excluding transactions spending coins from
    `t3cFfPt1Bcvgez9ZbMBFWeZsskxTkPzGCow` leaves 4,036,866.
    Whole-transaction sharing saves 1,463,478 in both samples. Independent
    groups save 2,637,673 and 1,894,417, respectively. The ratios use
    unrounded counts. For each funding address with $m$ inputs and $s$
    signatures in a transaction, retain $\lfloor s/m \rfloor$ signatures.
    Apply this only to single-address
    transactions for whole-transaction sharing. Address equality is a proxy
    for eligibility and does not establish a common sequence or spending path.
    Applying the 512-input limit to whole-transaction sharing saves 1,312,567
    signatures without splitting or 1,463,237 with one authorization per
    batch of up to 512 inputs. Both use the same uncapped group comparison
    and omit any subsequent spends needed to combine the proceeds.

[^sweeps]: The sample covers single-output, transparent-only transactions
    from two clusters of addresses spent together that paid
    [labelled exchange hot wallets](https://api.zecblock.com/v1/labels).
    Attribution is inferred. Model single-key PQ inputs and one PQ output per
    sweep, assuming each sweep can fund its fee. To stay within the default
    relay size, batch at most 40 addresses in order of first appearance
    for independent groups and at most 40 single coins per individual batch.
    Count two reference bytes per grouped input. No address contributed
    more than 59 coins to a sweep. Splitting yields 26,376 transactions
    and 1,065,418 input actions versus 5,802 transactions and 1,059,905
    actions for independent groups, at 1,000 zatoshis per action.

[^ledger]: [Bonsai. Ledger Nano S Plus signing measurements, messages 130 through 139.](https://github.com/valargroup/bonsai/blob/55798ebb147b4293c4d7708e15b458645a407941/docs/ledger-parents-blake2s-stream.csv)

[^verification]: [Bonsai. Signature verification per input byte, 6 December 2026.](https://bonsai.zakura.com/integration#verification)
