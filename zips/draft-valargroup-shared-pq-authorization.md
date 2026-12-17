    ZIP: Unassigned
    Title: Shared Authorization for Post-Quantum Transparent Inputs
    Owners: Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Consensus
    Updates: ZIP 248, ZIP 273
    Created: 2026-12-12
    License: MIT

# Terminology

The key words "MUST", "MUST NOT" and "SHOULD" in this document are to be
interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

This ZIP uses the terms of the Zcash Protocol Specification [^protocol], the v7
transaction format [^zip-0248] and the post-quantum (PQ) transparent protocol
[^zip-0273]. A **check** is the execution of a PQ signature-checking opcode
with a nonempty signature. The **first input** is entry 0 of `pq_in_effecting`.
Its authorization is entry 0 of `pq_in_auth`. Byte strings are hexadecimal.
`CompactSize` is the canonical integer encoding used by ZIP 248.

# Abstract

This ZIP lets a v7 transaction spend 2 to 512 PQ transparent coins with one
authorization. All transparent inputs must spend PQ coins with identical
script commitments and have the same sequence number. Coin values may differ.
The transaction can pay any permitted recipients and include shielded bundles.

The first input supplies the script. A validator checks every coin and runs
the script once. A single-key spend needs one signature and a *k*-of-*n*
spend needs *k*. Each covers all transaction effects and every spent
transparent coin. Sharing is optional. It makes repeated payments to one
address cheaper to spend together, which may encourage address reuse.

# Motivation

A miner may receive repeated payouts from a mining pool at one address.
An exchange may sweep several payments from a customer's deposit address
into its hot wallet.

Each payment creates a separate coin. ZIP 248 includes the input's position
in the signed message, so spending ten coins at one single-key PQ address
takes ten different signatures. At 7,812 bytes each [^zip-0274], the Bonsai
signatures alone occupy 78,120 bytes. Sharing saves 70,740 bytes, or 89.5%
of the encoded inputs.

| Ten single-key inputs | Individual | Shared |
|-----------------------|-----------:|-------:|
| Signatures | 10 | 1 |
| Bonsai verifications | 10 | 1 |
| Encoded input bytes | 79,030 | 8,290 |
| ZIP 317 input actions | 99 | 11 |

With a prepared key, a physical Ledger Nano S Plus took 85.27 seconds
for ten signatures including USB transfer [^ledger].
On an Apple M4 Max, single-threaded verification took a median of 61.3 µs
per signature [^verification].

## Why one signature can cover several inputs (non-normative)

