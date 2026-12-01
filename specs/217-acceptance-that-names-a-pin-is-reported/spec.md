---
id: "217-acceptance-that-names-a-pin-is-reported"
title: "Acceptance that names a pin as a literal is reported"
status: approved
kind: "tooling"
created: "2026-11-30"
implementation: complete
owner: "The spec-spine Authors"
risk: low
depends_on:
  - "003-conformance-lint"
  - "082-an-amended-acceptance-is-the-one-that-runs"
extends:
  # 3.1 to 3.3 the diagnostic and the pin reader, beside the other L- codes.
  - { spec: "003-conformance-lint", unit: "crates/spec-spine-core/src/lint.rs", nature: additive }
  # 3.5 the four cases.
  - { spec: "046-depends-on-ordinal-monotonicity", unit: "crates/spec-spine-core/tests/lint.rs", nature: additive }
summary: >
  A `## Verification` command that writes the current value of a pin (the
  toolchain channel, the engine pin, the package version) passes until the
  pin moves and then fails, and the corpus repairs that with a new spec that
  carries the whole block. `lint` now reports each live acceptance block that
  names one of those values, as `L-019` at `info`, and says where to read the
  value instead.
---

# 217: Acceptance that names a pin as a literal is reported

## 1. Purpose

An acceptance command such as `grep -q '^required_version = "=0.32.0"$'
spec-spine.toml` states two things at once: that the configuration carries an
exact pin, which is the requirement, and that the pin is 0.32.0, which is
true only until the next release. When the pin moves the command fails, the
amended spec cannot be edited (spec 037), and the repair is a new spec that
declares `amends_verification` and carries the block with the number changed
(spec 082).

That cost is measured in this corpus. On the day this is filed, spec 211
holds a block carried through fourteen predecessors, and five of its commands
name `0.32.0`. Each of the last five releases was a spec whose acceptance
change was those literals. This spec makes that cost visible before a block
is written, so a new block reads the value from its source and asserts
agreement.

## 2. Territory

