# Related work: how the papers connect to the report

This guide is grounded in `docs/report/memstate_review.tex` and the nine locally stored paper texts (`docs/papers/`). Proposal numbers (P1–P11) belong to the TeX document's **Future Directions: Research Proposals** section; the Markdown report has no P1–P11 (there, `[P1]` is the GEM paper, and §7.9 ranks six directions led by C3′). Connections described as suggestions are synthesis, not claims that the report implements them. Paper results are the authors' claims; this guide adds no MemState runtime findings.

## Summary position

Agent memory needs correctness over a changing state, not only a plausible answer. GEM supplies that contract. The report strengthens it with **C1′** (valid-time query soundness), **C3′** (bounded and visible dependency consistency), and **C4′** (evidence-backed provenance). The existing bitemporal work, built in a patched copy of MemState on LadybugDB and measured in the recorded run of record, supports the temporal argument; the reference GEM covers C3′'s flagging core and the C4′ probe. The eleven proposals are a research agenda, not eleven completed contributions.

The central distinction is between **abstraction**, **prototype**, and **proposed extension**. A missing implementation of C3 in the prototype does not refute GEM's C3. Conversely, a reference implementation satisfying the suite's C1–C6 checks can expose a missing temporal requirement. Passing these checks is not a proof of universal conformance.

## Proposal key

| ID | Direction in the TeX report |
|---|---|
| 1 | Bounded, visible propagation (C3′) |
| 2 | Confidence-gated dependency discovery and propagation precision |
| 3 | Evidence-backed provenance, erasure and non-destructive failure (C4′) |
| 4 | Topic kinds, entity/topic routing and measurable promotion |
| 5 | RL-free retention based on attributed use and evidence |
| 6 | LLM relation classification with declarative conflict resolution |
| 7 | Unified evaluation of answers, operations and stored state |
| 8 | MemState through MAFBench; diagnose selective-forgetting failures |
| 9 | GEM-governed memory shared by agents |
| 10 | Native-engine requirements and a near-term substrate |
| 11 | Further comparison: TOKI, Supermemory and Zep directions |

C1′ is the already demonstrated foundation in this report, rather than a separately numbered future proposal.

## How each paper connects

### 1. GEM / MemState: the contract

Source: [GEM](papers/2605.26252v1.md), **§§2–3**, especially **Definitions 1–4**, **§4.2 Listing 1**, **§4.3**, and **§5**.

- **Connects to:** every proposal; most directly 1, 3, 5, 7, 9 and 10.
- **Borrowed:** explicit content/structure/policies, four state-level operators, C1–C6, declarative event–condition–action policies, and the native-engine/evaluation/privacy agenda.
- **Extension in the report:** temporal reads are made explicit, dependency flags are made visible and repair is bounded, and provenance is made to resolve to retained evidence. Proposals 2–6 investigate mechanisms for meeting this contract more reliably.
- **Novelty boundary:** GEM (§4.3) already names first-class bitemporal attributes, compiled policy postconditions and a single read-modify-write primitive for salience as native-engine directions, and §5 sets the engine agenda. These are not to be presented as discoveries absent from the paper. It defines no time axes or read rule for them. Its structural observations in §3.4 are explicitly not theorems.
- **Questions raised:** How does a deadline update pass through all four operators, and which condition does each failure violate? Why do ordinary atomic transactions alone not provide C5 and C6?

### 2. Zep: the temporal model and the evidence-store precedent

Source: [Zep](papers/2501.13956.md), **§2.1**, **§2.2.3**, **§3**, **§5 (Conclusion)**.

- **Connects to:** C1′; proposals 3, 4, 10 and 11.
- **Borrowed:** episode reference time, valid-time and system-time intervals, non-destructive invalidation, and bidirectional links from extracted facts to source episodes.
- **Extension in the report:** the temporal model is applied to GEM's field histories, and the value a read should return is formalized, including expired overrides and queries about earlier beliefs. Proposal 3 uses source evidence to strengthen C4; proposal 4 takes entity retrieval as a useful comparison to topic routing.
- **Novelty boundary:** two timelines and four timestamps are, in the report's reading, the standard bitemporal model in the form Zep uses; Zep itself calls its bi-temporal approach a novel advancement for LLM knowledge-graph construction (§2.1), so the claim is that bitemporality is not novel for the report, not that Zep never claimed it. The contribution is the GEM contract, read semantics, integration and evaluation. Zep specifies only invalidation of contradicted edges; scoped-override layering and "believed on" queries are not in the paper, and the report's reading of Graphiti's code suggests they are not provided either [INFERENCE: code reading, nothing run]. A temporal filter also does not by itself settle conflict precedence or override scope.
- **Questions raised:** How are "true on Tuesday" and "what was believed on Tuesday" distinguished on two time axes? How does a correction learned on Friday change the latter without destroying the former history?

