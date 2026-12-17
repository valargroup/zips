    ZIP: Unassigned
    Title: Shared Authorization for Post-Quantum Transparent Inputs
    Owners: Roman Akhtariev <roman@valargroup.dev>
            Dev Ojha <dev@valargroup.dev>
    Status: Draft
    Category: Consensus
    Updates: ZIP 248, ZIP 273, ZIP 317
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
script commitments. Coin values may differ.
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
| ZIP 317 input actions | 99 | 13 |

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

Shared authorization sets the first byte (S.1) to `01` and omits the
input-specific context (S.7). It also omits the digests of legacy input
amounts (S.3) and scripts (S.4). Shared spends cannot include legacy
inputs, so both digests would be constant.

```
                               Individual          Shared
S.1       Signing variant      00                  01 (provisional)
S.2       Transaction ID       32 bytes            32 bytes
S.3, S.4  Legacy input digests 64 bytes            Omitted
S.4b      Spent PQ outputs     32 bytes            32 bytes
S.5, S.6  Bundle identifiers    2 bytes             2 bytes
S.7       Signature context    100 bytes           Omitted
                               ------------------  -----------------
          Bytes hashed         231                 67
          Digest Bonsai signs  32 bytes per input  32 bytes for both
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
* Specifying how partially created Zcash transactions (PCZTs) represent,
  combine or finalize shared authorizations. This belongs in a separate
  wallet specification.
* Keys, addresses, outputs, Bonsai, the transaction version, relay size
  limits, expiry and branch binding are unchanged.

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

For sighash variant 1, hash the following 67 bytes in order with BLAKE2b-256
personalized by `ZcashSigHash_v7_`. Field numbers refer to ZIP 248 [^zip-0248].

```
S.1    01                          1 byte   sighashVariant
S.2    txid_digest                32 bytes
S.4b   pq_spent_outputs_digest    32 bytes
S.5    00                          1 byte   CompactSize(bundleType)
S.6    00                          1 byte   CompactSize(bundleVariant)
```

S.3, S.4 and S.7 contribute no bytes. Do not insert empty-list hashes,
length prefixes or placeholders for these fields.

S.2 binds the transaction effects, including ordered outpoints, sequences,
outputs, expiry height and consensus branch ID. S.4b binds each spent PQ
coin's value, format, scheme and commitment in input order.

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

* **Bundle-local rules.** The `sighashInfo` of each entry in `pq_in_auth`
  MUST specify sighash variant 0 or 1. If any PQ input selects variant 1,
  the transaction MUST satisfy [Variant selection and encoding].
* **Sighash Variants and Variant 0 Signature Digest.** Variant 0 is unchanged.
  It includes S.3 and S.4 even when there are no legacy inputs. Variant 1
  uses the [Shared signature digest] to authorize all PQ inputs together.
* **Transparent Sighash Algorithms.** In transparent bundle variant 0,
  legacy inputs retain sighash variant 0. PQ inputs use either sighash
  variant permitted by “Bundle-local rules”. For both sighash variants,
  `associatedData` MUST be empty.

## Changes to ZIP 273

Remove “One signature that authorizes several inputs sharing a key” from
“Non-requirements”. The following changes apply only to sighash variant 1.

* **Input script.** The first input script MUST contain 1 to 1,000 pushes.
  Each later input script MUST be empty.
* **Digests.** Each PQ signature check in the first input's script uses
  the [Shared signature digest].
* **Spending a PQ output.** The [Shared spending rules] replace the
  per-input spending rules. Check every coin and evaluate the first
  input's script once.

The check budget and signature operation count formulas are unchanged.
Each later input has a check budget of zero and counts as zero signature
operations. In “Fees”, use the input sizes defined in ZIP 273 with the
weights in [Changes to ZIP 317].

## Changes to ZIP 317

From activation of ZIP TBD, wallets and nodes SHOULD use the following
input term for the transparent contribution to the conventional fee of a
v7 transaction under ZIP 317 [^zip-0317].

$$\mathsf{ceiling}((5 T + P + 5 S) / 800)$$

* $T$ is the total encoded size in bytes of the legacy transparent inputs.
* $P$ is the total encoded size in bytes of the individually authorized PQ
  inputs or, for shared authorization, the size of the first PQ input.
* $S$ is the total encoded size in bytes of all later shared PQ inputs.
  It is zero for transactions without shared authorization.

Exclude the transparent bundle's count fields. Combine all inputs before
rounding up to whole actions. All other ZIP 317 fee rules are unchanged.
The conventional fee is a policy recommendation and does not affect
consensus validity.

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

Without shared authorization, the default 320,000-byte relay limit allows
40 inputs in a single-key PQ transparent consolidation. The 2,000,000-byte
consensus block size limit allows about 252. Shared authorization reduces
each additional input from 7,903 to 43 bytes (36 for the outpoint, 4 for
the sequence and 3 for authorization).

The validator checks one signature but still looks up each coin. The table
compares validation time for one transaction at the proposed cap and near
each size limit without the cap.

| Binding limit | Inputs | Warm cache | Cold cache |
|---------------|-------:|-----------:|-----------:|
| Proposed consensus input cap | 512 | 9 ms | 127 ms |
| Default relay size alone | 7,250 | 122 ms | 1.71 s |
| Consensus block size alone | 46,280 | 760 ms | 6.07 s |

Times are medians of three runs on an Intel Xeon Platinum 8358 using a
standalone validator and five million synthetic unspent outputs in RocksDB.
They include coin lookups and exclude database writes.

At 512 inputs, the consensus cap binds before either size limit. It bounds
coin lookups and state updates per transaction even if a separate proposal
later increases the block size limit. A block can contain several such
transactions.

Excluding ZCG, 213,219 of 213,384 multi-input, single-address spends fit
the cap (99.92%). The savings depend on how wallets handle the other 165
spends [^sample].

| Wallet choice | Signatures saved | Share of uncapped group savings |
|---------------|-----------------:|--------------------------------:|
| Keep the original input sets | 1,312,567 | 69.3% |
| Split larger spends into batches of at most 512 | 1,463,237 | 77.2% |

Where splitting is possible, it retains 99.98% of what whole-transaction
sharing would save without a cap.

## Fee weighting

ZIP 317 counts 800 PQ input bytes per action because Bonsai signatures
are large relative to their verification cost. Each later shared input
carries no signature but still requires a coin lookup and a state update.
ZIP TBD therefore counts these inputs at the legacy rate of 160 bytes
per action.

In a standalone benchmark with five million synthetic unspent outputs,
a block-sized workload of shared spends with up to 512 inputs each
consumed 34,091 coins, compared with 13,352 for legacy P2PKH consolidations.
With cold database pages, the shared workload read 62% more bytes from
disk and took 39% longer to validate. With warm pages it took 32% less
time. These comparisons use the median of three runs per condition.

For 512 single-key inputs, the first input occupies 7,903 bytes and the
other 511 occupy 43 bytes each. The 29,876 encoded bytes count as 148
input actions, down 97.1% from 5,058 with individual authorization.
Outputs and other bundles can also affect the fee.

For ZIP 317, each PQ input contributes its outpoint, sequence number,
`TransparentSighashInfo` and length-prefixed `scriptSig`. These input sizes
exclude the input count and enclosing bundle lengths. The full transaction
size also includes the header, outputs and any other bundles.

## Exchange sweeps

An exchange can sweep each address with repeated deposits separately and
batch the remaining single coins with individual signatures. If all sweeps
pay the same hot-wallet script, their proceeds can later be spent together
with shared authorization.

Across 4,829 exchange-linked sweeps, splitting and independent groups would
each save 63,255 signatures under default relay limits [^sweeps]. Splitting
would take 26,376 transactions versus 5,802 (4.5 times as many).
The original model priced all PQ input bytes at the ZIP 317 Revision 3
rate. Its estimate of 0.055 ZEC in additional fees predates the weighting
in ZIP TBD and excludes operating costs and later spends of the proceeds.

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

S.1 separates the two signing variants. Omitting S.3 and S.4 relies on
the rule excluding legacy inputs. Every spent transparent coin is a PQ
coin, so S.2 and S.4b together cover the ordered list of inputs and their
coins. Under the security assumptions of ZIPs 248 and
273, changing the list, any spent coin, a sequence, payment, fee, expiry
height or consensus branch invalidates the signatures.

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

Wallets keep their existing derivation and recovery procedures.

## Authorization and fees

Before quoting a fee, check that the inputs are eligible and that the
required signers support sharing for this spending policy. A signer may
support single-key spends first.

The transaction identifier commits to the explicit fee but excludes the
signing variant [^zip-0248]. For identical transaction effects, both forms
pay the same fee. Under [Changes to ZIP 317], sharing can lower the
conventional fee by reducing the input contribution. The conventional fee
stays the same if outputs determine the transparent contribution in both
forms.

If sharing is unavailable, price the individual form and check its size
before signing. A fee quoted for sharing may fall below the conventional
fee for individual authorization. If the transaction is too large, select
different inputs or split the spend where possible. Shared PQ signatures
cannot authorize individual inputs. Changing the explicit fee also changes
the transaction identifier and requires new signatures over the revised
effects.

# Test Vectors

These examples use provisional byte `01`. Signed transactions and their
expected digests are pending variant assignment and review.

## Shared digest example

This example tests only the final hash in [Shared signature digest].
The two intermediate digests are synthetic. All bytes are in hash input
or output order.

```
S.2    000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
S.4b   202122232425262728292a2b2c2d2e2f303132333435363738393a3b3c3d3e3f

