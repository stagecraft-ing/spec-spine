---
id: "216-the-pinned-toolchain-follows-stable"
title: "The pinned toolchain follows the newest stable release"
status: draft
kind: "tooling"
created: "2026-11-29"
implementation: complete
owner: "The spec-spine Authors"
risk: low
depends_on:
  - "135-the-toolchain-floor-and-dependencies-are-checked"
establishes:
  - "rust-toolchain.toml"
extends:
  # 3.3: two findings the newer clippy raises, fixed without a behavior change.
  - { spec: "096-compaction-is-a-verb-not-a-session", unit: "crates/spec-spine-core/src/compact.rs", nature: additive }
  - { spec: "165-digest-guarded-edit-plans", unit: "crates/spec-spine-core/src/edit_plan.rs", nature: additive }
  # 3.2: the one sentence that names the channel.
  - { spec: "105-governed-scope-is-enabled-here", unit: "CLAUDE.md", nature: additive }
  # 3.4: the pin file joins the hashed inputs and the governed scope.
  - { spec: "105-governed-scope-is-enabled-here", unit: "spec-spine.toml", nature: additive }
references:
  - { unit: { kind: file, path: "Cargo.toml" }, role: "declares the floor, which does not move" }
summary: >
  `rust-toolchain.toml` pinned 1.92.0 while stable reached 1.100.1, and no
  spec owned the file or said when the pin moves. This spec claims it, moves
  the channel to 1.100.1, and states the rule: the pin is an exact stable
  release and follows the newest one; the floor adopters build with
  (`rust-version`, spec 135) is a separate promise and does not move with
  it. Two findings the newer clippy raises are fixed with no behavior
  change. The acceptance asserts the pin's form and that the documents agree
  with it, not the version.
---

# 216: The pinned toolchain follows the newest stable release

## 1. Purpose

Two versions describe this workspace's compiler. `rust-version` in
`Cargo.toml` is the floor an adopter running `cargo install` may rely on;
spec 135 owns it and CI builds and tests there. `rust-toolchain.toml` is the
exact compiler this repository's own CI and sessions use. Nothing owned the
second, so it stayed at 1.92.0 for eight stable releases, and the family's
repositories drifted to four different pins.

A stale pin costs twice: the lints and fixes of newer releases never run
here, and an upstream crate that needs a newer cargo cannot be built at all.

## 2. Territory

- **`rust-toolchain.toml`**: claimed here; it had no owner.
- **`CLAUDE.md`**: the sentence naming the channel.
- **`spec-spine.toml`**: one entry in each of two lists (3.4).
- **`crates/spec-spine-core/src/compact.rs`**,
  **`crates/spec-spine-core/src/edit_plan.rs`**: one lint finding each.

## 3. Behavior

### 3.1 The pin is exact and follows stable

`[toolchain] channel` names one stable release in full (`major.minor.patch`),
never a moving channel such as `stable`, so a build is reproducible from the
commit. The pin moves to the newest stable release when one is published.
The move is one change: the channel, the documents that name it, and any
fix the new release's `clippy -D warnings` or `fmt --check` requires. It
needs no new spec: where the move edits nothing but the channel it is a pin
move (spec 214), and where it requires a source fix that fix is declared by
whoever makes it.

On the day this is filed the newest stable release is 1.100.1.

### 3.2 The floor does not move with the pin

`rust-version` stays what spec 135 measured. Raising it is a decision about
which adopters can build the crates, and it is made on its own evidence.
The floor job keeps building and testing at `rust-version`, so a pin move
cannot silently start requiring a newer language.

### 3.3 The move to 1.100.1

`clippy` 1.100 raises two findings under `-D warnings`, both fixed with the
form it suggests and no behavior change: a `loop` with a leading `let else
break` in `compact.rs` becomes `while let`, and a reversed `sort_by` in
`edit_plan.rs` becomes `sort_by_key` over `Reverse`. Both forms build at the
floor. `fmt --check` reports nothing. cargo 1.100 also warns that
`package.homepage` repeats `package.repository`; it is a warning, the field
is published metadata, and it is left alone (section 4).

### 3.4 The pin file is hashed and governed

`rust-toolchain.toml` joins `[index] extra_hashed_inputs`, so a move restales
the inputs record, and `[coverage] governed_scope`, so an unclaimed change to
it is a `C-002` refusal. This spec's `establishes` is the claim.

## 4. Out of scope

- Raising `rust-version`.
- Removing `package.homepage`.
- Automating the move. A managed profile can open the change when a release
  is published; that belongs to the profile.
- The other repositories of the family. Each takes the same rule in its own
  corpus.

## 5. Resolved decisions

**D-1 (2026-11-29): the acceptance asserts form and agreement.** A block
asserting `1.100.1` would fail at the next release and need a spec to carry
it. The block below holds for every later pin: the channel is an exact
release, it is not below the floor, and `CLAUDE.md` names the same channel.

**D-2 (2026-11-29): the owner directed the family to the newest stable
toolchain** on 2026-11-29. This spec is that direction for this repository.

## Verification

```verify:cli
# 3.1: the channel is one exact release.
grep -qE '^channel = "[0-9]+\.[0-9]+\.[0-9]+"$' rust-toolchain.toml
# 3.2: the pin is not below the floor (compared as major.minor).
sh -c 'pin=$(sed -n "s/^channel = \"\([0-9]*\)\.\([0-9]*\)\..*/\1 \2/p" rust-toolchain.toml); floor=$(sed -n "s/^rust-version = \"\([0-9]*\)\.\([0-9]*\).*/\1 \2/p" Cargo.toml); set -- $pin $floor; test "$1" -gt "$3" || { test "$1" -eq "$3" && test "$2" -ge "$4"; }'
# 3.1: CLAUDE.md names the channel the file pins.
sh -c 'grep -qF "(channel \`$(sed -n "s/^channel = \"\(.*\)\"$/\1/p" rust-toolchain.toml)\`)" CLAUDE.md'
# 3.4: the pin file is a hashed input and in the governed scope.
test "$(grep -c '^  "rust-toolchain.toml",$' spec-spine.toml)" = 2
# 3.3: the workspace is clean under the pinned clippy.
cargo clippy --workspace --all-targets --locked -- -D warnings
```
