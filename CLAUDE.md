# Behavioural detection of AI browsing agents and continuous authentication

Research project (paper at ICAIIT, reviewed in two rounds). Question: can mouse and keystroke behaviour tell AI browsing agents from humans, and does a continuous-authentication (CA) system built on human data reject agents?

## Layout

| Notebook | What it does | Main outputs in `results/` |
|---|---|---|
| `agent_detection_experiments.ipynb` | Main notebook: FP-Agent sessions, FP-Agent (50) + motor (34) features, 5 protocols, substitution stress test, takeover, DELBOT, ClawBench | `features_full.csv` (gitignored), `results_*.csv` |
| `ca_public_mouse.ipynb` | Mouse CA on Balabit, SapiMouse, Bogazici; FP-Agent agents as impostors | `ca_*.csv` |
| `ca_public_keystrokes.ipynb` | Keystroke CA on Aalto, CMU | `ks_*.csv` |
| `ca_etesting.ipynb` | Mouse CA and substitution on the E-Testing dataset | `et_*.csv` |
| `review_checks.ipynb`, `robustness_checks.ipynb`, `takeover_scores.ipynb` | Reviewer requests; read code from the main notebook at run time | `rv_*.csv`, `rc_*.csv` |

- Datasets live in `data/` and are gitignored. Balabit, DELBOT, CMU download automatically; SapiMouse, Bogazici, Aalto, FP-Agent and E-Testing are manual (links in each notebook's first cell).
- Block-feature caches (`ca_blocks_*`, `ks_blocks_*`, `et_blocks_*`) and `features_full.csv` are gitignored. A fresh clone has only the final result CSVs.
- Notebooks are committed **without outputs**; executed copies go to `executed/` (gitignored).
- Later notebooks reuse code from earlier ones at run time (`ca_etesting.ipynb` reads the verifier, enrolment, metrics and bootstrap from `ca_public_mouse.ipynb`). Change shared code there, not in a copy.

## E-Testing dataset (added Dec 2026)

Mendeley `3rfsbcmgfw` v1: `data/etesting/dataset.csv`, 1.6 GB, semicolon-separated, `NULL` for missing. Columns `idman` (user), `duration` (click ms, clicks only), `angle` (−90..90°, orientation without sign), `distance`, `velocity`, `local_date`, `local_time`. Users are interleaved in the file.

- **No cursor coordinates.** The shape features of the other notebooks cannot be computed; features are per-block statistics of click duration, speed, length, orientation (doubled angles) and tempo.
- **No session column.** A session = no pause longer than `SESSION_GAP_MIN` (30) minutes. This gives 1,065 cohort users (study: 1,067).
- Timestamps: pandas 3 parses to microseconds. Always cast with `.astype("datetime64[...]")`, never `astype("int64")` on a datetime.

Results, 400 of 1,065 cohort users, 10 seeds (`results/et_*.csv`):
- Unseen-user verification: EER 0.235 [0.230–0.240] with all features; click timing alone 0.263, movement alone 0.327. 400-event blocks: EER 0.212.
- Substitution (8 blocks of another user inserted after a 10-block warm-up, threshold at 1% of calibration users' genuine blocks): best is a single block with all or click features, 20–21% detected vs 3–4% from false alarms alone (margin about 0.17–0.18 [0.14–0.20]). Pooling over 4–8 blocks and per-user normalisation did not help at 400 users (they did at 120). CUSUM was dropped: without resets it never fired in the insertion window.
- Section 6 (FP-Agent agents as impostors) has not run: needs `results/features_full.csv`.

## Open tasks

Run on the machine with the full setup (all datasets in `data/`, `results/features_full.csv` and the block caches present).

1. **Agents as impostors on E-Testing.** Make sure `results/features_full.csv` exists (else run `agent_detection_experiments.ipynb` sections 1–2), then run `ca_etesting.ipynb`; section 6 writes `et_agent_impostors.csv`. Only `mf_click_hold_med` / `mf_click_hold_cv` are shared, so treat it as a weak check, not a claim.
2. **Stronger substitution detector.** Current margin is about 0.18 at 1% false alarms. Try, in `ca_etesting.ipynb` section 5:
   - a per-user model trained on the user's own earlier sessions (one-class or user-vs-others) instead of the shared pairwise verifier;
   - 200- or 400-event blocks in the stream (better EER, fewer blocks per insertion: keep the inserted duration fixed, not the block count);
   - a distribution distance (Wasserstein between the recent window and the enrolment events), the method of the original study.
   Report `detected − null` with the bootstrap interval, never raw detection.
3. **Full cohort.** `ET_MAX_USERS=1065` (env var or config cell). First run about 2–3 h (features are cached after).
4. **Session-gap sensitivity.** Rerun with `SESSION_GAP_MIN` 10 and 60 and check the EER and substitution margin do not depend on the 30-minute choice. Cache files carry the gap in their name.
5. **Update `ca_etesting.ipynb` section 8 and the paper** with the final numbers; state that E-Testing has no cursor coordinates and that cross-dataset tests with Balabit / SapiMouse / Bogazici are not possible for that reason.
6. **Commit** the new `et_*.csv` files and the notebook (without outputs) to `main`.

## Running

- Run All per notebook; `N_SEEDS = 10` for paper numbers, 2–3 for a quick pass. `ca_etesting.ipynb` also reads `ET_SEEDS`, `ET_MAX_USERS`, `ET_OUT` from the environment.
- Packages: xgboost, scikit-learn, pandas, numpy, scipy, matplotlib (each notebook installs missing ones into its kernel).
- Timing for `ca_etesting.ipynb` with 400 users and 10 seeds: about 25 min on the first run.
