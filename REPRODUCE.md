# DetSAT-ATPG: how each result was produced

This folder holds everything behind the ETS 2027 submission on deterministic parallel SAT-based
ATPG: engine source, benchmarks, experiment runners, all raw results from five machines, the
analysis scripts. `results/analysis/SUMMARY.md` states every result;
this file says where each one comes from and how to regenerate it.

## Layout

| Path | Contents |
|---|---|
| `engine/` | Atalanta-based engine with the SAT phase (CaDiCaL in `third_party/`); `makefile` builds `atalanta` (frozen, used for all results), `atalanta_wc` (wall-clock stopping rule, E2.1/E2.3) and `atalanta_instr` (per-thread profile, E3.2; `-DATPG_INSTR`, behaviour unchanged) |
| `benchmarks/` | ISCAS'85, ISCAS'89, ITC'99, EPFL `.bench` files |
| `scripts/run_*.py` | experiment runners (one per experiment, table below) |
| `scripts/portable/` | lab-machine setup, queue scripts and bundle tool, exactly as run on the lab machines |
| `scripts/analyze_*.py`, `check_e21.py`, `rho_phase_split.py`, `combine_e15.py`, `make_c4_c5.py` | analysis; `scripts/reanalyze_all.sh` runs them all in order |
| `results/` | raw per-run CSVs and logs, named `<experiment>_<host>.csv`; `results/analysis/` derived tables + SUMMARY.md |
| `results/MANIFEST.sha256` | checksums of every raw result file at snapshot time |
| `paper/` | not shipped; `reanalyze_all.sh` creates `paper/figs/` and `paper/tables/` for its figure and table outputs |

## Machines (host name in every result row)

| Host | CPU | Used for |
|---|---|---|
| `fedora` | i9-14900 (8P+16E), primary | E1.1 seed 42–46, E1.4, E2.1, E2.3, E4.4, reference hashes. **The host was later re-fitted with a Xeon E-2146G under the same name; every `fedora` result predates that.** |
| CSE-SSL-52 | i9-13900 | E5.1 timing, E4.2 dump, E4.4 (lab), E1.5 div, E3.2, E7 sat_k0, E1.5 log2 Y1 J8 rep1 |
| CSE-SSL-51 | i9-13900, 7 cores / 14 threads | E1.1 Y2 seeds 44–46, E1.2, E2.2, E6, E7 baseline |
| CSE-SSL-50 | i9-13900 | E1.5 log2 Y0, Y2 |
| CSE-SSL-49 | i9-13900 | E1.5 log2 Y1 |

