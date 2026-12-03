---
id: "219-writing-planned-territory-is-not-an-authority-change"
title: "Writing planned territory is not an authority change"
status: draft
kind: "tooling"
created: "2026-12-03"
implementation: pending
owner: "The spec-spine Authors"
risk: high
depends_on:
  - "063-planned-territory-is-declared-not-inferred"
  - "071-a-change-is-classified-under-the-bases-rules"
  - "108-a-work-scope-is-declared"
  - "130-a-planned-claim-ends-at-completion"
  - "142-a-relocation-is-proven"
amends:
  # 3.2 to 3.4: 071's class table gains `fulfilled`, and both clauses of its
  # `authority` row stop applying to the two changes 3.2 and 3.3 name.
  - "071-a-change-is-classified-under-the-bases-rules"
  # 3.5: 108's three findings read a planned claim as a claim.
  - "108-a-work-scope-is-declared"
# One flat list for both targets: 3.3 is the class table in 071 and the
# findings table in 108; 3.4 is 071's per-class detail.
amends_sections: ["3.3", "3.4"]
extends:
  # 3.2 to 3.4 the classification, the class and its detail.
  - { spec: "071-a-change-is-classified-under-the-bases-rules", unit: "crates/spec-spine-core/src/delta.rs", nature: additive }
  - { spec: "071-a-change-is-classified-under-the-bases-rules", unit: "crates/spec-spine-types/src/delta.rs", nature: additive }
  - { spec: "071-a-change-is-classified-under-the-bases-rules", unit: "crates/spec-spine-cli/src/cmd_delta.rs", nature: additive }
  # 3.7 the delta cases, in the library and at the verb.
  - { spec: "071-a-change-is-classified-under-the-bases-rules", unit: "crates/spec-spine-core/tests/delta.rs", nature: additive }
  - { spec: "071-a-change-is-classified-under-the-bases-rules", unit: "crates/spec-spine-cli/tests/cli.rs", nature: additive }
  # 3.4, 3.5 the delta axis and the read axis each move one MINOR.
  - { spec: "071-a-change-is-classified-under-the-bases-rules", unit: "crates/spec-spine-types/src/version.rs", nature: additive }
  - { spec: "071-a-change-is-classified-under-the-bases-rules", unit: "crates/spec-spine-types/tests/dtos.rs", nature: additive }
  # 3.5 the evaluation and its rendering.
  - { spec: "108-a-work-scope-is-declared", unit: "crates/spec-spine-core/src/scope.rs", nature: additive }
  - { spec: "108-a-work-scope-is-declared", unit: "crates/spec-spine-cli/src/cmd_scope.rs", nature: additive }
  # 3.7 the scope cases.
  - { spec: "108-a-work-scope-is-declared", unit: "crates/spec-spine-core/tests/scope.rs", nature: additive }
  # 3.6 the adopter guidance, the verb reference and the version history.
  - { spec: "057-the-docs-name-what-adopters-derived", unit: "docs/specify-first.md", nature: additive }
  - { spec: "057-the-docs-name-what-adopters-derived", unit: "docs/schema-versioning.md", nature: additive }
  - { spec: "071-a-change-is-classified-under-the-bases-rules", unit: "docs/cli-reference.md", nature: additive }
references:
  - { unit: { kind: file, path: "specs/063-planned-territory-is-declared-not-inferred/spec.md" }, role: "section 3: the `planned` flag, its collisions and its two lint codes, all unchanged here" }
  - { unit: { kind: file, path: "specs/130-a-planned-claim-ends-at-completion/spec.md" }, role: "section 3.1: the flag holds a claim open only until `implementation: complete`" }
