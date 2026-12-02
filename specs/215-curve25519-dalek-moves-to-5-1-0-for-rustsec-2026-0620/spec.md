---
id: "215-curve25519-dalek-moves-to-5-1-0-for-rustsec-2026-0620"
title: "curve25519-dalek moves to 5.1.0 for RUSTSEC-2026-0620"
status: approved
kind: "tooling"
created: "2026-11-29"
implementation: complete
owner: "The spec-spine Authors"
risk: low
summary: >
  The required `supply-chain` and `cargo-deny` jobs refuse `main`'s locked
  tree: RUSTSEC-2026-0620 names `curve25519-dalek` 5.0.0, which
  `ed25519-dalek` pulls into `spec-spine-cli`. This spec moves the lock to
  5.1.0, the semver-compatible fix, and moves the crate's `cargo vet`
  exemption with it at unchanged criteria, as spec 212 did for `rustix`. Its
  acceptance asserts that the lock and the exemption agree and that the
  refused version is gone, not the literal fixed version.
extends:
  # 3.2: the exemption moves to the locked version.
  - { spec: "200-the-dependency-policy-has-an-owner-and-records", unit: { kind: file, path: "supply-chain/config.toml" }, nature: additive }
references:
  - { unit: { kind: file, path: "Cargo.lock" }, role: "the locked tree the advisory is read against" }
---

# 215: curve25519-dalek moves to 5.1.0 for RUSTSEC-2026-0620

## 1. Purpose

On 2026-11-29 `cargo deny` and `cargo audit` began refusing `main` with
RUSTSEC-2026-0620, a scalar multiplication bug in the AVX-512 backend of
`curve25519-dalek` 5.0.0. Both jobs are required, so every open pull request
fails them. The crate reaches the tree through `ed25519-dalek` 3, a direct
dependency of `spec-spine-cli`, which links it into the published binary for
attestation signatures.

## 2. Territory

- **`Cargo.lock`**: the one `curve25519-dalek` entry.
- **`supply-chain/config.toml`** (200's): one exemption version.

## 3. Behavior

### 3.1 The lock

`Cargo.lock` carries one `curve25519-dalek`, at 5.1.0, the first release the
advisory lists as fixed. No `Cargo.toml` changes: `ed25519-dalek`'s
requirement already admits it. `cargo deny --locked check advisories` reports
no advisory against the locked tree.

### 3.2 The vet exemption follows the version

`supply-chain/config.toml` exempts `curve25519-dalek` at the locked version
instead of 5.0.0, at the same `safe-to-deploy` criteria, as one entry.

## 4. Out of scope

- Replacing the exemption with an audit (200 §4).
- Any other lock movement.

## 5. Resolved decisions

**D-1 (2026-11-29): the exemption moves rather than an audit being added.**
A minor release of a crate already trusted by exemption at the same
criteria; 205 §3.3 and 212 D-1 are the precedent.

**D-2 (2026-11-29): the acceptance asserts agreement, not the version.** 205
and 212 assert a literal version, so the next move of the same crate fails
their blocks and needs a spec that carries them. The block below holds for
any later version: one lock entry, one exemption, the two agree, the
criteria are unchanged, and the refused version is absent. The advisory
check itself is the required jobs', which read the live database.

**2026-12-02: ratification.** This pull request flips the spec from
`draft` to `approved`. The flip takes effect only through the owner's
approval of the `review-exception` environment on this pull request's run,
which the gate enforces and which is the ratification of record.
This entry records that mechanism; it is not itself evidence of the
approval.

## Verification

```verify:cli
# 3.1: one lock entry, and it is not the refused version.
test "$(grep -c '^name = "curve25519-dalek"$' Cargo.lock)" = 1
sh -c '! grep -A1 '\''^name = "curve25519-dalek"$'\'' Cargo.lock | grep -qxF '\''version = "5.0.0"'\'''
# 3.2: one exemption, at the locked version, at the same criteria.
test "$(grep -c '^\[\[exemptions\.curve25519-dalek\]\]$' supply-chain/config.toml)" = 1
sh -c 'test "$(grep -A1 '\''^name = "curve25519-dalek"$'\'' Cargo.lock | sed -n 2p)" = "$(grep -A1 '\''^\[\[exemptions\.curve25519-dalek\]\]$'\'' supply-chain/config.toml | sed -n 2p)"'
grep -A2 '^\[\[exemptions\.curve25519-dalek\]\]$' supply-chain/config.toml | grep -qxF 'criteria = "safe-to-deploy"'
```