Every lab machine built the engine from source and passed `scripts/portable/setup_and_check.sh`
(`results/setup_check_<host>.txt`: ALL MATCH = reproduces the primary machine's test sets).
Timing rule: J ≤ 8 pinned to P-cores; J = 12–24 in hybrid order (P-cores, E-cores, then SMT);
timing runs ran alone on their machine.

## Claim → experiment → raw data → analysis

| Claim | Exp. | Runner (invocation) | Raw results | Analysis → output |
|---|---|---|---|---|
| C1 invariance | E1.1 | `run_e11_invariance.py` (seed 42); seeds 43–46 via `results/overnight_queue.sh`; Y2 44–46 via `portable/lab2_throughput_queue.sh` | `e11_invariance.csv`, `e11_seed4[3-6]*.csv` | `analyze_c1.py` → `c1_invariance.csv` |
| | E1.2 repeats | `portable/lab2_throughput_queue.sh` | `e12_repeat_CSE-SSL-51.csv` | same |
| | E1.3 cross-machine | `portable/setup_and_check.sh` | `setup_check_<host>.txt`, `ref_pat_sha16.csv` | same |
| | E1.4 load + migration | `run_e14_load.py` | `e14_load.csv` | same |
| | E1.5 heavy (div, log2) | `portable/heavy_queue.sh CKT [MODES] [JS] [REPS]` | `e15_heavy_*.csv` | `combine_e15.py` → `e15_heavy_combined.csv` |
| C2 stopping rule | E2.1 | `run_e11_invariance.py --bin engine/atalanta_wc --setenv ATPG_WALL_SCALE_US=0.1/1.0` (`overnight_queue.sh`) | `e21_wallclock.csv` | `check_e21.py` |
| | E2.2 budget sweep | `portable/lab2_bundle2_queue.sh` | `e22_budget_CSE-SSL-51.csv` | `analyze_c2.py` → `c2_budget.csv` |
| | E2.3 cost | `run_e51_speedup.py --modes 0,1,2 --J 1,8 --repeat 3 --variants "det=engine/atalanta;wc1.0=engine/atalanta_wc:ATPG_WALL_SCALE_US=1.0"` | `e23_cost_fedora.csv` | `analyze_c2.py` → `c2_cost.csv` |
| C3 ordered commit | E3.1/E3.3 | (from E1.1 rows) | `e11_*.csv` | `analyze_c3.py` → `c3_waste.csv` |
| | E3.2 thread profile | `portable/lab_e32_queue.sh` → `run_e32_idle.py` | `e32_idle_CSE-SSL-52.csv` | `analyze_e32.py` → `e32_util*.csv` |
| C4 cone size | E4.1/E4.4 | `run_phase_split.py` (`portable/lab1_timing_queue.sh` on the lab) | `e44_phase_split*.csv` | `rho_phase_split.py` |
| | E4.2 cost law, E5.2 CNF size | `portable/lab1_bundle2_queue.sh` → `run_e42_dump.py` | `e42_dump_CSE-SSL-52/`, `e42_summary_CSE-SSL-52.csv` | `analyze_c4_dump.py` → `c4_*.csv`, `c5_cnf_size.csv`; figure `make_c4_c5.py` |
| C5 architectures | E5.1 speedup | `portable/lab1_timing_queue.sh` → `run_e51_speedup.py`; sqrt J=12–24: `run_e51_speedup.py --hybrid --circuits sqrt --J 12,16,24 --repeat 3` | `e51_speedup*_CSE-SSL-52.csv` | `analyze_c5.py` → `c5_*.csv`; table `make_c4_c5.py` |
| Correctness | E6 | `portable/lab2_bundle2_queue.sh` → `run_e6_verify.py` (independent fault simulator `scripts/fsim_fast.cpp`) | `e6_verify_CSE-SSL-51.csv` | per-row verdicts (`good_machine`, `ref_match`); `cov_match`=NO on 30 rows is a fault-collapsing denominator difference, same undetected count (SUMMARY.md, E6) |
| Baseline | E7 | `portable/lab2_baseline_queue.sh`, `portable/lab_e7k0_queue.sh` → `run_e7_baseline.py` | `e7_baseline_CSE-SSL-51.csv`, `e7_satk0_CSE-SSL-52.csv` | `analyze_e7.py` → `e7_baseline.csv`, `paper/tables/e7_table.md` |

Older files `table1_*`, `table3_*`, `sat_phase_breakdown.csv` (runners `run_table1.py`,
`run_table3_full.py`, `run_reuse.py`, `run_eo_motivation.py`) predate the ETS plan and are kept for
reference only.

## Regenerate

```bash
# analysis only (any machine, python3 + numpy + scipy + matplotlib; ~2 min):
bash scripts/reanalyze_all.sh
# verify the raw data is untouched:
cd results && sha256sum -c --quiet MANIFEST.sha256 && echo RAW DATA OK
# rebuild the engine and check it reproduces the reference test sets (Linux, g++ with OpenMP, glibc):
bash scripts/portable/setup_and_check.sh
```

Re-running an experiment: use the runner/queue in the table; every runner is restartable and
writes one CSV row per run with `pat_sha16` (hash of the test set without its path-bearing first
line, comparable across machines). Never mix timing from different CPUs.

## Known caveats (also in SUMMARY.md)

- `e51_speedup_CSE-SSL-52.csv` column `ref_match` is NO in all rows: an early script compared
  the path-bearing whole-file hash. On `pat_sha16`, 576/576 match. Do not quote that column.
- The oldest files (`e11_invariance`, `e14_load`) have no `pat_sha16`; `analyze_c1.py` maps their
  whole-file hash through `ref_pat_sha16.csv`.
- One log2 Y1 run on CSE-SSL-49 is rc=-15: a duplicate stopped by hand; its group passes.
- `e15_heavy_log2_fedora.csv` is empty: a local start aborted before the hardware swap.