Input   01 || S.2 || S.4b || 00 || 00
Digest  bcf41be7c69c6b1a542d1965afe77272a54ef804796ed63d8c441e8a15b6ad02
```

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
* Reject shared signatures made over a digest that includes S.3, S.4 or
  both. With no legacy inputs, check that the variant 0 digest still
  includes both fields for individual PQ and shielded signatures.
* Keep signatures fixed and reject additions, removals, reordering and each
  change listed in [Security Considerations]. For identical effects check
  equal transaction identifiers and different authorizing digests.
* Reject unknown and inactive variants. Test spending pre-activation coins
  on both sides of activation and after a reorganization across it.

# Reference Implementation

Draft implementations exist and are not merged. They use the provisional
variant byte and a placeholder NU9 branch ID on test networks only.

* [Common](https://github.com/zakura-core/common/pull/924) encodes the
  records, verifies the script, and builds and signs shared spends.
  [Revision `bf680253`](https://github.com/zakura-core/common/blob/bf680253af34ec3e9d902a6882b7323e42fabe08/crates/zcash_primitives/src/transaction/sighash_v7.rs#L116-L138)
  still includes S.3 and S.4 in the shared digest and requires an update.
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
    Under ZIP 317 Revision 3, splitting cost 1,065,418 input actions versus
    1,059,905 for groups, at 1,000 zatoshis per action.

[^ledger]: [Bonsai. Ledger Nano S Plus signing measurements, messages 130 through 139.](https://github.com/valargroup/bonsai/blob/55798ebb147b4293c4d7708e15b458645a407941/docs/ledger-parents-blake2s-stream.csv)

[^verification]: [Bonsai. Signature verification per input byte, 6 December 2026.](https://bonsai.zakura.com/integration#verification)
