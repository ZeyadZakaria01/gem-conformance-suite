All dates below are in the **same year**. “Start-only” means selecting the latest applicable `valid_from`, without validity ends or recording timestamps. In the suite this reader is reference GEM phase 1. “Patched” is C1′ on MemState: patch step 3 (`9bd471e`) unless a step is named.

The country stories are illustrations. Each section maps to the suite's own case, whose verdicts are in the run of record `runs/record/20261021-194912/results.json` (F34, F41). The function walkthroughs come from reading `MemState-patched/src/memstate/datamodel/fields.py` at `9bd471e` (`_validity_ends` :144, `believed_at` :159, `resolve_valid` :174, `merge_histories` :260) and are [INFERENCE].

### C4 — preserve history during a dated merge

```text
Topic A: Country = France, valid from April 1
Topic B: Country = Egypt, valid from March 1
         B is recorded later

→ Merge them
→ Ask: country on May 1?
```

**Start-only:** can correctly return **France**, provided the merge preserves both entries and selection uses validity starts.

**Patched (step 3):**

```text
→ merge_histories(): both histories kept
  Egypt tagged operation = "merged", merged_from_topic_id = B,
  its provenance label unchanged
→ _validity_ends()
Egypt ends April 1
France has no known end

→ resolve_valid(May 1)
→ France
```

**C4 additionally checks that Egypt remains readable in the history, with its provenance label.** A correct current answer alone does not satisfy C4. The merge can lose an entry; that is separate from start-only selection. Step 2 shows it: it already stores all four timestamps but keeps upstream's merge, and it loses the dropped topic's value.

"Provenance label" is the stored `provenance` string. Resolving provenance to the stored source message is C4′, which is **absent** on the patch (only the reference GEM passes it).

**Recorded** (case `merge-dated`: A "April 20 since Jan 5"; duplicate B, recorded later, "March 15 since Dec 1"; read today):

| System | Case | Observed |
|---|---|---|
| Upstream, step 1 | n/a | accept no `valid_from` |
| Step 2 | broken | history `[April 20]`; March 15 lost |
| Step 3 | held | today April 20; history `[April 20, March 15 (kickoff-notes, merged_from_topic_id set)]` |
| Reference phase 1 (start-only) | held | same as step 3 |
| Reference phase 2 | held | same as step 3 |

### T5 — what memory knew then

```text
Recorded March 1:
    Country = Egypt, valid from March 1

Recorded April 15:
    Country = France, valid from April 1

→ Ask: what did memory believe on April 10?
```

**Start-only:** cannot be asked. It stores no recorded time, so the probe is **absent**, not wrong: no case runs. By its rule [INFERENCE], every question it can answer is a plain read:

```text
France starts April 1, before April 10
→ France, whichever question was meant
```

It cannot tell that France was learned later.

**Patched (steps 2 and 3):**

```text
→ believed_at(April 10)
Egypt: already recorded → keep
France: recorded April 15 → exclude

→ resolve_valid() receives only Egypt
→ Egypt ✓
```

Using **current knowledge** to ask what was true on April 10 would instead return France.

**Recorded** (probe T5: deadline April 20 from Jan 5; "moved to May 1 on Feb 1", recorded Feb 15; "believed on Feb 10" is asked at a real clock moment between the two writes): steps 2 and 3 and reference phase 2 **pass** (true on Feb 10 → May 1; believed on Feb 10 → April 20); reference phase 1 and upstream **absent**.

### T6 — future value, no earlier value

```text
Country = France, valid from June 1
No earlier country is stored

→ Ask: country on May 1?
```

**Start-only, correctly implemented:**

```text
June 1 is after May 1
→ No applicable value ✓
```

**Patched (steps 2 and 3):**

```text
→ _validity_ends(): France has no known end
→ resolve_valid(May 1)
France has not started → exclude
→ None ✓   (current: null)
```

**Recorded** (probe T6: "premium from December" is the only value; asked today → no current value, Dec 5 → premium): steps 2 and 3 and both reference phases **pass**; upstream **absent**.

**T6 needs the start-date check, not all four timestamps.** T5 demonstrates the extra recording timeline; C4 demonstrates preservation through a merge.
