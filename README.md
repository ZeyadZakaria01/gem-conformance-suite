# GEM Conformance Suite

A test suite that measures [MemState](https://github.com/CoDS-GCS/MemState) against the correctness conditions of the paper it implements: *Is Agent Memory a Database? Rethinking Data Foundations for Long-Term AI Agent Memory* (Orogat & Mansour, CoDS Lab, Concordia University, [arXiv:2605.26252](https://arxiv.org/abs/2605.26252)).

The paper defines Governed Evolving Memory (GEM) and six conditions, C1–C6, that an agent's memory must satisfy as facts change. The suite checks them on **stored state** (current values, field histories, salience, archived flags and edges), because a chat answer can be correct while the state behind it is not.

**Main results.** When unmodified MemState merges duplicate topics, a superseded value can become current. It also commits part of a rejected write, does not flag dependent topics, archives nothing as memory grows to 2,000 topics (its own limit is 500), and accepts no dates. My patch fixes the merge and the time cases; the other gaps remain. Separately, a reference GEM that passes the C1–C6 checks still cannot answer two of six time questions with one timestamp per value, so I propose an amendment to C1.

The repository contains:

- **The conformance suite**, run on unmodified MemState, a versioned-row baseline, and a small reference GEM built to the paper's definitions.
- **A patch to MemState** in three steps: a port from Kuzu, which is archived, to LadybugDB; bitemporal field histories; and merging by valid time. MemState already stamps each value with `valid_from` at write time. The patch lets a write supply that date, and adds end dates and recorded time. This is the standard bitemporal model in the form [Zep](https://arxiv.org/abs/2501.13956) uses, and a direction the paper itself names for a native engine (§4.3).
- **A [report](docs/report/gem-limitations-and-directions.md)** on the limits of GEM and of MAFBench, with research directions.

MemState describes itself as a proof of concept, not a full implementation, and the results should be read that way. Some of them differ from what the paper states: §4.3 says that C1, C2 and C4 hold by construction and that C5 and C6 hold under transitions, while the suite finds cases where C2 and C5 fail and C4 holds only partly.

## Results

From the [run of record](runs/record/20261021-194912/scorecard.md) (MemState at `945d7c4`):

| Condition | What is checked | MemState | Patched | Reference GEM | Versioned row |
|---|---|---|---|---|---|
| C1 Query soundness | A plain read returns the latest value | pass | pass | pass | pass |
| C2(a) Transition soundness | A merge does not make a superseded value current | fail | **pass** | pass | not scored |
| C2(b) | A rejected write stores nothing | fail | fail | pass | pass |
| C2(c) | A policy added at runtime is enforced | absent | absent | pass | absent |
| C2(d) | In the temporary-override stories, a value ended by a later statement is not returned as current ¹ | pass | pass | pass | pass |
| C3 Dependency consistency | An update triggers evaluation of dependent topics | absent | absent | pass | absent |
| C4 Provenance preservation ² | History survives updates, merges and a 501st write to a field; empty writes replace nothing | partial | partial | pass | pass |
| C5 Bounded active state | Mechanism: a low-salience topic without fields is archived at 500 topics | pass | pass | pass | absent |
| C5 | Natural use: topics are archived as memory grows to 2,000 topics | fail | fail | pass | absent |
| C6 Retrieval-induced adaptation | Retrieval raises salience and protects from forgetting | pass | pass | pass | absent |
| T1–T6 Time probes ³ | Retroactive, out-of-order, future-dated and temporary values; as-of reads | absent | **pass** | pass ⁴ | absent |

`pass`: holds in every case that could run. `partial`: holds in some. `fail`: implemented, but behaves incorrectly. `absent`: not implemented, confirmed by a probe. `not scored`: no case could run. C2(a)–(d) are the suite's own split of C2.

¹ An override that has only passed its own end date counts under T4, not here. MemState still returns it, and passes this row.<br>
² Cases that could not run are not counted: forgetting on both MemState columns (a topic with fields cannot be forgotten through its API), the dated merge on unmodified MemState, and forgetting and both merges on the versioned row.<br>
³ These test my proposed amendment to C1 (C1′ in the report), not a claim of the paper.<br>
⁴ With the amendment. Without it, the reference GEM still passes every C1–C6 check, but T4 (a temporary value that has ended) and T5 (what memory believed on a past date) are absent.

### What this shows

- **The merge.** MemState merges topics that share a title and keeps one of them. When the dropped topic held the newer deadline, the old deadline became current. This was arranged and reproduced in 20 of 20 repetitions, so it shows that the case exists, not how often it occurs. With random topic IDs it happened in 11 of 20. After the patch it happened in 0 of 20 both ways.
- **Time.** The six probes hand memory the correct dates, so they test storage and reads only. Getting dates out of chat is harder. With `qwen3.5:4b`, reasoning on, and a rule in the patch that resolves "two weeks ago" against the message date, the start date was stored correctly in 10 of 10 runs, but the question about duration was answered correctly in only 6.
- **State masking.** In a second arrangement, the copy that survives the merge holds only the newest deadline. MemState then loses the older deadline and the reason it changed. `qwen3.5:4b` still answered the current-deadline question correctly in 10 of 10 runs, because that question never touches what was lost.
- **What a versioned row lacks.** It passes C1, atomic commit and the C4 cases that could run, but has no dependency tracking, forgetting or salience.

MemState's own 39 tests pass, unedited, at every patch step.

## Quick start

You need Linux, Git, [uv](https://docs.astral.sh/uv/) and Python 3.12. These steps need no GPU, API key or running server.

```bash
git clone https://github.com/ZeyadZakaria01/gem-conformance-suite.git
cd gem-conformance-suite
git submodule update --init

# the patched copy of MemState (patch steps 1-3)
git -C MemState fetch "$PWD/patches/bitemporal.bundle" 'refs/heads/bitemporal:refs/heads/bitemporal' 'refs/superseded/*:refs/superseded/*'
git -C MemState worktree add ../MemState-patched bitemporal

uv venv -p 3.12 .venv
uv pip install -p .venv -e 'MemState[embedding]' 'kuzu==0.11.3' 'ladybug==0.21.2' httpx pytest pytest-asyncio ruff
git -C MemState checkout -- src/memstate.egg-info   # pip rewrites it; keep the submodule unmodified
```

Run the checks on the in-process systems (a few minutes), or replay the recorded chats:

```bash
.venv/bin/python -m demo.run --systems baseline,reference-gem-p1,reference-gem-p2
.venv/bin/python -m demo.chat.run replay
```

`p1` is the reference GEM without the amendment, and `p2` is with it.

To reproduce the merge result, compare MemState with the patched version. The runner starts and stops the servers:

```bash
mkdir -p .runtime
flock .runtime/server.lock .venv/bin/python -m demo.run --systems upstream,step3 --checks 'C2(a)'
```

The [demo runbook](docs/demo-runbook.md) covers the time probes, live mode and chat. The [operating manual](docs/suite.md) covers every option.

## Documentation

| Document | Contents |
|---|---|
| [Report](docs/report/gem-limitations-and-directions.md) | Limits of GEM and MAFBench, proposed refinements, method (§9) |
| [Findings](docs/findings.md) | Each measured behaviour, with the command that reproduces it |
| [Alignment](docs/papers/2605.26252v1-alignment.md) | How MemState's code lines up with the paper, condition by condition |
| [Time probe cases](docs/time-probe-cases.md) | Worked examples for C4, T5 and T6 |
| [Related work](docs/related-work.md) | How GEM relates to eight other papers |
| [Design decisions](docs/adr/) | Why the suite measures what it measures |
| [Glossary](GLOSSARY.md) | Terms used in the code and the report |
