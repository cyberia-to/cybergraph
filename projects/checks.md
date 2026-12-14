---
tags: cyber, cybergraph, ci, project
crystal-type: process
crystal-domain: cyber
status: proposed
date: 2026-12-14
product: soft3
---
# the repository checks itself

cybergraph's checks: one set of commands in the tree, run by the repository's workflow on every pull request — pages or code — and carried by the apparatus combine row for code. a pull request is mergeable when every check is green; each check is a program anyone reruns on a laptop with the same output.

## why

the specs are the canon of cybergraph, read by [[soft3]], [[foculus]] and [[bbg]]. the last review of [cybergraph#24](https://github.com/cyberia-to/cybergraph/pull/24) found a front page restating the signal's fields in the shape the change retired — `README.md:91` listing `neuron` among them (R3, closed in `992470b`). that defect class is mechanical: a program catches it at every commit, and lens review spends itself on meaning.

the combine classifies a pull request of pages only as "nothing to build" and skips its build gate, so the page checks reach a specs change only through the repository's workflow — which the combine reads as its CI gate.

the crate builds against eight siblings through `../` paths; a sibling change that breaks cybergraph surfaces today only when someone builds by hand.

## the checks

| id | verifies | why | command |
|---|---|---|---|
| C1 | the crate and the cli build and their tests pass against the locked dependency set | determinism: same input, same build | `cargo test --locked` · `cargo test --locked --manifest-path cli/Cargo.toml` |
| C2 | zero warnings, clippy included | every commit is warning-free | `cargo clippy --locked --all-targets -- -D warnings` · the same with `--manifest-path cli/Cargo.toml` |
| C3 | formatting | one form of the source | `cargo fmt --check` · the same with `--manifest-path cli/Cargo.toml` |
| P1 | every relative markdown link names an existing file and, with `#anchor`, an existing heading; every `[[cybergraph/...]]` wiki-link names a page in the tree | every reference is a link, and a link into nowhere is a stub | `nu scripts/check.nu links` |
| P2 | every tracked file is at most 500 lines, lock files (`Cargo.lock`, `cli/Cargo.lock`) excepted | the stack's file limit | `nu scripts/check.nu lines` |
| P3 | every `.md` under `specs/`, `projects/`, `docs/`, `audit/` and the root `README.md` opens with frontmatter carrying `tags`, `crystal-type`, `crystal-domain`; a `projects/` page also carries `status` and `date` | the graph indexes a page by its frontmatter | `nu scripts/check.nu frontmatter` |
| P4 | every tracked text file is English: Latin script, math and symbols; Cyrillic and CJK fail | the repository is English only | `nu scripts/check.nu english` |
| D1 | one definition: every registered restatement of a canonical object equals its source, and every restatement is registered | the defect class of R3 | `nu scripts/check.nu definitions` |
| D2 | retired forms: no registered retired phrasing remains in its scope | a shape change finishes in every page | `nu scripts/check.nu definitions` |
| D3 | shape lock: the source's tuple equals the locked shape, and the lock's last change entry names it | a shape change is one declared act | `nu scripts/check.nu definitions` |

the scripts are nushell — the stack's shell, already a tool the combine assumes — each file at most 500 lines, output sorted by path and line, exit 0 or 1. P1 reuses the link parser of [cyber/analizer/local-links.nu](https://github.com/cyberia-to/cyber/blob/master/analizer/local-links.nu), copied into the tree so the repository checks itself with no checkout of another one. every check reads the working tree only — no git history, no network — so one commit gives one output everywhere.

## one definition

a canonical object is defined once. `specs/definitions.toml` names each object, its source, its locked shape, every place that restates it and the phrasings it retired:

    [signal]
    source = "specs/signal.md"      # the $$s = (...)$$ formula and the table under "## structure"
    symbols = ['\vec\nu', '\mathit{net}', '\vec\ell', '\Delta\phi^*', '\sigma', 'h_0', 'h_1']
    names = ["subjects", "network", "links", "impulse", "proof", "inception", "sealing"]

    [[signal.change]]
    date = "2026-12-14"
    pr = "cybergraph#24"
    decided = "projects/multiparty-signal.md"
    old = ["neuron", "network", "links", "impulse", "proof", "inception", "sealing"]
    new = ["subjects", "network", "links", "impulse", "proof", "inception", "sealing"]

    [[signal.site]]
    file = "specs/README.md"
    form = "symbols"                # its $$s = (...)$$ formula
    [[signal.site]]
    file = "specs/README.md"
    form = "names-subset"           # the `name` column of the table under "## signal fields"
    [[signal.site]]
    file = "specs/intent.md"
    form = "names"                  # the line `signal   = (subjects, network, ...)`
    match = '^signal\s*=\s*\('
    [[signal.site]]
    file = "README.md"
    form = "names-subset"           # the `- signal fields —` line
    match = '^- signal fields —'

    [[signal.retired]]
    pattern = '\b(by|of) the neuron\b'
    scope = ["specs/proof.md", "specs/impulse.md", "specs/validate.md", "specs/order.md", "specs/signal.md"]
    since = "cybergraph#24"

normalization, exact and never fuzzy:
- a symbol tuple is the formula's parenthesized body split on `,`, with `\;` and whitespace dropped
- a name is a link's display text — `[[subject|subjects]]` → `subjects`, `[subjects](neuron.md)` → `subjects` — or, with no display text, the last path segment of the target: `[[cyber/impulse]]` → `impulse`
- `names` equals the canonical tuple; `names-subset` names only canonical fields, in canonical order

D1 reads the source's formula and its table's `field` and `name` columns and compares each site by its form. a site whose `match` finds nothing fails: a restatement that moved is one the check no longer sees. a discovery pass fails on any unregistered line matching `^\$\$s\s*=` or `^signal\s*=\s*\(` in any page, so a new restatement enters the registry before it merges. R3's `[neuron](specs/neuron.md)` fails `names-subset`: `neuron` is no canonical field name. the per-subject `neuron` column of the `signals` relation in [query](../specs/query.md) is a schema of rows, outside the registry; its reading stays with lens review. the envelope of soft3's chain ([cli](../specs/cli.md)) is a different object and enters as its own entry when its canonical page exists.

D2 holds the prose a shape change retires, scoped to the pages where the old phrasing meant the old shape; the author of a shape change registers its retired forms in the same pull request. the old `specs/proof.md:13` ("σ is produced by the neuron at sealing") fails the pattern above. prose drift beyond registered phrasings is lens review's.

## shape lock

D3 fails when the tuples read from the source differ from `symbols` and `names` in the registry, or when the last `change` entry's `new` differs from `names`. changing the shape of a signal is therefore three edits in one pull request — the source, the locked tuples, a change entry naming the project page that decided it — and the diff of `specs/definitions.toml` is the whole record of every shape the signal ever had.

a product that reads the signal pins a cybergraph commit and checks the registry's `names` against its own; a shape change then reaches it as a failed pin and a change entry to read before it upgrades. the multiparty shape enters the registry when the owner accepts [the signal is multiparty](multiparty-signal.md) and cybergraph#24 merges; the checks land after it.

## where it runs

`.github/workflows/checks.yml`, carrying the crystal frontmatter as comments the way [hemera's ci.yml](https://github.com/cyberia-to/hemera/blob/main/.github/workflows/ci.yml) does, runs on `pull_request` and on `push` to `master`, two jobs:

- `pages` — P1–P4, D1–D3; nushell only, no siblings, seconds
- `rust` — C1–C3; checks the eight siblings out into the parent directory at the commits pinned in `ci/siblings.toml` (repository → full commit hash), installs the toolchain `rust-toolchain.toml` pins, caches `target/`. a sibling moves forward only by a pull request that edits `ci/siblings.toml`, so a red job names the sibling commit that broke it. all eight siblings are public: no secret

the combine reads the workflow's result as its CI gate, for pages and code alike. for code, its build gate already carries the row `[repo.cybergraph]` of `apparatus/combine/gates.toml` (today `cargo check --workspace --all-targets` / `cargo test --locked`). the proposal to the apparatus owner, who alone edits that file:

    [repo.cybergraph]
    kind = "rust"
    check = ["cargo fmt --check", "cargo clippy --locked --all-targets -- -D warnings", "cargo clippy --locked --all-targets --manifest-path cli/Cargo.toml -- -D warnings"]
    test = ["cargo test --locked", "cargo test --locked --manifest-path cli/Cargo.toml"]
    linux = true

the combine builds siblings at the head of the pull request set it judges; the workflow builds them at the pinned commits. the combine answers "does the set land together", the workflow "does this repository stand alone".

## rollout

the tree breaks P2 and P3 today: `src/api.rs` is 574 lines, and 12 pages open with no frontmatter — `README.md`, `audit/import-commit-cost-2026-09-27.md`, and `amount`, `axon`, `cyberlink`, `intent`, `network`, `neuron`, `particle`, `signal`, `token`, `valence` under `specs/`. the C2 and C3 baselines are known after the first run with siblings in place. each existing violation enters `ci/baseline.toml`; a check fails on any violation absent from the baseline and on any baseline entry that no longer occurs, so the baseline only shrinks. the first pull request lands the checks with the baseline; each following one removes entries.

## out of scope

- bare wiki-links (`[[bbg]]`, `[[inception]]`, `[[subject|subjects]]`) — the cyber graph build resolves them against the union of subgraphs ([cyber/analizer/dangling.nu](https://github.com/cyberia-to/cyber/blob/master/analizer/dangling.nu))
- a blanket ban of alias words (`edge`, `cid`) — 32 matching lines today, most legitimate; root vocabulary holds through registered retired forms
- the meaning of a page — lens review
- each product's pin of the registry — that product's own sub-task
- benches — cybergraph has none yet
- `gates.toml` — the apparatus owner's

## acceptance

- `checks.yml` runs both jobs on a pull request of pages only and on one of code; both green on `master` with the baseline
- with `README.md` and `specs/proof.md` of `6bfd54a`, D1 fails at `README.md:91` and D2 at `specs/proof.md:13`; with those of `992470b` both pass
- one symbol edited in the formula of `specs/signal.md` alone fails D1 at `specs/README.md` and D3; the same edit with the registry tuples and a change entry fails D1 only, until the site follows
- an unregistered `signal = (...)` line on any page fails D1
- two runs on one commit print byte-identical output
- every script and workflow file is at most 500 lines, warning-free, English

## status

`proposed` — sub-task 5 of [the signal is multiparty](multiparty-signal.md).

see [[cybergraph/specs/signal|signal]] · [[cybergraph/specs/README|specs]]
