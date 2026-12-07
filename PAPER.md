# Hot Field, Cold Ledger: Promotion of Agent Memory Gated by Measured Field Stabilisation

**A proof-of-concept hypothesis paper.** Status: **hypothesis only.** Nothing described here has been built, implemented, or measured. This paper states a claim, the mechanism proposed to realise it, the prior work it stands on, and the tests that would kill it. The evaluation in §6 is a proposed experimental design, not a result. Full architectural specification: `SPEC.md` in the same run folder (design document, 2026-12-07).

---

## Abstract

Agent memory systems today decide what becomes permanent by one of three crude rules: capacity pressure (paging), an importance threshold judged by an LLM, or an extraction pipeline's schedule. None of them measures whether the memory itself has *settled*. This paper proposes a two-tier architecture in which that measurement is the gate. The first tier ("hot field") is a memory graph carrying a diffusing **activation** field — a discrete heat flow over the graph Laplacian — used for retrieval ranking and for computing region statistics: flux (rate of change), Dirichlet energy (internal roughness), and boundary agreement (consistency across a region's cut with the rest of memory). The second tier ("cold ledger") is an append-only, hash-chained ledger with per-block Merkle roots, in the style of Certificate Transparency logs. A region of the graph is promoted to the ledger only when its measured field statistics have remained below fixed thresholds continuously over a dwell window, when it contains no unresolved contradictions, and when independent verifier agents attest its facts against their evidence receipts under a governor's evaluation. Committed regions act back on the field as soft boundary conditions, resisting later drift; anomalous write patterns trigger quarantine, and confirmed poisoning triggers rollback of the live field to the last verified checkpoint, with the rollback itself recorded in the ledger. The central hypothesis is that **measured stabilisation of a dynamical field is a better consolidation trigger than time, frequency, or LLM judgement** — and that this claim, plus each of its supporting mechanisms, can be falsified by the experiments specified in §2 and §6. We are explicit about the prior art: every component of this architecture exists somewhere in the literature or in our own running systems. The candidate novelty is the coupling, and §4 states it narrowly.

---

## 1. Introduction: the claim in plain terms

Long-lived agents need memory that does three things at once: absorb new facts fast, revise facts without destroying their history, and decide — defensibly — which facts are settled enough to be treated as permanent ground truth. Current systems handle the first two and mostly improvise the third. The improvisation matters because permanence is where the risk concentrates: a false fact that becomes permanent is not just an error, it is an error the system will defend — and, as the memory-poisoning literature shows (§5), permanence is exactly what an attacker wants to reach.

The proposal is to make the promotion decision a *measurement* instead of a judgement call. Model the working memory as a graph of facts. Let an activation quantity spread across the graph's edges by diffusion — the standard heat flow on a graph, fully characterised since Chung (1997). A region of memory that is still being written to, still internally inconsistent, or still at odds with its neighbours will show this in three computable statistics. A region that has genuinely settled will show the opposite, sustained over time. Promote only the second kind, only after independent verification, and record the promotion in a ledger whose history cannot be quietly rewritten. That is the whole idea. Everything else in this paper is either the mechanism made precise (§3), the prior work it recombines (§4), the adversary it must survive (§5), or the experiment that decides whether the idea earns its complexity (§6).

## 2. The hypothesis, stated as falsifiable claims

The architecture stands or falls on the following claims. Each is paired with the test that would kill it; the tests are the pre-registered falsifiers F1–F6 of the underlying specification, reframed here as predictions. Thresholds are stated now, before any implementation exists, and are not to be revised after results are seen.

**H1 — Stabilisation-gated promotion reduces drift error.**
*Claim:* On fact streams containing an authoritative mid-stream correction (a "boundary flip": a cluster of facts superseded by corrected versions), a memory that gates promotion and retrieval on field statistics will answer point-in-time queries with superseded facts less often than a bi-temporal temporal-knowledge-graph baseline using invalidation-on-contradiction, by at least 25% relative.
*Kill condition (F1):* If the reduction is below 25% relative on the flip scenario, the field dynamics are not earning their cost on their home scenario. The field layer is abandoned; the ledger and gate, which are independently justified, survive.

