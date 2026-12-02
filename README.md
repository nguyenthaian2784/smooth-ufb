# Secant acceleration of DC iterations

The complete code, data, and SHA-256 manifest are in [UFB_R5_3_Code_GitHub_2026-12-02.zip](UFB_R5_3_Code_GitHub_2026-12-02.zip). Download the archive, extract it, and run the commands below from the extracted `ufb-r5.3` directory.

Computational companion to *Secant Acceleration of DC Iterations: Sharp Complexity, Local Convergence and Certified Predictors* by Nguyen Thai An, Hue University of Education, Hue City, Vietnam. Manuscript R5.3, 1 December 2026. Code release **R5.3-code.1**, 2 December 2026.

UFB takes the exact DC step to an anchor and tries a unit BFGS correction there. Screened UFB first tests a unit predictor at the incumbent. When the predictor passes the certificate, its value is bounded above by the anchor value and the anchor evaluation can be skipped. Each secant starts at the origin of the accepted correction. The numerical solvers retain seven pairs. The local theorem concerns full BFGS.

## Install and run

Use Python 3.12 and install the versions in `requirements.txt`. The recorded environment used Python 3.12.14, NumPy 2.3.5 and SciPy 1.17.0. The commands below run from the repository root.

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python code/reference_ufb.py
```

The last command runs a one-dimensional quadratic. For other smooth DC objectives, `code/reference_ufb.py` provides `minimize_ufb(fun, grad, dca_map, x0, P_inv)`. The map supplied by the caller must return the exact anchor. The inverse metric is a fixed linear positive definite operator.

To use the native kernels from the timing study, run these commands on Linux with a C99 compiler. Both kernels have NumPy fallbacks.

```sh
python matched/code/ufb_optimized.py --build
python method/panel.py
```

To solve one of the recorded regression problems with either policy:

```python
import sys
from pathlib import Path
from threadpoolctl import threadpool_limits

sys.path.insert(0, str(Path("method").resolve()))
from r5 import build, solve

with threadpool_limits(limits=1):
    model = build(dict(family="robust_cauchy", n=512, regime="difficult", seed=40127))
    for name in ("UFB", "screened", "scaled-LBFGS"):
        info, _, x = solve(model, method=name)
        print(name, info["iterations"], info["normalized_metric_residual"])
```

On this case the native release check gives **8, 10 and 9 updates**, respectively. The UFB call here uses column scaling. The scalar-scaled UFB arm in the ablation takes 34 updates.

## Verify the manuscript results

```sh
python verify.py
```

This command checks the source and measurement fingerprints, exercises the solvers, reevaluates saved endpoints and recalculates the printed entries in Tables 2–5. It regenerates Figure 1 under `runs/sharp/` and Figures 2–3 under `runs/figures/`. The numerical checks use ordinary Python with assertions enabled. The final summary is `runs/paper_checks.json`.

| Manuscript item | Implementation or data |
| --- | --- |
| Algorithm 1, general smooth DC objective | `code/reference_ufb.py` |
| Algorithms 1–2, dense Cauchy regression | `method/cauchy_solvers.py`, `method/panel.py`, `method/cauchy_kernel.c` |
| Model definitions, DC maps and common stopping rule | `experiments/reference/`, `experiments/code/fresh_confirm.py` |
| Limited-memory two-loop recursion and tuned kernels | `matched/code/ufb_optimized.py`, `matched/code/ufb_kernels.c` |
| Scalar comparisons and Figure 1 | `code/verify_sharp_cases.py` |
| Square-Dini example | `code/verify_square_dini.py` |
| Tables 2–3 and Figure 2 | `experiments/results/`, `code/independent_evidence_check.py`, `method/make_confirmation_figure.py` |
| Table 4, global values of separable quartics | `experiments/code/quartic_global_reference.py` |
| Table 5, Figure 3 and the supplementary BDCA/Newton comparison | `evidence/`, `method/benchmark_r5.py`, `method/second_order_controls.py`, `method/make_exhibits.py` |
| Matched implementation and Fourier controls in Section 6.3 | `matched/code/`, `matched/results/` |

The numerical study uses unit-first Armijo with coefficient 0.0001, contraction 0.5, an 80-trial limit, at most 3,000 outer updates and the normalized stationarity tolerance of 0.000001 in equation (43). Each admitted secant satisfies the relative curvature test of Section 2.2. The quasi-Newton column scale in Cauchy regression changes the search metric only. The DC anchor and stopping norm always use the original metric. Outside dense Cauchy regression the screened dispatcher uses Algorithm 1. The two-value extension in Section 5.3 is a theoretical result. The reported experiments use the unextended corrections.

## Rerun the solvers

```sh
python replay.py
```

Use both native kernels for the strict comparison to the published run. The command creates a prospective protocol in `runs/prospective/`, runs the four reference methods on the 24 confirmation cases and writes the main and supplementary timing blocks to `runs/main/`. It checks all 396 endpoint arrays and all non-timing fields in the associated case tables. The primary reference experiment uses three timed replays per case and solver. The Cauchy ablation uses eleven balanced replays per solver and the supplementary comparison uses eight. Use an idle machine for time measurements.

A later `python replay.py --compare-only` checks the results already in `runs/`. Exact replay depends on the numerical libraries, processor and compiler. Use `python verify.py` to check the archived results independently of new elapsed times. For the full structural and development experiment commands, see `experiments/README.txt`.

## Recorded evidence

`evidence/reported_comparisons.csv` identifies the cohort, timing block, numerator, denominator and common-qualified count for each reported comparison. Times are measured within their own block. A solver qualifies when its endpoint satisfies equations (43) and (44). For example, in the prospective experiment UFB qualified on 23 of 24 cases, Adaptive BDCA on 21, and their intersection contained 21.

`experiments/recorded_source/` preserves the source bytes named by the frozen experiment protocols. The active readers verify those fingerprints. The original timing records, seeds and endpoints are retained so that the published ratios can be recomputed after software or hardware changes.

## Release verification

The native replay used Linux, Python 3.12.16 and the pinned dependencies. The three blocks matched as follows.

| Experiment | Cases | Matched endpoints / solver runs |
| --- | ---: | ---: |
| Prospective four-method comparison | 24 | 96 / 96 |
| Main implementation study, including 16 dense Cauchy cases | 46 | 236 / 236 |
| Supplementary Cauchy comparison | 16 | 64 / 64 |

All 396 final vectors and the non-timing case fields matched the records exactly. Independent formulas checked 944 structural, development and prospective endpoint records. The native run reproduced the 137 screened updates, including 133 accepted predictors and four anchor corrections. All 137 satisfied the anchor-value bound. The 26 checkpoint regression tests passed. Each of the three regenerated figures matched the rendering of its R5.3 source figure at 1,100 pixels on the long edge.

The public solver entry points, benchmark settings and archived observations come from R5.3. This code release consolidates duplicate model files, directs new audit output to `runs/`, and removes a redundant search along the old DC displacement when the fallback direction at the anchor has an unusable slope. In that floating-point edge case the solver returns the anchor, as specified in Section 2.2. The underflow example in `code/verify_reference_ufb.py` exercises this branch.