obligations:
  - id: "R-1"
    kind: requirement
    text: "The only authored form of a claim on a path that does not exist yet is spec 063's `planned: true`; no second marker is added and no lifecycle state admits an unmarked claim."
    anchor: "3-1-the-authored-form-does-not-change"
  - id: "R-2"
    kind: requirement
    text: "A path added under a file or directory unit that a live, incomplete spec plans at the merge base, and owned at head by exactly the base's owners and those planners, is classed `fulfilled` and not `authority`."
    anchor: "3-2-a-path-written-under-a-planned-claim"
  - id: "R-3"
    kind: requirement
    text: "A `spec.md` whose edges differ from the merge base only by `planned` flags removed from units the head tree resolves is classed `fulfilled` and not `authority`."
    anchor: "3-3-a-flag-dropped-from-a-unit-that-is-written"
  - id: "R-4"
    kind: requirement
    text: "Every `fulfilled` change names the planning specs or the units whose flag was dropped, and `fulfilled` is not a class `priorPolicy` lists."
    anchor: "3-4-the-class-and-its-detail"
  - id: "R-5"
    kind: requirement
    text: "A scope evaluation reports the specs that plan a declared path beside its owners, and raises its three findings over owners and planners together."
    anchor: "3-5-a-scope-reads-a-planned-claim-as-a-claim"
  - id: "I-1"
    kind: invariant
    text: "No change that is `authority` under spec 071 as amended by spec 142 loses that class except the two changes R-2 and R-3 name, and no change gains it."
    anchor: "3-4-the-class-and-its-detail"
  - id: "V-1"
    kind: verification
    text: "Each rule is asserted with the fulfilled case and with every near case that keeps `authority`: an unmarked claim, a completed spec, a second owner at head, a unit kind with no path, a flag added, and a flag dropped from a unit that does not resolve."
    anchor: "verification"
    inputs:
      - "crates/spec-spine-core/tests/delta.rs"
      - "crates/spec-spine-core/tests/scope.rs"
      - "crates/spec-spine-cli/tests/cli.rs"
      - "crates/spec-spine-types/tests/dtos.rs"
intent:
  goal: "A spec that declared territory before it was written is implemented by a change whose delta report carries no class a consumer must judge under prior policy for that reason."
  non_goals:
    - "a second marker or a lifecycle-inferred claim: `planned: true` is the authored form (3.1)"
    - "deciding how a consumer reads `fulfilled`: the report names it and stops (3.4)"
    - "any change to `compile`, `index`, `lint`, `check`, `couple` or `index coverage`"
summary: >
  A spec can already claim a path that does not exist: spec 063's
  `planned: true`, bounded at completion by spec 130. What it cannot do is be
  implemented without an authority change. `delta` classes every file written
  under the planned unit as `authority`, because the base index holds no owner
  for it, and classes the spec's own `spec.md` as `authority` when the flag is
  dropped, which `lint` requires once the unit resolves. A consumer that
  refuses to accept an authority change on a candidate's own suite therefore
  refuses every implementation of ratified, planned territory. This spec adds
  one `delta` class, `fulfilled`, for exactly those two changes, proven against
  the merge base's own declaration, and lets `scope evaluate` read a planned
  claim as a claim. The flag, its collisions, its lint codes and every gate
  verdict are unchanged.
---

# 219: Writing planned territory is not an authority change

## 1. Purpose

A consumer that ratifies a spec and then has an unattended session implement
it needs the territory declared at ratification. statecraft-cli's acceptance
does not accept, on a candidate's own suite, a change `delta` classes
`authority`, so an ownership edge the candidate adds is an edge no unattended
run can land. Its spec 082 owns a new crate and says so only in prose, because
"the gate refuses a claim on a directory that does not exist yet".

That measurement used an unmarked claim, as the one spec 130 section 1 records
did. The declaration exists. Measured on 2026-12-03 with 0.32.0 at `6b4cb35b`,
in a scratch Cargo workspace with `require_ownership = true` and one spec
establishing `{ kind: directory, path: "crates/later/" }`, which is not on
disk:

| Claim | Spec | `compile`, `lint` | `index` records | `check`, `index check` | with `--fail-on-unresolved` | `couple`, `delta` |
|---|---|---|---|---|---|---|
| unmarked | in flight: `pending` or `in-progress`, or `draft` and not `complete` | 0, silent | `W-001` | 0 | 1 | run |
| unmarked | not in flight: `complete`, or `approved` with no `implementation` | 0, silent | `I-007` | 1 | 1 | 1, refused |
| `planned: true` | `draft` or `approved`, not `complete` | 0, silent | nothing | 0 | 0 | run |
| `planned: true` | `complete` | `lint` 1, `L-011` | `I-007` | 1 | 1 | 1, refused |