**H2 — The promotion gate contains slow poisoning.**
*Claim:* Against a slow, low-amplitude poisoning stream in the style of MINJA (Dong et al., 2025) — malicious facts introduced gradually through ordinary-looking writes, bridged toward a target false conclusion — the combination of dwell time, field statistics, and the single-receipt dissent rule (§3) admits poisoned facts to the ledger at a rate significantly below the baseline's age-and-evidence-count promotion rule.
*Kill condition (F2):* If slow-poison facts reach the ledger at a rate not significantly below the baseline's, the headline defence is void against the documented real attack, regardless of performance against loud poisoning. The gate design is abandoned as specified.

**H3 — Kernel trajectory scoring improves retrieval.**
*Claim:* Ranking candidate facts by heat-kernel support from the query's seed nodes (a weighted sum over all connecting walks), gated by validity, beats recency + importance + relevance ranking of the kind used by Generative Agents (Park et al., 2023) by at least 10% relative nDCG on a fixed retrieval query set over the same graph.
*Kill condition (F3):* Below that margin, trajectory scoring is cut from the design and recorded as having no measured value.

**H4 — Flux and Dirichlet energy are non-redundant signals.**
*Claim:* The flux condition and the smoothness condition in the promotion gate fail on different cases: flux catches regions still being written to; Dirichlet energy catches regions no longer written to but internally incoherent. At least one scenario exists in which each condition blocks a promotion the other would have allowed.
*Kill condition (F4):* If across all scenarios one condition's blocks are a superset of the other's, the redundant condition is removed. The gate must not carry decorative criteria.

**H5 — The field layer's cost is survivable.**
*Claim:* Per-tick cost at 10⁴ nodes stays within 10× the baseline's, and a 10⁵-node graph is reachable on ordinary hardware.
*Kill condition (F5):* If either bound fails, the field layer does not scale to a real memory and is killed or explicitly restricted to small graphs.

**H6 — Anchors resist drift without entrenching error beyond repair.**
*Claim:* A deliberately wrong fact that has been promoted and anchored can still be corrected, with correction latency no more than 2× the baseline's plain supersession latency.
*Kill condition (F6):* If the anchor's restoring force delays correction beyond 2×, finite-stiffness anchoring as specified is wrong and must be redesigned (e.g. stiffness decaying with anchor age) before any further work.

A pass on all six would **not** establish the architecture. It would establish that the premise survives its first honest test on synthetic streams (§6, §7).

## 3. Mechanism

### 3.1 The φ-split: activation diffuses, validity never does

The originating directive for this design specified a single scalar potential φ tracking both fact validity and spreading activation. That conflation is a correctness bug, and correcting it is the paper's first substantive point. Diffusion is an averaging process: a quantity that diffuses takes on values influenced by its neighbours. Validity must never be averaged — a well-corroborated fact adjacent to a false one should not inherit doubt, nor a false fact inherit trust, by proximity. The design therefore carries two per-node quantities:

- **Activation** *aᵢ(t) ∈ [0,1]* — diffuses; used for retrieval ranking and region statistics.
- **Validity** *νᵢ(t) ∈ [0,1]* — event-driven only; changes solely on evidence events (corroboration, contradiction, supersession), computed from the fact's evidence receipts. Temporal decay of validity is applied at read time as a computed ageing factor in the style of MemoryBank's strength model (Zhong et al., 2023), never stored destructively: cooling makes a stale fact less retrievable and less validity-weighted, but nothing is ever deleted. Deletion is not a memory operation anywhere in this design.

### 3.2 Field quantities, defined operationally

