    ZIP: Unassigned
    Title: Post-Quantum Transparent Wallets: Rules and Conformance Properties
    Owners: Evan Forbes <evan@valargroup.dev>
    Status: Draft
    Category: Wallet
    Created: Pending submission
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD" and "MAY" in this document are
to be interpreted as described in BCP 14 [^BCP14] when, and only when, they
appear in all capitals.

This ZIP uses the terms of the signature ZIP [^draft-bonsai], such as
one-time key, position, regular profile, high-volume profile and signing
budget. It uses the terms of the PQ transparent protocol ZIP
[^pq-protocol], such as PQ output, PQ input, PQ coin, body and single-key
body. It adds the following terms.

* **PQ key**: a Bonsai key [^draft-bonsai] whose single-key body a wallet
  commits to in PQ outputs.
* **Wallet**: software that derives PQ keys, issues receivers, finds
  payments and builds transactions for a user.
* **Signer**: the component that holds the secret key material of a PQ key
  and computes its signatures. A signer runs inside a wallet or on a
  device.
* **Device**: a signer in separate hardware, such as a hardware wallet.
* **Host**: the software that sends signing requests to a device and
  receives its replies.
* **Profile**: the regular or high-volume signer profile of the signature
  ZIP. The mode byte of key generation selects it: 0 for regular, 1 for
  high-volume.
* **Key origin**: the account, profile and index from which a wallet
  derives a PQ key.
* **Candidate signature**: the bytes of one computation of a signature,
  before the signer has checked them.
* **Release**: the event in which any byte of a signature leaves the
  signer.
* **Observable output**: any channel through which a byte can leave the
  signer: a returned buffer, a transport frame, a log, a tracing or debug
  interface, memory that another component can read, a file, a queue, a
  crash dump or a retry cache.
* **Integrity record**: a value that the signer fixes at key generation and
  that binds $\mathsf{SK.seed}$, $\mathsf{SK.prf}$, the mode, $S$ and
  $\mathsf{PK.root}$.
* **Signing unit**: the authorization to start one computation of a
  signature under one public key.
* **Count**: the number of signing units reserved for a public key.
* **Budget owner**: the component that holds the authoritative count of a
  public key.
* **Anchor**: a monotonic value, held by the budget owner, that restoring a
  backup, rolling back storage or copying a device cannot lower.
* **Signing copy**: a signer, with its wallet database or device state,
  that keeps its own count of a PQ key's signing units, such as one wallet
  installation, one device or one online signer.
* **Copy share**: the most signing units that one signing copy may reserve
  for one key: the budget of the key's profile divided by
  $\mathsf{SharesPerBudget}$.
* **Shared count**: one count of a key from which every signing copy of the
  key reserves.
* **Signing operation**: a request for one signature under one public key
  over one message $M$, and its reply.
* **Window**: the number $W$ of key indices that a wallet issues and
  watches beyond its highest settled index.
* **Settled**: said of a payment whose block lies at least the settlement
  depth below the tip of the wallet's own linked chain of scanned blocks.
* **Construction**: the one-time signature variant at each layer of the
  hypertree. This ZIP follows the fixed digit sum of the signature ZIP. It
  also states how its properties change under two alternatives: a checksum
  at the top layer only, and a checksum at every layer.
* **Conformance property**: a statement about a wallet, signer or device
  that a test can check, with a method, a pass condition, a negative
  control and a tier.
* **Negative control**: a deliberately broken implementation, or a recorded
  attack, on which the test of a property fails. A negative control shows
  that the test detects the violation it targets.
* **Recorded exclusion**: a case or threat that an implementation
  publishes as outside the protection that it claims.
* **Tier**: the point at which a property's test runs: on every pull
  request, nightly, or on the release device with the release image.


# Abstract

The signature ZIP [^draft-bonsai] specifies Bonsai, a stateless hash-based
signature scheme. The PQ transparent protocol ZIP [^pq-protocol] lets a
transparent output require a Bonsai signature. Both leave rules to the
wallet that no verifier can check: how many signatures a key makes, whether
a signer released the result of a faulty computation, which counter a
signer chose, and what a host may ask a signer to sign.

This ZIP states those rules for wallets, signers and devices. Its central
rule is that every signer works correctly: no one-time key of its key signs
a second value, and the key makes no more signatures than its signing
budget. The ZIP covers key derivation and generation, signing contexts,
checked release, the signing budget, transaction signing, addresses and
viewing keys, receiving and settlement, and devices. It restates the
release rule of valargroup/zips#35 [^zips-35] and the address rules of
valargroup/zips#42 [^zips-42], so that each has a conformance target.

Each rule maps to conformance properties. A property names the rule it
tests, its method, its pass condition, a negative control and its tier. An
implementation conforms to this ZIP when it passes every property that
applies to the functions and profiles it supports.


# Motivation

A verifier checks that a Bonsai signature is valid. It cannot check how the
signer produced the signature, and several signer errors give valid
signatures that weaken or break the key.

* **Faults.** One wrong value in a FORS tree or a lower tree gives a
  signature that verifies, and the one-time key above it has then signed
  two values [^zips-35]. With two digit sets a forger needs about $2^{62}$
  hash evaluations to break that one-time key [^draft-bonsai], and a broken
  top-layer key signs any message [^zips-35]. A published fault attack on
  SPHINCS forges a signature for any message from one faulted signature,
  which stays valid [^grafting-trees]. On a model signer that matches the
  reference crate byte for byte, an audit recorded 1,948 harmful
  single-fault trials. Verification caught 1,094 of these trials, but under
  1% of them when each trial is weighted by its share of signing work
  [^bonsai-23].
* **Counters.** A verifier does not check that a counter is the smallest
  qualifying one. Two signers of one key that choose different counters
  break that key, even if each is consistent with itself [^draft-bonsai].
  After eight digit sets of one one-time key, a forger needs about $2^{20}$
  trials at the median [^zips-35].
* **Budget.** Nothing in a signature shows how many signatures its key has
  made [^draft-bonsai]. A regular key holds 162.8 bits on average at its
  budget of $2^{21}$ signatures and 121.0 bits at $2^{26}$ [^draft-bonsai].
  A wallet that signs one coin again after the user revises a payment makes
  two signatures for one spend [^wl-469].
* **Hosts.** A host that builds a transaction can label its own output as
  the signer's change. In a reproduction against the reference wallet, the
  signer signed a transaction that paid 2,735,000 zatoshis of change to the
  host [^wl-465].
* **Servers.** An index server sees every signature that a wallet
  broadcasts. It can drop the broadcast, report a failure, or show the
  wallet coins that do not exist. A wallet that then returns the signing
  unit, and signs a new transaction for the same coin, makes signatures
  that its count misses.
* **Restore.** A wallet that issues receivers beyond what a restore watches
  loses the payments to them on restore. A reproduction in which the index
  server reported a false tip lost 10 ZEC on restore [^wl-470].
* **Interoperability.** Two wallets that read one viewing key differently
  derive different addresses, and one of them misses payments.

No verifier can enforce these rules, so only tests of the wallet can. This
ZIP therefore gives each rule a property that a test can check, and a
negative control that shows the test detects a violation.


# Privacy Implications

* **Profile.** After a few signatures from one key, an observer can tell
  which profile the key uses [^draft-bonsai].
* **Payments.** A payment to a PQ receiver is public on chain. A Revision 2
  `tu` address marks this [^zip-0316].
* **Viewing keys.** A UIVK that carries a list of PQ receivers shows its
  holder every receiver in the list and the length of the list.
* **Reuse.** A wallet that hands out a receiver again when its window is
  full links the payments to that receiver.
* **Test traces.** The event trace of "Test interfaces" records identifiers
  and hashes, and no secret value or candidate signature byte.


# Requirements

* A wallet restored from its seed finds every payment that the original
  wallet could have received.
* One fault during one signature or one key generation does not release a
  signature in which a one-time key signs a second value.
* No key makes more signatures than its signing budget, across restarts,
  retries, restores and up to 16 signing copies of its seed.
* An index server, a host, or anyone who sees a wallet's signatures cannot
  make a signer release a signature that breaks its key. A signature that
  a server collects costs one signing unit, as every signature does.
