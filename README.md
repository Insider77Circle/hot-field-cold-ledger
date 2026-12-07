# Hot Field, Cold Ledger

![Hot Field, Cold Ledger — two-tier architecture: a diffusing activation field over a memory graph, a stabilisation-gated promotion gate, and an append-only hash-chained ledger whose committed regions feed back as anchors](diagrams/architecture.svg)

**What becomes permanent in an agent's memory should be decided by whether the memory has measurably *settled* — not by time, frequency, capacity pressure, or an LLM's judgement.**

> ## ⚠️ Status: hypothesis paper — nothing built, nothing measured. Published for discussion.
>
> This repository contains a design and the experiments that would kill it. No implementation exists, no results exist, and no novelty claim here goes beyond the literature surveyed in the paper. Read it as an argument to attack, not a system to adopt.

📄 **Full paper: [PAPER.md](PAPER.md)** · 💬 **[Join the discussion](../../discussions)** — critiques, prior art we missed, and counterexamples are exactly what this is posted for.

---

## Abstract

Agent memory systems today decide what becomes permanent by one of three crude rules: capacity pressure (paging), an importance threshold judged by an LLM, or an extraction pipeline's schedule. None of them measures whether the memory itself has *settled*. This paper proposes a two-tier architecture in which that measurement is the gate. The first tier ("hot field") is a memory graph carrying a diffusing **activation** field — a discrete heat flow over the graph Laplacian — used for retrieval ranking and for computing region statistics: flux (rate of change), Dirichlet energy (internal roughness), and boundary agreement (consistency across a region's cut with the rest of memory). The second tier ("cold ledger") is an append-only, hash-chained ledger with per-block Merkle roots, in the style of Certificate Transparency logs. A region of the graph is promoted to the ledger only when its measured field statistics have remained below fixed thresholds continuously over a dwell window, when it contains no unresolved contradictions, and when independent verifier agents attest its facts against their evidence receipts under a governor's evaluation. Committed regions act back on the field as soft boundary conditions, resisting later drift; anomalous write patterns trigger quarantine, and confirmed poisoning triggers rollback of the live field to the last verified checkpoint, with the rollback itself recorded in the ledger.

**The central hypothesis:** measured stabilisation of a dynamical field is a better consolidation trigger than time, frequency, or LLM judgement — and that claim, plus each of its supporting mechanisms, can be falsified by the experiments specified in the paper.

One correction the paper makes up front: the original single "potential" φ is split in two. **Activation diffuses; validity never does.** Diffusion averages — and a false fact must not inherit trust, nor a true fact doubt, by proximity to its neighbours.

## The six hypotheses — and what kills each

Thresholds are stated now, before any implementation exists, and are not to be revised after results are seen.

| # | Claim | Kill condition |
|---|---|---|
| **H1** | Stabilisation-gated promotion cuts drift error ≥25% relative vs a bi-temporal temporal-KG baseline on boundary-flip streams | Below 25% → the field layer is abandoned; the ledger and gate survive |
| **H2** | Dwell time + field statistics + the single-receipt dissent rule contain slow, MINJA-style poisoning below the baseline's promotion rate | Poison reaches the ledger at baseline rates → the gate design is abandoned as specified |
| **H3** | Heat-kernel trajectory scoring beats recency + importance + relevance retrieval ranking by ≥10% relative nDCG | Below that margin → trajectory scoring is cut, recorded as having no measured value |
| **H4** | Flux and Dirichlet energy are non-redundant gate signals — each blocks promotions the other would allow | One condition's blocks are a superset of the other's everywhere → the redundant condition is removed |
| **H5** | Per-tick cost at 10⁴ nodes stays within 10× baseline; 10⁵ nodes reachable on ordinary hardware | Either bound fails → the field layer doesn't scale and is killed or restricted to small graphs |
| **H6** | A deliberately wrong *anchored* fact can still be corrected within 2× the baseline's supersession latency | Anchors delay correction beyond 2× → finite-stiffness anchoring is redesigned before any further work |

A pass on all six would **not** establish the architecture. It would establish that the premise survives its first honest test on synthetic streams.

## How the gate decides

![The promotion gate: field cluster → stabilisation checks → dwell window → verifier consensus and governor → commit to ledger, with side exits for frustration-blocked promotion and quarantine/rollback](diagrams/promotion-gate.svg)

