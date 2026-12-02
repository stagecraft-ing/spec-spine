---
id: "214-a-pin-move-is-mechanical"
title: "A pin move is mechanical: the toolchain, the engine pin and vet exemption versions self-clear"
status: approved
kind: "tooling"
created: "2026-11-29"
implementation: complete
owner: "The spec-spine Authors"
risk: high
depends_on:
  - "005-coupling-gate"
  - "027-cargo-workflow-dependency-waiver"
amends:
  # 027 3.4 and 3.5 name three manifest classes as the whole set the
  # mechanical waiver understands. 3.1 to 3.3 below add three pin files, which
  # changes what `auto_waive_dependency_only` clears for every adopter that
  # has it on.
  - "027-cargo-workflow-dependency-waiver"
amends_sections: ["3"]
extends:
  # 3.1 to 3.3 the three checkers and the dispatch, beside 027's classifiers.
  - { spec: "005-coupling-gate", unit: "crates/spec-spine-core/src/dep_only.rs", nature: additive }
  # 3.4 the pre-filter admits the pin files through `is_dependency_manifest`.
  - { spec: "005-coupling-gate", unit: "crates/spec-spine-cli/src/cmd_couple.rs", nature: additive }
  # 3.6 the end-to-end cases.
  - { spec: "005-coupling-gate", unit: "crates/spec-spine-cli/tests/couple.rs", nature: additive }
  # The new public functions, beside 027's.
  - { spec: "057-the-docs-name-what-adopters-derived", unit: "docs/api.md", nature: additive }
  # The re-exports of the new functions, beside 027's.
  - { spec: "005-coupling-gate", unit: "crates/spec-spine-core/src/lib.rs", nature: additive }
references:
  - { unit: { kind: file, path: "rust-toolchain.toml" }, role: "a pin file of this repository" }
  - { unit: { kind: file, path: "spec-spine.toml" }, role: "a pin file of this repository" }
  - { unit: { kind: file, path: "supply-chain/config.toml" }, role: "a pin file of this repository" }
summary: >
  The mechanical auto-waiver clears a change whose every path is a dependency
  version move in `package.json`, `Cargo.toml` or a workflow. Three other
  files carry a pin whose move is the same kind of change and is refused
  today whenever a spec owns the file: `rust-toolchain.toml` (the channel),
  `spec-spine.toml` (`[meta] required_version`) and cargo-vet's
  `supply-chain/config.toml` (the version of an existing exemption). This spec
  adds a fail-closed checker for each. A pin move in one of them, alone or
  beside the existing classes, self-clears under the existing opt-in flag;
  every other edit to the same file still refuses.
---

# 214: A pin move is mechanical

## 1. Purpose

Specs 005 and 027 let a dependency version move through the coupling gate
without a spec, because the move changes no behavior a spec states. The rule
stops at three manifest classes. A repository that gives its toolchain file,
its engine configuration or its cargo-vet records an owning spec then needs a
spec amendment, or an owner waiver, for a change of exactly the same kind:

- a toolchain bump edits one string, `[toolchain] channel`;
- an engine upgrade edits one string, `[meta] required_version`;
- a dependency bump that an exemption covers edits one string per crate, the
  exemption's `version`.

In this repository `supply-chain/` is spec 200's, and specs 212 and 213 were
filed to move exemption versions after a dependency move had already merged.
An adopter that claims `rust-toolchain.toml` cannot bump its compiler without
amending the owning spec. None of these moves is a decision about behavior,
and each one is checkable: the base and head documents either differ only at
the pin or they do not.

This is one part of a larger correction. The acceptance side (a spec that
asserts a literal version fails when the version moves) and the release bump
are named in section 4 and are not changed here.

## 2. Territory

