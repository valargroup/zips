    ZIP: Unassigned
    Title: Post-Quantum Transparent Key Derivation
    Owners: Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Wallet
    Created: 2026-12-05
    License: MIT

# Terminology

The key words "MUST" and "MUST NOT" in this document are to be interpreted as
described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.
A wallet seed and a hardened child index have the meanings given in ZIP 32 [^zip32].
An *origin* identifies one key by its network, account, key index, derivation version,
signature scheme, and key profile.

# Abstract

This ZIP specifies how a Zcash wallet or signing device derives a Bonsai transparent
signing key from a wallet seed and an origin. It defines a ZIP 32 registered subtree,
the exact tag on its final path element, and the mapping from the resulting bytes to
Bonsai key generation. An independent wallet can reproduce the same public key on
restore. Only the public key needs to leave a signing device for the wallet to recognize
a receiver. The key's origin can reveal relationships between receivers and accounts.

# Motivation

Bonsai defines key generation from three inputs [^bonsai]. The transparent protocol
defines how a receiver commits to a spending condition [^outputs]. A wallet restoring a
payment from a seed also needs to reproduce the particular key in that condition.
Agreement on the account and index alone is insufficient: two implementations using
different context bytes or a different final derivation operation obtain different keys.

# Privacy Implications

Exporting an account identifier and several indexed public keys together can link
receivers belonging to the same wallet. A wallet can store public keys for discovery
while the signer retains the seed and the secret key-generation inputs. This derivation
requires no origin metadata in a receiver or a transaction.

# Requirements

* Software wallets and signing devices can derive the same public key from the same
  seed and origin.
* Different networks, accounts, indices, schemes, profiles, and derivation versions
  select separate keys.
* A change in the number of keys a wallet prepares in advance preserves existing keys.

# Specification

## Registered subtree and inputs

Use the registered key derivation in ZIP 32 [^registered]. Set `ContextString` to
the 25 ASCII bytes of `Zcash PQ transparent keys`, with the spaces and capitalization
shown and no terminating zero byte. Set `ZipNumber` to the number assigned to **this
ZIP**. That number is unassigned in this draft. The fixture below supplies its own
number solely to make the test reproducible. While the ZIP number is unassigned,
implementations MUST NOT use the fixture parameters to issue live receivers.

Let `seed` be a ZIP 32 wallet seed (32 through 252 bytes inclusive).
Let `account` and `index` each be an integer from 0 through $2^{31}-1$ inclusive.
The index counts PQ keys within the account and policy, starting at zero. It is
independent of the Unified Address diversifier index. There is one such sequence
for each profile, with no external/change path level.

## Path and tag

The version 1 path is:

```text
m_ctx / ZipNumber' / coin_type' / account' / index'[tag]
tag = version_byte || scheme_byte || profile_byte || network_byte
```

Here `m_ctx` is the ZIP 32 registered master key for the exact context and seed
above. Each apostrophe denotes a hardened index: add 2^31 to the displayed
integer. The bracketed tag belongs to the final path element. It is exactly four
bytes in the order shown, with no length prefix added by the application.

| Tag offset | Meaning | Assigned values (hexadecimal) |
| --- | --- | --- |
| 0 | Derivation version | `01` = version 1 |
| 1 | Signature scheme | `01` = Bonsai |
| 2 | Bonsai profile | `00` = Regular, `01` = HighVolume (custody) |
| 3 | Network | `00` = Mainnet, `01` = Testnet, `02` = Regtest |

Use coin type 133 for Mainnet and 1 for Testnet and Regtest. The network byte
therefore distinguishes the two networks sharing coin type 1. A version 1
implementation MUST reject unsupported tag values and out-of-range inputs before
derivation. The wallet's lookahead window does not enter the path or tag.

## Derivation and Bonsai inputs

For valid inputs, perform these ZIP 32 operations in order [^registered]:

1. Compute `RegKD(ContextString, seed, ZipNumber)`. This returns the subtree root
   at `m_ctx / ZipNumber'` and consumes the ZIP-number path level exactly once.
2. From that root, apply registered child key derivation (`CKDreg`) at
   `coin_type'` with an empty tag. From the result, apply `CKDreg` at `account'`
   with an empty tag. These are ordinary registered child operations (lead byte 0).