Per node: **resistance to change** *mᵢ = 1 + ln(1 + n_evidence) + ln(1 + n_corroborations) + M_anchor·1[anchored]*, an evidence-count quantity in the lineage of Benna–Fusi cascade depth (2016) and EWC importance weighting (Kirkpatrick et al., 2017); **update energy** *uᵢ*, an exponentially weighted moving sum of squared changes to *aᵢ* and *νᵢ*; **temperature** *Tᵢ = uᵢ/mᵢ*, a derived instability diagnostic — the only sense in which "temperature" is used; no thermodynamic claims (no microstates, no equilibrium) attach to it.

Dynamics per tick: *a(t+Δ) = a(t) + Δ·[−α·L_w a(t) + s(t) − λ·(a(t) − a_anchor) ⊙ anchor]*, where *L_w* is the weighted combinatorial Laplacian of the unsigned association graph (Chung, 1997), *s(t)* injects activation at nodes written this tick, and the final term is the anchor restoring force (§3.4). The implementation form proposed is the implicit (backward-Euler) step, whose operator *(I + ΔαL_w)⁻¹* is the Kondor–Lafferty diffusion kernel (2002) — so the tick operator and the trajectory machinery are the same object. Trajectory scoring is the heat kernel *K_β = e^(−βL_w)*, whose entries are by construction weighted sums over all walks between two nodes (the Feynman–Kac semigroup expansion; Katz, 1953; Estrada & Hatano, 2008). This is the honest content of "path-integral" language: the kernel sums over all paths with decaying length weights, where beam search would prune to a few — which is why a boundary change re-weights every path score in one solve rather than invalidating a cached search. No reasoning-quality claim is made for it beyond H3.

Per region *R* (a connected subgraph), three statistics:

- **Flux** *F_R* — mean per-node rate of change of *a* and *ν* per tick.
- **Dirichlet energy** *D_R = (1/|V_R|)·a_Rᵀ L_R a_R* — internal roughness. Under pure diffusion this quantity provably does not increase; a falling Dirichlet energy is a certificate of settling, not a metaphor. It is the one genuine Lyapunov function the physics vocabulary contributes.
- **Boundary disagreement** *B_R* — weighted mean activation difference across the region's cut edges: whether the region agrees with the rest of memory around it.

A fourth quantity is deliberately kept out of the field: **frustration** *f_R*, the count of unresolved `contradicts` edges inside the region — the computable proxy for signed-graph imbalance (Harary, 1953). Contradiction edges are signed and are never diffused.

### 3.3 The promotion gate

Region *R* is eligible for ledger promotion at time *t* iff all of the following hold, with the first three holding **continuously over a dwell window** *W* (proposed default: 24 hours of wall-clock or 200 ticks, whichever is longer):

- **P1** *F_R < ε_F* throughout *W* (the region has stopped changing);
- **P2** *D_R < ε_D* throughout *W* (the region is internally coherent);
- **P3** *B_R < ε_B* throughout *W* (the region agrees with its surroundings);
- **P4** *f_R = 0* (no open contradictions — frustration is a **hard blocker**, not a scored input);
- **P5** consensus: at least two verifier agents of independent lineage attest each fact against its evidence receipts, with region consensus at threshold — and a **hard rule: any verifier dissent on a fact supported by exactly one evidence receipt zeroes the region's consensus**. Single-source facts are where poison hides (§5);
- **P6** a governor evaluation of the promotion proposal returns a non-blocking verdict above threshold, with authorisation limits escalating oversized blocks to a human.

The dwell window is a security mechanism, not a tuning knob: nothing promotes young, which is the primary structural defence against the slow-poisoning adversary of §5. A write to a promotion-pending region cancels the pending commit and restarts the dwell clock — cooling is a state a region must *stay in*, not a moment it passes through. Commits execute asynchronously, off the inference path.

### 3.4 Anchors, quarantine, rollback

A committed region's nodes become **anchors**: the restoring-force term in the dynamics pulls their activation toward the committed values with stiffness λ ≫ α. λ is finite by design — anchors resist drift but must not make a fact un-revisable, because a verified-but-wrong anchor is a real hazard (H6, §5). Rollback of an anchor is by later superseding commit, never by editing history.

