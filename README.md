# DetSAT-ATPG: deterministic fault-parallel SAT-based ATPG

Code and data for the paper *Deterministic Fault-Parallel SAT-Based ATPG via Conflict Budgets
and Ordered Commits* (A. Kumar, B. P. Nand, J. T. Tudu, IIT Tirupati).

DetSAT-ATPG stops every SAT call after a fixed number of conflicts and commits results in
fault-list order, so its test set is the same for every thread count, schedule, and machine.
This repository holds the engine, the benchmarks, every runner, all raw results, and the
analysis scripts behind each table and figure.

**Download:** all code, benchmarks, and raw results are in release
[v1.0](https://github.com/kramartya/detsat-atpg/releases/tag/v1.0) as `detsat-atpg-v1.zip`.
Unzip it and run the commands below from the `detsat-atpg` folder.

## Quick check (about 4 minutes)

Requirements: Linux with glibc, GNU make, g++ with OpenMP, python3, `taskset` (util-linux).

```bash
bash scripts/portable/setup_and_check.sh
```

This builds CaDiCaL and the engine from source, runs three circuits under all three solver
architectures at 1 and 12 threads, and compares each test-set digest with the reference
machine. It ends with `ALL MATCH -- this machine reproduces the primary machine's test sets`.

## Run the engine yourself

```bash
cd engine/third_party/cadical && ./configure && make && cd ../..
make atalanta
OMP_NUM_THREADS=8 ./atalanta -r 16 -a -b 0 -B 200 -s 42 -S 1 -Q 16 -K 1 -Y 0 -J 8 \
    ../benchmarks/iscas85/c432.bench
```

`-J` sets the thread count and `-Y` the solver architecture (0 Cone-Fresh, 1 Chunked Reuse,
2 Full Clone). The test set is written as a `.test` file in the working directory; skip its first
line (it holds the circuit path) and hash the rest to compare runs. Change `-J` and the hash stays the same.

Build without `-march`: CaDiCaL keeps floating-point activity scores, and fused multiply-add
contraction would change results across machines. On instruction sets with fused multiply-add
in the base set, also add `-ffp-contract=off`.

## Paper → data → script

| Paper | Raw results (`results/`) | Script (`scripts/`) |
|---|---|---|
| Table I (wall-clock limits) | `e21_wallclock.csv`, `e21cal_*.csv` | `check_e21.py` |
| Table II (one timing rule at a time) | `e21*`, `e23cal_*` (pinned pairs), unordered rows in `e51_speedup*` | `check_e21.py`, `analyze_c2.py`, `analyze_c3.py` |
| Table III (invariance, 3,873 runs) | `e11_*`, `e12_*`, `e14_load.csv`, `e15_heavy_*`, `e51_speedup*`, `setup_check_*`, `e16_ibex*` | `analyze_c1.py`, `combine_e15.py` |
| Table IV (per-circuit, FAN, Ibex) | `e51_speedup*`, `e7_baseline_*`, `e16_ibex*` | `analyze_c5.py`, `analyze_e7.py` |
| Fig. 2 (scaling) | `e51_speedup*`, `e32_idle_*`, `e11_*` | `analyze_c5.py`, `analyze_e32.py`, `analyze_c3.py` |
| Fig. 3 (cost of the budget) | `e23cal_*`, `e23cb3i_*` (3x budget) | `make_fig_cost_pgf.py` |
| Fig. 4 (chunk size) | `e51_speedup*` (chunk sweep) | `analyze_c5.py` |
| Budget sweep (Sec. V-C) | `e22_budget_*` | `analyze_c2.py` |
| Fault-simulator check (Sec. V-B) | `e6_verify_*` | `fsim_fast.cpp`, `run_e6_verify.py` |

`REPRODUCE.md` gives the full map from each experiment (E1.1–E7) to its runner, raw files, and
analysis, plus known caveats. To redo all analysis from the raw data:

```bash
bash scripts/reanalyze_all.sh                                        # python3, numpy, scipy, matplotlib
cd results && sha256sum -c --quiet MANIFEST.sha256 && echo RAW DATA OK  # raw data unchanged
```

Timing numbers depend on the machine; test sets and fault classes do not. The `host` column in
every result row names the machine (see `REPRODUCE.md`). Three log files had local paths
replaced by `./` for this release; their checksums in `MANIFEST.sha256` were updated.

## Third-party code and data

- `engine/` is based on Atalanta (H. K. Lee and D. S. Ha, Virginia Tech). **[License: to be confirmed by the authors.]**
- `engine/third_party/cadical/`: CaDiCaL 3.1.0, MIT license (see its `LICENSE`).
- `benchmarks/`: ISCAS'85, ISCAS'89, ITC'99, EPFL combinational suite, and the Ibex RISC-V core
  (lowRISC, Apache 2.0) synthesized with sv2v and Yosys; each belongs to its original authors.

## License

**[To be chosen by the authors, e.g. MIT, for the files written for this project.]**
