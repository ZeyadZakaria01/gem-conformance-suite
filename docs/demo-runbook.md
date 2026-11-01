# Demo runbook

Every block below is self-contained and is pasted whole into a terminal; each starts with `cd` into the repository. Commands and outputs were checked on 2026-10-27. Every option is documented in [`suite.md`](suite.md).

The demo consists of three separate activities:

| Activity | What is shown | Servers | Ollama |
|---|---|---|---|
| [1. Automated checks](#1-automated-checks) | stored state against C1–C6 and the time probes T1–T6 | started and stopped by the runner | no |
| [2. Live checks](#2-c1-live-in-the-graph-explorer) and [3. API by hand](#3-the-temporal-extension-by-hand-t4-t5-t6) | the same structured operations, paused or typed by hand | one, started by hand | no |
| [4. Chat](#4-chat-natural-language-through-an-llm) | natural language → LLM routing/extraction → memory → LLM answer | two, started by hand | yes |

`upstream` is MemState as published (`945d7c4`). `step3` is the patched MemState with all three patch steps: LadybugDB, bitemporal field histories, merge by valid time.

## Contents

| Topic | Section | Duration |
|---|---|---|
| A check, end to end | [1a](#1a-c1-the-control) | 10 s |
| The merge defect and its fix | [1b](#1b-c2a-the-merge-upstream-fails-step3-passes) | 40 s |
| Time probes T1–T6 | [1c](#1c-time-probes-t1t6) | 40 s |
| Where results are kept | [1d](#1d-results-scratch-runs-and-the-run-of-record) | |
| The Graph Explorer during a check | [2](#2-c1-live-in-the-graph-explorer) | 1 min |
| Valid time vs recorded time | [3](#3-the-temporal-extension-by-hand-t4-t5-t6), T5 | 1 min |
| The LLM chat | [4a replay](#4a-replay-of-the-recorded-chats), [4b live](#4b-live-chat-with-a-reference-time) | instant / 1 min |
| Code walkthrough | [5](#5-code-walkthrough) | |
| The suite's own tests | [6](#6-the-suites-own-tests) | 45 s |
| Recovery | [Troubleshooting](#troubleshooting) | |

## 1. Automated checks

No server is started by hand and no Ollama is needed. The runner starts each MemState server on a fresh database, runs the check and stops the server. The full output is long; the `grep` keeps one verdict line per row.

```bash
cd ~/personal/gem-conformance-suite
.venv/bin/python -m demo.run --list
```

### 1a. C1, the control

`Deadline = March 15` is written and updated to `April 20`; a plain read returns only April 20, a history read returns both.

```bash
cd ~/personal/gem-conformance-suite
.venv/bin/python -m demo.run --systems upstream,step3 --checks C1 | grep -E '^- C1|Results:'
```

Expected: `C1 on upstream: **pass**`, `C1 on step3: **pass**`.

### 1b. C2(a), the merge: upstream fails, step3 passes

Two duplicate topics are merged, with the newer value on the topic the merge drops; 20 repetitions.

```bash
cd ~/personal/gem-conformance-suite
.venv/bin/python -m demo.run --systems upstream,step3 --checks 'C2(a)' | grep -E '^- C2|Results:'
```

Expected: upstream `fail` (20 of 20 repetitions leave the stale `March 15` current), step3 `pass` (0 of 20). The quotes around `'C2(a)'` are required by the shell.

### 1c. Time probes T1–T6

`--checks T1` runs the whole time-probe check, so all six rows are printed.

```bash
cd ~/personal/gem-conformance-suite
.venv/bin/python -m demo.run --systems upstream,step3 --checks T1 | grep -E '^- T[1-6]|Results:'
```

Expected: upstream `absent` on all six (its API accepts no dates), step3 `pass` on all six. Story dates are shifted so that each story's "today" is the run day, so a label such as "Dec 20" is printed with a shifted date.

### 1d. Results: scratch runs and the run of record

| Folder | Content | In git |
|---|---|---|
| `runs/results/<run id>/` | every recorded-mode run, including the ones above | no (scratch) |
| `runs/results-live/<run id>/` | every live run | no (scratch) |
| `runs/record/20261021-194912/` | **the run of record cited by the report**: 7 systems, all checks, both chat cases | yes |
| `runs/record/20261021-085949/` | the same run on superseded patch commits, evidence for findings F32–F35 | yes |
| `runs/recordings/`, `runs/chat-series/` | chat takes of record and the 10-take series | yes |

```bash
cd ~/personal/gem-conformance-suite
less runs/record/20261021-194912/scorecard.md                          # the scorecard the report cites (q quits)
less "runs/results/$(ls -t runs/results | head -1)/scorecard.md"      # the most recent scratch run
```

### 1e. In-process systems (seconds)

The baseline and the reference GEM run in-process: no server, no lock.

```bash
cd ~/personal/gem-conformance-suite
.venv/bin/python -m demo.run --systems baseline --checks C1 | grep -E '^- C1'
.venv/bin/python -m demo.run --systems reference-gem-p2 --checks T1 | grep -E '^- T[1-6]'
```

Every check on the in-process systems (`--systems reference-gem-p1,reference-gem-p2,baseline`) takes about 5 minutes because of the C5 ramps.

## 2. C1 live in the Graph Explorer

**Terminal 1**: patched MemState on a fresh database, left running.

```bash
cd ~/personal/gem-conformance-suite
bash scripts/run_memstate.sh --patched
```

Once `Uvicorn running on http://127.0.0.1:8765` is printed, the Graph Explorer is at <http://127.0.0.1:8765/ui/>.

**Terminal 2**: C1 against that server, paused after every write and read.

```bash
cd ~/personal/gem-conformance-suite
.venv/bin/python -m demo.run --mode live --url http://127.0.0.1:8765 --as step3 --checks C1 --step
```

The run pauses four times; Enter continues, and the Explorer's refresh button updates the view (it does not refresh on its own):

1. after `ingest new_topic 'Website Redesign [live C1 …]'` with `Deadline='March 15'`: the topic appears;
2. after `ingest version_field` with `Deadline='April 20'`: the Deadline timeline holds two entries;
3. after the plain read, and 4. after the history read: the topic's salience badge rises.

Expected end: `C1 (control) … pass`, results in `runs/results-live/<run id>/`.

- `--as step3` labels the server for check selection only; the server's code is whatever Terminal 1 started.
- `--step` means a pause after each step, not patch step 3. `--delay 5` pauses 5 s instead of waiting for Enter.
- Upstream is watched the same way: `bash scripts/run_memstate.sh` (no `--patched`) in Terminal 1, `--as upstream` in Terminal 2.
- One database serves the whole live session; every title gets ` [live <check> <time>]` appended so runs do not collide.

The server is stopped with Ctrl-C in Terminal 1.

## 3. The temporal extension by hand (T4, T5, T6)

Requires the patched server of section 2, Terminal 1 (`bash scripts/run_memstate.sh --patched`). No Ollama.

The evidence is the `current` field of the `/v1/query` response. The Explorer's timeline lists entries by `valid_from`, but it does not show a read at a chosen date.

**Terminal 2, pasted once**: helpers. `ingest` prints the topic id; `current TOPIC FIELD [EXTRA]` prints the field's current value for a read with the extra JSON members (`null` = no value).

```bash
cd ~/personal/gem-conformance-suite
API=http://127.0.0.1:8765
RUN=$(date +%H%M%S)   # unique titles: MemState merges topics with the same title
ingest() { curl -s "$API/v1/ingest" -H 'Content-Type: application/json' -d "$1" | jq -r .topic_id; }
current() {
  curl -s "$API/v1/query" -H 'Content-Type: application/json' \
    -d '{"q":"read","stages":["temporal"],"topic_ids":["'"$1"'"]'"${3:+,$3}"'}' |
  jq -c --arg f "$2" '.candidates[].fields[] | select(.name == $f) | .current.value'
}
now() { date -u +%Y-%m-%dT%H:%M:%S+00:00; }
```

### T4: a scoped override lapses

Budget 50 USD from Sep 1; "80 USD for October only".

```bash
T=$(ingest '{"placement":"new_topic","title":"T4 budget '"$RUN"'","fields":[{"name":"Budget","value":"50 USD","valid_from":"2026-09-01"}]}')
ingest '{"placement":"version_field","topic_id":"'"$T"'","fields":[{"name":"Budget","value":"80 USD","valid_from":"2026-10-01","invalid_at":"2026-11-01"}]}' >/dev/null
current "$T" Budget '"valid_at":"2026-10-15"'   # "80 USD": inside the override
current "$T" Budget '"valid_at":"2026-11-05"'   # "50 USD": the override has lapsed
```

### T5: what was true vs what memory believed

Deadline April 20 (valid from Jan 5); later the deadline is learned to have moved to May 1 from Feb 1. `recorded_at` is the server's own clock at write time and cannot be backdated, so a moment between the two writes is noted.

```bash
T=$(ingest '{"placement":"new_topic","title":"T5 deadline '"$RUN"'","fields":[{"name":"Deadline","value":"April 20","valid_from":"2026-01-05"}]}')
sleep 1; M=$(now); echo "noted moment: $M"; sleep 1
ingest '{"placement":"version_field","topic_id":"'"$T"'","fields":[{"name":"Deadline","value":"May 1","valid_from":"2026-02-01"}]}' >/dev/null
current "$T" Deadline '"valid_at":"2026-02-10"'                          # "May 1": true on Feb 10, as known now
current "$T" Deadline '"valid_at":"2026-02-10","recorded_at":"'"$M"'"'   # "April 20": what memory held at the noted moment
current "$T" Deadline                                                    # "May 1": plain read
```

### T6: a future value with nothing before it

"Premium from December 1" is the only value.

```bash
T=$(ingest '{"placement":"new_topic","title":"T6 tier '"$RUN"'","fields":[{"name":"Tier","value":"premium","valid_from":"2026-12-01"}]}')
current "$T" Tier '"valid_at":"2026-11-20"'   # null: no current value yet
current "$T" Tier '"valid_at":"2026-12-05"'   # "premium"
```

### Full stored history of the last topic

```bash
curl -s "$API/api/ui/topics/$T" | jq '.fields'
```

### The same requests in the browser

Interactive API docs: <http://127.0.0.1:8765/docs>. `POST /v1/ingest` takes the JSON bodies above (with the topic id in place of `"$T"`), then `POST /v1/query`:

```json
{"q": "read", "stages": ["temporal"], "topic_ids": ["<topic id>"], "valid_at": "2026-10-15"}
```

## 4. Chat: natural language through an LLM

The structured checks hand MemState the intended fields directly. Chat tests whether the LLM produces those inputs and uses what is stored. Live chat is non-deterministic: one take proves nothing, and the findings rest on 10-take series (`runs/chat-series/`).

### 4a. Replay of the recorded chats

No server, no Ollama, no GPU.

```bash
cd ~/personal/gem-conformance-suite
.venv/bin/python -m demo.chat.run replay runs/recordings/two-weeks-20261021-194912.json | less
.venv/bin/python -m demo.chat.run replay runs/recordings/bad-merge-20261021-194912.json | less
```

### 4b. Live chat with a reference time

Any MemState from sections 2–3 is stopped first (Ctrl-C in its terminal). **Terminal 1**: Ollama, its proxy and patched MemState under one lock, with `qwen3.5:4b` and reasoning on (`GEM_THINK=1`, the setting of finding F40; with reasoning off, 4b stored nothing for the first message in the check on 2026-10-27).

```bash
cd ~/personal/gem-conformance-suite
mkdir -p .runtime
GEM_THINK=1 MEMSTATE_OLLAMA_MODEL=qwen3.5:4b \
  flock .runtime/server.lock bash -c 'bash scripts/run_ollama.sh --bg && exec bash scripts/run_memstate.sh --patched'
```

**Terminal 2**: the two-weeks case. Each turn is one request with its own `reference_time`; a turn takes 20–40 s with reasoning on.

```bash
cd ~/personal/gem-conformance-suite
chat() {
  curl -s --max-time 600 http://127.0.0.1:8765/api/llm/chat -H 'Content-Type: application/json' \
    -d '{"messages":[{"role":"user","content":"'"$1"'"}],"provider":"ollama","reference_time":"'"$2"'"}' |
  jq -c '{model, intent, reply}'
}
chat "I started my new job two weeks ago" 2026-10-06
chat "How long have I been at my new job?" 2026-10-20
curl -s http://127.0.0.1:8765/api/ui/topics | jq -r '.topic_ids[]' |
  while read -r id; do curl -s "http://127.0.0.1:8765/api/ui/topics/$id" | jq -c '{title, fields}'; done
```

The stored entry carries `valid_from` (correct: `2026-09-22`) and a `provenance` that records the reference time and how "two weeks ago" was resolved. The second answer should say four weeks; in F40 it did in 6 of 10 takes (on 2026-10-27 a single take stored Sep 22 correctly and then answered "two weeks").

### 4c. The Graph Explorer chat panel

With Terminal 1 of 4b running, the panel is at <http://127.0.0.1:8765/ui/>, with the "Ollama URL" field left empty. Two limits apply:

- The panel always sends its own model name, `llama3.2` or `qwen2.5`; on this laptop both are aliases of `qwen3.5:2b`, so the panel runs 2b, not the 4b set by `MEMSTATE_OLLAMA_MODEL` (checked on 2026-10-27: `/api/ps` showed the 2b digest).
- The panel sends no `reference_time`, so every message is dated now.

The `qwen2.5` name can be pointed at 4b while Ollama is up, and restored afterwards:

```bash
OLLAMA_HOST=127.0.0.1:11436 ~/.local/ollama/bin/ollama cp qwen3.5:4b qwen2.5:latest   # "qwen2.5" in the panel now runs 4b
OLLAMA_HOST=127.0.0.1:11436 ~/.local/ollama/bin/ollama cp qwen3.5:2b qwen2.5:latest   # restore
```

### Stopping the chat stack

Ctrl-C in Terminal 1 stops MemState; Ollama and the proxy are stopped with:

```bash
cd ~/personal/gem-conformance-suite
kill "$(cat .logs/ollama.pid)" "$(cat .logs/ollama-proxy.pid)"
```

## 5. Code walkthrough

### The suite (`demo/`): one check, end to end

`run.py` finds the check (`checks/`) and the system (`systems/registry.py`); `failures.run_check` runs it and turns crashes into `error` verdicts; `systems/session.py` opens a fresh system per check. The check (`checks/c1_query_soundness.py`) talks only to the adapter interface (`systems/adapter.py`: `ingest`, `query`, `read_topic`), which each system implements: the baseline and the reference GEM in-process, `systems/memstate.py` over HTTP, `LiveSystem` (`live.py`) against a server started by hand. Evidence is written by `evidence.py` to `runs/results/…`; `verdict.py` combines the cases; `reporting/` renders the scorecard.

![The demo suite: the call path of one C1 run](diagrams/demo-code-walkthrough.svg)

```bash
cd ~/personal/gem-conformance-suite
less demo/checks/c1_query_soundness.py      # the check: 2 writes, 2 reads, 2 cases
less demo/systems/adapter.py                # the interface every system implements
less demo/systems/memstate.py               # the HTTP adapter
less demo/checks/time_probes.py             # T1-T6: dates needed per probe, absent vs fail
less demo/workloads/time_stories.py         # the T1-T6 stories and their correct answers
```

### The patch (`MemState-patched/`): one ingest, end to end

Green in the picture marks what the patch changes against upstream `945d7c4`; `api/main.py` and the Reasoner are unchanged.

![Patched MemState: the call path of one ingest](diagrams/memstate-patched-code-walkthrough.svg)

```bash
cd ~/personal/gem-conformance-suite
git -C MemState-patched log --oneline 945d7c4..bitemporal                       # the three patch steps
git -C MemState-patched diff --stat 945d7c4 bitemporal -- src                   # files changed by the patch
less MemState-patched/src/memstate/core/models.py                               # valid_from, invalid_at, valid_at, recorded_at
less MemState-patched/src/memstate/datamodel/fields.py                          # current_entry, believed_at, keep-and-copy
```

## 6. The suite's own tests

These test the suite's code (in-process, no server); they are not a measurement of MemState, which is what `demo.run` does.

```bash
cd ~/personal/gem-conformance-suite
.venv/bin/python -m pytest -q
.venv/bin/ruff check .
```

Expected: `533 passed`, `All checks passed!` (2026-10-27).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `another run holds the machine-wide server lock` | a server from another section is still running; it is stopped with Ctrl-C, or with the block below |
| `demo.run` in recorded mode does not start | it waits for the lock while a server started by hand (sections 2–4) runs; that server is stopped with Ctrl-C |
| `no MemState server answering at http://127.0.0.1:8765` (live mode) | Terminal 1's server is not up yet, or was stopped |
| a T-topic no longer appears in `/v1/query` | two topics with the same title were merged (MemState merges exact-title duplicates); a new `RUN=$(date +%H%M%S)` avoids it |
| T5's `recorded_at` read returns `null` | the noted moment precedes the first write; the `sleep 1` before `M=$(now)` prevents it |
| `kill: … failed to send signal` | Ollama or the proxy had already stopped; harmless |

Ports in use, and stopping everything:

```bash
cd ~/personal/gem-conformance-suite
ss -ltnp | grep -E ':(8765|11435|11436)\b'                        # 8765 MemState, 11435 proxy, 11436 Ollama
kill "$(cat .logs/ollama.pid)" "$(cat .logs/ollama-proxy.pid)" 2>/dev/null
```

Port 11434 belongs to a system-wide Ollama that the demo does not use.

## Suggested order

Automated C1 (1a), live C1 (2), T4 then T5 by hand (3), the merge comparison (1b), the chat replay (4a).