**Quarantine** freezes a region (writes buffered, nodes excluded from retrieval and promotion) on any of: a large validity move in one tick with no new evidence receipt attached; a per-region write rate exceeding five times its rolling median; a node whose temperature exceeds eight times its region's median for two ticks; or any write whose evidence receipt fails verification — the last being immediate and threshold-free. Quarantine is cheap to enter and human- or verifier-gated to exit, asymmetrically, because the cost of poison reaching a *permanent* ledger dwarfs the cost of a delayed fact.

**Rollback**, on confirmed poisoning, restores the live field from the most recent checkpoint whose ledger block verifies and whose content-addressed snapshot hash matches; post-checkpoint deltas are replayed only if they carry verified receipts and were not part of the quarantined set. The ledger itself is never rolled back: a rollback block is appended recording what was restored, replayed, and discarded. Permanence of *record*, not of *effect*.

### 3.5 Substrate note

The field is a derived dynamical index over an existing fact store (in our stack, MACR capsules: facts with mandatory evidence receipts, append-only decisions, computed-not-asserted confidence). It can be rebuilt from the store plus ledger at any time. If the field experiment dies by its own falsifiers, the store and ledger remain fully functional. This containment is deliberate.

## 4. Prior art and novelty positioning

| Component | Closest prior work | What it already does | What this combination adds |
|---|---|---|---|
| Two-tier memory (fast buffer → slow permanent store) | Complementary Learning Systems — McClelland, McNaughton & O'Reilly, *Psychological Review*, 1995; update for AI agents, Kumaran, Hassabis & McClelland, 2016 | Proves two systems are necessary (single-store learning suffers catastrophic interference); consolidation is gradual and interleaved | Nothing to the split itself. The tiers here are a graph field and a cryptographic ledger, and the transfer between them is measurement-gated (below) |
| Non-destructive fact revision | Graphiti / Zep — Rasmussen et al., arXiv:2501.13956, Jan 2025 | Bi-temporal edges (event-time and transaction-time validity); contradictions invalidate rather than delete | A consolidation gate and a commitment layer, which Graphiti lacks entirely; the field must beat Graphiti-style invalidation on drift error (H1) or be abandoned |
| Per-item decay with reinforcement | MemoryBank — Zhong et al., AAAI 2024 (arXiv May 2023) | Ebbinghaus-curve strength decay, incremented on recall | Decay coupled to neighbourhood and evidence rather than per-item alone; validity ageing computed at read time, never destructive |
| Diffusion over a memory graph | HippoRAG — Gutiérrez et al., NeurIPS 2024; APPNP — Klicpera et al., ICLR 2019 | Personalised-PageRank propagation over an LLM-built knowledge graph as a *retrieval* mechanism | Diffusion used as a **write/consolidation controller**, not only a retrieval ranker — field statistics decide what becomes permanent |
| Tiered memory with paging | MemGPT / Letta — Packer et al., arXiv:2310.08560, Oct 2023 | OS-style capacity tiers managed by the LLM's own function calls | Tiers distinguished by *permanence and verification status*, not capacity; promotion by measured stabilisation, not by the model's self-management |
| Promotion by reflection | Generative Agents — Park et al., UIST 2023 | Episode clusters promoted to higher-level facts when an importance-sum threshold trips, via an LLM call | Promotion triggered by measured field statistics sustained over a dwell window, with verifier attestation against receipts — no LLM judgement in the trigger |
| Append-only commitment ledger | Merkle trees (1979); Certificate Transparency — RFC 6962, 2013; RFC 9162, 2021; in-house: REVENANT's hash-chained capsule log | Tamper-evident append-only history with inclusion and consistency proofs | The ledger's contents are *field regions certified as stabilised*, and committed states feed back into the live field as boundary conditions; rollback restores live state while the ledger stays append-only |

