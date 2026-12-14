---
tags: cybergraph, signal, plan
crystal-type: process
crystal-domain: cyber
status: proposed
date: 2026-12-14
---
# signal shape: cheap to change, safe to freeze

the multiparty shape is cheap to reshape today because no code reads it. the single-subject signal is already read: [foculus](https://github.com/cyberia-to/foculus/blob/master/src/chain.rs) owns `Signal`, cybergraph re-exports it, and cyb/core, soma/agent, lytics/rs, neural/rs and neuron/node build on it. this plan names today's bytes v0, gives the multiparty shape a tagged v1 beside it, lists every reader, fixes meaning in golden vectors, and lets CI enforce one definition per shape term. sub-task 4 starts on a frozen shape.

grounded in: [signal](../../specs/signal.md), [validate](../../specs/validate.md), [cybergraph](../../specs/cybergraph.md), [query — `signals`](../../specs/query.md), [project page](../../projects/multiparty-signal.md), [soft3 chain §2.1 envelope](https://github.com/cyberia-to/soft3/blob/main/specs/chain.md#21-envelope), [mudra NSIG1](https://github.com/cyberia-to/mudra/blob/master/specs/neuron-auth.md), [conformance tiers](https://github.com/cyberia-to/conformance/blob/main/specs/README.md#tiers), [hemera CI](https://github.com/cyberia-to/hemera/blob/main/.github/workflows/ci.yml), [hemera vectors](https://github.com/cyberia-to/hemera/blob/main/vectors/hemera.json), apparatus `combine/gates.toml` row `[repo.cybergraph]` (line 82).

## what the tree shows today

| fact | where | consequence |
|---|---|---|
| preimage $H(\vec\nu \| net \| \vec\ell \| \Delta\phi^* \| t)$ has no domain tag and no version | `specs/signal.md:39,50`, `specs/validate.md:18,34`, `specs/cybergraph.md:41` | a v2 can reinterpret v1 bytes, so a shape change becomes a flag day |
| the formula is written 5 times on 3 pages; the review listed 2 pages | same lines | a shape change must find every copy. R2/R3 of the last review were a missed copy of this kind |
| code hashes differ from the spec: `Signal::hash` = `neuron‖step‖prev‖network` (104 B), `content_id` = `neuron‖network‖step‖prev‖links‖delta_pi‖box_moves`; each link in code carries `neuron`, while in the spec a link has no author field | foculus `src/chain.rs:70,88` | the spec's $H(s)$ has no bytes, and today's bytes have no spec. v0 has to be named before v1 is defined |
| no byte layout for $\vec\nu$, the group boundaries or m | `specs/validate.md:18` says "serialized group by group" | two encoders can disagree while both claim conformance |
| no bound on $m = \|\vec\nu\|$ | `specs/signal.md` | rs edition needs a bound, and adding one later breaks the wire |
| `signals`: one row per subject, key `(neuron, step)`, joined by `hash` | `specs/query.md:95-112` | for query readers, m=1 is already the one-row case. a `shape` column is missing |
| chain envelope: `version: u8 = 1`, one NSIG1 per tx, statement `hemera("soft3/chain/sign/v1\0" ‖ chain ‖ tx_bytes_without_sig)`; header `version` bits 0–15 = rule set | soft3 `specs/chain.md` §1.1, §2.1 | the convention to copy. the multi-signer form is sub-task 3 |
| CI: only `notify-cyber.yml`. the gates row has `cargo check --workspace --all-targets`, `cargo test --locked`; deps are sibling paths | `.github/workflows/`, `Cargo.toml:12-25`, `gates.toml:82` | GitHub cannot build the crate alone. combine shows ⚪ build/use/CI on a pages-only PR |
| `src/api.rs` is 574 lines | `src/` | a ≤ 500 check is red on the current tree |

## steps

| # | what | where | who | done when | size |
|---|---|---|---|---|---|
| 0 | confirm R2/R3 closed at `992470b`; the combine verdict comes from apparatus | PR #24 | agent reads the verdict | no open stale-line finding | 1 pomodoro |
| 1 | yes or no on the project page | `projects/multiparty-signal.md` | owner | `status: accepted`, PR #24 merged | owner |
| 2 | name v0: today's foculus bytes for `hash` and `content_id`, as a table | new section `## versions` in `specs/signal.md` | agent | the v0 table matches `chain.rs:70-120` byte for byte | 1 pomodoro |
| 3 | v1 preimage with tags: `statement = H("cybergraph/signal/sign/v1\0" ‖ net ‖ m ‖ ν⃗ ‖ ℓ⃗ ‖ Δφ* ‖ t)`, the signal id under its own tag, one `shape: u8` at the head of the signal bytes | new section `## preimage` in `specs/signal.md` | agent writes, owner approves the tag strings | the formula exists once | 2 pomodoros |
| 4 | one definition: `validate.md:18,34`, `signal.md:39,50`, `cybergraph.md:41` link to `signal#preimage` | those lines | agent | check D1 green | 1 pomodoro |
| 5 | v1 byte layout: m, ν⃗ (32 B each, in order), per group `len ‖ links`, the link layout, `M_MAX` | `## preimage`, one table | agent drafts, owner sets widths and `M_MAX` | an encoder can be written from the table alone | 2 pomodoros |
| 6 | retired phrases ("the signing neuron", "the signal's neuron", "one signature per signal" …) | `[[signal.retired]]` in `specs/definitions.toml` | agent; each shape PR appends | check D2 green on the tree | 1 pomodoro |
| 7 | golden vectors: preimage hex, statement hash, signal id, verdict; v0 cases taken from today's foculus | `specs/vectors/signal.json`, shaped like `hemera/vectors/hemera.json`; generator in `tests/vectors.rs` (test code only) | agent | vectors regenerate bit for bit in combine (`cargo test --locked --test vectors`) | 1 session |
| 8 | the checks, sub-task 5 | [checks](../../projects/checks.md) | agent | runs on every PR | 1 session |
| 9 | readers registry: who decodes signal bytes, who queries `signals`, which version, whether it assumes m=1 | new page `specs/readers.md` | agent fills; each reader's owner confirms the row | rows for foculus, bbg, cli, cyb/core, soma/agent, lytics/rs, neural/rs, neuron/node, soft3 envelope, cyb-ts | 2 pomodoros |
| 10 | migration rules | `## versions` in `specs/signal.md` | agent drafts, owner sets W | text below adopted | 1 pomodoro |
| 11 | `shape` column in `signals` | `specs/query.md:100-109` | agent | a reader can branch per row | 1 pomodoro |
| 12 | decision gate for sub-task 4 | project page, `## freeze` | owner | every line below answered | owner, ~1 pomodoro |
| 13 | freeze: vectors at tier delta (`[conformance:delta]` commit tag), `status: frozen` | project page, `specs/vectors/` | owner tags, agent commits | sub-task 4 may start; the test generator moves into foculus | 1 pomodoro |

order: 0 → 1 → (2, 3, 4, 5, 6 in one PR) → 7 → 8 → (9, 10, 11) → 12 → 13. steps 2–11 run beside sub-tasks 2 and 3; step 12 waits on both.

## golden vectors (step 7)

positive:
- v0, m=1: a signal as foculus encodes it today (`hash`, `content_id`)
- v1, m=1, one link, zero card
- v1, m=1, three links, explicit net
- v1, m=2, a trade: one link each, conservation across both
- v1, m=3, unequal group sizes
- v1, m=M_MAX

negative, each a valid/mutated pair with the expected reject:
- ν⃗ permuted, a link moved between groups, groups split or merged, net changed in relay: every signature breaks
- v0 bytes presented as v1, and the reverse: the tag differs, so the signature breaks
- zero card with m=2: `WrongNetwork`
- one leg spends a box it does not own: the whole signal rejects
- per-subject equivocation: the whole signal rejects
- m=M_MAX+1: decode error

every implementation (foculus, bbg, the soft3 envelope, cyb-ts) runs the same file. "conforms" means it passes all of them.

## versions and migration (step 10)

- a shape is its `shape` byte plus its domain tags. any change to the tuple, the preimage or the layout is a new shape with new `…/vN\0` tags. bytes of one shape never validate under another
- the exposed schema only adds columns; an existing column keeps its meaning
- for query readers, m=1 is the one-row case of `signals`. byte readers are different: v1 with m=1 is a new encoding, and v0 bytes stay decodable for as long as v0 history exists
- activation binds to a chain rule set, like soft3 header `version` bits 0–15. v(n+1) activates at height H; for W blocks nodes accept both; after H+W writers must use v(n+1)
- stored signals are never rewritten. each keeps its shape and id, so reading history in both versions is permanent and W governs writes only
- a shape PR updates `signal.md#preimage`, the vectors, the `retired` entries of `specs/definitions.toml` and the affected `readers.md` rows together

## decide before sub-task 4 (step 12)

1. the tag strings and the `shape` byte (step 3)
2. the layout widths and `M_MAX` (step 5)
3. which id `hash` in `signals` is: the spec's $H(s)$, or code's chain-position `hash` with `content_id` beside it
4. whether a link keeps a `neuron` field in v1, since the code has one and the spec derives the author from the group
5. who pays the fee of a multi-subject signal: conservation names "+ fee" once, and no page names the payer
6. sub-task 2's open question (what authorizes the declarer's offer leg). if the answer adds the $i$ field, it lands in v1
7. sub-task 3: m NSIG1 in ν⃗ order, a new `kind`, the size rule, and which statement the signatures cover (the cybergraph statement or soft3's over the tx). also W and the rule-set binding

## sub-task 5: the repository checks itself

specified in [checks](../../projects/checks.md): pages, one definition (D1), retired forms (D2) and the shape lock (D3) in `specs/definitions.toml`, the Rust build against pinned siblings. once `specs/vectors/signal.json` exists (step 7), a vectors-tag check joins it there: the vectors change only together with the `signal.md#preimage` tags.

## what this buys

- a wrong shape becomes a new version, not a rewrite: tags keep v0, v1 and later apart (steps 2, 3, 10)
- the blast radius is known before a change (step 9)
- meaning is fixed in bytes (step 7)
- the R2/R3 defect class is caught by a machine (steps 4, 6, 8)
- code starts on a frozen shape (steps 12, 13)

total: agent ≈ 2 sessions; owner ≈ 1 pomodoro at steps 1, 3, 5, 12, 13.
