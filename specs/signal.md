# signal

a bundle of [[cyberlinks]] one or more [[neurons]] commit in a single [[step]] — the atomic broadcast unit in [[cyber]]. each link in the signal consumes [[focus]], making every statement a [[costly signal]]. a signal is multiparty by design: its links are grouped by author, the subjects are those authors, and the signal lands for all of them or for none

## structure

$$s \;=\; (\vec\nu,\; \mathit{net},\; \vec\ell,\; \Delta\phi^*,\; \sigma,\; h_0,\; h_1)$$

| field | name | type | semantics |
|-------|------|------|-----------|
| $\vec\nu$ | [[subject|subjects]] | $N^+$ | the signing [[neurons]] — the authors of the links in $\vec\ell$, one group of links per subject; a signal of one neuron is the common case, a signal of many is one atomic act of many |
| $\mathit{net}$ | network | $\text{CardId}$ | destination [[network]] this signal is delivered to — a [[card]] id. defaults to the sender's private network for a signal of one subject; a signal of many names it explicitly |
| $\vec\ell$ | links | $(L^+)^m$ | the links, grouped by author: $\vec\ell = (\vec\ell_1, \dots, \vec\ell_m)$ for the $m$ subjects of $\vec\nu$, $\vec\ell_k$ the one or more links of $\nu_k$ — each a 5-tuple $(p, q, \tau, a, v)$. the group is where authorship lives: a cyberlink carries no author field of its own |
| $\Delta\phi^*$ | [[cyber/impulse]] | $(P \times \mathbb{F}_p)^*$ | sparse [[focus]] update: how the batch of links shifts $\phi^*$ |
| $\sigma$ | proof | $\Pi$ | [[zheng]] proof covering the [[cyber/impulse]], all conviction box movements, and [[cyberlink]] validity against the current [[BBG]] root |
| $h_0$ | [[inception]] | $\mathbb{Z}_{\geq 0}$ | block height at which the signal was declared — one height for the whole signal, shared by every subject, not one per leg |
| $h_1$ | [[sealing]] | $\mathbb{Z}_{\geq 0}$ | block height when the signal was finalized and proven — one height for the whole signal; every subject's leg seals at the same height, because there is one proof |

a signal has duration: $h_0$ marks when its subjects committed to the act; $h_1$ marks when the proof was produced and the signal became final. the gap $h_1 - h_0$ is the signal's span

before $h_1$ is assigned and $\sigma$ produced, the signal exists as an [[intent]]: declared, identity-proven, but not yet sealed

the signal separates what a [[neuron]] asserts (the [[cyberlinks]]) from what the assertion computes (the [[cyber/impulse]]). see [[cyber/impulse]] for how $\Delta\phi^*$ is computed

## destination network

$\mathit{net}$ names the [[network]] the signal is delivered to. a network is identified by a [[card]] id — unique, owned, transferable — so one network is never interchangeable with another. one signal targets one network; all its [[cyberlinks]] land in that network's state.

the default is the sender's private network: the zero card (`SELF_NETWORK`) resolves to $\text{private\_network}(\nu) = H(\texttt{"network:"} \,\|\, \nu)$ at the cybergraph boundary. every [[neuron]] writes to its own sovereign private network by default; joining a shared network is the explicit act of setting $\mathit{net}$ to that network's card id. `$CYB` is a [[coin]], so it is never a network — there is no privileged global default.

the zero card resolves only for a signal of one subject: with $|\vec\nu| > 1$ there is no single $\nu$ to derive from, and no subject's private network is the others' to write into. a signal of many subjects therefore carries an explicit $\mathit{net}$ — acting together is already a deliberate act, and the network it lands in is part of it. the gate rejects an unresolved zero card with `WrongNetwork` ([[validate]]).