- **`crates/spec-spine-core/src/lint.rs`** (003's): the `L-019` pass, the pin
  reader and the token match.
- **`crates/spec-spine-core/tests/lint.rs`** (046's): the cases in 3.5.

## 3. Behavior

### 3.1 The pins

`lint` reads three values from the repository it is linting:

| Pin | Source |
|---|---|
| the toolchain channel | `rust-toolchain.toml`, `toolchain.channel` |
| the engine pin | `[meta] required_version`, with one leading comparator (`=`, `^`, `~`, `>=`, `<=`, `>`, `<`) removed |
| the package version | the root `Cargo.toml`, `workspace.package.version`, else `package.version` |

A value counts only when it is a dotted number of two or more groups
(`1.100.1`, `0.32.0`, `1.92`). A file that is absent or does not parse, a
missing key and a named channel such as `stable` contribute no pin. A floor
such as `>=0.32.0` is a pin on the same terms as an exact one, because a
command that names it fails when the floor moves; a requirement of more than
one comparator is not a dotted number and contributes none. Two
sources carrying the same value are one pin, named for the first source in
the table's order. A repository with no pin gets no diagnostic.

`rust-version` is not a pin: it is a promise to consumers and moves by
decision.

### 3.2 The block that is judged

Only a block that `verify` would run is read: the spec's own `verify:cli`
commands, as `plan_from_markdown` returns them, so a comment and a block
under another tag are not commands. A spec is skipped when its status is
`superseded` or `retired`, or when a live spec holds its acceptance through
`amends_verification` (spec 082 3.2). Those blocks cannot fail on a pin move,
because nothing runs them.

### 3.3 The match

A command names a pin when the value appears in it as a whole token, written
plainly (`0.32.0`) or with its dots escaped for a pattern (`0\.32\.0`, and
the doubled-backslash form a quoted shell string needs). A token is bounded:
the character before is not a digit or a dot, and what follows is not a
digit or a further `.<digit>` group in any of the three spellings. `10.32.0`,
`0.32.01`, `0.32.0.1` and `0\.32\.0\.1` do not name `0.32.0`.

### 3.4 The diagnostic

One `L-019` per spec and pin, at `info`, located at the spec's `spec.md`. It
names the spec, the pin, its value, the number of commands and the source to
read instead. `info` is deliberate: `lint --fail-on-warn` is in every
adopter's gate, and a new warning would turn an engine upgrade into a red
gate over text that passes today. `--fail-on-info` makes it binding where an
adopter wants that.

The diagnostic is advisory about one cost and decides nothing else. A literal
that is not one of the three pins (a profile revision, a schema version, a
dependency's version) is not reported.

### 3.5 Tests

In `tests/lint.rs`, over a repository pinned three ways:

- each pin named plainly or as an escaped pattern is one diagnostic, with the
  command count, at `info`;
- a command that reads the value from its source, the near-miss tokens of
  3.3 and a `rust-version` literal are silent;
- a block held by another spec and a retired spec's block are silent, and
  the same literal in the holder is reported once, against the holder;
- a repository with no pin, and one whose channel is `stable`, are silent.

## 4. Out of scope

- **Restating spec 211's block.** The five commands this diagnostic finds
  here are restated as agreement assertions by a separate spec, which
  carries the block one last time for this reason and merges first (D-5).
- **Raising the severity.** A warning is the next step once the adopters'
  corpora are clean; it is a decision for each of them.
- **Other pin files and other literals.** `.nvmrc`, `.python-version`, a
  profile revision and a schema version are small additions on the same
  terms when one of them is shown to cost a spec.
- **Folding a carry chain.** A block carried through many specs keeps a
  dated note in each of them. Compressing that record is a `compact` (spec
  096) question and is not changed here.

## 5. Resolved decisions

**D-1 (2026-11-30): the pins are read, not configured.** A list of patterns
in `spec-spine.toml` would need a new key, and `Config` denies unknown
fields, so no released engine could read a repository that set it. The three
sources are the ones a toolchain move and a release change, and each is read
from the file that states it.

**D-2 (2026-11-30): `info`, with no flag.** A lint that is off by default is
not read. `info` prints in every `lint` run and fails only a gate that asks
for `--fail-on-info`.

**D-3 (2026-11-30): one diagnostic per spec and pin.** A carried block names
the same value in several commands; one line with the count says what to
change without repeating itself.

**D-4 (2026-11-30): owner items.** The owner directed this work on
2026-11-29 as part of removing the per-release ceremony. Ratification remains
the owner's act. The diagnostic reaches this repository's own gate when a
release carries it and the engine pin moves.

**D-5 (2026-11-30): this corpus is such a gate, so the restatement lands
first.** Spec 051's acceptance runs `lint --fail-on-info` here, and the
diagnostic reports spec 211's block. The merge queue refused this change for
that reason on 2026-11-30. The change that restates the block merges before
this one, after which the corpus has no finding.

**2026-11-30: ratification.** This pull request flips the spec from
`draft` to `approved`. The flip takes effect only through the owner's
approval of the `review-exception` environment on this pull request's run,
which the gate enforces and which is the ratification of record.
This entry records that mechanism; it is not itself evidence of the
approval.

## Verification

```verify:cli
# 3.1 to 3.4: the diagnostic, its silence, the judged block and the unpinned repository.
sh -c 'cargo test -p spec-spine-core --locked --test lint -- --exact l019_names_each_pin_an_acceptance_block_states_as_a_literal l019_is_silent_for_agreement_and_for_near_miss_tokens l019_judges_the_block_that_runs l019_is_silent_where_nothing_is_pinned 2>&1 | grep -q "test result: ok. 4 passed; 0 failed"'
grep -qF '"L-019"' crates/spec-spine-core/src/lint.rs
```