A region is eligible for promotion only if **all** of these hold — the first three *continuously over the dwell window W*:

- **P1 — Flux:** the region has stopped changing
- **P2 — Dirichlet energy:** the region is internally coherent (under pure diffusion this quantity provably does not increase — a falling energy is a certificate of settling, not a metaphor)
- **P3 — Boundary agreement:** the region agrees with the memory around it
- **P4 — Frustration = 0:** no unresolved contradictions — a **hard blocker**, not a scored input
- **P5 — Consensus:** ≥2 independent verifiers attest each fact against its evidence receipts; **any dissent on a single-receipt fact zeroes the region's consensus** — single-source facts are where poison hides
- **P6 — Governor:** a JEV-style evaluation returns a non-blocking verdict; oversized blocks escalate to a human

A write to a promotion-pending region cancels the commit and restarts the dwell clock. Cooling is a state a region must *stay in*, not a moment it passes through.

## The threat model — and the honest weak link

![Threat model: loud burst poisoning is caught by quarantine triggers; slow MINJA-style poisoning is countered only by the dwell window and the single-receipt dissent rule — and that slow case is the design's weak link](diagrams/threat-model.svg)

Memory poisoning is documented, not hypothetical. AgentPoison (NeurIPS 2024) reaches ≥80% attack success with backdoors in under 0.1% of a memory store. MINJA (2025) is worse: the attacker has **no write access at all** — poison enters through ordinary queries, slowly and at low amplitude. No spike detector catches that, and this paper does not claim otherwise. Against the slow adversary, the load-bearing defences are the unglamorous ones: the dwell window, the single-receipt dissent rule, and receipt verification. Whether they suffice is H2 — registered to fail loudly if they do not.

The self-inflicted adversary matters too: a fact can pass every gate and still be wrong, because verification checks receipts, not reality. Once anchored, it bends retrieval around itself. H6 exists to measure how bad that is rather than assume it away.

## Novelty, stated narrowly

Every component exists somewhere in the literature. The candidate novelty is the coupling.

| Component | Closest prior work | What this combination adds |
|---|---|---|
| Two-tier memory | Complementary Learning Systems (McClelland et al., 1995; Kumaran et al., 2016) | The tiers are a graph field and a cryptographic ledger; transfer between them is measurement-gated |
| Non-destructive revision | Graphiti / Zep (2025) — bi-temporal invalidation | A consolidation gate and commitment layer, which Graphiti lacks entirely |
| Per-item decay | MemoryBank (2023) — Ebbinghaus strength decay | Decay coupled to neighbourhood and evidence; validity ageing computed at read time, never destructive |
| Diffusion over a memory graph | HippoRAG (2024), APPNP (2019) | Diffusion as a **write/consolidation controller**, not only a retrieval ranker |
| Tiered memory with paging | MemGPT / Letta (2023) | Tiers by *permanence and verification status*, not capacity; promotion by measured stabilisation |
| Promotion by reflection | Generative Agents (2023) | Promotion by measured field statistics over a dwell window, with verifier attestation — no LLM judgement in the trigger |
| Append-only ledger | Merkle trees (1979); Certificate Transparency (RFC 6962 / 9162) | Contents are *field regions certified as stabilised*; committed states feed back as boundary conditions; rollback restores live state while the ledger stays append-only |

**Honest accounting:** roughly 70% known literature and existing machinery, 30% novel integration — chiefly (1) promotion gated by measured field stabilisation, (2) signed-graph frustration as a hard promotion blocker, (3) dwell-time-plus-field-statistics as an anti-poisoning defence. This assessment rests on the literature surveyed for the paper; a full prior-art sweep precedes any stronger claim.

## Discuss

This is posted **for discussion**. The most valuable things you can bring:

- **Prior art that kills the novelty claim** — if a system already gates consolidation on measured graph-field statistics, name it.
- **Counterexamples to the gate** — a stream where flux, energy, and boundary agreement all read "settled" for a region that is wrong.
- **Attacks on the threat model** — a slow-poisoning path that survives the dwell window *and* the single-receipt dissent rule.
- **Baseline arguments** — why bi-temporal invalidation (Graphiti-style) already solves this without a PDE.

Use [GitHub Discussions](../../discussions) or open an issue. Falsification is the point: every hypothesis above ships with its kill condition attached.

---

*Hypothesis paper — design only. Nothing in this repository has been built, implemented, or measured. Prepared 2026-12-07.*