The first two rows are spec 023's tiers over the in-flight window specs 038
and 041 define, and the refusal is spec 044's flag. The last two are specs 063
and 130: `registry plan` and `index coverage` list the unit as planned, and
`registry show --json` carries `planned: true` on it. A spec can be ratified
with its territory declared today, and a mistyped path is still `W-001`,
because nobody marked it.

What fails is the change that writes it. Three candidates against the base
whose spec is `approved`, `pending` and plans the directory, each adding
`crates/later/Cargo.toml` and `crates/later/src/lib.rs`:

| Candidate | `lint --fail-on-warn` | `couple` | `delta` |
|---|---|---|---|
| code only | 1, `L-012` | 1, `C-001` | both files `authority, implementation` |
| code, `implementation: complete`, flag kept | 1, `L-011` and `L-012` | 0 | both files `authority, implementation`; `spec.md` `lifecycle` |
| code, `implementation: complete`, flag dropped | 0 | 0 | both files `authority, implementation`; `spec.md` `authority, lifecycle` |

Every candidate carries `authority`, and the only one the gate accepts carries
it twice:

- **The files.** Spec 071 section 3.3 classes a path `authority` when its
  owner set differs between base and head. Spec 063 section 3.2 keeps a
  planned unit out of the index, so the base owner set is empty and the head
  owner set is the planning spec. The report reads `baseOwners: []`,
  `headOwners: ["001-later"]`, the same shape as a transfer nobody approved,
  for ownership the base's corpus declared.
- **The flag.** `L-012` requires the flag to be dropped once the unit
  resolves, and `L-011` refuses completion with it. Spec 071 compares edge
  items as parsed, so the same unit with and without `planned` is one edge
  removed and one added.

A file added inside a directory that already exists is not affected: the
resolved directory claim covers it at the base.

## 2. Territory

No new files.