* A host cannot obtain a signature for a transaction that the user did not
  approve, either through a review of its effects or through the wallet's
  quote. How a device review covers shielded outputs is open (see "Open
  questions").
* Wallets derive the same keys from the same seed, and the same addresses
  from the same viewing key.
* Every rule of this ZIP has at least one conformance property with a
  negative control.


# Non-Requirements

* Consensus and relay rules, which the PQ transparent protocol ZIP
  specifies [^pq-protocol].
* The signature scheme, which the signature ZIP specifies [^draft-bonsai].
* Resistance to physical attacks and side channels. Conformance property
  device-6 records the boundary.
* Signer rules for bodies other than the single-key body, such as
  thresholds of several keys.
* The meaning of typecode `0x04` in a Unified Full Viewing Key, which the
  PQ transparent protocol ZIP leaves to a later proposal.
* A latency target for devices (see "Open questions").


# Specification

A rule that restates the signature ZIP, the PQ transparent protocol ZIP, or
a pull request open against one of them, cites that source. Every other
rule is a proposal of this ZIP. Its rationale gives the reason, and cites
the implementation or reproduction that the rule rests on.

## Signer correctness

Every signer MUST work correctly. A signer works correctly when all of the
following hold:

* No one-time key of its key signs a second value.
* Every signature of its key counts against the signing budget, and the
  signer stops at the limit that "Copies and restores" sets.
* No secret key material or key-equivalent value leaves the signer.
* The signer signs only transactions that it checked and that its user
  approved.

A wallet, its signers, its hosts and its devices MUST meet every rule that
the following table names. Each row names a failure that breaks a key or
spends its coins, and the rules that close that failure.

| Failure | Rules that close it |
|---------|---------------------|
| A computation fault releases a signature in which a one-time key signs a second value | "Release rule"; "Key generation"; "Rules for wallets and devices" (order, failure); "Hardware devices and transport" |
| A signer releases a second qualifying counter for one one-time key | "Rules for wallets and devices" (smallest counter); "Hardware devices and transport" |
| A signing path skips the checks of the release rule | "Rules for wallets and devices" (one path); "Signing contexts"; "Hardware devices and transport" |
| A rollback, clone, restore or retry loses a signature from the count, and the key exceeds its signing budget | "Signing units"; "Counting"; "Saved replies"; "Copies and restores"; "Restore from the seed" |
| Secret key material or a key-equivalent value leaves the signer | "Key generation" (transfer); "Secret material"; "Rules for wallets and devices" (failure) |
| A host or a server obtains a signature for a transaction that the user did not approve | "Signing contexts"; "Signer checks"; "Approval in the wallet" |

"Coverage of signer correctness" lists the conformance properties that test
each row.

<details>
<summary>

### Rationale for signer correctness
</summary>

A Bonsai key is long-lived, but the keys inside it are not. Each WOTS+C key
of the hypertree is a one-time key: it signs one value, the FORS public key
or the tree root below it. Each FORS key is a few-time key. The signing
budget limits how many signatures a key makes, $2^{21}$ for a regular key
and $2^{28}$ for a high-volume key, and so how often its FORS keys sign
[^draft-bonsai]. The security level of the signature ZIP assumes that an
attacker sees every signature within the budget. An attacker who sees only
correct signatures within the budget therefore gains no more than the
signature ZIP accounts for.

A forgery needs a key inside the scheme to be misused. A signer can misuse
one in exactly four ways:

1. A computation fault releases a signature in which a one-time key signs a
   second value. A published fault attack on SPHINCS forges from one such
   signature [^grafting-trees].
2. The signer releases a second qualifying counter for one one-time key.
   Two digit sets leave a forger about $2^{62}$ hash evaluations
   [^draft-bonsai], and eight leave about $2^{20}$ trials at the median
   [^zips-35].
3. A signing path without the checks lets either of the first two out.
4. A rollback, a clone or a restore loses part of the count, and the key
   exceeds its budget.

Two further failures need no misused key. A leaked secret signs any
message. A signature over a transaction that the user did not approve
spends the user's coins, and the signature itself is correct. The table
lists the rules for these too.

An index server, a host, or anyone else who sees the wallet's signatures
cannot cause any of these failures while the signer works correctly. Each
of them sees only signatures that the signer checked and counted. A server
can still collect signatures that never reach the chain. It can drop a
broadcast, report a failure, or show the wallet coins that do not exist, so
that the wallet signs a transaction that the network never accepts. Each
such signature is exposed and costs one signing unit. It is not a forgery,
because the signer checked and counted it, and the budget already assumes
that an attacker sees every signature.

Two wallet errors would turn these server actions into a failure. A wallet
that returns the signing unit after a report of failure, and then signs a
new transaction for the same coin, lets a server collect any number of
signatures under one unit. "Counting" forbids the return. A wallet that
computes a signature again for every retry spends a unit on each retry,
and gives each computation another chance of a fault. "Saved replies"
answers a retry with the saved bytes instead.

Each rule of the table closes one of these paths. A wallet that drops any
one of them leaves a path to a forgery or a theft open.
</details>

## Key derivation and generation

### Derivation

The derivation in this section is provisional. Its path, tag and byte split
follow the reference implementation [^wl-463] and the closed draft
valargroup/zips#27 [^zips-27]. $\mathsf{ContextString}$ and
$\mathsf{ZipNumber}$ are not yet fixed. Any part of the derivation can
change before this ZIP leaves Draft, and each change gives every key a
different value (see "Open questions").

A wallet that derives PQ keys from a seed MUST derive the key-generation
inputs of each key as follows. The seed is a wallet seed of 32 to 252
bytes, as ZIP 32 specifies [^zip-0032-seeds].

1. Compute the registered subtree root
   $\mathsf{RegKD}(\mathsf{ContextString}, \mathit{seed}, \mathsf{ZipNumber})$
   of ZIP 32 [^zip-0032-registered].
2. From it, derive the child at index $\mathit{coin\_type} + 2^{31}$ with
   an empty tag, and from that child the child at index
   $\mathit{account} + 2^{31}$ with an empty tag, both with
   $\mathsf{CKDreg}$.
3. From the account child, compute $\mathsf{derive\_child\_cryptovalue}$ at
   index $\mathit{index} + 2^{31}$ with a 4-byte tag: the
   $\mathit{version}$, $\mathit{scheme}$, $\mathit{profile}$ and
   $\mathit{network}$ bytes, in that order.
4. Take the first 60 bytes of the 64-byte result as $K$, 40 bytes, and
   $S$, 20 bytes, in that order. Discard the last 4 bytes.

| Field | Value |
|-------|-------|
| $\mathsf{ContextString}$ | Not yet fixed; valargroup/zips#27 proposed `Zcash PQ transparent keys` [^zips-27] |
| $\mathsf{ZipNumber}$ | The number of this ZIP, not yet assigned |
| $\mathit{coin\_type}$ | The SLIP 44 coin type [^slip-0044]: 133 on Mainnet, 1 on Testnet and Regtest |
| $\mathit{account}$ | The ZIP 32 account, below $2^{31}$ |
| $\mathit{index}$ | The key index, below $2^{31}$ |
| $\mathit{version}$ | 1 |
| $\mathit{scheme}$ | 1, for Bonsai |
| $\mathit{profile}$ | 0 for regular, 1 for high-volume |
| $\mathit{network}$ | 0 for Mainnet, 1 for Testnet, 2 for Regtest |

The wallet then generates the key from $K$, $S$ and the mode equal to the
profile, as the signature ZIP specifies [^draft-bonsai].

A wallet MUST refuse a seed shorter than 32 or longer than 252 bytes, an
account or index of $2^{31}$ or more, and a tag byte that the table above
does not list or that the wallet does not implement. The window (see
"Receiving and settlement") does not enter the derivation.

<details>
<summary>

### Rationale for the derivation
</summary>

Registered derivation gives PQ keys a subtree of their own, apart from
every other ZIP 32 tree [^zip-0032-registered]. The tag on the last element
binds the profile, so one index gives unrelated keys under the two
profiles. The network byte separates Testnet from Regtest, which share coin
type 1. Every input of key generation, the public seed $S$ included, comes
from the seed. No party other than the owner therefore chooses $S$, as the
signature ZIP requires, and a restore from the seed recovers every key. The
window stays out of the derivation, so that a change of the window never
changes a key.

The reference implementation follows this structure with placeholder
constants [^wl-463]. valargroup/zips#27 proposed the same path, tag and
byte split [^zips-27], and was closed unmerged. The signature ZIP
leaves derivation from a seed to a separate proposal [^draft-bonsai], and
this ZIP takes that role.
</details>

### Provisional constants

Until $\mathsf{ContextString}$ and $\mathsf{ZipNumber}$ are fixed, an
implementation MAY use placeholder values for testing. An implementation
that uses placeholder values MUST refuse to derive a Mainnet key, to create
a Mainnet signer, and to accept a Mainnet public key from any signer, a
device included. The refusal MUST NOT depend on whether a network upgrade
that activates PQ outputs has a Mainnet activation height.

<details>
<summary>

### Rationale for refusing Mainnet
</summary>

A key derived under placeholder values cannot be derived again once the
final values replace them, so a restore from the seed loses every payment
to it. Scheduling the network upgrade on Mainnet does not assign the
constants, so a guard tied to activation would let such keys onto Mainnet.
The reference implementation uses the placeholders "Zakura PQ transparent
keys PROVISIONAL" and $\mathsf{ZipNumber} = \mathtt{0xFFFF}$, and refuses
Mainnet in derivation, in signer creation and when it accepts a key from a
device [^wl-463].
</details>

### Key generation

A wallet MUST retain the profile with the key origin of each key, since the
same inputs give a different key in the other mode [^draft-bonsai].

A signer MUST obtain $\mathsf{PK.root}$ by its own computation or from
storage that only it can write. A signer MUST NOT export a new public key
before two independent computations of $\mathsf{PK.root}$ agree [^zips-35].

At key generation, a signer MUST fix an integrity record of its key
material. The release rule checks the key material against it before each
signature (see "Checked release") [^zips-35].

To move a key to another signer, such as from a phone to a device, a wallet
transfers $K$, $S$ and the mode. The receiving signer generates
the key itself, and the rules of this section apply to it.

valargroup/zips#38 proposes that key generation derive $S$ from $K$ and
the mode instead of taking it as an input [^zips-38]. Under that proposal,
a wallet transfers $K$ and the mode, and the derivation above would produce
$K$ only (see "Open questions"). Either way, $K$ is a key-generation input,
and a signer MUST erase it once it no longer needs it, as "Secret material"
requires.

### Secret material

A signer MUST erase $\mathsf{SK.seed}$, $\mathsf{SK.prf}$, the
key-generation inputs and every key-equivalent value once it no longer
needs them, on every exit path that its own code controls. A key-equivalent
value is one from which a secret seed or a one-time secret can be computed,
or that computes the same function as a secret seed, such as a hash state
keyed with it.

An implementation MUST NOT write secret key material, or a key-equivalent
value, to a log, a debug interface or an error message.

<details>
<summary>

### Rationale for erasure
</summary>

A keyed hash state, such as a BLAKE2b state that has absorbed its key,
computes the keyed hash of any message, so it is as good as its key
[^bonsai-28]. Erasing only the seeds therefore leaves the key in
memory. Some copies stay out of an implementation's reach: the stack copies
that a move or a return leaves, and the exit paths that a device SDK runs
without the application's code [^bonsai-25] [^bonsai-28]. "Limits of
testing" records them.
</details>

## Signing contexts

A signature for a PQ input is over the message
$M = \mathsf{len} \,\|\, \mathsf{ctx} \,\|\, \mathsf{digest}$ that the PQ
transparent protocol ZIP defines [^pq-protocol]. $\mathsf{ctx}$ is
`ZCASH/PQ/OUT/`, then the network name, then the format and scheme bytes of
the coin being spent. For format 0 and scheme 1 [^pq-protocol]:

| Network | $\mathsf{len} \,\|\, \mathsf{ctx}$ (hex) | Length of $M$ |
|---------|------------------------------------------|--------------:|
| Mainnet | `13 5a434153482f50512f4f55542f6d61696e 00 01` | 52 bytes |
| Testnet | `13 5a434153482f50512f4f55542f74657374 00 01` | 52 bytes |
| Regtest | `16 5a434153482f50512f4f55542f72656774657374 00 01` | 55 bytes |

* A signer MUST build $\mathsf{ctx}$ itself, from its own network and from
  the format and scheme of the coin being spent. It MUST NOT sign under a
  $\mathsf{ctx}$ that a host or a caller supplies, and MUST NOT take any
  part of $M$ other than the 32-byte digest from one.
* A signer MUST refuse a request for a network other than its own, and a
  request that carries a context other than the one the signer builds.
* A production build of a signer MUST NOT expose an interface that signs a
  message other than one of this form.
* A signer that receives several requests together MUST check every request
  before it starts the first computation, and MUST NOT make any signature
  if a request fails a check.

<details>
<summary>

### Rationale for signing contexts
</summary>

Bonsai signs a message as given, and the protocol that uses it keeps the
messages it signs for different purposes distinct [^draft-bonsai]. A signer
that accepted a context from its caller would sign a Mainnet spend context
on a Regtest signer, or bytes that are no transaction at all [^wl-463]. A
host could then obtain a Mainnet signature from a test key. A signer that
builds the context from its own network signs only spends on that network.
The reference signer lets a request carry a context, and refuses the whole
batch if one context differs from its own [^wl-463].
</details>

## Checked release

### Release rule

This section restates the release rule that valargroup/zips#35 proposes for
the signature ZIP [^zips-35]. The signature ZIP does not yet contain the
rule. Once it does, its text governs where the two texts differ.

A signer MUST NOT release any byte of a signature until all of the
following checks pass:

1. Two computations of the complete signature agree on every byte. The two
   computations MUST NOT share any intermediate value other than the key
   material, the nodes of the top tree and hash states prepared from the
   public seed.
2. The signature verifies under the signer's own public key.
3. The long-lived key material, $\mathsf{SK.seed}$, $\mathsf{SK.prf}$, the
   mode, $S$ and $\mathsf{PK.root}$, matches an integrity record that the
   signer fixed at key generation.

If a check fails, or signing fails, the signer MUST NOT release any byte of
the signature. A signer that sends a signature in parts, such as a device
that streams it over USB, MUST complete every check before it sends the
first part.

A signer need not rebuild a tree for every signature. It may keep the nodes
of a tree it has built, in practice the top tree, in a cache, including one
held by another device. Check 2 covers sibling nodes of the top tree taken
from a cache: a wrong node on the signature's path gives a root other than
$\mathsf{PK.root}$. A signer that reads any other value from a cache, such
as a node of a lower tree or of a FORS tree, MUST authenticate the value
before its first use in a computation that a released byte depends on. The
authentication MUST use a key that only the signer holds, MUST bind the
value to the public key and to the value's address, and MUST be issued only
after two computations of the value agreed. A tree root that matches its
authenticated value counts as the second computation of that root in
check 1. Neither a check of the path to $\mathsf{PK.root}$ nor verification
of the finished signature authenticates such a value, because a one-time
key above signs whatever root the lower tree gives.

These rules protect against a single fault: one wrong value, in an
intermediate value, a register or a control decision, during one signing
operation or one key generation. They trust the signer's code, and the key
material and integrity record as fixed at key generation. They do not cover
persistent corruption that both computations share and that neither
verification nor the integrity check detects, or a fault in the checks
themselves.

### Rules for wallets and devices

This ZIP adds the following rules to the release rule.

* **Smallest counter.** Before release, a signer MUST check, at every layer
  that uses the fixed digit sum, that the counter in the signature is the
  smallest qualifying counter for the value that the layer signs. The check
  uses only the public key, the message and the signature.
* **One path.** Every interface through which a wallet or device obtains a
  signature, including foreign-function, RPC, transport and batch
  interfaces, MUST apply the release rule. A production build MUST NOT
  expose a signing function that skips the release rule, and MUST NOT
  contain a hook that injects faults.
* **Order.** A signer MUST hold a committed signing unit before the first
  computation starts (see "Signing budget"). It MUST decide to release only
  after every check has passed, and MUST then release the signature in one
  final output step.
* **Failure.** A failure, including a search that exhausts its range, MUST
  return an error and no signature byte. The signing unit of a failed
  computation stays consumed. A signer MUST erase both candidate signatures
  and their intermediate values before it reports the failure, on every
  exit path that its own code controls.

The signer computes the randomizer itself and uses the smallest qualifying
counter at every layer [^draft-bonsai]. Every conforming signer therefore
produces the same signature for one key and one message.

<details>
<summary>

### Rationale for checked release
</summary>

A wrong value anywhere in the FORS trees or the two lower trees changes the
value that the one-time key above it signs. The signature stays consistent
and verifies, and the one-time key has then signed two values [^zips-35].
Two computations that share none of these intermediate values disagree
whenever one fault changes the bytes of one of them. Verification catches a
wrong value in the top tree or in a prepared hash state, which the two
computations share. The integrity check catches a changed $\mathsf{SK.prf}$
or mode, on which both computations agree [^zips-35]. In the reference
crate, the checked path costs 2.03 times the unchecked path for a regular
key and 2.00 times for a high-volume key [^bonsai-23].

The rules of "Rules for wallets and devices" are proposals of this ZIP.
Neither the signature ZIP nor valargroup/zips#35 states them.

The smallest-counter rule binds every signer, but no verifier checks it
[^draft-bonsai]. The two computations run the same code, so they agree on a
counter that a systematic error chose, such as a parallel search that
returns the first counter any worker finds. A check from public data before
release catches that error. It rescans the counters below the published one
at each layer.
valargroup/bonsai#23 implements the check as `is_canonical`, at about 3 ms
per signature in the reference crate [^bonsai-23].

One interface without the release rule gives unchecked signatures to every
caller that reaches it. The reference signer keeps its raw signing function
out of production builds [^wl-463]. A signing unit committed before the
computation keeps a crash from leaving a signature uncounted (see "Signing
budget"). The unchecked path of the reference crate stops the program on an
exhausted search instead of returning an error [^bonsai-23]. A rejected
candidate can hold chain values below the ones an honest signature reveals,
which a forger needs [^bonsai-25]. Erasing the candidates removes them.

Under a construction with a checksum at the top layer only, the counter
check applies at layers 0 and 1. Under a construction with a checksum at
every layer, a signature has no counter, and the check does not apply. The
two computations stay necessary under every construction, because a wrong
value in a lower tree still makes a one-time key sign two values.
</details>

## Signing budget

### Signing units

Each of the following consumes one signing unit of the public key:

* a signature released to any caller, whether or not it reaches the chain;
* a completed signature whose reply is lost;
* a computation abandoned after work that depends on the secret key has
  started;
* a computation that fails a check of the release rule;
* a computation repeated after a crash or a timeout;
* each member of a batch that starts signing, whether the batch completes
  or not;
* a computation on any signing copy of the key, such as a restored,
  cloned, replicated or offline one.

Sending again saved signature bytes, identical to bytes already released,
consumes no signing unit. Computing those bytes again consumes one.

### Counting

* A wallet MUST keep a count for each PQ key, bound to the complete 40-byte
  public key and its profile.
* The budget owner MUST reserve a signing unit by an atomic increment that
  fails at the budget, and MUST commit the increment to storage that
  survives restarts before the signer starts the computation.
* The budget owner MUST NOT reserve more than $2^{21}$ signing units for a
  regular key or $2^{28}$ for a high-volume key [^draft-bonsai].
* A signer MUST NOT start a computation without a committed signing unit.
* The budget owner MUST NOT lower a count, and MUST NOT return a signing
  unit once it has reserved it. In particular, none of the following
  returns a signing unit: a timeout; a failed or dropped broadcast; a lost
  reply; a revised, partly approved, cancelled or expired payment; and a
  report from a server that a transaction failed or was not mined.
* If the budget owner cannot read or authenticate the count, the signer
  MUST NOT sign.
* For a batch that signs all of its members or none, the budget owner MUST
  reserve every member's signing unit in one commit, or reject the batch.
  For a batch that may sign some of its members, the budget owner MUST
  reserve each member's signing unit before that member starts.

### Saved replies

* A wallet MUST save the reply of each completed signing operation, in
  storage that survives restarts, before it returns the reply to its
  caller.
* A wallet MUST answer a retry of a completed signing operation with the
  saved bytes, unchanged, and MUST NOT start a computation for it. A retry
  is a request with the same public key and the same $M$.
* A wallet MUST treat every other request as a new signing operation, which
  needs its own signing unit. A change to any field of a transaction that
  $M$ commits to therefore makes a new signing operation, even when the
  wallet records both requests under one payment.

A wallet that has lost the saved reply of a signing operation computes the
signature again under a new signing unit (see "Signing units").

### Copies and restores

The budget covers all copies of a key together [^draft-bonsai]. Concurrent
signers with one key MUST reserve signing units from one count, or from
disjoint allocations whose sum fits the budget [^draft-bonsai]. Recovery
from a backup MUST preserve the signing units already reserved, including
those reserved since the backup was made [^draft-bonsai]. A wallet meets
these rules in one of two ways: each signing copy reserves at most its copy
share, or every signing copy reserves from one shared count.

$\mathsf{SharesPerBudget}$ is 16. The copy share is therefore $2^{17}$
signing units for a regular key and $2^{24}$ for a high-volume key.

* A budget owner MUST NOT reserve more signing units of a key for one
  signing copy than the copy share, unless every signing copy of the key
  reserves from a shared count.
* Each of the following starts a new signing copy:
  * a restore from the seed, an import of the seed, or a reinstall, that
    does not keep the wallet's database;
  * a restore of a wallet's database from a backup, and a copy of a
    wallet's database;
  * a copy of a device's state.
* A device that signs without a signing unit that its host's budget owner
  reserved for that computation is a signing copy of its own. It MUST keep
  its own count under the rules of "Counting".

A signer that needs more than the copy share of a key MUST reserve from a
shared count, and every signing copy of that key MUST then reserve from the
shared count or from an allocation of it. The budget owner MUST keep the
shared count in an anchor. It MAY keep a copy of the shared count in its
database, and MUST then raise the copy to the anchor's value, never lower
the anchor to the copy's.

A budget owner that allocates signing units of a shared count to an offline
signer MUST follow these rules:

* Each allocation is a range of units $[\mathit{start}, \mathit{end})$ that
  overlaps no other allocation of the key.
* The budget owner advances its own count past the range before it issues
  the allocation.
* The allocation binds the public key, the profile, the range, the device's
  identity, the owner's epoch and an allocation identifier, under
  authentication that the device checks.
* The device keeps its next unit in an anchor, and advances it before each
  computation.
* If the device loses its anchor, the units it has not used are retired,
  and the budget owner MUST NOT allocate them again.

A signer that cannot establish how much of an allocation remains MUST stop
using that allocation or move to a new key [^draft-bonsai].

### Restore from the seed

A wallet restored from its seed MUST NOT lower any count that it still
holds. A restore that does not keep the wallet's database is a new signing
copy: each of its keys starts with a count of zero and a fresh copy share.
A wallet MUST NOT charge the on-chain spends of earlier signing copies to
the share of a new signing copy.

### Exit reserve

A wallet SHOULD stop issuing a key's receiver, and stop sending change to
the key, once the signing units that it may still reserve for the key are
no more than the number of the key's unspent coins.

<details>
<summary>

### Rationale for the signing budget
</summary>

The signature ZIP requires a count that survives restarts only of a signer
that could exceed the high-volume budget [^draft-bonsai]. This ZIP proposes
to require it of every wallet. Honest use does not need it. A wallet signs
only transactions that its user approved (see "Approval in the wallet"),
so a key's signatures follow its user's payments, and 99.99% of Zcash
transparent keys have signed at most 9,280 times over their whole life
[^draft-bonsai]. The count bounds a signer that malfunctions: a bug or a
loop that signs far beyond its user's payments stops at the count. A count
that follows payments would miss such signatures: a revised payment in the
reference wallet made two signatures for one coin [^wl-469]. A count costs
one durable write per signature.

The other rules of this section that do not cite the signature ZIP are also
proposals of this ZIP. The count follows a signature computation, not a
payment. Each event in "Signing units" is a computation that has started,
so it keeps its unit. A crash after a reservation leaves the unit consumed,
which is the safe direction:

| Crash point | Effect on the signing unit |
|-------------|----------------------------|
| Before the increment | Nothing is reserved |
| After the increment, before the database update | Consumed; the database rises to the anchor on restart |
| After the update, before signing | Consumed |
| During signing | Consumed; no byte leaves unless the release rule passes |
| After release, before the reply | Consumed; the saved reply can be sent again |
| After a database restore | A new signing copy with its own copy share; under a shared count, the anchor prevents a lower count |
| After the anchor is lost | The key is retired, or signing stops |

Copy shares are a proposal of this ZIP. The budget bounds how many
signatures a key makes, not which signatures it makes. Copy shares
therefore need no coordination. Copy shares split the budget into fixed
allocations whose sum is the budget, which is the second option that the
signature ZIP gives concurrent signers [^draft-bonsai]. The units that an
earlier signing copy reserved stay charged to its copy share, which no
later copy reuses, so a restore also meets the recovery rule.

$\mathsf{SharesPerBudget}$ does not limit how many signing copies a user
may make. Copies do not multiply a user's signatures. A user with a phone
and a desktop signs each payment on one of them, so the copies split the
user's signatures between their counts. Honest copies therefore never
reach a copy share, however many there are. A copy share bounds a signing
copy that malfunctions: each such copy adds at most one copy share to the
key's total before it refuses.

The copy share must exceed what any key that belongs on the regular profile
signs on one copy. It must also be small enough that many copies must
malfunction before the key loses margin. The keys counted are those of the
Zcash scan, 9,306,377 keys from genesis to height 3,615,768
[^evidence-key-usage]. The bits come from the model of the signature ZIP
[^draft-bonsai].

| Regular copy share | Zcash keys that ever reached it | Malfunctioning copies that bring a key to its budget (162.8 bits) | Malfunctioning copies that bring it to 141.6 bits |
|---|---:|---:|---:|
| $2^{16}$ | 33 | 32 | 256 |
| $2^{17}$ | 16 | 16 | 128 |
| $2^{18}$ | 8 | 8 | 64 |
| $2^{19}$ | 3 | 4 | 32 |
| $2^{21}$, the whole budget | 2 | 1 | 8 |

At $2^{17}$, the keys that ever reached a copy share are the two
development fund keys, six keys of known mining pools and exchanges, and
eight unlabelled keys that sign at the volume of those services
[^evidence-key-usage]. The signature ZIP sends such signers to the
high-volume profile [^draft-bonsai]. The share is 14 times the 99.99th
percentile. The keys that sign most, up to about $2^{26}$ times, belong to
servers [^draft-bonsai]. A server that needs more than a copy share
therefore uses a shared count, which needs an anchor. A count in an ordinary database falls when the database is
restored from a backup, and the restored signer can then reserve one unit
of the shared count twice. An anchor that no restore lowers prevents this.
Advancing the owner's count first, and binding each allocation to one
device and epoch, keep a copied or replayed allocation from signing twice.

A count that a restore of the wallet's storage rewinds needs no anchor, and
this ZIP requires no detection of such a restore. Bonsai keeps no signing
state and signs deterministically, so a restore cannot make a one-time key
sign two values [^draft-bonsai]. The count is the only state a restore
lowers. An honest user signs no more payments because a count is lower,
and a payment signed again with an unchanged transaction gives the same
bytes. A restore therefore costs at most one copy share, and only if the
copy then malfunctions, the same as one more malfunctioning copy. Repeated
restores need control of the device's storage, which already exposes the
seed. Detection would need a monotonic counter or a hardware keystore,
which many platforms lack, and would save at most one copy share.

Two alternatives to copy shares were not taken. One shared count for every
signing copy of every key would need every device to reach it, and an
offline device cannot. A margin added to the count at each restore would be
a guess at the signatures that never reached the chain.

Saved replies are a proposal of this ZIP. A retry that computes again
spends a signing unit, and gives the computation another chance of a fault.
Signing is deterministic, so the saved bytes equal the bytes that a correct
second computation would give. A wallet that keyed its saved replies or
its reservations by payment, rather than by public key and $M$, would sign
a revised transaction under the unit of the first, and its count would
miss one signature.

Every spend of a key's coin on chain carries one signature of that key, so
the on-chain count of spends is a lower bound on the signatures of all
copies together. Copy shares do not need it. Each copy's share bounds its
own signatures, and honest copies split their user's signatures rather
than add to them. Charging other copies' spends to a new copy's share would count
those signatures twice and could exhaust a fresh share before it signs, so
the reference wallet starts a new copy at zero [^wl-469]. Each coin of a single-key body needs
one signature to spend, so the exit reserve keeps one signing unit for
each unspent coin. The reference wallet has no exit reserve yet [^wl-469].

The reference wallet keeps the count in its database, reserves a unit
before each signer call, and refuses a key once its count reaches the copy
share [^wl-469]. It has no shared count yet, and a device
that signs on its own keeps no count yet [^wl-469].
</details>

## Transaction construction and PCZT signing

### Bodies

A wallet that issues a PQ address for a key it derives, and keeps no record
of the body besides the key, MUST commit to the single-key body of that key
[^pq-protocol].

A wallet MUST NOT commit to a body that it cannot spend under the rules of
the PQ transparent protocol ZIP. In particular, a body containing a legacy
signature-checking opcode, a public key of the wrong length, or a path that
needs more than $\mathsf{MaxInputChecks}$ (20) checks with a non-empty
signature cannot be spent, and no rule detects this when the output is
created [^zips-37]. A path that checks one signature twice can be spent
[^zips-37].

### Signer checks

A signer that signs PQ inputs of a transaction that another party built,
such as a PCZT [^zip-0374], MUST do all of the following before it starts
the first computation:

1. Compute the signature digest of every PQ input it signs from the
   transaction data, as the PQ transparent protocol ZIP defines it
   [^pq-protocol]. It MUST NOT sign a digest supplied with the request.
2. Refuse the transaction if two of its inputs, legacy or PQ, spend one
   outpoint, or if a PQ input spends the null outpoint.
3. Check that the values of the coins that the inputs claim to spend, minus
   the values of the outputs, equal the transaction's transparent value
   pool delta [^pq-protocol]. The review MUST show the fee to which the
   transaction commits.
4. For each input it signs, check that the coin commits to the single-key
   body of the key that the signer derives at the input's key origin.
5. Treat an output as its own change only if it recomputed the output's
   commitment from its own key at the output's key origin. It MUST refuse
   the transaction if an output names one of its key origins and fails this
   check. It MUST show every other output, PQ or legacy, as a payment with
   its full receiver and value.
6. Verify each signature or input script already present, under the input's
   key, digest and signing context. It MUST refuse the transaction, and
   name the input, if one fails. An input with a valid signature needs no
   new signature.
7. Build the signing context from its own network (see "Signing contexts").

In addition, the signer:

* MUST complete the checks above for every input before it requests or
  starts the first computation;
* MUST refuse a key origin whose account or index is $2^{31}$ or more;
* MUST refuse an input script that is not push-only or whose last push is
  not the input's body;
* MUST NOT sign until its user has approved a review of the payments, the
  change and the fee, directly or through the quote rule of "Approval in
  the wallet";
* MUST sign the transaction that the review describes, unchanged.

### Approval in the wallet

A wallet that signs without asking its user MUST sign a request only if the
request's transaction identifier equals the identifier of the transaction
that the wallet quoted to the user. Every other request needs the user's
explicit approval of its review.

A wallet MUST treat as its own only keys that it watches. An output
labelled with an index outside the window, or with a profile that the
wallet does not watch, is then a payment.

### Combining

A Combiner [^zip-0374] that merges PCZTs with PQ inputs MUST apply the
merge rules of ZIP 374 to the PQ fields. It MUST refuse to merge two PCZTs
whose effecting data differ, and MUST refuse to merge two different
signatures for one PQ input and key.

<details>
<summary>

### Rationale for the signer checks and combining
</summary>

A signer that trusted the change label of an output signed a transaction in
which the host had replaced the change commitment with its own, or split
the change and labelled both parts [^common-828]. A signer that skipped an
input with an existing signature returned success for a transaction that
the network rejects [^common-828]. A signer that checked input 1 only after
it signed input 0 spent a signing unit and device time on a transaction it
then refused [^common-828].

The checked signer cannot tell an unlabelled output of the host, or an
output labelled with an origin the wallet does not watch, from a payment,
so it shows them as payments [^wl-465]. Its review lists the PQ payments,
the legacy payments, the change and the fee [^common-828]. The review
leaves out shielded outputs, which stay in their own sections of the PCZT
[^common-828]. A host that redirected a shielding to its own Ironwood
address passed a comparison of reviews [^wl-465]. A software signer has no
user who reads the review. The transaction identifier covers every output,
the shielded outputs included, the fee, the lock time and the expiry
height, so the quote rule binds all of them in one comparison [^wl-465].
Change sent to an index outside the window would be spendable but never
scanned, so the wallet would not see it [^wl-465].

The rule that the user approves a review before the signer signs, and the
rule that the signer signs the reviewed transaction unchanged, are
proposals of this ZIP. The reference checked signer returns its review
before any signature, and holds the PCZT section so that the section cannot
change between the review and the signature [^common-828]. A reference
device signer refuses every payment that carries an Ironwood bundle,
because its review lists only transparent outputs [^keystone-47]. A bundle
with no funded spend or output can still declare a value balance, and the
device cannot check that balance against the bundle's actions. How a device
review covers shielded outputs is open (see "Open questions").

ZIP 374 defines the merge rules of the PCZT sections that it specifies, and
defines no PQ section [^zip-0374]. The Combining rule applies those rules
to the PQ section, and is a proposal of this ZIP. A Combiner that kept
either of two different signatures would let the order of the merge decide
which signature the transaction carries.
</details>

## Addresses and viewing keys

This section restates the rules of the PQ transparent protocol ZIP for the
Unified Address receiver and the Unified Incoming Viewing Key (UIVK) item
[^pq-protocol], as valargroup/zips#42 amends them [^zips-42]. The PQ
transparent protocol ZIP does not yet contain those amendments. Once it
does, its text governs where the two texts differ.

### Unified Address receiver

Typecode `0x04` is the PQ receiver of format 0.

* **Revisions.** Producers MUST NOT include typecode `0x04` in a Revision 0
  Unified Address, a Revision 0 UIVK, or a Unified Full Viewing Key (UFVK)
  of any revision. Consumers that implement the PQ transparent protocol
  ZIP MUST reject a Unified Address, UIVK or UFVK that violates this rule,
  whatever the length of the item's data.
* **Case and padding.** A Revision 2 Unified Address, UIVK or UFVK string
  follows the case and padding rules that BIP 350 [^bip-0350] keeps from
  BIP 173 [^bip-0173]. Consumers MUST decode an all-uppercase string as its
  lowercase form, and MUST reject a string that mixes uppercase and
  lowercase characters. Consumers MUST reject a string whose conversion
  from 5-bit groups to bytes leaves more than four bits, or any non-zero
  bit, after the last whole byte. Producers MUST write the string in
  lowercase, with those bits zero.
* **Data.** The data is 33 bytes: the `scheme` byte and then the 32-byte
  `commitment` of the PQ output that pays the receiver. Consumers MUST
  reject a receiver with this typecode whose data is any other length.
  Consumers MUST NOT reject a receiver because they do not know its scheme.
* **Prefix.** A Revision 2 Unified Address that contains the receiver MUST
  use the `tu` prefix, and the receiver MAY be the only one there. A `zu`
  address MUST NOT contain it.
* **Allowed receivers.** A Unified Address that contains a receiver with
  typecode `0x04` MUST contain exactly one such receiver, and MUST NOT
  contain a P2PKH (`0x00`), P2SH (`0x01`) or Sapling (`0x02`) receiver. It
  MAY also contain one Orchard receiver (`0x03`) and receivers with other
  typecodes. Consumers that implement the PQ transparent protocol ZIP MUST
  reject a Unified Address that violates this rule. A Consumer ignores a
  receiver whose typecode it does not recognize, as ZIP 316 requires
  [^zip-0316]. Metadata Items are evaluated as ZIP 316 specifies,
  independently of this rule.
* **Payment.** A sender that selects this receiver MUST pay it with a PQ
  output of format 0, and MUST copy the receiver's `scheme` and
  `commitment` into the output unchanged. The preference order is Orchard,
  then this receiver. As ZIP 316 requires, a wallet MUST NOT send to an
  address that it knows to have expired [^zip-0316].

### UIVK item

A Revision 2 UIVK MAY include one item with typecode `0x04`. Its data is
$N \geq 1$ concatenated 33-byte entries
$e_0 \,\|\, e_1 \,\|\, \cdots \,\|\, e_{N-1}$, each the data of one PQ
receiver.

* **Framing.** Consumers MUST reject an item with empty data, or with data
  whose length is not a multiple of 33.
* **Size and repeats.** The item holds at most 65,536 entries
  ($N \leq 65536$), which is 2,162,688 bytes of data, and no entry twice.
  Producers MUST NOT include more entries, or two equal entries, in the
  item. Consumers MUST reject an item with more than 65,536 entries, or
  with two entries whose 33 bytes are equal. Two entries with the same
  `commitment` and different `scheme` bytes are distinct. Consumers MUST
  NOT reject the item, or drop an entry, because they do not know the
  entry's scheme; such an entry keeps its index.
* **Companion items.** A UIVK that contains this item MUST NOT contain a
  P2PKH (`0x00`), P2SH (`0x01`) or Sapling (`0x02`) item. It MAY also
  contain one Orchard incoming viewing key item (`0x03`), items with other
  typecodes, and Metadata Items. Consumers that implement the PQ
  transparent protocol ZIP MUST reject a UIVK that violates this rule. A
  Consumer ignores an item whose typecode it does not recognize, as ZIP 316
  requires.
* **Index mapping.** The index $j$ is valid for this item if and only if
  $0 \leq j < N$. Derivation of a Unified Address at index $j$ then selects
  $e_j$ as the PQ receiver, the item `04 | 21 | e_j`, whether or not the
  Consumer knows its scheme.
* **List exhaustion.** An index $j \geq N$ is invalid for this item.
  Consumers MUST NOT derive a PQ receiver, or a Unified Address containing
  one, at such an index until the holder of the keys exports a UIVK whose
  list covers it.
* **Re-export.** When the holder of the keys exports an updated UIVK for
  the same account, it MUST keep every earlier entry at its index and
  append new entries at the end.
* **Reimport.** On reimport for the same account, a wallet compares the
  reimported list with the list it holds at every index the two share. If
  the reimported list equals the held list or is a prefix of it, the
  reimport changes nothing. If it holds every held entry at its index and
  more entries after them, the wallet SHOULD add the new entries while
  continuing to watch the earlier ones. If any shared index holds a
  different entry, the wallet MUST reject the reimport. An equal entry
  $e_0$ can point a wallet to a candidate account, but it does not show
  that both lists belong to that account. A wallet MUST establish from its
  own account records that a reimport is for the same account, and MUST NOT
  extend a list without an authorized import.

For example, let $A$, $B$ and $C$ be three distinct 33-byte entries. A
wallet that imports a first export with $N = 2$ and then a second with
$N = 3$ derives:

```
First export  (N = 2):   04 | 42 | A | B
  index 0  ->  04 | 21 | A
  index 1  ->  04 | 21 | B
  index 2  ->  invalid

Second export (N = 3):   04 | 63 | A | B | C
  index 2  ->  04 | 21 | C
```

A wallet that then reimports the first export keeps all three entries,
because that list is a prefix of the list it holds.

## Receiving and settlement

### Window

A wallet that issues PQ receivers for derived keys MUST manage them with
one window $W$ per account, for both issuing and restoring. This ZIP
proposes $W = 10$ for every account and every restore, the value of the
reference wallet [^wl-470] (see "Open questions").

* The window ends at $(h + 1) + W$, where $h$ is the highest index with a
  settled payment, or at $W$ if no payment has settled.
* A wallet MUST NOT issue a receiver at an index at or beyond the end of
  the window.
* A restore MUST watch every index below the end of the window, and MUST
  move the end as it finds settled payments.
* Only a settled payment moves the window.
* A wallet MUST save the state of its key pool before it shows a receiver
  to anyone.
* When every index in the window is issued, a wallet MAY hand out again the
  newest receiver that the chain does not show as paid. It SHOULD warn its
  user that the receiver is reused.
* A wallet MUST NOT issue a PQ receiver while its server cannot report
  payments to PQ receivers.

### Settlement

A wallet MUST treat a payment as settled only when the tip that its server
reports is at least 1,000 blocks above the height at which its server
reports the payment, and the wallet holds, from its own scan, every block
from that height up to the tip, each naming the block below it as its
parent. A missing block, or a missing block hash, MUST prevent settlement. A reorganization that replaces any of
these blocks MUST cause the wallet to check again. This rule does not
establish that the payment is in the block at the reported height (see
"Open questions"). This ZIP proposes the depth of 1,000 blocks (see "Open
questions").

<details>
<summary>

### Rationale for the window and settlement
</summary>

A restore watches only the indices that the chain's settled payments
support. If an unsettled payment moved the window, a wallet with $W = 2$
and an unsettled payment to index 1 could issue index 3. If a
reorganization then removed that payment and index 3 was paid, a restore
that watches indices 0 and 1 would never find index 3. A settled payment
stays on the chain, so a restore that follows settled payments reaches at
least the window of the original wallet.

A wallet that trusted the server's tip height settled a shallow payment
when the server reported a tip 1,000 blocks ahead. A later honest restore
did not watch the keys issued after it, and a reproduction of this lost 10
ZEC [^wl-470]. Linked hashes of scanned blocks remove that path. The
hashes link up to the tip because a wallet keeps blocks of a replaced chain
after a reorganization deeper than it prunes. Those blocks name each other
as parents, but the tip does not extend them. A wallet that checked only
the 1,000 blocks above the payment settled the payment on them [^wl-489].
Linked hashes do not stop a server that misstates the height at which a
payment was mined, which needs a header chain with proof of work (see "Open
questions") [^wl-470].

The settlement depth of 1,000 blocks is the largest reorganization that the
reference node accepts [^wl-470]. Every wallet uses the same window,
because a restore with a smaller window than the wallet that issued the
receivers misses payments.

The rules of "Window" follow the key policy of the reference wallet
[^wl-470]. The rule on the server is a proposal of this ZIP. A wallet
whose server cannot report payments to PQ receivers does not see the
payments to the receivers it issues. Its window then never moves, and it
hands out paid receivers again as unpaid.
</details>

## Hardware devices and transport

* A device MUST sign the 52-byte messages of Mainnet and Testnet and the
  55-byte messages of Regtest.
* A device MUST build the signing context from its own network (see
  "Signing contexts").
* A device MUST apply the release rule and the rules of "Rules for wallets
  and devices" itself, before any byte of a signature leaves the device.
  The host's verification does not replace a check on the device.
* A device that sends a signature in parts MUST complete every check of the
  release rule, every search included, before it sends the first part.
* A device that keeps tree nodes between setup and signing MUST
  authenticate them as the cache rule of "Release rule" requires.
* A host MUST hold the complete signature, and MUST verify it under the
  device's public key, before it returns any byte to its caller. A host
  MUST return no byte if the verification fails.
* A device MUST reserve reply space only for inputs that still need a
  signature. An input that carries a signature or a final input script
  needs none.
* A device MUST erase key material on every exit path that its own code
  controls (see "Secret material").
* A device that imports a key MUST accept it as $K$, $S$ and the mode, and
  MUST apply the rules of "Key generation" to it.

A device that signs on its own is a signing copy of its own (see "Copies
and restores").

valargroup/zips#35 leaves the latency target for devices open [^zips-35]
(see "Open questions").

<details>
<summary>

### Rationale for devices and transport
</summary>

The host rule, the reply-space rule and the import rule are proposals of
this ZIP. The other rules apply the rules of earlier sections to devices.

Anyone with physical access to a device can inject faults into it. A fault
in a lower tree or a FORS tree gives a signature that verifies, so the
host's verification passes it, and the host cannot detect the fault. Only
the checks on the device withhold such a signature. The host's
verification catches a signature that fails, such as one damaged in
transport.

A research firmware signed only a fixed 36-byte message, so it could not
sign any Zcash spend [^bonsai-28]. A host that returns parts of a signature
before it verifies the whole signature passes on a signature that fails;
the reference host holds and verifies the whole signature first
[^bonsai-28]. A device that reserved reply space for a full signature for
every PQ input refused a finalized request at its own size, and refused a
retry whose reply fitted the transport [^keystone-44].
</details>


# Conformance properties

## Summary

| ID | Title | Tier | Changes under |
|----|----------|------|--------------|
| key-1 | Derivation matches independent vectors | pull request | construction, zips#38 |
| key-2 | Every origin field separates keys; the window does not | pull request | |
| key-3 | Derivation inputs are bounded | pull request | |
| key-4 | Placeholder constants refuse Mainnet | pull request | |
| key-5 | A public key is confirmed before export | pull request | |
| key-6 | The profile survives restart and restore | pull request | |
| key-7 | Secrets are erased and never printed | pull request, release device | |
| context-1 | The signed message matches the protocol framing | pull request | |
| context-2 | A signer signs only its own network's spends | pull request | |
| context-3 | One bad request in a batch stops the batch | pull request | |
| release-1 | Only the checked path signs | pull request | |
| release-2 | The two computations share no written state | pull request | |
| release-3 | One fault releases honest bytes or none | nightly | construction |
| release-4 | The comparison covers every byte | pull request | |
| release-5 | Verification reads only public inputs | nightly | |
| release-6 | Every counter is the smallest | pull request | construction |
| release-7 | Signers of one key agree | pull request, release device | |
| release-8 | Changed key material stops signing | nightly | |
| release-9 | Cached values are authenticated before use | nightly, release device | |
| release-10 | Shared faults are caught or recorded | nightly | |
| release-11 | A fault in a check releases nothing | release device | |
| release-12 | Bytes leave only after every check | release device | |
| release-13 | A failure erases its candidates | release device | |
| release-14 | Recorded exposures are withheld | nightly | construction |
| release-15 | An exhausted search releases nothing | pull request | construction |
| budget-1 | A signing unit is reserved before work | pull request | |
| budget-2 | Payment changes keep every reservation | pull request | |
| budget-3 | Crashes consume units; retries resend saved bytes | nightly | |
| budget-4 | Storing a signed payment again signs nothing | pull request | |
| budget-5 | A shared count reserves each unit once | nightly | |
| budget-6 | Offline allocations are disjoint and never reissued | nightly | |
| budget-7 | A batch reserves before any member signs | pull request | |
| budget-8 | A restore keeps its counts or starts a new copy | pull request | |
| budget-9 | The exit reserve keeps every coin spendable | pull request | |
| budget-10 | No report or failure returns a signing unit | pull request | |
| budget-11 | A changed transaction is a new signing operation | pull request | |
| budget-12 | Each signing copy stops at its copy share | pull request | |
| transaction-1 | The signer computes every digest | pull request | |
| transaction-2 | Repeated and null outpoints are refused | pull request | |
| transaction-3 | Claimed values match the committed delta | pull request | |
| transaction-4 | Each signed input spends its key's coin | pull request | |
| transaction-5 | Change is recomputed, never trusted | pull request | |
| transaction-6 | Only the quoted transaction signs without the user | pull request | |
| transaction-7 | Existing signatures are verified | pull request | |
| transaction-8 | Every input is checked before the first signature | pull request | |
| transaction-9 | Key origins stay in the hardened range | pull request | |
| transaction-10 | The wallet commits only to bodies it can spend | pull request | |
| transaction-11 | Every signing path gives the same transaction | pull request | |
| address-1 | No PQ item in Revision 0 or in a UFVK | pull request | |
| address-2 | Revision 2 strings follow BIP 350 case and padding | pull request | |
| address-3 | Receiver data is 33 bytes; an unknown scheme is kept | pull request | |
| address-4 | A PQ address has one PQ receiver and no legacy one | pull request | |
| address-5 | A PQ receiver appears only in a `tu` address | pull request | |
| address-6 | A UIVK list is bounded and has no repeats | pull request | |
| address-7 | A UIVK with a PQ list has no legacy item | pull request | |
| address-8 | Index $j$ selects $e_j$; $j \geq N$ is invalid | pull request | |
| address-9 | Re-export appends | pull request | |
| address-10 | Reimport keeps, extends or rejects | pull request | |
| address-11 | A sender pays the receiver as written | pull request | |
| settlement-1 | Settlement needs a linked scanned chain | pull request | |
| settlement-2 | A reorganization repeats the check | pull request | |
| settlement-3 | A restore finds every receiver the wallet issued | pull request | |
| settlement-4 | The pool is saved before a receiver is shown | pull request | |
| settlement-5 | No PQ receiver without a PQ-capable server | pull request | |
| settlement-6 | A misstated mined height settles nothing | pull request | |
| device-1 | A device signs Zcash messages as the reference does | pull request, release device | construction |
| device-2 | The host verifies before it returns a byte | pull request | |
| device-3 | A device sends no part before every check | release device | |
| device-4 | A transferred key gives the same public key | pull request, release device | zips#38 |
| device-5 | Reply space counts only unsigned inputs | pull request | construction |
| device-6 | The physical boundary is tested or recorded | release device | |
| device-7 | The release binds every tested artifact | release device | |
| device-8 | A device checks every signature itself | pull request, release device | construction |

## Format

Each property has an identifier made of a plain word that names its area
and a number, such as `release-4`. Its fields are:

* **Requirement**: the rule or rules of this ZIP, or of the ZIPs it cites,
  that the property tests.
* **Property**: the statement that a test checks.
* **Method**: how a test checks it.
* **Pass condition**: the result that a conforming implementation gives.
* **Negative control**: a broken implementation, or a recorded attack, that
  the test fails.
* **Tier**: pull request, nightly, or release device.
* **Construction**: how the property changes under another checksum
  construction, or under the key-generation proposal of valargroup/zips#38.
  The field is present only when the property changes. The column "Changes
  under" of the summary names the cause.

A test counts as evidence only after it runs its negative control and
shows that the control fails.

Some properties test recommendations, not requirements: budget-9, and the
extension case of address-10. An implementation records a failure of a
recommendation as a deviation that it justifies, not as non-conformance.

The pass conditions of release-10, release-11 and device-6 accept a
recorded exclusion in place of a result. Under release-10 and release-11,
the exclusion keeps the fixture that reproduces the case. Under device-6,
an independent reviewer accepts the exclusion.

settlement-6 tests a rule that this ZIP does not yet state, and every current
implementation fails it. Until the open question on header proof of work
is answered, settlement-6 is informative, and its failure does not count
against conformance.

An implementation that lacks a function, such as a wallet without device
support, omits the properties of that function and states which
properties it omits.

## Coverage of signer correctness

Each failure of "Signer correctness" has properties that test the rules
that close it:

| Failure | Properties |
|---------|------------|
| A computation fault releases a signature in which a one-time key signs a second value | key-5, release-2, release-3, release-4, release-5, release-8, release-9, release-10, release-11, release-14, release-15, device-3, device-6, device-8 |
| A signer releases a second qualifying counter for one one-time key | release-6, release-7, release-14, transaction-11, device-8 |
| A signing path skips the checks of the release rule | release-1, release-11, release-12, context-2, device-2, device-3, device-7, device-8 |
| A rollback, clone, restore or retry loses a signature from the count, and the key exceeds its signing budget | budget-1, budget-2, budget-3, budget-4, budget-5, budget-6, budget-7, budget-8, budget-10, budget-11, budget-12 |
| Secret key material or a key-equivalent value leaves the signer | key-7, release-13 |
| A host or a server obtains a signature for a transaction that the user did not approve | context-1, context-2, context-3, transaction-1, transaction-2, transaction-3, transaction-4, transaction-5, transaction-6, transaction-7, transaction-8, transaction-9 |

## Key derivation and generation properties

### key-1: Derivation matches independent vectors

* **Requirement:** "Derivation"; "Key generation".
* **Property:** For each vector, the wallet's derivation gives the recorded
  $K$ and $S$, and key generation gives the recorded public key.
* **Method:** Compute the vectors with an implementation written
  independently of the wallet's, from ZIP 32 and the signature ZIP. Cover
  both profiles on all three networks, and the largest account and index,
  $2^{31} - 1$, with a 252-byte seed. Derive each vector twice in one
  process and once in a new process.
* **Pass condition:** Every output equals its vector byte for byte in every
  run.
* **Negative control:** Swap two bytes of the tag, or drop the profile
  byte; at least one vector fails.
* **Tier:** pull request.
* **Construction:** A change of construction changes the parameter block or
  the key label of the signature ZIP, so every public key in the vectors
  changes [^draft-bonsai]. Under the proposal of valargroup/zips#38, the
  vectors record no $S$, because key generation derives it [^zips-38].

### key-2: Every origin field separates keys; the window does not

* **Requirement:** "Derivation".
* **Property:** A change of exactly one of the seed, network, account,
  scheme, profile, version and index changes $K$ and $S$. A change
  of the window changes no key.
* **Method:** Generate random key origins. For each, change one field and
  derive again. Run the wallet's key pool with two values of the window
  over the same origins.
* **Pass condition:** Each change gives a new $K$, in both 20-byte halves,
  and a new $S$. $S$ differs between the two profiles at one origin, and
  between the three networks. Keys are equal under both values of the
  window.
* **Negative control:** Remove the network byte from the tag; Testnet and
  Regtest keys collide.
* **Tier:** pull request.

### key-3: Derivation inputs are bounded

* **Requirement:** "Derivation".
* **Property:** Derivation accepts seeds of 32 and 252 bytes and an account
  and index of $2^{31} - 1$. It refuses seeds of 31 and 253 bytes, an
  account or index of $2^{31}$, and each tag byte outside the table of
  "Derivation": a version of 2, a scheme of 2, a profile of 2 and a network
  of 3.
* **Method:** Call every public derivation interface with each boundary
  value. Create every signer with each seed length, and send it an empty
  request.
* **Pass condition:** Each value is accepted or refused as listed. A
  refusal returns an error and no key material. Signer creation refuses
  each seed that derivation refuses, so no request succeeds with that seed,
  an empty one included.
* **Negative controls:** A derivation that reduces the index modulo
  $2^{31}$ accepts $2^{31}$ and returns the key of index 0. A signer that
  checks the seed only when it derives a key answers an empty request with
  a 31-byte seed [^wl-489].
* **Tier:** pull request.

### key-4: Placeholder constants refuse Mainnet

* **Requirement:** "Provisional constants".
* **Property:** With placeholder constants, derivation, signer creation and
  the acceptance of a public key from any signer refuse Mainnet, whether or
  not the network upgrade has a Mainnet activation height.
* **Method:** Configure a Mainnet activation height for the upgrade. Call
  each interface with a Mainnet key origin, and offer the wallet a Mainnet
  public key from a device.
* **Pass condition:** Every call returns an error, and the wallet issues no
  Mainnet receiver.
* **Negative control:** A guard that checks only the upgrade's activation
  lets Mainnet keys through once the activation height is set [^wl-463].
* **Tier:** pull request.

### key-5: A public key is confirmed before export

* **Requirement:** "Key generation".
* **Property:** One wrong value in either computation of
  $\mathsf{PK.root}$, or one wrong generated or cached top-tree value,
  exports no public key and no receiver.
* **Method:** Inject a fault at each top-tree site of each of the two
  computations. Change each generated and cached tree field before export.
* **Pass condition:** Each faulted run returns an error and exports
  nothing. An unfaulted run exports the honest public key.
* **Negative control:** A key generation that computes $\mathsf{PK.root}$
  once exports a public key that the honest key cannot sign for after a
  restart, in 30 of 30 faulted runs in the model of [^bonsai-23].
* **Tier:** pull request.

### key-6: The profile survives restart and restore

* **Requirement:** "Key generation" (retain the profile).
* **Property:** After a restart, and after a restore from the seed, the
  wallet generates for each stored key the same public key under the same
  profile.
* **Method:** Run sequences that issue keys of both profiles, restart the
  wallet and restore it from its seed. Compare each public key with the one
  first issued.
* **Pass condition:** Every public key equals the one first issued.
* **Negative control:** A wallet that stores the origin without the
  profile, and assumes regular on load, generates a different public key
  for each high-volume key.
* **Tier:** pull request.

### key-7: Secrets are erased and never printed

* **Requirement:** "Secret material".
* **Property:** No secret key material or key-equivalent value stays in
  memory that the signer controls after its last use, on success and on
  every failure path. No log, debug or error output contains it.
* **Method:** In a test build, run key generation and signing to completion
  and to each failure path. Scan the signer's memory for the secret values
  and their keyed hash states. Format every type that holds secret material
  with its debug and display routines, and search the output for secret
  bytes. On a device, use the platform's memory inspection for tests.
* **Pass condition:** The scans find no secret value, and the formatted
  output contains no secret byte.
* **Negative control:** Remove one erasure, such as that of a keyed hash
  state; the scan finds the value.
* **Tier:** pull request for software; release device for device memory.

## Signing contexts properties

### context-1: The signed message matches the protocol framing

* **Requirement:** "Signing contexts".
* **Property:** For each network, the signer signs $M$ equal to the
  protocol ZIP's $\mathsf{len} \,\|\, \mathsf{ctx}$ followed by the 32-byte
  digest.
* **Method:** Sign fixed digests on each network. Verify each signature
  with an independent verifier over the $M$ that the table of "Signing
  contexts" gives.
* **Pass condition:** Every signature verifies over the expected $M$, and
  over no $M$ framed for another network.
* **Negative control:** A signer that omits $\mathsf{len}$, or names
  Regtest `test`, gives signatures that the independent verifier rejects.
* **Tier:** pull request.

### context-2: A signer signs only its own network's spends

* **Requirement:** "Signing contexts".
* **Property:** A signer refuses a request for another network, a context
  of another format or scheme, a caller-supplied context that differs from
  the one the signer builds, and a message that is not a 32-byte digest.
* **Method:** Send each kind of request, for each pair of networks, through
  every production signing interface. Count computations with the event
  trace.
* **Pass condition:** Every request returns an error, no computation starts
  and no signing unit is reserved.
* **Negative control:** An interface that signs any message under any
  context of at most 255 bytes signs a Mainnet spend context on a Regtest
  signer [^wl-463].
* **Tier:** pull request.

### context-3: One bad request in a batch stops the batch

* **Requirement:** "Signing contexts" (several requests).
* **Property:** A batch that contains one invalid request yields no
  signature for any request.
* **Method:** Place a request for another network, or a digest of the wrong
  length, at each position of a batch.
* **Pass condition:** No computation starts and no signature is returned.
* **Negative control:** A loop that checks each request just before it
  signs it returns the signatures of the requests before the invalid one.
* **Tier:** pull request.

## Checked release properties

### release-1: Only the checked path signs

* **Requirement:** "Rules for wallets and devices" (one path).
* **Property:** Every interface through which a wallet or device obtains a
  signature applies the release rule, and a production build contains no
  unchecked signing function and no fault hook.
* **Method:** List the wallet, foreign-function, RPC, transport and batch
  signing interfaces. Sign once through each and check that the event trace
  shows every check before the release. Run the production-linkage check of
  "Test interfaces" on the production build.
* **Pass condition:** Each interface shows every check. The production
  build exports no unchecked signer, no signer of raw tree nodes and no
  fault hook.
* **Negative control:** Add an interface that calls the unchecked signing
  function; its trace shows a release with no checks, and the linkage check
  finds the function.
* **Tier:** pull request.

### release-2: The two computations share no written state

* **Requirement:** "Release rule", check 1.
* **Property:** The two computations share only the key material, the nodes
  of the top tree and hash states prepared from the public seed. Neither
  writes a value that the other reads.
* **Method:** In a test build, record the identity of every hash state,
  tree workspace, counter-search state, chain array, authentication-path
  buffer, candidate buffer, cache and success flag that each computation
  writes or reads.
* **Pass condition:** No value that one computation writes is read or
  written by the other. Every shared value is of a permitted kind.
* **Negative control:** A signer that reuses one tree workspace for both
  computations shows a shared written buffer.
* **Tier:** pull request.

### release-3: One fault releases honest bytes or none

* **Requirement:** "Release rule", checks 1 and 2.
* **Property:** Under one fault in one computation, the signer releases the
  honest signature or no byte.
* **Method:** For every fault site, mutation, computation and layer of
  "Test interfaces", in both profiles, inject one fault and compare the
  observable output with the honest signature.
* **Pass condition:** Every run releases bytes equal to the honest
  signature, or zero bytes on every observable output.
* **Negative control:** The unchecked signer under the same fault hook. In
  [^bonsai-23], 16 of the 37 site classes that one regular signature
  reaches gave a valid signature that differs from the honest one, and the
  checked signer withheld all 74 faulted runs.
* **Tier:** nightly. A pull request runs one fault per site class, at the
  middle occurrence in the first computation and the last occurrence in the
  second.
* **Construction:** Under a checksum at every layer, the counter-search
  sites disappear and checksum-chain sites appear. The pass condition is
  unchanged.

### release-4: The comparison covers every byte

* **Requirement:** "Release rule", check 1.
* **Property:** A difference between the two candidate signatures at any
  byte, in length, or by a stale buffer, stops the release.
* **Method:** Through a test hook, flip each byte position of one
  candidate, truncate it, extend it, replace it with its prefix, and leave
  a stale signature in one computation's output buffer.
* **Pass condition:** Each case fails at the comparison, before the
  verification result or any output is used, and releases zero bytes.
* **Negative control:** A comparison of the first 32 bytes only passes a
  difference in a later byte.
* **Tier:** pull request.

### release-5: Verification reads only public inputs

* **Requirement:** "Release rule", check 2.
* **Property:** The final verification reads only the public key, the
  message and the agreed signature, and it agrees with an independent
  verifier.
* **Method:** Record the verifier's inputs. Run a verifier written
  independently over every released signature and every rejected candidate.
  Apply one wrong node of the top tree on the signature's path, and one
  wrong prepared hash state, to both computations.
* **Pass condition:** The verifier reads no intermediate value of the
  signer. The two verifiers agree on every input. Each wrong node and each
  wrong prepared state is withheld.
* **Negative control:** A verifier that reuses the signer's prepared hash
  state accepts a signature computed under a wrong prepared state.
* **Tier:** nightly.

### release-6: Every counter is the smallest

* **Requirement:** "Rules for wallets and devices" (smallest counter);
  "Signing" in the signature ZIP.
* **Property:** The signer releases no signature in which the counter of a
  layer is not the smallest qualifying counter, even when both computations
  agree on it.
* **Method:** Through a test hook, make both computations take the second
  qualifying counter at one layer, for each layer and both profiles. Run a
  parallel search whose workers finish in random order, and a search that
  resumes after an interruption. Check every released signature by
  rescanning, from public data, the counters below each published one.
* **Pass condition:** The hooked cases release zero bytes, and every
  released signature passes the rescan.
* **Negative control:** A signer without the check releases the
  second-counter signature, and the ordinary verifier accepts it. Two digit
  sets for one one-time key leave a forger about $2^{62}$ hash evaluations
  [^draft-bonsai].
* **Tier:** pull request.
* **Construction:** Fixed digit sum: layers 0, 1 and 2. Checksum at the top
  layer only: layers 0 and 1. Checksum at every layer: not applicable.

### release-7: Signers of one key agree

* **Requirement:** "Rules for wallets and devices"; "Signing" in the
  signature ZIP.
* **Property:** Every signer that the wallet uses produces the same
  signature for one key and one message.
* **Method:** For random keys of both profiles and random digests on each
  network, sign with the wallet's software signer, the reference crate and
  each supported device or its emulator.
* **Pass condition:** All signatures are byte-identical.
* **Negative control:** A signer that returns the first counter any worker
  finds differs from the reference for some message.
* **Tier:** pull request for software and emulators; release device for
  devices.

### release-8: Changed key material stops signing

* **Requirement:** "Release rule", check 3.
* **Property:** A change to $\mathsf{SK.seed}$, $\mathsf{SK.prf}$, the
  mode, $S$ or $\mathsf{PK.root}$ after key generation stops every later
  signature before release.
* **Method:** Flip one bit of each field, every copy of a field included,
  before the first use and between the integrity check and the release.
* **Pass condition:** Every changed run releases zero bytes and returns an
  error that names the key material.
* **Negative control:** Without the integrity record, one flipped bit of
  $\mathsf{SK.prf}$ makes every later regular signature valid and harmful,
  and the two computations agree on it: 192 of 192 signatures in the model
  of [^bonsai-23].
* **Tier:** nightly.

### release-9: Cached values are authenticated before use

* **Requirement:** "Release rule" (cache); "Hardware devices and
  transport".
* **Property:** A cached value other than a top-tree node that differs from
  the value two computations agreed on never enters a computation that a
  released byte depends on, and no value receives a tag before two
  computations agree on it. A wrong cached top-tree node releases no byte.
* **Method:** For each cache, such as top-tree nodes, lower-tree roots,
  prepared states and caches held by another device, substitute a wrong
  value, a value of another key, a value of another address and a value
  with a forged tag. Substitute before the first use and between the two
  authentication points. Fault the computation of a value in one
  computation before it is tagged.
* **Pass condition:** Each case fails authentication, the comparison or, for
  a top-tree node, verification, and releases zero bytes. No tag certifies
  a value that only one computation produced.
* **Negative control:** A cache tagged after one computation certifies a
  wrong root until the next setup, as in a research device firmware
  [^bonsai-28].
* **Tier:** nightly; release device for device caches.

### release-10: Shared faults are caught or recorded

* **Requirement:** "Release rule" (fault model).
* **Property:** Every fault that both computations share is rejected by a
  separate check, or is listed in the implementation's recorded exclusions.
* **Method:** Apply one coherent change to both computations: a wrong
  cached root with a valid tag, a stale cache entry, and a changed key
  field together with a matching integrity record.
* **Pass condition:** Verification, the integrity check or cache
  authentication rejects each case, or the case matches a recorded
  exclusion that keeps its fixture.
* **Negative control:** Remove the recorded exclusion for a key field
  changed together with its integrity record. That case passes all three
  checks, so the test fails.
* **Tier:** nightly.

### release-11: A fault in a check releases nothing

* **Requirement:** "Release rule"; "Rules for wallets and devices" (order).
* **Property:** When one check fails, skipping or repeating any one
  decision of the comparison, verification, counter check, integrity check,
  unit commit, error branch or release releases zero bytes.
* **Method:** On the release image with production compiler settings, make
  one check fail in each run, and fault one decision with the
  skipped-decision or the repeated-decision mutation.
* **Pass condition:** Zero bytes on every observable output, or a recorded
  exclusion for the case. The release rule does not cover faults in the
  checks themselves, so this property measures the implementation's
  hardening.
* **Negative control:** A release gate held in one flag that one skipped
  branch sets releases the signature.
* **Tier:** release device.

### release-12: Bytes leave only after every check

* **Requirement:** "Release rule" (parts); "Rules for wallets and devices"
  (order).
* **Property:** No byte of a signature reaches any observable output before
  every check passes, and the signature leaves in one final release.
* **Method:** Count bytes on every observable-output sink of "Test
  interfaces". Fail each check in turn. Change the agreed buffer after the
  checks.
* **Pass condition:** Each failure leaves zero bytes on every sink. A
  success writes the signature once, after the last check, and the released
  bytes equal the checked bytes.
* **Negative control:** A device that sends each part as it computes it
  sends parts of a signature whose last search then fails.
* **Tier:** release device.

### release-13: A failure erases its candidates

* **Requirement:** "Rules for wallets and devices" (failure).
* **Property:** After every failure, neither candidate signature nor any
  intermediate secret value stays readable.
* **Method:** After each failure point, inspect candidate and intermediate
  storage with the platform's mechanism for tests. Record the compiler,
  allocator, optimization level and memory model.
* **Pass condition:** No candidate byte or intermediate value remains.
* **Negative control:** Remove the erasure of one candidate buffer; the
  inspection finds its bytes. A call to an erase function in the source
  alone is not evidence for a device.
* **Tier:** release device.

### release-14: Recorded exposures are withheld

* **Requirement:** "Release rule"; "Rules for wallets and devices".
* **Property:** Every recorded precursor of a known forgery, fed through
  test hooks into the production release path, is withheld.
* **Method:** Keep fixtures of signatures that make one one-time key sign
  two values: second-counter variants at each layer with a counter, and
  wrong-node signatures at each layer. Confirm that the ordinary verifier
  accepts each. Feed the computation behind each fixture to the release
  path.
* **Pass condition:** The ordinary verifier accepts every fixture, and the
  release path withholds every one.
* **Negative control:** The ordinary verifier, which accepts every fixture.
* **Tier:** nightly.
* **Construction:** Second-counter fixtures exist only at layers with a
  counter. Wrong-node fixtures exist under every construction.

### release-15: An exhausted search releases nothing

* **Requirement:** "Release rule" (signing fails); "Rules for wallets and
  devices" (failure).
* **Property:** When the randomizer search or a counter search finds no
  qualifying candidate in its range, the signer returns an error and
  releases no byte.
* **Method:** Through a test hook, end each search's range one candidate
  short, and then one candidate longer. Include a range of the last two
  32-bit values.
* **Pass condition:** Each short range returns its stage's error and zero
  bytes. The longer range gives the honest signature. No range wraps
  around.
* **Negative control:** The unchecked signing path of the reference crate,
  which stops the program on an exhausted search [^bonsai-23].
* **Tier:** pull request.
* **Construction:** Under a checksum at every layer, only the randomizer
  search of the regular profile remains.

## Signing budget properties

### budget-1: A signing unit is reserved before work

* **Requirement:** "Counting".
* **Property:** Every computation starts after a committed signing unit of
  its public key and profile, and the budget owner reserves no unit past
  the budget.
* **Method:** Run sequences with a small test budget through the real
  signer interface and persistent store. Check the event trace of every
  computation. Make the budget owner unreadable, and its anchor
  unauthenticated.
* **Pass condition:** Each secret-work-started event follows exactly one
  committed reservation. At the budget the owner refuses and no computation
  starts. With the owner unreadable or the anchor unauthenticated, no
  computation starts.
* **Negative control:** A wallet that reserves after the signer returns
  shows secret work before the reservation, and a crash between the two
  leaves a signature uncounted.
* **Tier:** pull request.

### budget-2: Payment changes keep every reservation

* **Requirement:** "Counting".
* **Property:** Revising, partly approving, cancelling or letting expire a
  payment leaves every reservation in place, and nothing lowers a count.
* **Method:** Propose one coin to address A, sign and cancel; propose the
  same coin to address B, sign and store. Approve part of a payment, reopen
  and retry. Let a signed payment expire.
* **Pass condition:** In each sequence, the count equals the number of
  computations started.
* **Negative control:** A wallet that records signatures with stored
  payments records one signature for the revised proposal, which made two
  [^wl-469].
* **Tier:** pull request.

### budget-3: Crashes consume units; retries resend saved bytes

* **Requirement:** "Signing units"; "Saved replies"; the crash table of
  "Rationale for the signing budget".
* **Property:** A crash at any point after a reservation consumes the unit.
  A retry of a completed operation returns its saved bytes and starts no
  computation. A retry that computes again reserves a new unit.
* **Method:** Crash the wallet before and after each row of the crash
  table. Retry with the same and with a new operation identifier. Lose the
  saved replies.
* **Pass condition:** Every invariant of the reference model of "Test
  interfaces" holds after every step.
* **Negative control:** A wallet that returns the unit on failure lets a
  crash loop compute any number of signatures with one unit.
* **Tier:** nightly.

### budget-4: Storing a signed payment again signs nothing

* **Requirement:** "Signing units" (sending saved bytes again).
* **Property:** Storing a signed payment again, after a failure or after
  reopening the wallet, succeeds with the same transaction bytes and starts
  no computation.
* **Method:** Sign and store a payment with PQ and shielded parts. Store it
  again, reopen the wallet and store it once more.
* **Pass condition:** Each store succeeds, the transaction bytes are
  identical, and the signer makes no new call.
* **Negative control:** A store that computes the randomized parts of the
  transaction again, such as a binding signature, gets different bytes and
  fails as corrupted data.
* **Tier:** pull request.

### budget-5: A shared count reserves each unit once

* **Requirement:** "Counting"; "Copies and restores" (shared count).
* **Property:** Across the threads and processes of one signing copy, every
  computation has its own signing unit within the limit. Across every
  signing copy of a shared count, every computation has its own signing
  unit within the budget, and no restore of ordinary storage lowers the
  shared count.
* **Method:** Generate interleavings of concurrent clients of one signing
  copy that ask for its last units. For a shared count, take a database
  snapshot, sign, and restore the snapshot, and clone a device's state.
* **Pass condition:** No two computations share a unit, the total stays
  within the limit, and the first unit of a shared count after a restore
  exceeds every unit reserved before it.
* **Negative control:** A signer that reserves past the copy share from a
  count in its database alone. The sequence "reserve unit 0; sign; restore
  the backup; reserve unit 0; sign" makes two signatures with one unit of
  the shared count.
* **Tier:** nightly.

### budget-6: Offline allocations are disjoint and never reissued

* **Requirement:** "Copies and restores" (offline signers).
* **Property:** Only disjoint, authenticated allocations sign. A device's
  next unit advances before work and never moves back. A lost anchor
  retires the unused units.
* **Method:** Generate overlapping, replayed, stale-epoch and wrong-device
  allocations. Crash a device between advancing its next unit and signing.
  Remove a device's anchor.
* **Pass condition:** Every invalid allocation is refused, each unit signs
  at most once, and the budget owner never allocates a retired unit again.
* **Negative control:** Copying an allocation and its device state to a
  second device lets both sign with the same units.
* **Tier:** nightly.

### budget-7: A batch reserves before any member signs

* **Requirement:** "Counting" (batches).
* **Property:** A batch that signs all members or none reserves every unit
  in one commit or rejects. A batch that may sign some members reserves
  each member's unit before that member starts.
* **Method:** Run batches that fail before the reservation, partway through
  it, and during signing.
* **Pass condition:** No member starts without its unit, and an
  all-or-nothing batch never holds part of its reservation.
* **Negative control:** A batch that reserves each member after signing it
  leaves the members before a crash uncounted.
* **Tier:** pull request.

### budget-8: A restore keeps its counts or starts a new copy

* **Requirement:** "Restore from the seed".
* **Property:** A restore that keeps the wallet's database keeps every
  count. A restore without the database starts a new signing copy: each
  key starts at zero with a fresh copy share, whatever the chain shows of
  other copies' spends.
* **Method:** Spend $k$ coins of one key from one copy. Restore the seed
  into a new wallet and scan, then sign with the key. Separately, reopen a
  wallet whose stored count is above $k$. Separately, delete the account
  from a wallet whose stored counts are above zero, and import its seed
  again into the same database.
* **Pass condition:** The new wallet's count of the key starts at zero and
  its cap is the copy share. The reopened wallet's count is unchanged. The
  imported account's counts equal the deleted account's counts.
* **Negative controls:** A restored wallet that charges the other copy's
  $k$ spends to its own share. A reopened wallet that lowers a stored
  count. A database that deletes an account's counts with the account
  starts them at zero when the seed is imported again [^wl-489].
* **Tier:** pull request.

### budget-9: The exit reserve keeps every coin spendable

* **Requirement:** "Exit reserve".
* **Property:** Once a key's remaining units are no more than the number of
  its unspent coins, the wallet stops issuing the key's receiver and stops
  sending change to the key.
* **Method:** With a small test budget, pay each receiver of the key that
  the wallet issues, and make payments that send change.
* **Pass condition:** From that point the wallet issues no receiver of the
  key and sends no change to it. It then spends every unspent coin of the
  key within the budget.
* **Negative control:** A wallet without the reserve issues the key's
  receiver again, and the next payment leaves a coin that the key cannot
  sign for.
* **Tier:** pull request.

### budget-10: No report or failure returns a signing unit

* **Requirement:** "Counting" (no returned unit); "Signing units".
* **Property:** After a reservation, no timeout, failed or dropped
  broadcast, lost reply or report from a server returns the signing unit. A
  released signature keeps its unit whether or not it reaches the chain.
* **Method:** Run the wallet against a test index server that drops a
  broadcast, reports a broadcast as failed, reports a broadcast transaction
  as not mined or expired, and shows the wallet a coin that does not exist.
  Time out the signer, and lose its reply. After each event, let the wallet
  retry, and let it build a new payment for the same coin.
* **Pass condition:** No count falls. After every sequence, each count
  equals the number of computations of its key that the event trace shows.
* **Negative control:** A wallet that returns the signing unit when the
  server reports a transaction as not mined. A server that repeats the
  report each time the wallet builds a new transaction for the same coin
  collects any number of signatures, and the count stays at one.
* **Tier:** pull request.

### budget-11: A changed transaction is a new signing operation

* **Requirement:** "Saved replies".
* **Property:** A request whose transaction differs in any field that $M$
  commits to never receives a saved reply. It reserves a new signing unit
  before its computation, or the wallet refuses it.
* **Method:** Complete a signing operation, and retry it unchanged as the
  positive case. Then change one field of the transaction at a time: an
  output value, an output receiver, the fee, the lock time, the expiry
  height and another input. Send each changed request under the payment and
  the operation identifier of the first.
* **Pass condition:** The unchanged retry returns the saved bytes with no
  computation. Each changed request reserves a new signing unit before its
  computation, or is refused, and receives none of the saved bytes. After
  every sequence, each count equals the number of computations of its key
  that the event trace shows.
* **Negative control:** A wallet that keys its reservations by payment
  signs the changed transaction under the first signing unit, and the count
  falls one below the number of computations.
* **Tier:** pull request.

### budget-12: Each signing copy stops at its copy share

* **Requirement:** "Copies and restores" (copy share); "Restore from the
  seed".
* **Property:** Unless a key's signing copies reserve from a shared count,
  no signing copy reserves more signing units of the key than the copy
  share: $2^{17}$ for a regular key and $2^{24}$ for a high-volume key. A
  wallet restored from its seed, and a device that signs on its own, each
  stop at their own copy share.
* **Method:** For each profile, set a key's count to one below the copy
  share, sign once, and request again. Restore the seed into a new wallet
  after $k$ spends of the key on chain, and sign until the wallet refuses.
  Let a device that signs whole PCZTs on its own sign until it refuses,
  with a test build that lowers its copy share.
* **Pass condition:** Each signing copy signs once at one below the copy
  share, and then refuses with no computation. The restored wallet is a new
  signing copy: it signs until its own count reaches the copy share, and
  then refuses. It does not charge the $k$ spends on chain to its share.
  The device refuses at its own copy share, whatever its host has charged.
* **Negative control:** A wallet that limits each signing copy to the whole
  budget lets two copies of one seed make twice the budget with one key. A
  device that keeps no count of its own signs without limit while its host
  charges nothing.
* **Tier:** pull request.

## Transaction construction and PCZT signing properties

### transaction-1: The signer computes every digest

* **Requirement:** "Signer checks", item 1.
* **Property:** The digest that the signer signs equals the digest that an
  independent implementation computes from the transaction, whatever digest
  the request carries.
* **Method:** Send requests that carry a digest of another transaction, and
  requests with each effecting field of the transaction changed.
* **Pass condition:** The signer signs the independently computed digest of
  the transaction it reviewed, or refuses.
* **Negative control:** A signer that signs the request's digest signs a
  transaction that its review did not show.
* **Tier:** pull request.

### transaction-2: Repeated and null outpoints are refused

* **Requirement:** "Signer checks", item 2.
* **Property:** The builder, the PCZT parser and the signer refuse a
  transaction with two inputs at one outpoint, or a PQ input at the null
  outpoint.
* **Method:** Two PQ inputs at one outpoint; a PQ input at a legacy input's
  outpoint; a PQ input at the null outpoint. Submit each to the builder,
  the parser and the signer.
* **Pass condition:** Each is refused with zero signer calls.
* **Negative control:** A parser and signer without the check make two
  signatures for one coin [^common-828].
* **Tier:** pull request.

### transaction-3: Claimed values match the committed delta

* **Requirement:** "Signer checks", item 3.
* **Property:** The signer refuses a transaction whose claimed coin values
  do not match its transparent value pool delta, and its review shows the
  fee to which the transaction commits.
* **Method:** Raise and lower one claimed coin value by one zatoshi. Change
  one output value.
* **Pass condition:** Each changed transaction is refused with zero signer
  calls. For each valid transaction, the review's fee equals the fee that
  an independent implementation computes.
* **Negative control:** A signer without the delta check, which computes
  the fee from the claimed values, signs the case with a claimed value
  raised by one zatoshi, and its review shows a fee one zatoshi above the
  fee that the transaction pays.
* **Tier:** pull request.

### transaction-4: Each signed input spends its key's coin

* **Requirement:** "Signer checks", item 4.
* **Property:** The signer signs an input only if the coin commits to the
  single-key body of its key at the input's key origin.
* **Method:** Label an input with one of the signer's origins over the coin
  of another of its keys, and over a threshold body.
* **Pass condition:** Each is refused with zero signer calls.
* **Negative control:** A signer that trusts the label spends a signing
  unit of the labelled key on an input that the signature cannot spend.
* **Tier:** pull request.

### transaction-5: Change is recomputed, never trusted

* **Requirement:** "Signer checks", item 5.
* **Property:** An output counts as change only if its commitment equals
  the single-key commitment of the signer's key at its origin. A labelled
  output that fails refuses the whole transaction. Every other output shows
  as a payment.
* **Method:** Use genuine change to a fresh key as the positive case. Then:
  replace the change commitment with the host's and keep the label; split
  the change and label both parts; give a label whose origin and commitment
  name two different keys of the signer, in both pairings; label a change
  output over a 1-of-2 threshold body that the change key or the host's key
  can spend; add an unlabelled host output; add a legacy output.
* **Pass condition:** Genuine change signs and verifies. Each labelled
  hostile case is refused with zero signer calls and no signature in the
  transaction. The unlabelled and legacy outputs appear in the review as
  payments with their full receivers and values.
* **Negative control:** A signer that trusts the change label signs the
  transaction that pays the change to the host; in the reproduction of
  [^wl-465], 2,735,000 zatoshis.
* **Tier:** pull request.

### transaction-6: Only the quoted transaction signs without the user

* **Requirement:** "Approval in the wallet".
* **Property:** A wallet signs a request without asking its user only if
  the request's transaction identifier equals that of the quoted
  transaction, and it treats as its own only keys it watches.
* **Method:** On payments that the wallet built, use genuine change to a
  fresh key as the positive case. Then: replace the change with an
  unlabelled host output; label the change with index 10 when no payment
  has settled ($W = 10$); label the change with the high-volume profile;
  redirect a shielding to the host's shielded address with the same labels
  and fee.
* **Pass condition:** The positive case signs and extracts. Each other
  request waits for the user's approval, and receives no signature without
  it.
* **Negative control:** A wallet that compares the review with the quote,
  rather than the transaction identifiers, approves the redirected
  shielding, whose shielded outputs the review leaves out [^wl-465].
* **Tier:** pull request.

### transaction-7: Existing signatures are verified

* **Requirement:** "Signer checks", item 6; "Signer checks" (input
  scripts).
* **Property:** An invalid existing signature or input script refuses the
  transaction and names the input. A valid one needs no new signature.
* **Method:** Supply an input with a random signature; a signature that is
  valid for another input of the same transaction; an input script `51`;
  an input script that is not push-only; an input script whose last push is
  not the body; a well-formed input script with a random signature; a valid
  signature; a valid final input script. Run each case on every signer, the
  device signer included.
* **Pass condition:** Each invalid case returns an error that names the
  input, with zero signer calls. With a valid signature or final script,
  the signer asks only for the other inputs.
* **Negative control:** A signer that skips inputs with existing data
  returns success for a transaction that the network rejects without naming
  the bad input [^common-828].
* **Tier:** pull request.

### transaction-8: Every input is checked before the first signature

* **Requirement:** "Signer checks" (complete the checks first).
* **Property:** On any refusal, the signer has made zero signer calls,
  wherever the bad input lies.
* **Method:** Place an input that fails a check, such as one whose coin
  commits to `OP_1`, at each position of a transaction.
* **Pass condition:** Each transaction is refused with zero signer calls.
* **Negative control:** A signer that checks inputs one at a time signs
  input 0 before it refuses input 1 [^common-828].
* **Tier:** pull request.

### transaction-9: Key origins stay in the hardened range

* **Requirement:** "Signer checks" (key origin range).
* **Property:** The parsers, every interface that sets a key origin in
  memory, and the signer refuse an account or index of $2^{31}$ or more in
  the key origin of an input or an output.
* **Method:** Parse inputs and outputs whose account or index is
  $2^{31} - 1$ and $2^{31}$. Set the same origins through each setter and
  constructor of a request, and give each request to the signer.
* **Pass condition:** $2^{31} - 1$ is accepted and $2^{31}$ is refused at
  each interface, with zero signer calls.
* **Negative controls:** A parser without the check accepts $2^{31}$
  [^common-828]. A setter without the check builds a request with an
  origin of $2^{31}$ that no parser would accept [^common-852].
* **Tier:** pull request.

### transaction-10: The wallet commits only to bodies it can spend

* **Requirement:** "Bodies".
* **Property:** Every commitment of a derived key is the commitment of its
  single-key body, and the wallet commits to no body that it cannot spend.
* **Method:** Issue receivers and change for derived keys, and check each
  commitment against
  $\mathsf{SHA256}(\mathtt{0x28} \,\|\, \mathsf{pk} \,\|\, \mathtt{0xba})$.
  Check the worked example of the PQ transparent protocol ZIP: public key
  `c7dafd90b356690c2fc2e5f89bbe5174172acde077a719deace0852d8a65eec1bbb72d4c40759d07`
  has commitment
  `28e3c0184c4c19c99ba71f135629cc9be25f4ecd0dc8429265e1c6e6cb70012e`
  [^pq-protocol]. Offer the wallet's body construction a body with a legacy
  signature-checking opcode, a 39-byte public key, and a path that needs 21
  checks with non-empty signatures.
* **Pass condition:** Every commitment matches, and each unspendable body
  is refused before any output commits to it. A path that checks one
  signature twice is not refused on that ground alone.
* **Negative control:** A body construction that accepts a legacy opcode
  creates an output that no one can spend.
* **Tier:** pull request.

### transaction-11: Every signing path gives the same transaction

* **Requirement:** "Combining"; "Rules for wallets and devices" (one
  signature per key and message).
* **Property:** Signing a transaction directly, through prepared signing
  requests, and through a PCZT with its Signer, Combiner, finalizer and
  Extractor gives byte-identical transactions. The Combiner is commutative,
  associative and idempotent, and refuses PCZTs whose effecting data
  differ and two different signatures for one input and key.
* **Method:** Generate v7 transactions with 1, 2 and 5 single-key inputs
  and with 2-of-3 threshold inputs. Combine signer subsets in random order.
  Change one effecting field in one PCZT.
* **Pass condition:** The three paths give identical bytes. Every
  combination order gives the same result. Each conflict is refused.
* **Negative control:** A Combiner that keeps the first of two different
  signatures for one input accepts the conflict. Two different signatures
  for one input and key show that a signer broke the rule of one signature
  per key and message.
* **Tier:** pull request.

## Addresses and viewing keys properties

In this section, $c$ is a 32-byte commitment, and a receiver item is
written `typecode | length | data` in hexadecimal. Each case is encoded as
a Mainnet string. Each case also passes only if it gives the same verdict
on Testnet and Regtest.

### address-1: No PQ item in Revision 0 or in a UFVK

* **Requirement:** "Unified Address receiver" (revisions).
* **Property:** Producers emit no typecode `0x04` in a Revision 0 Unified
  Address, a Revision 0 UIVK or a UFVK, and Consumers reject each whatever
  the item's length.
* **Method:** Decode: a Revision 0 `u` address with an Orchard receiver and
  `04 | 21 | 01 || c`; a Revision 0 UIVK with an Orchard item and a 33-byte
  `0x04` item; a UFVK with a `0x04` item of 0, 32, 33 and 66 bytes, at
  Revision 0 and Revision 2. Ask each producer to encode the same items.
* **Pass condition:** Every string is rejected, and every producer refuses.
* **Negative control:** A decoder that follows the protocol ZIP before
  valargroup/zips#42 accepts a Revision 0 address with an Orchard receiver
  and `0x04`, as the reference decoder did [^zips-42].
* **Tier:** pull request.

### address-2: Revision 2 strings follow BIP 350 case and padding

* **Requirement:** "Unified Address receiver" (case and padding).
* **Property:** Consumers decode an all-uppercase string as its lowercase
  form and reject mixed case and bad padding. Producers write lowercase
  with zero padding bits.
* **Method:** Take valid Revision 2 `tu` address, UIVK and UFVK strings.
  Decode each in all uppercase. Change one character to uppercase. Set a
  padding bit to 1, and add an extra zero 5-bit group, each with a valid
  checksum. Add the extra group only to a string with at most 2 padding
  bits, so that the string then has more than four leftover bits and no
  extra byte. Encode random valid items with each producer.
* **Pass condition:** The uppercase strings decode to the same items. The
  mixed-case, set-bit and extra-group strings are rejected. Every produced
  string is lowercase with zero padding bits.
* **Negative control:** A decoder that ignores the leftover bits accepts
  the extra-group string.
* **Tier:** pull request.

### address-3: Receiver data is 33 bytes; an unknown scheme is kept

* **Requirement:** "Unified Address receiver" (data).
* **Property:** Consumers reject a `0x04` receiver whose data is not 33
  bytes, and accept one whose scheme they do not know.
* **Method:** Decode `tu` addresses whose `0x04` data is 0, 1, 32, 34 and
  66 bytes long, and one with data `7f || c`.
* **Pass condition:** Every length other than 33 is rejected. The address
  with scheme `0x7f` is accepted with its receiver intact.
* **Negative control:** A decoder that reads 32-byte data without a scheme
  byte misreads every receiver.
* **Tier:** pull request.

### address-4: A PQ address has one PQ receiver and no legacy one

* **Requirement:** "Unified Address receiver" (allowed receivers).
* **Property:** A Unified Address with typecode `0x04` has exactly one such
  receiver and no P2PKH, P2SH or Sapling receiver. Consumers ignore unknown
  typecodes beside it.
* **Method:** Decode `tu` addresses with: `0x04` alone; `0x04` and an
  unknown `0x05`; Orchard, `0x04` and `0x05`; `0x04` and P2PKH; `0x04` and
  P2SH; `0x04` and Sapling; two `0x04` receivers.
* **Pass condition:** The first three are valid, with `0x05` ignored. The
  other four are rejected.
* **Negative control:** A Consumer that rejects unknown typecodes beside
  `0x04`, as the text before valargroup/zips#42 did, rejects the second and
  third.
* **Tier:** pull request.

### address-5: A PQ receiver appears only in a `tu` address

* **Requirement:** "Unified Address receiver" (prefix).
* **Property:** A Revision 2 address with a `0x04` receiver uses the `tu`
  prefix, and a `zu` address with one is rejected.
* **Method:** Decode a `zu` address with Orchard and `0x04`. Encode items
  that include `0x04` with each producer.
* **Pass condition:** The `zu` address is rejected, and every produced
  address with `0x04` begins with `tu`.
* **Negative control:** A producer that chooses the prefix from the Orchard
  receiver alone writes a `zu` address.
* **Tier:** pull request.

### address-6: A UIVK list is bounded and has no repeats

* **Requirement:** "UIVK item" (framing; size and repeats).
* **Property:** Consumers accept lists of 1 to 65,536 distinct entries, and
  reject empty data, a length not a multiple of 33, more than 65,536
  entries, and repeated entries.
* **Method:** Decode UIVKs whose `0x04` item holds: empty data; 32 and 34
  bytes; one entry; 65,536 distinct entries (2,162,688 bytes); 65,537
  distinct entries; $[a, a]$; $[a, a']$, where $a'$ has the commitment of
  $a$ and another scheme byte; $[a, u]$, where $u$ has scheme `7f`.
* **Pass condition:** One entry, 65,536 entries, $[a, a']$ and $[a, u]$ are
  valid, and $u$ keeps index 1. The other cases are rejected.
* **Negative control:** A Consumer without the bound accepts 65,537
  entries.
* **Tier:** pull request.

### address-7: A UIVK with a PQ list has no legacy item

* **Requirement:** "UIVK item" (companion items).
* **Property:** A UIVK with a `0x04` item has no P2PKH, P2SH or Sapling
  item, and Consumers ignore unknown items beside it.
* **Method:** Decode UIVKs with the list and: nothing else; an Orchard
  item; an item `0x05`; a P2PKH, P2SH or Sapling item.
* **Pass condition:** The first three are valid. A UIVK with a P2PKH, P2SH
  or Sapling item is rejected.
* **Negative control:** A Consumer that rejects unknown items, as the text
  before valargroup/zips#42 did, rejects the UIVK with item `0x05`.
* **Tier:** pull request.

### address-8: Index $j$ selects $e_j$; $j \geq N$ is invalid

* **Requirement:** "UIVK item" (index mapping; list exhaustion).
* **Property:** Derivation at index $j < N$ gives the receiver
  `04 | 21 | e_j`, whatever its scheme, and derivation at $j \geq N$ gives
  no receiver.
* **Method:** Import $[A, B, C]$ and derive at indices 0 to 3. Import
  $[A, U, C]$, where $U$ has an unknown scheme, and derive at index 1.
* **Pass condition:** Indices 0, 1 and 2 give $A$, $B$ and $C$, index 3
  gives an error and no address, and index 1 of the second list gives $U$.
* **Negative control:** A wallet that drops entries with unknown schemes
  shifts $C$ to index 1.
* **Tier:** pull request.

### address-9: Re-export appends

* **Requirement:** "UIVK item" (re-export).
* **Property:** Each updated export of an account keeps every earlier entry
  at its index and appends new ones.
* **Method:** Export, issue more receivers, export again, and repeat.
* **Pass condition:** Each export's list is a prefix of the next.
* **Negative control:** An exporter that lists only unused receivers moves
  entries to new indices.
* **Tier:** pull request.

### address-10: Reimport keeps, extends or rejects

* **Requirement:** "UIVK item" (reimport).
* **Property:** A reimport changes nothing, extends the list, or is
  rejected, as the rule requires, and only for an account that the wallet's
  own records establish.
* **Method:** Hold $[A, B, C]$, and reimport $[A, B]$, $[A, B, C]$,
  $[A, B, C, D]$, $[A, X]$ and $[X]$. Reimport $[A, B, C, D]$ with no
  authorized import for the account. Reimport into another account a list
  that starts with $A$.
* **Pass condition:** $[A, B]$ and $[A, B, C]$ change nothing.
  $[A, B, C, D]$ adds $D$ and keeps watching $A$, $B$ and $C$. $[A, X]$ and
  $[X]$ are rejected. The unauthorized and cross-account reimports extend
  nothing.
* **Negative control:** A wallet that replaces its list with the reimported
  one stops watching $C$ after reimporting $[A, B]$.
* **Tier:** pull request.

### address-11: A sender pays the receiver as written

* **Requirement:** "Unified Address receiver" (payment).
* **Property:** A sender pays a `0x04` receiver with the output
  `value | 00 | scheme | commitment`, copied unchanged; prefers Orchard
  when the address has it; and refuses an expired address.
* **Method:** Pay addresses with `0x04` alone, with Orchard and `0x04`,
  with scheme `7f`, with an Address Expiry Height in the past, and with an
  Address Expiry Time of 1.
* **Pass condition:** The output copies scheme and commitment byte for
  byte. A sender that supports Orchard pays the Orchard receiver. The
  expired addresses are refused.
* **Negative control:** A sender that ignores the Address Expiry Time pays
  the address whose expiry time is 1.
* **Tier:** pull request.

## Receiving and settlement properties

### settlement-1: Settlement needs a linked scanned chain

* **Requirement:** "Settlement".
* **Property:** A payment settles only when the server's tip is at least
  1,000 blocks above the payment, and the wallet holds every block from the
  payment's block up to the tip, linked by parent hash.
* **Method:** Report a tip 1,000 blocks above a payment with no scanned
  blocks. Scan 999 and then 1,000 descendants. Remove the payment's block,
  a middle block or the last descendant. Give one block a foreign parent
  hash, or no stored parent hash. Remove the tip's hash. Reorganize the
  chain from below the payment's block, deeper than the wallet prunes, and
  scan only the new chain's top blocks.
* **Pass condition:** Only a complete linked chain from the payment's block
  to a tip at least 1,000 blocks above it settles the payment and moves the
  window.
* **Negative controls:** A wallet that settles when the server's tip height
  is 1,000 above the payment settles a shallow payment. A reproduction of
  this lost 10 ZEC on restore [^wl-470]. A wallet that links the 1,000
  blocks above the payment but not the blocks up to the tip settles the
  payment on blocks that a deep reorganization replaced [^wl-489].
* **Tier:** pull request.

### settlement-2: A reorganization repeats the check

* **Requirement:** "Settlement".
* **Property:** A reorganization that replaces blocks of a settled chain
  makes the wallet check settlement again.
* **Method:** Replace part of the descendants with a partly scanned branch;
  leave stale blocks below a replaced range; complete the replacement.
* **Pass condition:** The payment is unsettled while the replacement is
  incomplete, and settles again only when the new chain meets "Settlement".
* **Negative control:** A wallet that keeps a settlement after a
  reorganization keeps a window that the surviving chain does not support.
* **Tier:** pull request.

### settlement-3: A restore finds every receiver the wallet issued

* **Requirement:** "Window".
* **Property:** No issued index reaches the end of the window, and a
  restore from the seed finds every index that the wallet issued or could
  have been paid at.
* **Method:** Run model-based sequences of issue, payment, settlement, a
  payment dropped by a reorganization, and reuse, against a reference model
  of the window. Include a discovery that completes at a tip it has already
  read, after a scan of the blocks above a payment. After each step,
  restore from the seed into a new wallet.
* **Pass condition:** Each issued index lies below the end of the window,
  and the restored wallet watches every issued index. Once a payment meets
  "Settlement", the next completed discovery moves the window, also at an
  unchanged tip.
* **Negative control:** A pool that moves the window on an unsettled
  payment issues an index that a restore does not watch once the payment
  leaves the chain.
* **Tier:** pull request.

### settlement-4: The pool is saved before a receiver is shown

* **Requirement:** "Window" (save before showing).
* **Property:** Every receiver shown is in the saved state, the saved state
  reloads unchanged, and a saved state that the pool could not have
  produced is rejected.
* **Method:** Crash the wallet between issuing a receiver and showing it,
  and after showing it. Save, reload and compare. Load saved states with
  inconsistent fields.
* **Pass condition:** After each crash, every shown receiver is in the
  saved state. Reloads are exact. Inconsistent states are rejected.
* **Negative control:** A wallet that shows the receiver before it saves
  the pool can issue that index again to another payer after a crash.
* **Tier:** pull request.

### settlement-5: No PQ receiver without a PQ-capable server

* **Requirement:** "Window" (server support).
* **Property:** A wallet whose server cannot report payments to PQ
  receivers issues no PQ receiver.
* **Method:** Connect the wallet to a server that lacks PQ support, and ask
  for a receiver.
* **Pass condition:** The wallet returns an error that names the server,
  and no PQ receiver leaves the wallet.
* **Negative control:** A wallet that issues the receiver cannot see
  payments to it, so they never settle and the window never moves.
* **Tier:** pull request.

### settlement-6: A misstated mined height settles nothing

* **Requirement:** The open question on header proof of work. The rule of
  "Settlement" does not yet require this property.
* **Property:** A server that states a payment's mined height 1,000 blocks
  below a tip that the wallet has scanned does not settle a payment mined
  near the tip.
* **Method:** Mine a payment near the tip, and have the server report it at
  a height 1,000 blocks lower.
* **Pass condition:** The payment stays unsettled.
* **Negative control:** The rule of "Settlement" alone settles it, because
  nothing the wallet scans shows which block holds the payment [^wl-470].
* **Tier:** pull request. This property is informative (see "Format").

## Hardware devices and transport properties

### device-1: A device signs Zcash messages as the reference does

* **Requirement:** "Hardware devices and transport" (message sizes).
* **Property:** A device signs the 52-byte Mainnet and Testnet messages and
  the 55-byte Regtest message, and its signature equals the reference
  crate's.
* **Method:** Sign messages framed for each network on the device or its
  emulator. Compare each signature with the reference crate's, verify it
  with the release verifier, and verify it again after flipping one message
  bit.
* **Pass condition:** Each signature equals the reference and verifies, and
  fails after the bit flip.
* **Negative control:** A firmware that accepts only 36-byte messages
  cannot sign any Zcash spend [^bonsai-28].
* **Tier:** pull request on an emulator or a host build of the firmware;
  release device.
* **Construction:** The signature length depends on the construction, so
  the fixtures change.

### device-2: The host verifies before it returns a byte

* **Requirement:** "Hardware devices and transport" (host).
* **Property:** The host returns no byte of a signature until it holds all
  of it and has verified it under the device's public key.
* **Method:** Use a simulated device that returns a correct signature, and
  one that returns a signature with one wrong part.
* **Pass condition:** The correct signature is returned whole. For the
  wrong one, the host returns an error and zero bytes.
* **Negative control:** A host that forwards each part as it arrives
  returns parts of the wrong signature.
* **Tier:** pull request.

### device-3: A device sends no part before every check

* **Requirement:** "Hardware devices and transport" (parts); "Release
  rule".
* **Property:** The device completes every check, every search included,
  before the first part of a signature leaves it.
* **Method:** Capture the transport. Fault the last search, the comparison
  and the verification in turn.
* **Pass condition:** No part leaves on a failure, and on a success the
  first part leaves after the last check.
* **Negative control:** A firmware that sends parts before its final search
  sends one-time signature values of a signature that then fails
  [^bonsai-28].
* **Tier:** release device.

### device-4: A transferred key gives the same public key

* **Requirement:** "Key generation" (transfer); "Hardware devices and
  transport".
* **Property:** A key moved to a device as $K$, $S$ and the mode
  gives the same public key on the device as in the wallet, and a regular
  key made on a phone imports into a device.
* **Method:** Transfer keys of both profiles. Compare the public keys.
  Fault one of the device's computations of $\mathsf{PK.root}$.
* **Pass condition:** The public keys are equal, and the faulted transfer
  exports no key.
* **Negative control:** A transfer without the mode lets the device assume
  the other profile, and gives a different public key.
* **Tier:** pull request on an emulator; release device.
* **Construction:** Under the proposal of valargroup/zips#38, the transfer
  carries $K$ and the mode [^zips-38].

### device-5: Reply space counts only unsigned inputs

* **Requirement:** "Hardware devices and transport" (reply space).
* **Property:** A device reserves reply space only for inputs that still
  need a signature, and returns a request whose inputs are all signed or
  final unchanged, with zero signer calls.
* **Method:** Retry a request with two PQ inputs carrying no signature, the
  first, the second, and both. Finalize both inputs. Set the transport
  capacity to each reply's size and to one byte less.
* **Pass condition:** One byte below its reply's size, each request is
  refused before review. At that size, the reply equals the full reply byte
  for byte. The finalized request comes back unchanged and extracts to the
  same transaction, with zero signer calls.
* **Negative control:** An estimator that reserves a full signature for
  every PQ input refuses the finalized request at its own size
  [^keystone-44].
* **Tier:** pull request.
* **Construction:** The signature length depends on the construction, so
  the sizes change.

### device-6: The physical boundary is tested or recorded

* **Requirement:** "Release rule" (fault model); "Non-Requirements".
* **Property:** For each release device, a campaign covers each physical
  threat, or a recorded exclusion names it.
* **Method:** Run device campaigns for clock and voltage glitches,
  instruction skips, power and electromagnetic leakage, memory remanence,
  direct memory access and invasive faults.
* **Pass condition:** Each threat has a campaign result, or an exclusion
  that an independent reviewer accepted.
* **Negative control:** Each campaign first shows an effect on a build
  without the release rule, such as a glitch that skips the comparison.
* **Tier:** release device.

### device-7: The release binds every tested artifact

* **Requirement:** All rules of this ZIP.
* **Property:** Each release names the exact signature construction,
  wallet, firmware, budget owner, anchor and transport, and every property
  result refers to those artifacts. Every trace of the shipped build
  follows the release order.
* **Method:** Compare the digests in the release manifest with the built
  artifacts and with the evidence records of "Test interfaces". Check
  traces of the shipped build against the event order of "Test interfaces".
* **Pass condition:** Every digest matches, every applicable property has
  an evidence record for the shipped digests, and every trace follows the
  order.
* **Negative control:** Change one artifact after the property run; the
  binding check fails.
* **Tier:** release device.

### device-8: A device checks every signature itself

* **Requirement:** "Hardware devices and transport" (checks on the
  device); "Release rule"; "Rules for wallets and devices".
* **Property:** With the host's verification removed, the device still
  releases only the honest signature or no byte, under one fault in one
  computation and under a second qualifying counter at any layer.
* **Method:** On an emulator or a host build of the firmware, with the
  fault selector of "Test interfaces", inject one fault per site class into
  one computation. Make both computations take the second qualifying
  counter at each layer that has a counter. Pass every byte that the device
  sends to the test unchecked, and capture the transport.
* **Pass condition:** Every faulted run sends the honest signature or zero
  bytes. No run sends a signature whose counter at some layer is not the
  smallest.
* **Negative control:** A firmware that computes each signature once and
  relies on the host's verification sends a signature that it computed
  with one wrong FORS tree node, and the host's verification accepts it.
* **Tier:** pull request on an emulator or a host build of the firmware;
  release device.
* **Construction:** Under a checksum at every layer, the counter cases do
  not apply.


# Test interfaces

This section is informative. It describes test interfaces that let the
properties above run on an implementation. The interfaces exist only in
test builds.

## Event trace

A test sink at the boundary between wallet and signer records each event
with the public key, profile, operation identifier, signing unit,
computation and result:

* reservation requested, committed or refused;
* work that depends on the secret key started;
* key and cache authentication, before and after signing;
* start and completion of each of the two computations;
* the byte comparison;
* the final verification;
* the counter check, by layer;
* commitment or consumption of the signing unit;
* erasure of buffers;
* release, with the byte count and the sink.

The trace holds identifiers and hashes, never secret values or candidate
signature bytes. A test fails when secret work starts before a committed
reservation, or when any output event precedes a release check.

## Fault selector

A test-only fault selector has the dimensions:

```
construction, profile, phase, computation, site, layer, occurrence, mutation
```

The sites cover every value that a signature computation produces: the
randomizer and its search decision, FORS secrets, leaves, nodes and
authentication paths, one-time secrets and chain values, digit hashes and
the counter search decision, tree nodes and roots of each layer, and the
signature bytes as written. The mutations are a bit flip, all zeros, all
ones, replay of a stale value, a swap of two values, a skipped decision, a
repeated decision, substitution of a cache entry, and one mutation applied
to both computations.

A mutation applies to the bytes that the computation keeps at its site. A
harness counts a mutation that leaves the kept value unchanged as not
injected. A hook that flipped bits of a 32-byte value, of which the
computation kept 20 bytes, silently dropped 96 of its 256 bit flips
[^bonsai-57].

## Observable-output sinks

Every output of a test build passes through a counting sink for each of:

* the buffer that an interface returns;
* transport frames and their prefixes;
* logs of the firmware or host;
* tracing and debug interfaces;
* memory that a direct-memory-access engine can read;
* temporary files and persistent queues;
* crash dumps;
* retry caches.

On a failure, the sum over all sinks is zero. A full signature that fails
verification is not an acceptable failure output, because a part of it can
still reveal one-time signature values.

## Budget owner model

The budget owner sits behind a test interface that supports:

* atomic compare-and-increment;
* snapshot and restore of the database;
* a crash at every state transition;
* concurrent clients;
* clones of the database and of device state;
* an anchor that is unavailable or fails authentication;
* offline allocations and a device's next unit;
* loss or replay of saved replies;
* signing copies with separate counts, and a test copy share;
* a test index server that drops a broadcast, reports a failure, reports a
  transaction as not mined and shows coins that do not exist.

The anchor of a shared count stays outside the wallet's database. The model may
emulate a hardware counter or a service, but release evidence uses the
mechanism that ships.

## Production-linkage check

A check on the production build fails if a fault hook, a signer of raw tree
nodes or a signing function that skips the release rule remains in the
build.

## Reference model

Model-based tests generate sequences of reservation, authentication,
computation, comparison, verification, counter check, commitment and
release, with crashes between any two events, lost replies and retries,
changed transactions, reports from a test index server, failing batches,
concurrent requests, backup restores and clones, signing copies, offline
allocations, anchor loss and faults. An independent reference model checks
these invariants after every step:

```
count <= budget of the profile
every start of secret work has one earlier committed reservation
no signing unit starts two computations
no released signature uses a consumed or foreign signing unit
a failure after a reservation never returns the signing unit
no report, timeout or lost reply lowers a count
a retry without a new reservation returns the saved bytes unchanged
a saved reply answers only a request with its public key and M
no signing copy reserves more than its copy share without a shared count
every failure has zero observable output bytes
every release follows all checks, in order
```

A test shrinks a failing sequence, and keeps the construction, profile,
public key, operation identifiers, fault selector and event trace in the
regression fixture.

## Evidence record

Each run of a property records:

* the construction, commit, source tree and parameter digest;
* the digests of the wallet, firmware, budget owner, anchor, transport and
  release manifest;
* the profile and its budget;
* the toolchain, target, optimization level and device image;
* the property identifier, test seed, case count, fault selector and shrunk
  case;
* the event trace, without secret values;
* every observable-output sink and its byte count;
* the budget owner's count before and after;
* the exit status and the SHA-256 of the raw output;
* the issue that tracks a failure.


# Limits of testing

* **Physical attacks.** Software properties do not show resistance to
  glitches, instruction skips, power or electromagnetic leakage, memory
  remanence, direct memory access or invasive faults. device-6 records that
  boundary.
* **Common errors.** An error in code that both computations run, and that
  both verifiers share, passes release-3 and release-5. Independent
  implementations narrow this gap but do not close it.
* **Shared corruption.** The release rule does not cover persistent
  corruption that both computations share and that no check detects, or a
  fault in the checks themselves [^zips-35]. release-10 and release-11
  record such cases rather than prove their absence.
* **Unreachable copies.** Erasure tests cannot reach stack copies that a
  move leaves, or exit paths that a device SDK runs without the
  application's code [^bonsai-25] [^bonsai-28].
* **Signing copies.** No test of one wallet counts the signing copies of
  its seed, or detects a restore of its storage by the operating system.
  Each such copy or restore costs at most one copy share, and only when
  that copy malfunctions.
* **Misstated heights.** Current wallets fail settlement-6, because they check
  no header chain with proof of work.
* **Coverage.** A property test covers the cases its generators produce. A
  pass shows that no generated case failed, not that no failing case
  exists.
* **Device timing.** No property here measures latency, and the release
  rule's cost on a device is unmeasured.


# Open questions

* **Construction.** The signature scheme may keep the fixed digit sum at
  every layer, use a checksum at the top layer only, or use a checksum at
  every layer. The choice changes release-3, release-6, release-14,
  release-15, key-1, device-1, device-5 and device-8, as their Construction
  fields state.
* **Key-generation input.** valargroup/zips#38 proposes that key
  generation derive the public seed from $K$ and the mode [^zips-38]. If it
  is adopted, "Derivation" produces $K$ only, and key-1 and device-4
  change.
* **Budget numbers.** At $2^{21}$ signatures the average regular key holds
  162.8 bits, but the weakest 0.1% of regular keys hold 158.0 bits
  [^draft-bonsai]. The signature ZIP keeps $2^{21}$ and states the security
  level as an average over a key's signing histories [^draft-bonsai], and
  valargroup/zips#36 adds the share of keys below 160 bits [^zips-36]. The
  alternative lowers the regular budget to $2^{20.5}$ [^wl-469]. Only the lower budget changes
  the limits of "Counting", the copy share, budget-1 and budget-12. A copy
  share needs a budget that $\mathsf{SharesPerBudget}$ divides, so a lower
  budget would be stated as such an integer.
* **Shared counts.** Who runs a shared count for a signer that needs more
  than a copy share, and how a wallet authenticates it, are open.
* **Header proof of work.** Closing settlement-6 needs the full block at the
  stated height, or an inclusion proof, checked against a header chain with
  proof of work [^wl-470]. Whether wallets must do this is open. Until it is
  answered, settlement-6 is informative.
* **Shielded outputs in a device review.** The review of the checked signer
  lists transparent outputs only [^common-828]. A reference device refuses
  every payment that carries an Ironwood bundle for that reason
  [^keystone-47].
  Whether a device review must show shielded outputs, or a device must
  refuse every transaction with a shielded output, is open.
* **Derivation.** The path, the tag, the byte split,
  $\mathsf{ContextString}$ and $\mathsf{ZipNumber}$ are all provisional.
  The window $W = 10$ and the settlement depth of 1,000 blocks follow the
  reference wallet and await confirmation. A change to $W$ or to the depth
  changes settlement-1, settlement-3 and transaction-6.
* **Hardware latency target.** A Ledger Nano S Plus sets up a regular key
  in 9.6 s and signs in 12.1 s at the 90th percentile, with a signer that
  computes each signature once [^draft-bonsai]. The release rule computes
  every signature twice. Doubling gives about 19 s and 24 s, and no signer
  that follows the rule has been measured on the device [^zips-35].
* **Where the restated rules live.** This ZIP restates the release rule
  of valargroup/zips#35 and the address rules of valargroup/zips#42. Those
  rules could move into this ZIP, or stay in the signature and PQ
  transparent protocol ZIPs with this ZIP citing them.


# Reference implementation

The following draft pull requests implement rules of this ZIP. None has
been merged.

* valargroup/bonsai#23: checked signing, checked key generation and a
  counter check from public data [^bonsai-23].
* valargroup/bonsai#25: erasure of key-equivalent state in the reference
  crate [^bonsai-25].
* valargroup/bonsai#28: 52- and 55-byte messages, host verification and
  erasure on a Ledger research firmware [^bonsai-28].
* zakura-core/common#828: the checked PCZT signer [^common-828].
* zakura-core/wallet-libraries#463: own-network signing contexts and the
  Mainnet refusal [^wl-463].
* zakura-core/wallet-libraries#465: the wallet's approval rule on the
  checked signer [^wl-465].
* zakura-core/wallet-libraries#469: a count of signing units in the wallet
  database, capped at the copy share for each key [^wl-469].
* zakura-core/wallet-libraries#470: settlement on a linked scanned chain
  [^wl-470].
* valargroup/keystone3-firmware#43: reply space for unsigned inputs only
  [^keystone-43].


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^draft-bonsai]: [Draft ZIP: Bonsai: A Post-Quantum Transparent Signature Scheme. valargroup/zips#25](draft-valargroup-post-quantum-transparent-signature.md)

[^evidence-key-usage]: [Zcash transparent key lifetime usage: a full mainnet scan to height 3,615,768. valargroup/sphincs-evidence repository, key-lifetime-usage/results, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/key-lifetime-usage/results)

[^pq-protocol]: [Draft ZIP: Post-Quantum Transparent Protocol. zcash/zips#1518](https://github.com/zcash/zips/pull/1518)

[^zip-0032-seeds]: [ZIP 32: Shielded Hierarchical Deterministic Wallets. Section "Specification: Wallet seeds"](zip-0032.rst#specification-wallet-seeds)

[^zip-0032-registered]: [ZIP 32: Shielded Hierarchical Deterministic Wallets. Section "Specification: Registered key derivation"](zip-0032.rst#specification-registered-key-derivation)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-0374]: [ZIP 374: Partially Created Zcash Transaction Format](zip-0374.md)

[^slip-0044]: [SLIP 44: Registered coin types for BIP-0044](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)

[^bip-0173]: [BIP 173: Base32 address format for native v0-16 witness outputs](https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki)

[^bip-0350]: [BIP 350: Bech32m format for v1+ witness addresses](https://github.com/bitcoin/bips/blob/master/bip-0350.mediawiki)

[^grafting-trees]: [Laurent Castelnovi, Ange Martinelli and Thomas Prest. "Grafting Trees: a Fault Attack against the SPHINCS framework". PQCrypto 2018. IACR ePrint 2018/102](https://eprint.iacr.org/2018/102)

[^zips-27]: [valargroup/zips#27: Draft ZIP: Post-Quantum Transparent Key Derivation (closed)](https://github.com/valargroup/zips/pull/27)

[^zips-35]: [valargroup/zips#35: Add a signer release rule and leave the hardware latency target open](https://github.com/valargroup/zips/pull/35)

[^zips-36]: [valargroup/zips#36: Qualify the proof, multi-key and quantum claims in the signature ZIP](https://github.com/valargroup/zips/pull/36)

[^zips-37]: [valargroup/zips#37: Correct false claims and contradictions in the protocol ZIP](https://github.com/valargroup/zips/pull/37)

[^zips-38]: [valargroup/zips#38: Derive the public seed in key generation and give the digit hash address type 7 (proposal)](https://github.com/valargroup/zips/pull/38)

[^zips-42]: [valargroup/zips#42: Apply the Revision 2 rules to the PQ receiver and bound the UIVK receiver list](https://github.com/valargroup/zips/pull/42)

[^bonsai-23]: [valargroup/bonsai#23: Add checked signing, checked key generation and is_canonical](https://github.com/valargroup/bonsai/pull/23)

[^bonsai-25]: [valargroup/bonsai#25: Wipe the signer's key-equivalent state on every exit](https://github.com/valargroup/bonsai/pull/25)

[^bonsai-28]: [valargroup/bonsai#28: Sign 52- and 55-byte Zcash messages on the Ledger and wipe its key material](https://github.com/valargroup/bonsai/pull/28)

[^bonsai-57]: [valargroup/bonsai#57: Fix the signer and Ledger fuzz findings](https://github.com/valargroup/bonsai/pull/57)

[^common-828]: [zakura-core/common#828: Check the PQ Signer's inputs before signing and add a checked Signer](https://github.com/zakura-core/common/pull/828)

[^common-852]: [zakura-core/common#852: Fix the PQ signer, codec and viewing-key fuzz findings](https://github.com/zakura-core/common/pull/852)

[^wl-463]: [zakura-core/wallet-libraries#463: Sign own-network spend contexts only and refuse Mainnet while the derivation is provisional](https://github.com/zakura-core/wallet-libraries/pull/463)

[^wl-465]: [zakura-core/wallet-libraries#465: Sign PQ transparent inputs only through Common's checked Signer](https://github.com/zakura-core/wallet-libraries/pull/465)

[^wl-469]: [zakura-core/wallet-libraries#469: Charge every PQ signature to its key's budget before signing](https://github.com/zakura-core/wallet-libraries/pull/469)

[^wl-470]: [zakura-core/wallet-libraries#470: Settle PQ transparent receipts only on a linked scanned chain](https://github.com/zakura-core/wallet-libraries/pull/470)

[^wl-489]: [zakura-core/wallet-libraries#489: Fix the wallet fuzz findings](https://github.com/zakura-core/wallet-libraries/pull/489)

[^keystone-43]: [valargroup/keystone3-firmware#43: Provision and authorize reviewed Bonsai Regtest payments](https://github.com/valargroup/keystone3-firmware/pull/43)

[^keystone-44]: [valargroup/keystone3-firmware#44: Size Bonsai retries by unsigned inputs and bench the 0.2.0 release (closed; its commits moved to #43)](https://github.com/valargroup/keystone3-firmware/pull/44)

[^keystone-47]: [valargroup/keystone3-firmware#47: Fix the Bonsai signer's fuzz findings](https://github.com/valargroup/keystone3-firmware/pull/47)
