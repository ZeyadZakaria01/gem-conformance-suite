# Runs of record

Copied here by `python -m demo.run --record` (`demo/reporting/record.py`); a folder is never overwritten. Scratch runs stay in the git-ignored `runs/results/` and `runs/results-live/` and are not evidence of record.

| Folder | Status | Cited by |
|---|---|---|
| [`20261021-194912/`](20261021-194912/scorecard.md) | **the run of record**: seven systems, 3 ramp repeats, both chat cases, final patch commits (`089b823`, `4272a07`, `9bd471e`) | the report (§9), README, finding F41 |
| [`20261021-085949/`](20261021-085949/scorecard.md) | superseded: the same command on the earlier patch commits (`refs/superseded/` in the submodule) | findings F32–F35 only |

Each run's databases stay outside git in `.runtime/gem-suite/<run id>/`; `results.json` (`servers`) cites their absolute paths.