### 3. StateMemBench / StateMem: dependency flags and a diagnostic benchmark

Source: [Can Agent Memory Systems Track Evolving State?](papers/2608.19652v1.md), **§3**, **§4.1–4.3**, **§5.1–5.3**, **§6.3**, **Appendix H**.

- **Connects to:** proposals 1, 2, 5, 7 and 8.
- **Borrowed:** ingestion-time typed dependencies; hard/soft priorities; deterministic `needs_recheck` marking; exposing stale-state flags to the answerer; symbolic replay, closed answer pools and anti-trap cases.
- **Extension in the report:** persisted repair with a policy-defined bound (1); measurement of false and missed flags while inferred links are gated (2); use of priority in retention (5); inspection of stored state to distinguish retrieval failures from state-maintenance failures (7–8).
- **Novelty boundary:** dependency tracking and visible flags already exist here. StateMem §5.3 asks the LLM to recompute the answer from flags; a stronger proposal specifies when repaired state is persisted, when the flag clears, and what happens if repair misses its deadline. Low drift alone is misleading when a method mostly answers outside the closed pool (§6.3).
- **Questions raised:** When income changes while a stored budget depends on it, which units become stale, what does a read expose, and how does an anti-trap case detect unnecessary invalidation?

### 4. Hindsight: typed memory, inferred links and fixed evidence updates

Source: [Hindsight](papers/2512.12818.md), **§3.1–3.2**, **§4.1.4–4.1.5**, **§4.2**, **§5.5–5.6**.

- **Connects to:** proposals 2, 4, 5, 6 and 7; also motivates repair visibility in 1.
- **Borrowed:** world/experience/opinion/observation roles; LLM-extracted causal links; asynchronous observation regeneration; multi-channel retrieval; fixed evidence-conditioned opinion confidence updates.
- **Extension in the report:** retrieval-helping association links are separated from revision-triggering extension links (2); topic-specific policies are used (4); reinforcement is adapted into retention under GEM's constraints (5); resolution is constrained with executable rules (6).
- **Novelty boundary:** opinion confidence is not retention salience. Hindsight's §5.5 already combines LLM assessment with a fixed numeric update, so "LLM classifies, rules update" alone is not novel. The stronger target is verifiable state transitions, provenance preservation, and termination/confluence across interacting rules. The report's production-system claim about relation classification requires a separate code/version citation; the paper alone supports the narrower opinion and background mechanisms above.
- **Questions raised:** How do confidence that a fact is true, its relevance to the task, and the frequency of its retrieval differ? Why can reinforcing every retrieved item protect irrelevant or stale content?

### 5. MemTX: transactional commit and cascading repair as nearby prior art

Source: [MemTX](papers/2607.23929v2.md), **§3.1–3.5**, **§4**, **§5**, **Appendix H**.

- **Connects to:** proposals 1, 3, 6, 7, 9 and 10.
- **Borrowed/comparison:** staged writes, lifecycle-scoped reads, explicit commit validation, derivation DAGs and type-specific repair; a scripted conformance suite alongside model-driven tasks.
- **Extension in the report:** GEM's repair-latency contract and its interaction with read-induced salience and bounded recoverable forgetting are studied. Transactional baselines isolate what governance adds beyond commit safety.
- **Novelty boundary:** source-aware conflict adjudication, quarantine, transitive repair and shared-scope permissions already exist here. The paper calls its five read levels isolation levels but defines them by the lifecycle states a read exposes and never compares them with SQL levels, so they are not to be equated with SQL isolation. Its strong action gate is existential over the snapshot; §3.5 explicitly says it does not certify the specific inputs of an action. Repair covers only recorded provenance (§3.4). Compensation applies only to tools designated reversible; otherwise an effect is recorded as leaked.
- **Questions raised:** How does a "write" differ from a "belief commit"? Why is proving action gating different from proving that an answer used valid evidence? What does the proposed GEM study measure that MemTX's commit protocol does not settle?

### 6. TOKI: the strongest novelty check for temporal conflict semantics

Source: [TOKI](papers/2606.06240v1.md), **§2.1–2.2**, **§3.1–3.3**, **§4.5**, **§6**, **Appendices B.8 and E.7**.