- **`crates/spec-spine-core/src/dep_only.rs`** (005's, extended by 027): three
  checkers, three path predicates and three dispatch arms.
- **`crates/spec-spine-core/src/lib.rs`**: the re-exports.
- **`crates/spec-spine-cli/src/cmd_couple.rs`**: a comment; the pre-filter
  already calls `is_dependency_manifest`.
- **`crates/spec-spine-cli/tests/couple.rs`**: the end-to-end cases.
- **`docs/api.md`**: the new signatures.

## 3. Behavior

A pin file is recognized by name, in any directory. For each, base and head
are parsed as TOML table documents and compared structurally. Exactly one
kind of path may differ, and only from a string to a string. A parse failure
on either side, a non-table document, a key or array element present on one
side only, and any other difference refuse the waiver. A formatting-only or
comment-only change clears, as it does for 027's classes: it alters no
governed fact.

### 3.1 `rust-toolchain.toml`: the channel

Only `toolchain.channel` may differ. A change to `components`, `targets` or
`profile` refuses, and so does a channel added or removed. The extensionless
`rust-toolchain` file is not recognized: in its common form it is not TOML,
and a file the checker cannot parse is never waived.

### 3.2 `spec-spine.toml`: the engine pin

Only `meta.required_version` may differ. Every other key of the configuration
decides what the gate governs (the bypass list, the ownership ratchet, the
hashed inputs, this flag itself), so a pin move carrying any other edit
refuses. A pin added where there was none, or removed, refuses: introducing
or dropping the requirement is a decision, moving it is not.

### 3.3 `supply-chain/config.toml`: exemption versions

Only `exemptions.<crate>[i].version` may differ, for exemptions present on
both sides: the same crates, the same number of entries per crate, in the
same order, with `criteria` and every other field equal. Refused:

- an exemption added or removed, for a new crate or as a second entry;
- a `criteria` change, alone or with a version move;
- any change under `[cargo-vet]`, `[imports.*]` or `[policy.*]`.

The file is recognized at cargo-vet's default store path,
`supply-chain/config.toml`, in any directory. `supply-chain/imports.lock` and
`supply-chain/audits.toml` are not pin files (D-2).

### 3.4 The whole-diff rule is unchanged (amends 027 3.4)

The waiver still fires only when every non-bypassed changed path qualifies in
its own class, at the merge base and head, in git-diff mode. The set of
classes is now six. A change that moves a dependency in `Cargo.toml`, its
exemption in `supply-chain/config.toml`, the toolchain channel and the engine
pin together clears iff each file qualifies; one non-qualifying path sinks
the whole waiver and the drift is reported unwaived.

### 3.5 Config, freshness and report shape (amends 027 3.5)

No new configuration key. `[coupling] auto_waive_dependency_only` covers the
six classes. An adopter with the flag on gains the three pin files with the
engine release that carries this spec (D-1).

No hash projection is added. 060 and 192 project a workflow and a package
manifest so that a Dependabot bump leaves the ledger fresh, because the bot
cannot re-index its own pull request. A pin move is authored by a person or
by Statecraft, both of which regenerate: where a repository lists a pin file
in `[index] extra_hashed_inputs`, as this one lists `spec-spine.toml` and
`supply-chain/*.toml`, the move restales `inputs.json` and the same change
commits the regenerated record. `check` still refuses a stale tree.

The report shape is unchanged. The waiver reason names the six classes.

### 3.6 Tests

Unit, in `dep_only.rs`: for each pin file, the move clears, an unchanged and
a comment-only document clear, and each refusal in 3.1 to 3.3 is one named
case. The path predicates are asserted for the accepted and the near-miss
shapes. The dispatch clears a diff of all four files and refuses when one of
them carries another edit or when `imports.lock` is in the diff.

End to end, in `couple.rs`, on a repository whose three pin files are claimed
by a spec: one change moving a dependency, its exemption, the channel and the
engine pin exits 0 and reports `auto-waived`; a criteria change, a component
change and a coupling key added beside the pin each exit 1; an exemption
move with an `imports.lock` change exits 1.

## 4. Out of scope

- **Acceptance that asserts a literal.** A `## Verification` block that greps
  an exact version fails when the version moves, and the corpus answers with
  an amending spec that carries the block (49 specs declare
  `amends_verification` on the day this is filed). That is the larger cost
  and it needs a rule about what acceptance may assert, which is its own
  spec.
- **The release bump.** A release moves `[workspace.package] version`, which
  027 refuses on purpose.
- **A new exemption.** Trusting a crate for the first time is a decision.
- **`rust-version` (the MSRV).** It is a promise to adopters, not a pin.
- **Other ecosystems' pin files** (`.nvmrc`, `.python-version`,
  `.tool-versions`). Each is a small addition on the same terms when an
  adopter needs it.