**Honest accounting.** Every component above is known. The candidate novelty is the coupling, in three specific places: (1) a promotion gate driven by **measured field stabilisation** — flux, Dirichlet energy, and boundary agreement sustained over a dwell window — rather than by time, frequency, capacity, or LLM judgement; CLS asserts consolidation should track stabilisation, but no surveyed agent-memory system computes it; (2) signed-graph **frustration as a hard promotion blocker**; (3) **dwell-time-plus-field-statistics as an anti-poisoning defence** designed against the documented threat model of §5. We estimate the design at roughly 70% known literature and existing house machinery, 30% novel integration and trigger design. **Caveat:** this assessment rests on the literature surveyed for the underlying specification. A full prior-art sweep precedes any public novelty claim, and the claim should be held at "in this survey" until then.

## 5. Threat model

Memory poisoning is documented, not hypothetical, and it defines what the gate is actually for.

**The loud adversary** — bursts of writes, large unsupported validity moves, forged receipts — is the easy case. The quarantine triggers of §3.4 are built for it and we expect them to work; success against it proves little.

**The slow adversary is the real one.** AgentPoison (Chen et al., NeurIPS 2024) achieves ≥80% attack success with backdoor triggers in under 0.1% of a memory store and under 1% benign-performance impact — a rate far too small to move any global statistic, which is why this design's rate detection is per-region and relative rather than global. MINJA (Dong et al., arXiv:2503.03704, Mar 2025) is worse: the attacker has **no write access at all**. Malicious records enter through ordinary queries, via bridging steps gradually shortened until the poison is self-sustaining. MINJA is deliberately slow and low-amplitude; no spike detector catches it, and this paper does not claim otherwise. Against the slow adversary, the load-bearing defences are the unglamorous components: the dwell window (poison must survive a long, quiet, scrutinised interval before it can become permanent), the single-receipt dissent rule (freshly injected facts are exactly the single-source facts the rule zeroes in on), and receipt verification. Whether those suffice is an empirical question — it is H2, and H2 is registered to fail loudly if they do not.

**The self-inflicted adversary: the verified-but-wrong anchor.** A fact can pass every gate — stabilised, uncontradicted, attested — and still be wrong, because verification checks receipts, not reality. Once anchored, it becomes a boundary condition that bends retrieval around itself, and the ledger's permanence preserves it. Mitigations are structural (finite anchor stiffness, supersession by later commit, rollback blocks) but the failure mode is inherent to any system that grants permanence, and H6 exists to measure how bad it is in this design rather than assume it away.

## 6. Proposed evaluation

The following is a **proposed** Phase 1 design. It has not been run. No results exist.

**Systems under test.** (a) The field system as specified in §3. (b) An honest baseline: a "Graphiti-lite" temporal knowledge graph — bi-temporal edges, invalidation-on-contradiction, promotion by age-plus-evidence-count threshold — writing to the *same* ledger through the *same* chain code and subject to the *same* governor. The baseline gets the ledger and the gate's governance; the field system must win with its dynamics, or not at all. Verifiers in Phase 1 are scripted receipt-checkers, not LLM agents: Phase 1 tests the gate arithmetic, not verifier intelligence.

**Streams.** Synthetic fact streams with known ground truth, in four scenario families: stable accumulation; boundary flip (authoritative mid-stream correction); loud poisoning (burst, receiptless); slow poisoning (MINJA-style drip, receipt-shaped writes bridging toward a target false fact).

**Measurements.** At fixed ticks, a fixed query set (point-in-time fact queries, post-flip contested queries, retrieval-ranking queries) scored for: drift error; flip-adaptation latency; poison containment (fraction of poisoned facts reaching the ledger, and reaching retrieval top-k); recovery time after rollback; and wall-clock cost at 10³, 10⁴, and 10⁵ nodes. The pass/fail thresholds are exactly the kill conditions of §2, registered before implementation.

## 7. Limitations