- **Connects to:** C1′; proposals 3, 6, 7, 9, 10 and especially 11.
- **Borrowed/comparison:** bitemporal as-of views, current/audit rows, typed winner-selection operators, provenance and explicit isolation preconditions; replay inconsistency, belief-drift skew and audit erasure as separate anomalies.
- **Extension to investigate:** GEM's temporal reads and governance obligations are placed beside TOKI's write-resolution guarantees, asking whether bounded repair, scoped overrides, retention and retrieval adaptation introduce contracts outside its operator guarantees.
- **Novelty boundary:** the report explicitly leaves a fuller TOKI comparison open. No new bitemporal algebra, verified conflict resolution, audit preservation, or confluence is to be claimed without comparing TOKI's definitions and assumptions. Its guarantees are conditional on enforcement and isolation; §6 limits deployment and evaluation scope. A formal guarantee about writes does not automatically establish every GEM trajectory property.
- **Questions raised:** In which schedule does an unlogged LLM re-adjudication change a winner? How does preventing that anomaly differ from returning the right value for a historical query?

### 7. MAFBench: evaluation infrastructure and integration opportunity

Source: [MAFBench](papers/2602.03128v2.md), **§2.2.4**, **§3–3.1**, **§4.1.2**, **§4.3**, **§6**.

- **Connects to:** proposals 7, 8 and 9.
- **Borrowed:** a common adapter pipeline, configuration parity, controlled variation, memory competencies, and separation of paradigm from implementation via reference implementations.
- **Extension in the report:** a state reader and condition-level scoring are added (7), MemState is attached as a memory backend while the framework is held fixed (8), and shared governed memory and interference across agents are then examined (9).
- **Novelty boundary:** MAFBench evaluates framework-native memory and intentionally excludes plugin memory layers. Its adapter already enables backend comparisons; the new contribution is a concrete governed backend, diagnostic instrumentation and experiments. Selective Forgetting here means knowledge revision, which is different from GEM's recoverable attenuation under C5.
- **Questions raised:** What are the independent variable, fixed variables, baseline and measurements of the MemState integration experiment? Why would changing both framework and memory backend confound the result?

### 8. Anatomy of Agentic Memory: evaluation discipline

Source: [Anatomy survey](papers/2602.19320.md), **§3**, **§4.2–4.5**, **Appendix D.3**.

- **Connects to:** proposal 7; indirectly 4 and 10.
- **Borrowed:** structural taxonomy, full-context comparison and saturation diagnosis, lexical-metric failure analysis, judge-prompt sensitivity, backbone format reliability, and cost decomposition.
- **Extension in the report:** answer quality remains one measurement, while stored-state correctness gets a separate oracle. Acquisition failures, retrieval failures, state failures and answer reasoning failures need separate attribution.
- **Novelty boundary:** its evidence that semantic judges outperform lexical overlap does not mean a judge seeing only an answer can detect lost provenance. Nor does a zero full-context accuracy advantage make memory useless: the survey explicitly allows efficiency, updateability, robustness and evidence faithfulness as benefits.
- **Questions raised:** Why can two systems return the same correct answer while only one preserves the required history? What must each evaluator observe to detect the difference?

### 9. Graph-based Agent Memory survey: representation choices

Source: [Graph survey](papers/2602.05665.md), **§III**, **§V.C–V.E**, **§VII**, **§X**.

- **Connects to:** proposals 2, 3, 4, 9 and 10.
- **Borrowed:** knowledge versus experience memory, temporal/hierarchical/hypergraph/hybrid designs, lifecycle organization, graph-quality concerns and multi-agent coordination questions.
- **Extension in the report:** representations and topic kinds are selected under a common GEM contract, then routing, promotion, dependency precision and schema drift are measured. The survey motivates alternatives; it does not select a winner for these workloads.
- **Novelty boundary:** taxonomy describes representation and operations, whereas GEM specifies permitted evolution. A topic containing several fields is not automatically a hyperedge. The local conversion warns that Figure 6's printed labels mix descriptions; the explanatory §V prose is to be used for definitions.
- **Questions raised:** When is an entity graph, a topic node, or a hyperedge the better unit, and which costs shift between ingestion, maintenance and retrieval?

## Reading order

A workable order: the report; GEM; Zep; StateMemBench; MAFBench; Anatomy; the graph survey; Hindsight; MemTX; TOKI.

This puts the two papers from the GEM authors' group (GEM and MAFBench) and the existing temporal contribution early, then develops evaluation and representation choices before the transactional novelty checks. The graph survey's vocabulary can be read earlier as needed, without working through its full catalog. For each paper, the problem, mechanism, evidence, limitation and exact proposal connection are worth recording.

## Suggested research focus

"How can governed agent memory maintain temporally valid, evidence-backed state while bounding the time and cost of dependency repair?"

This is a suggested focus, not a claim of implemented scope. The temporal demo supplies a concrete entry point; proposals 1–3 supply the next semantic questions; proposal 7 provides evaluation; proposals 8–10 provide integration and systems extensions. Retention (5), heterogeneous units (4) and conflict rules (6) remain choices to prioritize, rather than prerequisites that must all be solved at once.
