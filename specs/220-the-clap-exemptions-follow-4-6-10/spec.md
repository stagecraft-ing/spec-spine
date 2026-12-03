---
id: "220-the-clap-exemptions-follow-4-6-10"
title: "The clap exemptions follow 4.6.10"
status: draft
kind: "tooling"
created: "2026-12-03"
implementation: complete
owner: "The spec-spine Authors"
risk: low
summary: >
  Dependabot's cargo group (#552) moves `clap` from 4.6.9 and `clap_builder`
  from 4.6.7 to 4.6.10. `cargo vet --locked` refuses both, because their
  exemptions name the old versions, so the required `supply-chain` job fails. This spec moves the two
  exemptions to the locked version at unchanged criteria, as specs 212, 213
  and 215 did. Its acceptance asserts that the lock and each exemption agree,
  not the literal version.
extends:
  # 3.1: the two exemptions move to the locked version.
  - { spec: "200-the-dependency-policy-has-an-owner-and-records", unit: { kind: file, path: "supply-chain/config.toml" }, nature: additive }
references:
  - { unit: { kind: file, path: "Cargo.lock" }, role: "the locked tree the records describe" }
---

# 220: The clap exemptions follow 4.6.10

## 1. Purpose

#552 moves `clap` from 4.6.9 and `clap_builder` from 4.6.7 to 4.6.10 in
`Cargo.lock`, patch releases. Spec 200 pins each `cargo vet` exemption to a
version, and the two exemptions named the old locked versions. No imported
audit covers 4.6.10, so `cargo vet --locked` reported both as unvetted and the
required `supply-chain` job failed.

## 2. Territory

- **`supply-chain/config.toml`** (200's): two exemption versions.

## 3. Behavior

### 3.1 The exemptions follow the version

`supply-chain/config.toml` exempts `clap` and `clap_builder` at the locked
version, each as one entry at the same `safe-to-deploy` criteria. No
`Cargo.toml` changes. `cargo vet --locked` reports 51 crates fully audited
and 124 exempted.

## 4. Out of scope

- Replacing either exemption with an audit (200 section 4).
- Any other lock movement.

## 5. Resolved decisions

**D-1 (2026-12-03): the exemptions move rather than audits being added.** A
patch release of crates already trusted by exemption at the same criteria;
205 section 3.3, 212 D-1, 213 D-1 and 215 D-1 are the precedent.

**D-2 (2026-12-03): a spec records a move spec 214 would self-clear.** Spec
214 makes an exemption version move mechanical, but the gate runs the pinned
0.32.0 engine, which predates it, and `couple` refuses the move as `C-001`.
Once a release carrying 214 is the pinned engine, a move like this one needs
no spec.

**D-3 (2026-12-03): the acceptance asserts agreement, not the version.** As
in 213 D-3 and 215 D-2, the block holds for any later version: one lock
entry, one exemption, the two agree, and the criteria are unchanged. On the
base, `main` at `6b4cb35b`, lock and exemptions agree, so the block passes
there as well; what it refuses is the tree Dependabot's commit `0320be96`
produced, where the lock carries 4.6.10 and the exemptions the old versions.
On that tree the block fails at command 3, as 213 D-2 records for #537.

## Verification

```verify:cli
# 3.1: clap_builder has one lock entry and one exemption, and they agree.
test "$(grep -c '^name = "clap_builder"$' Cargo.lock)" = 1
test "$(grep -c '^\[\[exemptions\.clap_builder\]\]$' supply-chain/config.toml)" = 1
sh -c 'test "$(grep -A1 '\''^name = "clap_builder"$'\'' Cargo.lock | sed -n 2p)" = "$(grep -A1 '\''^\[\[exemptions\.clap_builder\]\]$'\'' supply-chain/config.toml | sed -n 2p)"'
grep -A2 '^\[\[exemptions\.clap_builder\]\]$' supply-chain/config.toml | grep -qxF 'criteria = "safe-to-deploy"'
# 3.1: the same for clap.
test "$(grep -c '^name = "clap"$' Cargo.lock)" = 1
test "$(grep -c '^\[\[exemptions\.clap\]\]$' supply-chain/config.toml)" = 1
sh -c 'test "$(grep -A1 '\''^name = "clap"$'\'' Cargo.lock | sed -n 2p)" = "$(grep -A1 '\''^\[\[exemptions\.clap\]\]$'\'' supply-chain/config.toml | sed -n 2p)"'
grep -A2 '^\[\[exemptions\.clap\]\]$' supply-chain/config.toml | grep -qxF 'criteria = "safe-to-deploy"'
```