$\mathit{net}$ is bound into the signal hash — it sits in the preimage every subject signs ([[validate]], the signature criterion) — so the destination is tamper-evident in relay. links whose $p$/$q$ live in another network are cross-network — see [[3c]] for [[zheng]] proof-relay; intra-network delivery is assumed here. see [[network]] for the full model.

## zheng proof coverage

$\sigma$ is a single [[zheng]] proof that covers the entire signal atomically:

- correctness of each [[cyberlink]] in $\vec\ell$ (valid particle references, well-formed, and carried in the group of exactly one subject $\nu_k \in \vec\nu$ — its author) — a link carries neither an author field nor a signature of its own: the grouping names the author, and the signature is one per subject over the whole signal, $H(\vec\nu \,\|\, \mathit{net} \,\|\, \vec\ell \,\|\, \Delta\phi^* \,\|\, t)$ (see [[validate]], the signature criterion), so no subject's leg can be lifted into a signal its author never saw
- validity of all conviction box movements (each link's $(\tau, a)$ spend is backed by an unspent output owned by that link's author)
- conservation over the union: $\sum$ box inputs of all subjects $= \sum$ outputs $+$ fee, one equation for the whole signal
- correctness of the [[cyber/impulse]] $\Delta\phi^*$ (the [[tri-kernel]] computation against $\text{bbg\_root}$ from the current header)

one proof for everything. proving $n$ links together costs less than $n$ separate proofs because shared neighborhood state and box set are proved once. any verifier runs `decide(σ)` in $O(\log n)$ without recomputing anything

## many subjects, one act

a signal with $|\vec\nu| > 1$ is how neurons act together: a trade, a settlement, a joint claim. the rules are the single-subject rules applied per author, plus one shared id — the signal's own hash:

- a link's author is the subject whose group carries it — $\ell \in \vec\ell_k$ means $\nu_k$ authored $\ell$. the preimage every subject signs is $H(\vec\nu \,\|\, \mathit{net} \,\|\, \vec\ell \,\|\, \Delta\phi^* \,\|\, t)$: the subject vector in order, the destination $\mathit{net}$, and $\vec\ell$ serialized group by group with its boundaries, so the mapping group $\to$ subject — permutations of $\vec\nu$ included — is covered by every subject's signature
- authorization and ownership are checked per link against that link's author, never against one signer for all
- the signal extends every subject's chain: one `prev` per subject, and the signal counts as that subject's step for equivocation ([[order]])
- conservation is one equation over every subject's boxes; what one subject gives another receives inside the same signal
- the signal lands for every subject or for none — a failed leg rejects the whole signal, no partial entry into $L$

the signal id is the signal's own hash $H(s)$ — the `hash` column of the exposed `signals` relation ([[query]]) — and it is the same for every leg, so a subject names the joint act by that id without the others' private state

## two effects

validation of a signal produces two outcomes:

1. each link in $\vec\ell$ enters $L$ — conviction boxes are created for each [[cyberlink]]
2. if $\|\Delta\phi^*\| > 0$ and $\sigma$ is valid, each subject claims the shift its own links account for and self-mints [[$CYB]] for it — a reward box is created per subject. the [[tri-kernel]] shift is a fixed point, not a sum over links, so the claims of the subjects of one signal are not a partition of $\Delta\phi^*$: they overlap, and the minting-conservation rule below is what resolves them — inside one signal exactly as between signals

the conviction boxes ([[tokens]] spent into links) and the reward box ([[tokens]] minted for contribution) are separate token movements within one atomic signal. see [[cyber/rewards]] for the full reward specification

## minting conservation

total minting per epoch is bounded by the actual global $\Delta\phi^*$, verifiable from consecutive headers. if the sum of individual claims exceeds the actual shift (overlapping neighborhoods), all claims are scaled proportionally

this is one rule, not two: the claims of several subjects of one signal are claims like any other, scaled by the same bound. there is no separate split rule inside a signal. the claim function itself — what shift a set of links accounts for — lives in [[tru]]; see [[cyber/rewards]]