3. From the account key, apply ZIP 32's **full-width child cryptovalue** operation
   at `index'` with the four-byte tag (lead byte 1). Let `C` be the resulting
   64 bytes in ZIP 32 output order. As required by ZIP 32, implementations MUST NOT
   feed this cryptovalue into another ZIP 32 key derivation operation.
4. Take the following slices, with zero-based offsets and exclusive upper bounds.
   Pass the first three to Bonsai key generation in the selected profile [^bonsai].

| Bytes of C | Use |
| --- | --- |
| `C[0..20]` | First secret key-generation input, Bonsai K1 |
| `C[20..40]` | Second secret key-generation input, Bonsai K2 |
| `C[40..60]` | Public seed, Bonsai S |
| `C[60..64]` | Discard |

K1 and K2 are the inputs from which Bonsai derives its internal secret seeds.
For real wallet keys, the signer MUST keep the wallet seed, intermediate extended
secret keys, full cryptovalue, K1, and K2 secret.
The encoded public key is the 20-byte public seed followed by the 20-byte Bonsai root.

# Rationale

The context identifies the wallet key tree across implementations. The registered ZIP
number identifies its owning specification. Tagging the final index allows an account
to use the same index numbering for two profiles while obtaining separate key material
for each. The full-width operation supplies all 60 input bytes in one derivation.
A wallet's lookahead affects which indices it searches during recovery. Keeping it
outside the derivation lets the wallet expand that search without changing any key.

# Test vector

This public fixture uses the synthetic seed bytes 0 through 31 and the **test-only
ZIP-number input 65535** (`0xffff`). It assigns no ZIP number. All byte strings below are hexadecimal,
in byte order from left to right.

| Input | Value |
| --- | --- |
| Seed | `000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f` |
| Context bytes | `5a63617368205051207472616e73706172656e74206b657973` |
| Network, profile | Regtest, Regular |
| Account, key index | 3, 9 |
| Path | `m_ctx / 65535' / 1' / 3' / 9'[01 01 00 02]` |
| Tag | `01010002` |

| Expected output | Bytes |
| --- | --- |
| K1 | `2ef271fe3fc4b34bfe7e23c02e4f6260d09c21b2` |
| K2 | `5253975cd05a3b17ccf97e9d038bb938a16ebc80` |
| S | `d9aa4ba54efc98901a08e9f6f87a39b8246e2738` |
| Discarded tail | `d4ed2ba3` |
| Encoded Bonsai public key | `d9aa4ba54efc98901a08e9f6f87a39b8246e2738111e648f9ad2529e496458c5ba92c2bd9ed6c127` |

The four slice rows reconstruct the entire cryptovalue in order. A signing device
can check interoperability by returning just the public key for this fixture.

# Deployment

Once the ZIP Editors assign a number, add a vector using that number before issuing
live receivers. Changing the context or ZIP number changes the derived keys. Recovery
of an earlier prototype receiver requires its original derivation parameters. Receiver
encoding, transaction signing, and wallet discovery policy are specified separately
or left to the wallet.

# Reference implementation

The wallet-libraries prototype [^wallet] implements the path, tag and input split.
Its reviewed revision uses a different provisional context string. Reproducing the
fixture above requires supplying the exact context bytes and test number given here.

# References

[^BCP14]: [BCP 14: Requirement Levels](https://www.rfc-editor.org/info/bcp14)

[^zip32]: [ZIP 32: Shielded Hierarchical Deterministic Wallets](zip-0032.rst)

[^registered]: [ZIP 32: Registered key derivation](zip-0032.rst#specification-registered-key-derivation)

[^bonsai]: [Bonsai: Key generation](draft-valargroup-post-quantum-transparent-signature.md#key-generation)

[^outputs]: [Post-Quantum Transparent Outputs](draft-valargroup-post-quantum-transparent-outputs.md)

[^wallet]: [Wallet-libraries: PQ key derivation at the reviewed prototype revision](https://github.com/zakura-core/wallet-libraries/blob/69885a67d9a3daa47229f6af31fc3dc5e0e14011/zakura/pq-keys/src/derivation.rs)