## 5. Resolved decisions

**D-1 (2026-11-29): the existing flag covers the new classes.** 027 3.5 made
the same choice for cargo and workflows: the flag is opt-in and fail-closed,
and a repository that wants its dependency versions waived wants its pins
waived on the same terms. A second key would also be unreadable by every
released engine (`Config` denies unknown fields), so this repository could
not set it until after the release that introduced it.

**D-2 (2026-11-29): `imports.lock` is not a pin file.** It records audits
published by third parties, and `cargo vet --locked` reads it without
fetching. A pure function of base and head cannot tell a refreshed record
from an authored one, so a waived edit would let a forged audit through the
gate. It stays under its owning spec. It becomes admissible if a required
job proves the committed file equals what the declared imports serve; that
job is a managed-workflow change and is not proposed here.

**D-3 (2026-11-29): an exemption move at unchanged criteria clears.** 205 3.3
and 213 D-1 set the precedent in this repository: a version move of a crate
already trusted by exemption moves the exemption at the same criteria. The
coupling gate asks whether the owning spec has something to say, and it does
not. Whether the new version is acceptable is `cargo vet`'s and the
reviewer's question, and both still run.

**D-4 (2026-11-29): owner items.** This spec changes what the gate clears,
which `AGENTS.md` reserves to the owner. The owner directed the work on
2026-11-29; ratification remains the owner's act. The change reaches this
repository's own gate only when a release carries it and the engine pin
moves, because the managed gate runs the pinned release.

**2026-12-01: ratification.** This pull request flips the spec from
`draft` to `approved`. The flip takes effect only through the owner's
approval of the `review-exception` environment on this pull request's run,
which the gate enforces and which is the ratification of record.
This entry records that mechanism; it is not itself evidence of the
approval.

## Verification

```verify:cli
# 3.1 to 3.3: each pin file clears its pin and refuses everything else.
sh -c 'cargo test -p spec-spine-core --locked --lib -- --exact dep_only::tests::toolchain_channel_move_is_pin_only dep_only::tests::toolchain_other_edits_are_not dep_only::tests::engine_pin_move_is_pin_only dep_only::tests::engine_config_other_edits_are_not dep_only::tests::vet_exemption_version_move_is_pin_only dep_only::tests::vet_other_edits_are_not dep_only::tests::pin_file_path_shapes 2>&1 | grep -q "test result: ok. 7 passed; 0 failed"'
# 3.4: the classes mix, and one bad file sinks the waiver.
sh -c 'cargo test -p spec-spine-core --locked --lib -- --exact dep_only::tests::waiver_mixes_pin_files_with_manifests 2>&1 | grep -q "test result: ok. 1 passed; 0 failed"'
# 3.6: end to end through the gate.
sh -c 'cargo test -p spec-spine-cli --locked --test couple -- --exact a_pin_move_across_every_class_auto_waives a_pin_file_edit_that_is_not_a_pin_move_still_drifts an_imports_lock_change_refuses_the_waiver 2>&1 | grep -q "test result: ok. 3 passed; 0 failed"'
grep -qF 'vet_exemption_versions_only_change' docs/api.md
```