- `crates/spec-spine-core/src/delta.rs`, `crates/spec-spine-types/src/delta.rs`
  and `crates/spec-spine-cli/src/cmd_delta.rs` (071's): the two rules, the
  class and its detail.
- `crates/spec-spine-core/src/scope.rs` and
  `crates/spec-spine-cli/src/cmd_scope.rs` (108's): the planners of a declared
  path.
- `crates/spec-spine-types/src/version.rs` and its pin test in
  `crates/spec-spine-types/tests/dtos.rs`: the delta and read axes.
- `crates/spec-spine-core/tests/delta.rs`, `crates/spec-spine-core/tests/scope.rs`
  and `crates/spec-spine-cli/tests/cli.rs`: the cases in 3.7.
- `docs/specify-first.md`, `docs/cli-reference.md` and
  `docs/schema-versioning.md`.

**This spec `amends` 071.** Its section 3.3 says `authority` applies to "a
`spec.md` whose typed edges or `depends_on` changed; or any path whose owner
set differs between base and head". Sections 3.2 and 3.3 below take one change
out of each clause, and section 3.4 adds a class to the table and a detail to
071 section 3.4.

**This spec `amends` 108.** Its section 3.3 raises `S-001` for a path "no spec
owns" and `S-002` for a path "owned by a spec other than `ownSpec`". Section
3.5 below makes both read a planned claim as a claim.

**It does not amend 063 or 130.** Spec 063 section 3.2 says a planned unit
contributes no `ResolvedLocation` and no `TraceMapping`, and that no authority
query may resolve to it. That holds: the index still records nothing for a
planned unit, `baseOwners` is still what the base index says, and a scope
entry's `owners` is still what the committed index says. The planners are
reported under their own member in both documents. The flag's grammar, its
collisions (`V-015` to `V-017`), `L-011`, `L-012` and the completion bound are
untouched.

**It does not amend 142**, which added `relocation` to the same table. This
spec adds a class beside it on the same terms.

## 3. Behavior

### 3.1 The authored form does not change

A spec declares a path that does not exist yet by marking the unit
`planned: true` in its object form (spec 063 section 3.1), on any owning edge.
`spec-spine` MUST NOT accept a second marker for the same state, and MUST NOT
admit an unmarked claim on a missing path because of the claiming spec's
`status` or `implementation`.

Everything spec 063 and spec 130 decide about the flag stands:

- An unmarked claim on a missing path is `W-001` while its spec is in flight
  and the unit kind's `I-0xx` error otherwise. A mistyped path is unmarked.
- A planned unit produces no diagnostic until its spec says
  `implementation: complete`, and the kind's error from then on.
- Two specs planning one unit, a spec planning a unit another spec owns, and
  an `extends` edge naming a planned unit are `V-015`, `V-016` and `V-017`.
- A planned unit that resolves is `L-012`, and one on a complete spec is
  `L-011`.

### 3.2 A path written under a planned claim

For a changed path that is absent at the merge base and present at head, the
**planners** are the specs that, in the merge base's corpus:

1. have `status` `draft` or `approved`;
2. do not have `implementation: complete`;
3. declare, on an owning edge, a unit marked `planned: true` of kind `file` or
   `directory`;
4. whose path covers the changed path by the rule a resolved claim uses: the
   same path, or a subtree that contains it.

No supersedes transfer is applied to a planner.

When the planners are not empty, and the head owner set equals the base owner
set together with the planners, the path MUST carry `fulfilled`, and the
owner-set clause of `authority` MUST NOT apply to it. Both owner sets are the
ones spec 071 section 3.2 already computes.

In every other case the path is classed as today. In particular a path stays
`authority` when the base claim was unmarked, when the planning spec was
`complete`, `superseded` or `retired` at the base, when any spec other than
the base's owners and planners owns the path at head, when a planner does not
own it at head, and when the only planned unit that would reach it is a
`symbol`, `section`, `crate` or `module`.

Every other class the path carries is unchanged: a fulfilled source file is
`fulfilled, implementation`.

### 3.3 A flag dropped from a unit that is written

For a `spec.md` present on both sides, compare its typed edges and
`depends_on` twice: as parsed, and with `planned` cleared on every unit
(`Unit::subject`).

When the edges differ as parsed and are equal with the flag cleared, and every
unit that differs carried the flag at the merge base and does not at head, and
the head tree resolves each of those units for that spec to at least one
location, the `spec.md` MUST carry `fulfilled`, and the edge clause of
`authority` MUST NOT apply to it. The head tree is the one spec 071 section
3.2 already indexes under the base's configuration. This holds for a unit of
any kind.

In every other case the edge clause applies as today, with `edgesAdded` and
`edgesRemoved` computed over the items as parsed. In particular a `spec.md`
stays `authority` when a unit gains the flag, when a flag is dropped from a
unit the head tree does not resolve, and when any edge differs in anything
besides the flag.

A lifecycle change in the same `spec.md` is still `lifecycle`, and a body
change is still `requirement`.

### 3.4 The class and its detail

`fulfilled` is the thirteenth class. It is not one of the classes spec 071
section 3.5 lists, so it does not by itself set `priorPolicy.required`. The
declaration it rests on is in the merge base's corpus and is read under the
merge base's configuration, which is the condition spec 071 sets for every
other fact the report states.

A change that carries `fulfilled` MUST carry a `fulfilled` member, present
exactly when the class is:

- `plannedBy`: for a path under 3.2, the planners, sorted;
- `units`: for a `spec.md` under 3.3, the identity of each unit whose flag was
  dropped, in the form `registry plan` prints (`directory:crates/later/`),
  sorted.

A member that would be empty is omitted. `counts` carries `fulfilled` like
every other class. The human rendering prints the class in the path's class
list.

`DELTA_SCHEMA_VERSION` MUST move one MINOR. A report over a change that
fulfils nothing differs from today's only in that version and in a zero
`counts` entry. A consumer that keeps the class list closed must add the
token; until it does, a report carrying it is a contract that consumer has not
read.

`spec-spine` does not say what a consumer should do with the class. It reports
that the change wrote what the base said a spec would own, and names the spec.

### 3.5 A scope reads a planned claim as a claim

For each declared path, `scope evaluate` MUST also resolve its **planners**
from the committed registry: the specs meeting conditions 1 to 3 of 3.2 whose
planned unit's path overlaps the declared path (spec 108 section 3.2:
containment either way), and for which the committed index holds no location
for that unit.

An entry gains `planned`, the planners' ids, sorted, omitted when empty.
`owners` keeps its meaning: the specs the committed index says own the path.

The three findings are raised over owners and planners together:

- `S-001` only when the path has neither an owner nor a planner;
- `S-002` when a `mutable` path has an owner or a planner other than
  `ownSpec`;
- `S-003` when a `shared` path's owners and planners, other than `ownSpec`,
  differ from its `with` set.

A finding's `owners` member names the other specs it disagrees about, whether
each owns or plans the path; the entry says which.

`READ_SCHEMA_VERSION` MUST move one MINOR. An evaluation over a corpus with no
planned unit is unchanged apart from that version.

### 3.6 Documentation

`docs/specify-first.md` MUST state, beside the table spec 130 added, what
`delta` reports for the change that writes a planned unit and for the change
that drops its flag, and that a planned `crate`, `module`, `symbol` or
`section` needs a planned `file` or `directory` beside it for the written
paths to be `fulfilled`. `docs/cli-reference.md` MUST name the class under
`delta` and the member under `scope evaluate`. `docs/schema-versioning.md`
MUST record both version moves, each in its own entry that cites spec 219: the
delta entry names `fulfilled`, and the read entry names the `planned` member.

### 3.7 Tests

In `crates/spec-spine-core/tests/delta.rs`, each over a base tree and a head
tree:

- a file added under a planned directory, and under a planned file subtree, is
  `fulfilled, implementation` with `plannedBy`, and the report's
  `priorPolicy.required` is false;
- the same file is `authority` when the base claim is unmarked, when the
  planning spec is `complete` at the base, when a second spec owns the path at
  head, and when the base plans only a `crate` unit;
- a `spec.md` that drops the flag from a unit the head resolves is `fulfilled`
  with `units`, and with a lifecycle flip in the same change is
  `fulfilled, lifecycle`;
- a `spec.md` that adds the flag, drops it from a unit the head does not
  resolve, or drops it and changes another edge, is `authority`.

In `crates/spec-spine-core/tests/scope.rs`: a `mutable` path under `ownSpec`'s
planned directory has `planned` and no finding; the same path under another
spec's planned directory is `S-002`; a path nobody owns or plans is still
`S-001`.

In `crates/spec-spine-cli/tests/cli.rs`: the three candidates of section 1 at
the verb, where the third reports no `authority`. In
`crates/spec-spine-types/tests/dtos.rs`: both versions and the class token.

Every test this spec adds is named with the prefix `spec219`, so the
acceptance can count them: four in `delta.rs`, one per item above; three in
`scope.rs`, one per case; one in `cli.rs`; one in `dtos.rs`.

## 4. Out of scope

- **A second marker, or admitting an unmarked claim by lifecycle.** Decided in
  D-1.
- **`fulfilled` for a planned `crate`, `module`, `symbol` or `section`.** None
  of them names a path at the base. Which directory a crate id resolves to,
  and which file holds a symbol, are decided by the candidate's own tree.
- **When `L-012` fires.** It still fires as soon as the unit resolves. The
  flag is dropped by the change that writes the unit, and 3.3 is what makes
  that change reportable without `authority`.
- **`index owner`.** It answers from the index, which holds no planned unit.
  `registry plan`, `index coverage` and now `scope evaluate` are the reads for
  planned territory.
- **A refusal for overlapping planned claims.** `V-015` compares unit
  identities. A planned directory and a planned file inside it, in two specs,
  are shared territory the base declared, as two resolved claims would be, and
  3.2 requires both planners to own the path at head.
- **`couple`.** It reads ownership at the candidate and already holds the
  written files to the planning spec (`C-001` in section 1's first row).
- **A consumer's reading of the class.** statecraft-cli's acceptance keeps a
  closed class list and fails closed on a token it has not read. Adding
  `fulfilled` to that list is its change.

## 5. Resolved decisions

**D-1 (2026-12-03): the existing flag, not a new marker and not a lifecycle
rule.** The request was for a forward claim admitted while a spec is not
complete, with an explicit `forward: true` as the alternative. A lifecycle
rule admits every unmarked claim on a missing path, so a mistyped path on a
pending spec passes the gate until completion; spec 063 section 4 rejected it
for that reason and spec 130 D-1 confirmed it. A marker cannot hide a typo,
because the author writes it on the one unit meant. That marker is
`planned: true`, in every release since 0.18.0, and a second spelling would
give the corpus two forms for one state.

**D-2 (2026-12-03): a class of its own.** Three alternatives were weighed.
Leaving the written files `implementation` alone reports nothing where the
report used to say `authority`, and a consumer could not tell a fulfilled
plan from an ordinary edit. Reporting the dropped flag as `lifecycle` keeps
it under prior policy, and statecraft-cli reads `lifecycle` and `authority` as
the same member, so nothing would change for it. Classing it `requirement`
is false: nothing a spec requires moved. Spec 142 set the precedent of a
class that is proven against the merge base and replaces a stricter one.

**D-3 (2026-12-03): `fulfilled` is not under prior policy.** Spec 071 lists a
class there when the change moves a rule the base did not hold. Here the base
held the declaration: the planning spec and its unit are read from the merge
base's corpus, and the head must match them exactly. A consumer that wants
the class judged anyway can read the token; the report does not decide for
it.

**D-4 (2026-12-03): exact equality, and added paths only.** The path rule
removes `authority` only when the head owner set is the base's owners and
planners and nothing else. A path that exists at the base is never under an
unresolved planned `file` or `directory`, so restricting the rule to added
paths costs nothing and keeps it away from every existing file.

**D-5 (2026-12-03): dropping the flag is fulfilment only when the unit
resolves, and adding it is always `authority`.** Adding the flag to an
unmarked, unresolved claim turns a `W-001` or an error into a declared state,
which loosens what the gate holds. Dropping it from a unit that does not
resolve turns a declared state into a diagnostic; that is stricter, and it is
also not a written unit, so the class would misname it.

**D-6 (2026-12-03): planners are reported beside owners, never among them.**
Putting a planner in `baseOwners` or in a scope entry's `owners` would make
two documents say the index holds a claim it does not hold, which is the
statement spec 063 section 3.2 forbids. A separate member keeps both facts
readable.

**D-7 (2026-12-03): no supersedes transfer for a planner.** `owners_for_path`
adds a resolved owner's successors. A planner with a successor at the base is
rare, and when the transfer would matter the owner sets do not match and the
path stays `authority`, which is the conservative answer.

## Verification

```verify:cli
# 3.2 to 3.4: the fulfilled cases, and each near case that keeps `authority`.
sh -c 'cargo test -p spec-spine-core --locked --test delta -- spec219 2>&1 | grep -q "test result: ok. 4 passed; 0 failed"'
# 3.5: a scope reads a planned claim as a claim.
sh -c 'cargo test -p spec-spine-core --locked --test scope -- spec219 2>&1 | grep -q "test result: ok. 3 passed; 0 failed"'
# Section 1's three candidates at the verb.
sh -c 'cargo test -p spec-spine-cli --locked --test cli -- spec219 2>&1 | grep -q "test result: ok. 1 passed; 0 failed"'
# 3.4, 3.5: the class token and both version moves.
sh -c 'cargo test -p spec-spine-types --locked --test dtos -- spec219 2>&1 | grep -q "test result: ok. 1 passed; 0 failed"'
# 3.6: the guidance, the verb reference, and one history entry per axis.
grep -qF 'fulfilled' docs/cli-reference.md
sh -c 'grep -F "scope evaluate --scope" docs/cli-reference.md | grep -qF "planned"'
grep -qF 'fulfilled' docs/specify-first.md
sh -c 'grep -F "spec 219" docs/schema-versioning.md | grep -qF "delta report"'
sh -c 'test "$(grep -cF "spec 219" docs/schema-versioning.md)" -ge 2'
grep -qF 'fulfilled' docs/schema-versioning.md
```
