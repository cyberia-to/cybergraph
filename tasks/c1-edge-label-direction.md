---
tags: cybergraph, neural, task, finding
alias: c1 edge label direction, c1
kind: task
status: open
owner: master
serves: one model of a typed relation across soft3
found: 2026-12-25, in sigma `tasks/s1-one-sigma.md` (the dialect of sigma)
lane: wide
---
# c1 · edge labeling points the label at the axon; neural points the axon at the label

a finding, registered and not fixed. its twin is neural `tasks/n1-relation-link-direction.md`.

## what is wrong

two contracts of soft3 describe the same thing — how a link gets its type — with the second link pointing in opposite directions.

| where | says | direction |
|---|---|---|
| cybergraph `specs/cyberlink.md` § edge labeling, line 93 | `"is-a" --cyberlink--> axon(A, B)    the label` — "create a cyberlink from a type-particle to the axon-particle" | relation-word → axon |
| neural `specs/relation.md` line 20 | `H(cat, animal) → is_a` — "the type — a link on the axon of the pair"; line 23: "you stake a link *from* that axon *to* the relation-word" | axon → relation-word |

the two are different cyberlinks with different axons. a book labelled one way is not read by a query written for the other.

## how to see it

`grep -n "is_a\|is-a" neural/specs/relation.md cybergraph/specs/cyberlink.md`

## what the finder did

sigma's dialect (`sigma/specs/dialect.md` § how a sentence lands) follows neural, which calls its model settled. nothing here was changed.

## what closes it

- one direction, decided by the owner of both pages, and written in both
- § edge labeling either turned to match, or kept and neural turned; the page that loses links the page that holds the rule
- the twin task closed with the same commit or pull request named