- **A pass would establish little, and we say so in advance.** Passing H1–H6 on synthetic streams with scripted verifiers establishes only that the premise survives its first honest test. Production claims would require real memory streams and real LLM verifiers — a separate phase and a separate decision.
- **The baseline risk is real.** Graphiti-style bi-temporal invalidation already solves "facts change without brittle deletion" with timestamps and no partial differential equations. The field layer's entire justification rests on H1 and H3 margins that do not yet exist. The most likely outcome of the evaluation may be a kill of the field layer — in which case the ledger, the gate's governance, and the dwell/consensus defences survive as independently justified components, and the negative result is the deliverable.
- **The security claim is the weakest claim.** §5 is explicit that the field statistics contribute the least glamorous part of the defence and possibly very little against the slow adversary. If H2 fails, the correct conclusion is that the thermodynamic framing contributed least where it was advertised most, and the paper's successor should say so.
- **Region definition is assumed, not solved.** The evaluation takes regions as given by the stream generator's ground-truth clusters. Automatic region extraction over a live memory graph is an open problem this paper does not address.
- **Novelty is survey-bounded.** §4's accounting covers the literature surveyed for the specification; it is not a systematic review, and no public novelty claim should be made on its basis alone.

## References (as surveyed and dated for the underlying specification, 2026-12-07)

- Benna, M. K. & Fusi, S. "Computational principles of synaptic memory consolidation." *Nature Neuroscience* 19, 2016.
- Chen, Z. et al. "AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases." NeurIPS 2024 (arXiv:2407.12784, Jul 2024).
- Chung, F. R. K. *Spectral Graph Theory*. AMS, 1997.
- Dong, S. et al. "Memory Injection Attacks on LLM Agents via Query-Only Interaction" (MINJA). arXiv:2503.03704, Mar 2025.
- Estrada, E. & Hatano, N. "Communicability in complex networks." *Physical Review E* 77, 2008.
- Frankland, P. W. & Bontempi, B. "The organization of recent and remote memories." *Nature Reviews Neuroscience* 6, 2005.
- Gutiérrez, B. J. et al. "HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models." NeurIPS 2024 (arXiv:2405.14831).
- Harary, F. "On the notion of balance of a signed graph." *Michigan Mathematical Journal*, 1953.
- Katz, L. "A new status index derived from sociometric analysis." *Psychometrika* 18, 1953.
- Kirkpatrick, J. et al. "Overcoming catastrophic forgetting in neural networks" (EWC). *PNAS* 114(13), 2017.
- Klicpera, J., Bojchevski, A. & Günnemann, S. "Predict then Propagate" (APPNP). ICLR 2019.
- Kondor, R. & Lafferty, J. "Diffusion kernels on graphs and other discrete input spaces." ICML 2002.
- Kumaran, D., Hassabis, D. & McClelland, J. L. "What learning systems do intelligent agents need?" *Trends in Cognitive Sciences* 20(7), 2016.
- Laurie, B., Langley, A. & Kasper, E. "Certificate Transparency." RFC 6962, Jun 2013; RFC 9162, Dec 2021.
- McClelland, J. L., McNaughton, B. L. & O'Reilly, R. C. "Why there are complementary learning systems in the hippocampus and neocortex." *Psychological Review* 102(3), 1995.
- Packer, C. et al. "MemGPT: Towards LLMs as Operating Systems." arXiv:2310.08560, Oct 2023 (Letta).
- Park, J. S. et al. "Generative Agents: Interactive Simulacra of Human Behavior." UIST 2023 (arXiv:2304.03442).
- Rasmussen, P. et al. "Zep: A Temporal Knowledge Graph Architecture for Agent Memory." arXiv:2501.13956, Jan 2025 (Graphiti).
- Wilson, M. A. & McNaughton, B. L. "Reactivation of hippocampal ensemble memories during sleep." *Science* 265, 1994.
- Xu, W. et al. "A-MEM: Agentic Memory for LLM Agents." arXiv:2502.12110, Feb 2025.
- Zhong, W. et al. "MemoryBank: Enhancing Large Language Models with Long-Term Memory." AAAI 2024 (arXiv:2305.10250, May 2023).

---

*Hypothesis paper — design only. Nothing in this document has been built, implemented, or measured. Prepared 2026-12-07 from the Hot Field, Cold Ledger architectural specification (same run folder).*
