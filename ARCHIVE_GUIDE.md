# Online Resource 6: experiment archive

Companion to *Fixed-cycle recovery planning for human–robot collaborative two-sided assembly lines*.

## Which records support the current manuscript?

| Directory | Records | Purpose |
|---|---:|---|
| `original_batch5/runs_EKR` | 288 | 60 s reference runs |
| `original_batch5/runs_EK5` | 1728 | Original 5 s batch, retained for transparency; superseded in current comparison |
| `original_batch5/runs_EK15` | 1728 | 15 s comparison |
| `batch5r/runs_EK5` | 1728 | Quiet-node 5 s rerun used in current comparison |
| `diag_stagetiming/runs_DJ5` | 288 | Separate stage-timing diagnostic |

Total: 5760 raw JSON run records. The current cobot comparison uses 3744 records: 288 reference + 1728 quiet-node 5 s + 1728 original 15 s. Do not pool the old and new 5 s runs. `original_batch5/summary_ALL.json` describes the historical batch, not the current combined comparison. Current 5 s and 15 s summaries are `batch5r/summary_EK5.json` and `original_batch5/summary_EK15.json` respectively.

`original_batch5/` is byte-preserved from the earlier ESM_6 archive, including its original manifest and verifier. The new rerun/diagnostic code, plans, job lists, logs and records are also preserved. Previously external data symlinks are replaced by physical copies of their original input files. Historical launch scripts refer to the original workstation paths; they are execution records, not portable installation scripts.

## Environment and analysis

Recorded workstation-B environment: Python 3.12.3, OR-Tools 9.15.6755, one solver thread per timed run. Earlier batches have their own environment records in ESM_2–5. CPU/load-dependent timings are not guaranteed on other systems.

Install OR-Tools in a separate Python environment, then run these commands from a **working copy** (analysis scripts overwrite summaries):

```sh
python -m pip install ortools==9.15.6755
python verify_release.py
python original_batch5/verify_esm6.py
python batch5r/code/analyze5.py EK5
python original_batch5/code/analyze5.py EK15
(cd diag_stagetiming && python analyze_diag.py)
```

For a new timed experiment, copy the relevant directory, remove only the copied `runs_EK5/` or `runs_DJ5/`, choose an available CPU core, then run `python code/runner4.py EK5 CORE` or `python code/runner4.py DJ5 CORE`. Existing records are skipped by the runner. Follow the preserved plan and gate checks, retain new results separately, and record hardware/load. Historical scripts' absolute environment paths need adaptation.

## Interpretation limits

The DJ5 diagnostic uses one seed and 288 runs; it is explanatory. Its original analysis `timeout_calls` counter checks only literal TIMEOUT, so zero does not mean all solver calls proved optimality. UNKNOWN and FEASIBLE statuses remain in raw records. The original predeclared wording and verdict are preserved, but the stage-1/build median ratio is not a decomposition of total runtime saved: the constructed model is reused. See the manuscript's diagnostic discussion for this qualification.

Original plan hashes identify historical files; the root `SHA256.json` verifies the bytes of this redistributed release. Hash checks establish integrity, not independent scientific validation.