Suppose Alice spends two coins she received at the same single-key address.
Under ZIP 248, both signatures already cover all transaction effects and
both coins. Each signature also singles out one input by repeating its details
and giving its position in the input list. This extra information is the
[signature context (S.7)](https://zips.z.cash/zip-0248#s-7-transparent-signature-context).
Even if the coins have the same value, they came from different outputs,
so removing just the position would still leave two different messages.

Shared authorization changes the first byte (S.1) to distinguish the two
ways of signing and leaves out the entire input-specific context (S.7).

```
                              Individual             Shared
S.1      Signing variant      00                     01 (provisional)
S.2–S.6  Common fields        130 bytes              Same 130 bytes
S.7      Signature context    One input (100 bytes)  Empty (0 bytes)
                              -------------------    ----------------
         Bytes hashed         231                    131
         Digest Bonsai signs  32 bytes per input     32 bytes for both
```

Omitting S.7 is safe here because two other parts of the signed message
already cover every input in order.

* The transaction ID (S.2) includes the [PQ effects digest](https://zips.z.cash/zip-0248#t-3-0d-pq-effects-digest),
  which identifies each previous output by transaction ID and output
  index and records each input's sequence number.
* The [spent PQ outputs digest (S.4b)](https://zips.z.cash/zip-0248#s-4b-pq-spent-outputs-digest)
  covers each coin's value, format, signature scheme and script commitment.

The [Shared spending rules] require the same spending policy and sequence
number for both inputs. Alice authorizes both together, so there is no
single input to pick out. Adding, removing or reordering inputs invalidates
her signature.

# Privacy Implications

Each PQ transparent output reveals its script commitment when it is created.
Observers can already link outputs with identical commitments before any of
them are spent. Sharing adds no new link between those outputs.

Each PQ input records its signing variant, so observers can see whether a
wallet used shared authorization. While few wallets support sharing, its
use can help identify the wallet software.

Cheaper consolidation may encourage address reuse. For example, a wallet
that returns change to the address it spent from may pay a lower fee when
it spends that change together with later deposits. The matching commitment
also makes the change easy to recognize. In a transaction with two transparent
outputs, this can reveal which amount went to the recipient.

Wallets can use fresh receivers for payments and change where available,
and share only when several payments have already arrived at one address.

# Requirements

* Allow one authorization to cover every eligible transparent input together.
* Bind each signature to all transaction effects and all spent transparent coins.
* Bound verification work and account for every coin and every encoded byte.
* Preserve individual authorization for every existing spending path.
* Allow shared authorization in multisignature spending paths, with a
  separate signature for each required signer.

# Non-requirements

* Sharing signatures submitted from distinct keys.
* Sharing in transactions that mix legacy and PQ transparent inputs. Such
  transactions use individual authorization.
* Keys, addresses, outputs, Bonsai, the transaction version, fee weights,
  relay limits, expiry and branch binding are unchanged.

# Specification

## Activation and scope

Before the adopting network upgrade activates, full validators MUST reject
shared authorization. From activation it is available for PQ inputs of the v7
transparent bundle (`bundleType = 0`, `bundleVariant = 0`), including spends of
coins created earlier. It remains available under every later network upgrade
unless that upgrade withdraws it. A transaction's consensus branch ID is that
of the epoch of the block containing it, so a check by block height and a
check by branch ID agree.

It MUST NOT be used for other inputs or bundles. In a transaction whose PQ
inputs select variant 1, every shielded signature still uses the variant 0
digest unchanged.

All rules of ZIPs 248 and 273 apply except as amended below. Individual
authorization (sighash variant 0) is unchanged. This draft uses the provisional
sighash variant 1 (`01`) for shared authorization throughout.

## Variant selection and encoding

If any PQ input selects variant 1, the transaction MUST have 2 to 512 PQ
inputs inclusive and no legacy transparent inputs. Every PQ input MUST then
select variant 1 and satisfy [Shared spending rules].

Each PQ input retains its `TransparentInputAuth` record in input order.
For both variants, `associatedData` MUST be empty. The first byte below is
`sizeSighashInfo`, the length of the variant byte alone.

| PQ input | `TransparentSighashInfo` | Length-prefixed `scriptSig` |
|----------|--------------------------|-----------------------------|
| Individual | `01 00` | Complete ZIP 273 encoding |
| First shared | `01 01` | Complete ZIP 273 encoding |
| Each later shared | `01 01` | `00` |

An empty script encodes as `00`. A script containing `OP_0` encodes as
`01 00` and is invalid on a later shared input.

The rules in this section depend only on the transaction, as do the equal
`nSequence` rule and the distinctness of outpoints in [Shared spending rules].
All of them are consensus rules. A validator SHOULD check them before
resolving any coin, so that the input cap also bounds the lookups made for
an invalid transaction.

## Shared signature digest

For variant 1, use ZIP 248's “Variant 0 Signature Digest” with S.1 set to
`01` and S.7 empty. S.7 contributes no bytes, including no length prefix.
Hash the following 131 bytes in order with BLAKE2b-256 personalized by
`ZcashSigHash_v7_`.

```
S.1    01                          1 byte   sighashVariant
S.2    txid_digest                32 bytes
S.3    amounts_sig_digest         32 bytes
S.4    scriptpubkeys_sig_digest   32 bytes
S.4b   pq_spent_outputs_digest    32 bytes
S.5    00                          1 byte   CompactSize(bundleType)
S.6    00                          1 byte   CompactSize(bundleVariant)
```

S.2 binds the transaction effects, including ordered outpoints, sequences,
outputs, expiry height and consensus branch ID. S.3 and S.4 are the ZIP 248
hashes of the empty legacy lists. S.4b binds each spent PQ coin's value,
format, scheme and commitment in input order.

With no legacy inputs, S.3 and S.4 are each BLAKE2b-256 of the empty byte
string under their ZIP 248 personalizations (`ZTxTrAmountsHash` and
`ZTxTrScriptsHash`). They are not hashes of an encoded zero count, so they
are the same in every shared spend:

```
S.3    cbdc27bd0946a43495971d2887d6dd1eb4bfde3807b0f74e195e9dc17d4eb3f0
S.4    f1c4ad734fe0613f1078b0598d9baa9a9663de48f390393cf842aa37fe095b98
```

The transaction identifier and authorizing digest algorithms are unchanged.
A.1.0c hashes the exact `pq_in_auth` sequence, including every
`TransparentSighashInfo` and length-prefixed `scriptSig`.

## Shared spending rules

For variant 1, the steps below replace ZIP 273's per-input “Spending a PQ
output”. A full validator MUST reject the transaction if any step fails. It
MUST NOT retry with individual authorization. Because later scripts are
empty, no transaction satisfies both variants. The rule forbids evaluating
the first input under the variant 0 digest.

1. Resolve every coin. Enforce coin kinds, distinct unspent outpoints, maturity,
   finality, lock time and value limits. Count each value separately in the
   transparent value pool delta.
2. Check the variant and encoding rules above. All spent transparent coins
   MUST have format 0, scheme 1 (Bonsai) and the same 32-byte commitment.
   All PQ inputs MUST have the same `nSequence`. Values may differ.
3. Parse the first input script under ZIP 273. Hash its body with BLAKE2b-256
   personalized by `ZcashIP273Script`. The result MUST equal every spent coin's
   commitment. Each later script MUST be empty. The later scripts are the
   only input scripts exempt from ZIP 273's requirement of 1 to 1,000 push
   operations. Leave them empty in the serialization and skip their
   evaluation.
4. Evaluate the first script once under ZIP 273 using the transaction's
   `lock_time` and the common `nSequence`. For every Bonsai signature, use the
   [Shared signature digest] as the message $M$ and the six ASCII bytes
   `ZcashT` as the context. At least one PQ checking opcode MUST execute with
   a nonempty signature. Every check given a nonempty signature MUST verify,
   and the final evaluation MUST succeed. A check given an empty signature
   is false without verification, as in ZIP 273, and does not satisfy this
   requirement. The result applies to all transparent inputs.

## Verification and signature operation count

Apply ZIP 273's “Check budget” and “Signature operation count” once, to the
first input. For a first script of $L$ bytes excluding its length prefix, the
budget is $\min(\lfloor L / 7812 \rfloor, 20)$. Reject a check exceeding
the budget before verifying its signature.

Count the smaller of this budget and the number of PQ checking opcodes in
the body toward the block limit. Count even unexecuted opcodes, excluding
bytes in pushed data. Each later input contributes zero budget and zero
signature operations.

## Changes to ZIP 248

The definitions above remain in this ZIP. ZIP 248 changes in five places,
each referring to them. Below, “ZIP TBD” stands for the number that the ZIP
Editors assign to this ZIP, and `[#zip-tbd]_` for a reference to it.

In “Bundle-local rules”, replace:

> ```
> * For each PQ input, the ``sighashInfo`` of the corresponding entry in
>   ``pq_in_auth`` MUST specify sighash variant 0.
> ```

with:

> ```
> * For each PQ input, the ``sighashInfo`` of the corresponding entry in
>   ``pq_in_auth`` MUST specify sighash variant 0 or sighash variant 1. A
>   transaction in which any of them specifies sighash variant 1 MUST satisfy
>   the 'Variant selection and encoding' section of ZIP TBD. [#zip-tbd]_
> ```

In “Sighash Variants”, after:

> ```
> Variant 0 is the "commit to all effecting data" sighash algorithm.
> ```

add:

> ```
> Variant 1 also commits to all effecting data, but to no single input, so
> that one authorization covers every PQ input of a transparent bundle. It is
> defined in ZIP TBD. [#zip-tbd]_
> ```

In “Variant 0 Signature Digest”, replace:

> ```
> For sighash variant 0 (the only variant
> currently defined for v7 transactions), the digest algorithm is as specified
> below.
> ```

with:

> ```
> For sighash variant 0, the digest algorithm is as specified below. The digest
> algorithm for sighash variant 1 is specified in the 'Shared signature digest'
> section of ZIP TBD. [#zip-tbd]_
> ```

In “Transparent Sighash Algorithms”, replace:

> ```
> For the transparent bundle at ``bundleVariant = 0``, sighash variant 0 is the
> only variant defined, and its ``associatedData`` is the empty byte string. A
> signature made with it commits to the digest defined in `Variant 0 Signature
> Digest`_, with ``bundleType = 0``, ``bundleVariant = 0``, and the
> ``signature_context`` defined in `S.7: Transparent Signature Context`_.
> ```

with:

> ```
> For the transparent bundle at ``bundleVariant = 0``, sighash variants 0 and 1
> are defined. The ``associatedData`` of each is the empty byte string. A
> signature made with variant 0 commits to the digest defined in `Variant 0
> Signature Digest`_, with ``bundleType = 0``, ``bundleVariant = 0``, and the
> ``signature_context`` defined in `S.7: Transparent Signature Context`_.
> Variant 1 is defined only for PQ inputs. A signature made with it commits to
> the digest defined in the 'Shared signature digest' section of ZIP TBD.
> [#zip-tbd]_
> ```

In the same section, replace:

> ```
> A PQ input uses sighash variant 0, as required in `Bundle-local rules`_. The
> PQ protocol specifies how the input script uses the resulting digest. [#zip-0273]_
> ```

with:

> ```
> A PQ input uses a sighash variant permitted by `Bundle-local rules`_. The
> PQ protocol specifies how the input script uses the resulting digest. [#zip-0273]_
> ```

## Changes to ZIP 273

ZIP 273 changes in four areas. Its check budget, signature operation count
and fee formulas remain as written: for an empty input script they already
give a budget of zero, zero signature operations and 43 bytes. ZIP 273 is a
Markdown document, so `[^zip-tbd]` stands for the reference to this ZIP.

In “Non-requirements”, remove:

> ```
> * One signature that authorizes several inputs sharing a key.
> ```

In “Input script”, replace:

> ```
> A PQ input script consists of 1 to 1,000 push operations.
> ```

with:

> ```
> A PQ input script consists of 1 to 1,000 push operations. The one exception
> is a PQ input, other than the first, whose `sighashInfo` specifies sighash
> variant 1. Its input script is empty, as specified in "Shared spending
> rules" in ZIP TBD [^zip-tbd].
> ```

In “Digests”, replace:

> ```
> For a PQ input, use the "Variant 0 Signature Digest" with `bundleType = 0`,
> `bundleVariant = 0` and the PQ input context in S.7.
> ```

with:

> ```
> For a PQ input whose `sighashInfo` specifies sighash variant 0, use the
> "Variant 0 Signature Digest" with `bundleType = 0`, `bundleVariant = 0` and
> the PQ input context in S.7. For sighash variant 1, use the digest defined
> in "Shared signature digest" in ZIP TBD [^zip-tbd].
> ```

In “Spending a PQ output”, replace:

> ```
> A PQ input is valid only if its `scriptSig` has the encoding defined in
> [Input script], its body hashes to the commitment of the PQ coin being
> spent, and evaluation succeeds under the rules below.
> ```

with:

> ```
> A PQ input whose `sighashInfo` specifies sighash variant 0 is valid only if
> its `scriptSig` has the encoding defined in [Input script], its body hashes
> to the commitment of the PQ coin being spent, and evaluation succeeds under
> the rules below. PQ inputs that specify sighash variant 1 are valid only as
> specified in "Shared spending rules" in ZIP TBD [^zip-tbd], which evaluates
> the first PQ input's script once under the rules below.
> ```

# Rationale

## Why one execution suffices

A format 0 body sees the same arguments, digest, lock time and sequence
for every shared input. It reads the last two through `OP_CHECKLOCKTIMEVERIFY`.
It cannot inspect the input position, outpoint, amount or outputs directly.
Exposing per-coin data to scripts would require revisiting this rule.

At least one check must run to bind the spend to the digest. This excludes
signature-free branches without prescribing wallet templates. Timelocks,
recovery paths and alternative key orders remain available.

## Why require all transparent inputs?

One extra input from a different address can rule out sharing. Allowing
independent groups within a transaction would save more signatures, at the
cost of consensus rules for group membership, references and what each group
signs. With one authorization, the input list defines the group.

We estimated the fraction of signatures each design would save on Mainnet
at heights 3,195,288 through 3,615,768, before size or input limits [^sample].
The last column divides the first estimate by the second. These historical
ECDSA spends show address reuse. They cannot establish that PQ inputs would
have equal sequences or use the same spending path.

| Sample | All inputs together | Independent groups | Group savings retained |
|--------|--------------------:|-------------------:|-----------------------:|
| All transactions sampled | 30.6% | 55.2% | 55.5% |
| Excluding former ZCG sweeps | 36.3% | 46.9% | 77.3% |

In 372 sweeps, each transaction spent 1,000 coins from the former Zcash
Community Grants (ZCG) address and one from a second address. Only independent
groups could share the first 1,000 inputs. ZIP 2008 changed the address
[^zip-2008]. At NU8, ZIP 1018 redirects
the 8% stream to a lockbox [^zip-1018]. Existing coins remain spendable,
but the stream creates no new coins to sweep.

## The 512-input limit

Each additional shared input occupies 43 bytes (36 for the outpoint, 4 for
the sequence and 3 for authorization) but still requires a coin lookup and
a state update. The cap bounds this work per transaction, independently of
relay policy. A block can contain several such transactions.

Excluding ZCG, 213,219 of 213,384 multi-input, single-address spends fit
the cap (99.92%). The savings depend on how wallets handle the other 165
spends [^sample].

| Wallet choice | Signatures saved | Share of uncapped group savings |
|---------------|-----------------:|--------------------------------:|
| Keep the original input sets | 1,312,567 | 69.3% |
| Split larger spends into batches of at most 512 | 1,463,237 | 77.2% |

Where splitting is possible, it retains 99.98% of what whole-transaction
sharing would save without a cap.

For a single key the first input occupies 7,903 bytes, including a 7,858-byte
script and its three-byte length. With 511 more inputs the total is 29,876
bytes, or 38 input actions. ZIP 317 Revision 3 [^zip-0317] rounds up once
per transaction at 800 bytes per PQ input action. Outputs and other bundles
also affect the fee.

Input sizes in this ZIP count the outpoint, the sequence, the
`TransparentSighashInfo` and the length-prefixed `scriptSig`. They exclude
the input count and the length prefixes of the enclosing bundle data, so an
encoded transaction can differ from these sums by a few bytes.

## Exchange sweeps

An exchange can sweep each address with repeated deposits separately and
batch the remaining single coins with individual signatures. If all sweeps
pay the same hot-wallet script, their proceeds can later be spent together
with shared authorization.

Across 4,829 exchange-linked sweeps, splitting and independent groups would
each save 63,255 signatures under default relay limits [^sweeps]. Splitting
would take 26,376 transactions versus 5,802 (4.5 times as many) and add about
0.055 ZEC in conventional fees across the sample (0.5%, or about USD 35 at
an illustrative USD 643 per ZEC).
The estimate excludes operating costs and later spends of the proceeds.

# Security Considerations

A signer given only a 32-byte digest cannot tell whether it is signing for
one input or for every PQ input in the transaction. The variant byte (S.1)
is part of the data hashed to produce the digest.

Before signing, each signer SHOULD authenticate every spent transparent
coin, check that all inputs share the same spending policy and sequence
number, review the full transaction effects, including recipients, change
and fee, and compute the signature digest itself.

For a single-key spend, one signature can authorize up to 512 coins. A
signing service that rate-limits signature requests therefore permits more
coins to be spent per request under shared authorization. Enforcing a
spending limit requires examining the transaction effects.

S.1 separates the two signing variants. S.2 and S.4b together identify the
entire ordered list of inputs and their coins, leaving no subset for S.7 to
identify. Under the security assumptions of ZIPs 248 and 273, changing the
list, any spent coin, a sequence, payment, fee, expiry height or consensus
branch invalidates the signatures.

Valid individual and shared authorizations of the same effects have the same
transaction identifier and different authorizing digests. A validator cannot
cache authorization results by transaction identifier alone.

# Open Questions

* **Which variant byte should the ZIP Editors assign?** The
  [deferred broadcast draft](draft-nuttycom-deferred-broadcast-sighash.md)
  also proposes `01` for transparent signatures. Its digest omits the expiry
  height and consensus branch ID. The two variants need distinct assignments
  in both the authorization records and S.1.
* **Should the 512-input cap stay, change or be removed?** Compare validation
  time and peak memory for full blocks of shared spends and ordinary
  transparent consolidations, including coin lookups and state updates.
  Include transactions whose last input fails an eligibility check.
* **Would independent groups justify their extra consensus rules?** How often
  do wallets need to spend from several addresses in one transaction? What
  would splitting sweeps and later spending the proceeds cost them?

# Deployment

NU9 is proposed. The deployment specification sets the height and branch ID.
NU8 validators reject shared spends. Block validation, mempool admission and
mining need the same activation checks, including revalidation after a
reorganization across activation. Readers limited to variant 0 can miss
payments. Indexers can associate the first script with each input while
retaining its own outpoint and amount. Relay policy can treat the empty
script of a later input as standard only within a shared transaction.

Wallets keep existing derivation and recovery procedures. Check eligibility
and signer support before quoting a fee. Signers may support single-key
spends first, and a wallet may decline sharing for a spending policy its
signers do not support. If sharing is unavailable, including for more than
512 coins that the wallet does not split, construct and price an individual
spend before collecting signatures.

In a partially created Zcash transaction (PCZT), fix the input order and
variant before signing, and record the variant on every PQ input. The
transaction identifier does not commit to the variant and the two forms pay
different fees, so every role rejects a PCZT whose PQ inputs disagree on it.
Signers check every coin, the common policy, recipients, change and fee.
Combiners reject copies whose variants, inputs or coins differ, checking the
coins where they have the funding data. A party that keeps its own copy
combines each reply with it. A reply with the variant removed from every
input would otherwise read as an individual spend of the same effects that
pays the lower shared fee.

Collect shared signatures only on the first input and reject signatures on
later inputs. A shared spend is fully signed when the first input holds the
signatures its script requires. A finalized later input has an empty script,
which is consistent with any body it records. PCZT encoding and hardware
interfaces belong in wallet specifications. Until one defines a field for
the variant, an implementation has to carry it in a proprietary entry, which
other parties may drop.

# Test Vectors

These examples use provisional byte `01`. Signed transactions and expected
digest bytes are pending variant assignment and review.

## Three single-key inputs

For equal commitments and sequences, let `A` be the 7,858-byte single-key
script. The three authorization records in order are

```
01 01 fd b2 1e <A>
01 01 00
01 01 00
```

The inputs occupy 7,989 bytes instead of 23,709. They require one signature
and count as one signature operation.

## Five inputs with a 2-of-3 policy

Keys 1 and 3 sign the shared digest. The first input carries

```
body    = 28 <K1> ba 28 <K2> bc 28 <K3> bc 52 9c
script  = 4d 84 1e <sig3> 00 4d 84 1e <sig1> 4c 80 <body>
```

The body occupies 128 bytes. The 15,761-byte script has a budget of two,
so its three checking opcodes count as two signature operations. Each later
record is `01 01 00`. Two signatures suffice in place of ten.

## Conformance cases

* Accept 2 and 512 shared inputs. Reject 1 and 513. Cover the encoding of
  the PQ input count at 252 and 253, two valid 512-input spends in one
  block, a validator that resolves or verifies a later input before the
  first, and a later input whose coin is created earlier in the same block.
* Accept unequal amounts, different recipients, shielded bundles whose
  signatures use the variant 0 digest, single-key,
  timelocked, conditional recovery and `OP_CHECKPQSIGADD` spends (1-of-2,
  2-of-3, 20-of-20 and unsorted keys) meeting the check requirement.
* Reject legacy inputs in shared spends, mixed variants, differing commitments
  or sequences, duplicate outpoints, unsupported formats or schemes, nonempty
  `associatedData`, malformed lengths (a `sizeSighashInfo` other than 1, a
  noncanonical CompactSize, a script length past the end of the data), an
  empty first script or any later nonempty script.
* Reject paths executing no check, including `OP_TRUE`, pure hashlocks,
  0-of-$n$ and signature-free branches. Reject nonminimal pushes, failed
  checks, exceeded budgets and other ZIP 273 violations. Preserve valid
  variant 0 spends, including signature-free paths, mixed legacy and PQ
  inputs and spends above the shared cap.
* Keep signatures fixed and reject additions, removals, reordering and each
  change listed in [Security Considerations]. For identical effects check
  equal transaction identifiers and different authorizing digests.
* Reject unknown and inactive variants. Test spending pre-activation coins
  on both sides of activation and after a reorganization across it.

# Reference Implementation

Draft implementations exist and are not merged. They use the provisional
variant byte and a placeholder NU9 branch ID on test networks only.

* [Common](https://github.com/zakura-core/common/pull/924) encodes the
  records, computes the digest, verifies the script, and builds and signs
  shared spends, including the PCZT section.
* [Zakura](https://github.com/zakura-core/zakura/pull/3032) enforces
  activation, resolves the coins and accounts for one execution.
* [The wallet libraries](https://github.com/zakura-core/wallet-libraries/pull/608)
  select the variant and coordinate signing.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification.](protocol/protocol.pdf)

[^zip-0248]: [ZIP 248. Extensible Transaction Format.](zip-0248.rst)

[^zip-0273]: [ZIP 273. Post-Quantum Transparent Protocol.](zip-0273.md)

[^zip-0274]: [ZIP 274. Bonsai, a Post-Quantum Transparent Signature Scheme.](zip-0274.md)

[^zip-0317]: [ZIP 317. Proportional Transfer Fee Mechanism.](zip-0317.rst)

[^zip-2008]: [ZIP 2008. Update to the ZCG funding address list.](zip-2008.md)

[^zip-1018]: [ZIP 1018. Future Dev and Legal Defense Fund Lockbox.](zip-1018.md)

[^sample]: For each address supplying $m$ inputs and $s$ signatures, retain
    $\lfloor s/m \rfloor$ signatures. For whole transactions apply this only
    to single-address spends. Including and excluding spends from
    `t3cFfPt1Bcvgez9ZbMBFWeZsskxTkPzGCow`, respectively, the sample has
    4,781,238 and 4,036,866 signatures. Groups save 2,637,673 and 1,894,417.
    Whole transactions save 1,463,478 in either sample before the cap.
    Batching counts one authorization per batch and omits later spends to
    combine proceeds. Ratios use unrounded counts.

[^sweeps]: Attribution is inferred from two clusters of addresses spent
    together in transparent-only, single-output payments to
    [labelled exchange hot wallets](https://api.zecblock.com/v1/labels).
    Model single-key PQ inputs, one PQ output and sufficient funds for fees.
    For default relay size, batch up to 40 addresses in first-appearance
    order with two reference bytes per grouped input, or up to 40 individual
    single coins. No address supplied more than 59 inputs per sweep.
    Splitting costs 1,065,418 input actions versus 1,059,905 for groups,
    at 1,000 zatoshis per action.

[^ledger]: [Bonsai. Ledger Nano S Plus signing measurements, messages 130 through 139.](https://github.com/valargroup/bonsai/blob/55798ebb147b4293c4d7708e15b458645a407941/docs/ledger-parents-blake2s-stream.csv)

[^verification]: [Bonsai. Signature verification per input byte, 6 December 2026.](https://bonsai.zakura.com/integration#verification)
