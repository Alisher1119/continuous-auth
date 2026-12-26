# Behavioural detection of AI browsing agents and continuous authentication

PhD project (TUIT). Question: behavioural detectors of LLM browser agents report ~100% accuracy, but do they rely on agents
not moving the mouse? The work shows this dependence (feature-substitution test), proposes substitution-augmented training
(robust because of pacing features), finds its limit (agents that also fake pacing), and studies agents as impostors in
behavioural continuous authentication (CA). Paper at ICAIIT (accepted after three review rounds).

## Rules
- Never estimate, simulate or invent a result: every number in a paper comes from a CSV in `results/` produced by the notebooks.
  When a paper number changes, say which file it comes from.
- Keep each notebook runnable top to bottom (`nbconvert --execute`). `N_SEEDS = 10` for paper numbers.
- Results and figures go to `results/`. Never overwrite raw data in `data/`, and never send anything from `data/` to external services.
- Don't rerun notebooks or start long jobs (> a few minutes) without asking. Don't commit or push without asking.
- The repo is public: `paper/` and `CLAUDE.local.md` stay local (`.git/info/exclude`).
- Answers short and directly executable; the user often follows from a phone.

## Layout

| Notebook | What it does | Main outputs in `results/` |
|---|---|---|
| `agent_detection_experiments.ipynb` | Main notebook: FP-Agent sessions (7,712; 7 agents, 64 humans, 3 tasks), FP-Agent (50 `fp_*`) + motor (34 `mf_*`) features, 5 protocols (random, LOTO, LOUO, LOAO, LOTO+LOAO), substitution test, one-class substitution, agent identification, CA and takeover, ablation (~65 min), pacing attacks, DELBOT, ClawBench, CIs and Holm-corrected tests. Full run 2–3 h | `features_full.csv` (gitignored), `results_*.csv` |
| `ca_public_mouse.ipynb` | Mouse CA on Balabit, SapiMouse, Bogazici, DELBOT-Mouse; FP-Agent agents as impostors | `ca_*.csv` |
| `ca_public_keystrokes.ipynb` | Keystroke CA on Aalto 136M, CMU | `ks_*.csv` |
| `ca_etesting.ipynb` | Mouse CA and substitution on the E-Testing dataset | `et_*.csv` |
| `review_checks.ipynb`, `robustness_checks.ipynb`, `takeover_scores.ipynb`, `rc_scroll_time.ipynb`, `rc_reviewer_runs.ipynb`, `rc_baselines_pacing.ipynb` | Reviewer requests; read code from the main notebook at run time | `rv_*.csv`, `rc_*.csv`, `rv2_*.csv` |

- Datasets live in `data/` and are gitignored. Balabit, DELBOT, CMU download automatically; SapiMouse, Bogazici, Aalto, FP-Agent and E-Testing are manual (links in each notebook's first cell).
- Block-feature caches (`ca_blocks_*`, `ks_blocks_*`, `et_blocks_*`) and `features_full.csv` are gitignored. A fresh clone has only the final result CSVs.
- Notebooks are committed **without outputs**; executed copies go to `executed/` (gitignored).
- Later notebooks reuse code from earlier ones at run time (`ca_etesting.ipynb` reads the verifier, enrolment, metrics and bootstrap from `ca_public_mouse.ipynb`). Change shared code there, not in a copy.

## Machines
- Windows: `E:\research\continuous-auth\`, notebooks at the repo root. Python `.venv\Scripts\python.exe`; shared env
  `E:\research\.shared\venv` (kernel `research-shared`). Git needs a `safe.directory` exception. `data/bogazici/` holds the split
  archive and its extracted contents (19 users, 33.8 GB; no 7-Zip, extracted with a Python script).
- Linux: `~/research/continuous-auth/`, notebooks in `src/`, `data` and `runs` on `/run/media/s1/SSD/research/continuous-auth/`.
  i9-14900K, 61 GB RAM, RTX 4080 SUPER. If runs are slow, check `powerprofilesctl get`.
- If the XGBoost ablation kernel crashes, set `n_jobs=8` in `make_xgb`.

## Main results (run of 2026-12-07, 10 seeds)
- Naive XGBoost (84 features): 100% of unseen agents → 11.7% with mouse features replaced, 7.4% with mouse+scroll+keys, 5.4% control.
- One-class SVM: 51.1% with mouse replaced, 11.8% with three groups. Isolation forests 13.7% / 19.7%.
- Substitution-augmented training: 99.7% (mouse), 94.7% (three groups); 6.0% when pacing is faked too; 70.8% with pacing in training.
- Ablation: robustness comes from 3 pacing features (without them 5.3%; pacing alone 92.3%).
- CA (FP-Agent): verifier catches 76.2% of other humans, 93.4% of agents, 6.0% of agents with the victim's mouse;
  fusion with the agent detector 70.6% / 100% / 99.9%; takeover in the first 30 s window 95.1% (standard detector 17.5%).
- External check (mouse-only detector): flags 2.5% Balabit, 4.5% SapiMouse, 4.4% (2.8–6.2%) Bogazici humans; 1.5% GAN mouse bots.
  Bogazici verifier EER 0.29; it rejects 48% of agents with a mouse path, the human model 100% (`ca_agent_impostors.csv`).
  Harness LLM agents as impostors (run 2026-12-16, `ca_public_mouse.ipynb` §7 reads `../ca-agent-harness/results/llm_{v1,os_v1}`;
  `ca_ci.csv`): Bogazici human model rejects 0.8% (CDP) / 2.1% (OS) vs FP-Agent humans 12.0%; verifier 63.7% / 38.3% vs 38.2%.
  Balabit/SapiMouse verifiers ≈ FP-Agent humans (72–76 vs 69; 96–97 vs 92). Human-like LLM agents = just another stranger.
  In Paper 2 (2026-12-16): abstract, contribution 4, §4.6, §5.5 + new Table 6 (KMT tables renumbered 7, 8), limitations, conclusion, data availability.
  Paper 2's own system on the 100 LLM sessions (run 2026-12-23, `ca_llm_agents.ipynb`, reads `ca_experiment` from the main notebook, which
  now takes `extra` / `extra_mimic`; `ca_llm_agents_ci.csv`; original rows reproduce `results_continuous_auth.csv` exactly): agent detector
  7.7% (CDP) / 13.8% (OS) vs 6.4% of humans; verifier 93.4 / 86.5%; fusion 90.4 / 84.6%. With the victim's mouse (simulated): verifier
  1.5 / 1.3%, detector 22.2 / 19.7%, fusion 10.4 / 9.2% (FP-Agent agents: 99.9%). In Paper 2 as §4.6, §5.5, Table 7 (KMT tables now 8, 9).
  Held-out donor (`heldout_mimic=True`: mouse from a genuine session outside the enrolment): verifier 18.0% (12.7–24.5) instead of 6.0% for
  FP-Agent agents, fusion 100%; LLM agents verifier 7.4 / 8.5%, fusion 14.6 / 14.2%. In Paper 2: abstract, §4.3, §5.1, Table 7, limitations, conclusion.
  Binomial (Clopper–Pearson) intervals over sessions (2026-12-23): `ca_llm_agents.ipynb` §3 → `ca_llm_binom.csv` (Paper 2 Tables 6, 7, square brackets);
  harness `scripts/rate_intervals.py` → `results/{,llm_v1/,llm_os_v1/}detection_rates_binom.csv` (Paper 1 §5.8, captions of Tables 10, 11).
  Pooled over tasks, 5% FPR: CDP LLM (60) naive 0% (0–6.0), hardened 11.8% (4.9–22.8), pacing-aware 97.7% (90.0–99.9); OS pacing-aware
  Claude 79.5% (55.8–94.0) vs Qwen4 8.5% (0.8–29.7). Claude OS Shopping hardened 83% (47.5–98.4) vs CDP 30% (6.7–65.2): overlap.
  CDP feature test (2026-12-23, harness `scripts/swap_llm_scroll.py` → `results/swap_llm_scroll.csv`; scripted pairs already in
  `swap_input_test.csv`): the pacing-aware variant catches CDP input through the scroll group, mainly fp_30–33 (≈0.1 via CDP, 650–730 via OS,
  FP-Agent humans 429). Scroll from an OS scripted donor: scripted CDP 93.6→2.7%, Qwen4 93.5→8.0%, Gemma 99.5→20.5%, Claude 100→24.0%;
  CDP scroll into OS sessions: scripted 1.8→82.3%, Qwen4 8.5→78.0%. In Paper 1: abstract, §5.8, §6.3 (19 pages).
  fp_30–33 = FP-Agent scroll_time mean / median / range / stdev: duration in ms of a scroll burst (first `scroll` to `scrollend`; −1 if none).
  Inside FP-Agent (run 2026-12-23, `rc_scroll_time.ipynb`, 5.5 min, reads the main notebook's code; `rc_scroll_time_{by_agent,ci,per_agent,pacing_attack}.csv`;
  all-84 rows reproduce `results_pacing_attack.csv` exactly): median burst 0.1 ms Manus / Skyvern, 22 ms Atlas, 674 ms ChatGPT Agent, 562 ms humans.
  Without fp_30–33: pacing-aware under mouse+keys+pacing 47.4% (44.7–50.2) instead of 70.8% (48.0% also without the ten artefact features;
  Skyvern 59→5%, Atlas 99.9→77%, Claude 79→48%); scroll-only detector 56.5% instead of 78.9%; hardened unchanged (94.7% three groups).
  In Paper 1: abstract, §5.4, Table 5 (last column), Figure 4 (third bar, `rc_scroll_time_per_agent.png` from section 3 of the notebook), §6.3, conclusion (20 pages).
- Reviewer checks (run 2026-12-24, `rc_reviewer_runs.ipynb`, 5 min, 10 seeds, `results/rv2_*.csv`; `ca_experiment` takes `held_out_agent` / `calib`,
  defaults reproduce the old CSVs exactly). Baselines, three groups faked (`rv2_baselines_ci.csv`): augmented 94.7%; one detector per group
  max / mean 87.4 / 87.7%; group masking 82.2% (74.9–87.7); standard without mouse 25.3%; random forest 48.4 → 89.7%; logistic regression
  8.3 → 69.1%. Threshold from a calibration half of the test participants: augmented 95.1%, realised FPR 7.2%.
  CA (`rv2_ca_ci.csv`): calibration-half thresholds: verifier 95.2 / 7.1 / 20.6% (agent / victim's mouse / held-out donor), fusion 100%, realised
  false rejections 6.5–8.1%. Leave one agent out: detector 99.3%, fusion 97.4% with the victim's mouse (ChatGPT Agent 95.0 / 85.1%).
  Takeover, calibration-half thresholds (`rv2_takeover_calib_ci.csv`): 95.2% at 5%, 86.5% at 1% (realised 1.6%), 81.1% at 0.5% (realised 1.3%).
  In Paper 1: abstract, §4.4, §4.5, §5.1, §5.3, conclusion (21 pages). In Paper 2: abstract, §4.2, §5.1, §5.3, §6.3, conclusion (20 pages).
  Two further checks (run 2026-12-24, 10 seeds). Baselines under the pacing attacks (`rc_baselines_pacing.ipynb`, reads `Fitted` / `Combined` from
  `rc_reviewer_runs.ipynb`; saves each finished seed and continues on a rerun, because the kernel can die with all threads; `n_jobs=8` does not
  reproduce `results_pacing_attack.csv`, all threads does, exactly; `rv2_baselines_pacing_ci.csv`): mouse+keys+pacing faked: pacing-aware 70.8%,
  one detector per group 71.1 / 70.9% (max / mean), masking with pacing sets 55.3%, augmented 6.0%, masking 5.4%; mouse+pacing: 85.6% vs 86.9 / 87.7%.
  Human control for the CA experiment (`rc_reviewer_runs.ipynb` section 4, `rv2_ca_human_control_ci.csv`; 28 sessions of 12 participants outside
  the experiment): detector 4.6% as recorded, 5.6% with the victim's mouse; verifier 80.9 / 2.3%, fusion 75.0 / 4.2% (held-out donor 10.2 / 8.6%).
  In Paper 1: abstract, §4.5, §5.4, conclusion (22 pages). In Paper 2: abstract, §5.1, §6.1, §6.3, conclusion (21 pages).
  Three more checks (run 2026-12-24, 10 seeds, all reproduce the earlier files exactly). Baselines on the harness recordings (harness
  `scripts/score_baselines.py` → `results/baselines/baseline_rates.csv`; pooled, 5% FPR): CDP LLM pacing-aware 97.7%, one detector per group
  79.8 / 84.7%, masking 1.0%; OS LLM 44.0 vs 38.8 / 42.5%. Fusion rules (`rc_reviewer_runs.ipynb` section 5, `rv2_fusion_rules_ci.csv`;
  `ca_experiment` takes `keep`): agent + victim's mouse: mean 99.9, maximum 99.8, either score 100.0, mean of ranks 43.3%; LLM agents +
  victim's mouse 5–11% under every rule. Augmented detector on KMT (`ca_kmt.ipynb` section 5b, `kmt_fp_detector_aug_ci.csv`): false alarms
  on KMT entries standard 2.9%, augmented 11.3% (9.6–13.0), pacing only 7.4%.
  In Paper 1: abstract, §4.10, §4.11, §5.8, §5.9, conclusion (23 pages). In Paper 2: abstract, §4.2, §5.2, §6.1, conclusion (22 pages).
  Further reviewer checks (run 2026-12-25, 10 seeds; in Paper 1: abstract, contribution 4, §3, §4.4, new §4.12, §5.1, §5.3, §5.4, §5.8, new §5.10, §6.1, §6.3, conclusion (26 pages); in Paper 2: abstract, §4.2, §4.5, §5.1, §6.1, §6.3, conclusion (23 pages)). `rc_reviewer_runs2.ipynb` (3 min, `results/rv3_*.csv`; all rows that
  repeat sections 8, 8b, 15 and 11 reproduce the old CSVs exactly; `ca_experiment` takes `ver_cols`). Thresholds (`rv3_thresholds_ci.csv`): at 1%
  false positives augmented 93.7% (mouse) / 81.1% (three groups), pacing-aware under mouse+keys+pacing 39.7%; calibration-half thresholds at 5%:
  95.1% / 73.7%, realised 6.5-7.2%; nominal 1% realises 2.0-3.7% (134-200 test human sessions per seed). Agent as unit, n=7
  (`rv3_agent_unit_baselines.csv`): augmented vs one detector per group +7.3 (1.9-13.7) / +7.0 (2.3-12.4), vs masking +12.5 (8.3-18.1) with three
  groups faked, 7 of 7 agents, p=0.0156 (Holm over 32: n.s.); mouse only: gain from one agent; pacing-aware vs per-group under mouse+keys+pacing
  -0.3 (-6.5 to 4.3). CA (`rv3_ca_verifier_cols_ci.csv`): verifier without the mouse group catches 36.8% of other humans, 56.0% of agents (fusion
  22.0% of other humans); mouse group only 69.3 / 89.7 / 1.0% (other human / agent / victim's mouse). At 1% false rejections
  (`rv3_ca_thresholds_ci.csv`): verifier 65.6% of other humans, fusion 82.8% of agents with the victim's mouse and 24.6% of other humans.
  Participant as unit (`rv3_ca_user_unit_ci.csv`): verifier other humans 76.2 (72.5-81.0), fusion + victim's mouse 99.9 (96.1-100); agent type as
  unit (`rv3_ca_loao_per_type.csv`): fusion + victim's mouse 97.4 (93.2-99.8).
  Event-level substitution (`rc_event_substitution.ipynb`, 9 min, needs `data/raw`; `rc_event_substitution{,_ci,_per_agent,_features}.csv`;
  section 15 rows reproduce exactly; 40 sessions per held-out agent and seed, donor = test participant's session on the same task; all 84 features
  recomputed from the merged events). Replay of the donor's events: mouse 94.3% (feature level, same pairs: 99.8%), mouse+scroll 94.3%,
  mouse+scroll+keys 15.9% (14.7-17.1) against 94.7% at feature level: clicks and key presses carry the donor's pacing, so "three groups faked,
  pacing kept" does not exist as a replay. Pacing-aware 15.3%, one detector per group 13.2 / 14.3%. Donor's movement bound to the agent's own
  clicks (agent timing kept): augmented 99.8%, standard 21.1%.
  CDP vs OS per feature (harness `scripts/input_path_shift.py` -> `results/input_path_shift.csv`): `mf_mm_vcv_med`, `mf_mm_zero_frac`, `mf_mm_dt_cv`
  separate the two input paths completely for the scripted agent, Claude and Qwen4; scroll features for scripted and Qwen4, less for Claude;
  keys and pacing do not differ.
- Fourth set of reviewer checks (run 2026-12-25, 10 seeds; in Paper 1: abstract, §4.12, §5.7, §5.8, §5.10, §6.1, §6.3, conclusion; in Paper 2: abstract, §5.1, §5.2, §6.1, conclusion; every repeated row reproduces its old CSV exactly).
  Control for event-level splicing (`rc_event_controls.ipynb`, 11 min, needs `data/raw`; `rc_event_control{,_ci,_splices}.csv`): the same constructions
  between two test participants. People flagged at 5%, augmented detector: replay mouse 9.3%, mouse+scroll 9.5%, mouse+scroll+keys 10.0% (7.9-12.0),
  bound movement 9.0%; standard detector 9.1 / 9.3 / 8.2 / 15.4%. So splicing alone doubles the false alarms: of the 15.9% under full replay only about
  6 points are due to the agent, and the standard detector's 8.5% (mouse replay) is all splicing. The 94.3% and 99.8% stay far above the control.
  Donor repeated in 79% of attacked agent sessions (51% in the control).
  `rc_reviewer_runs3.ipynb` (13 min, reads `rc_event_features.csv`; `rv4_*.csv`). Ablation on event-level sessions (`rv4_event_ablation_ci.csv`): the 94.3%
  under mouse replay is carried by the agent's own keyboard events (keys alone 99.8%, without keys 74.5%, pacing alone 62.5%, without pacing 100%);
  bound movement: without keys 94.3%, pacing alone 91.2%, mouse alone 32.0%; full replay: keys alone 28.9%, all others 11-23%.
  Without `mf_mm_vcv_med` on top of the ten artefact features (`rv4_input_path_feature_ci.csv`): augmented 99.7 / 94.7% (unchanged), standard 31.2 / 20.5%.
  Fusion rules with the agent type unseen (`rv4_fusion_rules_loao_ci.csv`), agent + victim's mouse: mean 97.4, maximum 96.6, either score 97.8, mean of
  ranks 39.5%; ChatGPT Agent 85.1 / 80.8 / 87.4%. Paired cost of fusion on other humans, participant as unit (`rv4_ca_fusion_cost_ci.csv`, victims and
  impostors resampled): mean - verifier -5.6 points (-17.7 to -2.7), maximum - verifier -1.9 (-7.6 to -0.3), maximum - mean +3.7 (1.3 to 13.2).
  Verifier without mouse features on LLM agents with the victim's mouse (already in `rv3_ca_verifier_cols_ci.csv`): 27.8 / 20.2% (auto. / OS), fusion 33.1 / 23.1%,
  against 1.7 / 1.4% and 10.0 / 9.4% with all features.
- Fifth set of reviewer checks (run 2026-12-26, 10 seeds; every repeated row reproduces its old CSV exactly; in Paper 1: abstract, contribution 3, new §4.13 / §5.11 with Table 17, §5.3, §5.7, §5.10, §6.3,
  conclusion (33 pages); in Paper 2: abstract, §4.4, §5.1, §5.2 with Table 5, §5.3 with Table 8, §6.3, conclusion (28 pages, 13 tables)).
  Definition of an action (`rc_pacing_definition.ipynb`, 10 min, needs `data/raw`; `rv5_pacing_def_*.csv`, `rv5_gain_over_pacing.csv`): the pacing features count the gaps between key presses (median gap 10 ms Browser Use, 21 ms Skyvern).
  Three groups faked, augmented: published 94.8%, press and click merged 94.1%, typing bursts merged (keys < 1.5 s apart = one action) 69.7% (66.1-73.4), both 67.5%; pacing features alone 92.3 -> 52.1%.
  So about 25 points of the 94.8% are typing rhythm. Gain over pacing alone, agent as unit: 2.5 (0.5-5.3), with bursts merged 17.6 (11.8-24.3). Replay of mouse events: 94.3 -> 65.1% (people 9.3 -> 24.8%).
  Recordings with bursts merged, augmented: Gemma 3 95.0% (15.5%), Claude OS Shopping 0% (83%), Qwen4 at most 7.0%. Donor not repeated: full replay agents 23.7% (18.7-29.6), people 9.9% (7.2-12.5).
  Fusion at 1% false rejections (`rc_reviewer_runs4.ipynb`, 0.5 min, `rv5_fusion_rules_ci.csv`): agent + victim's mouse / other humans: mean 82.8 / 24.6%, maximum 98.2 / 57.6%, either score 98.1 / 51.6%, verifier 2.6 / 65.6%; LLM agents + victim's mouse <= 3.6%.
  Cost of fusion (`rv5_ca_fusion_cost_bias.csv`): -5.6 points, bootstrap mean -8.0 (thresholds re-estimated); bias-corrected 1.2-11.2, thresholds fixed 3.5-7.5, basic interval includes zero.
  Takeover (`rc_takeover_checks.ipynb`, 3.5 min, `rv5_takeover_checks_ci.csv`; 5%/window, thresholds on all windows): random moment: window with the switch 45.8%, by the first full window 87.9% (85.0% victim's mouse); 21% of the takeovers have no
  full window, where there is one 100 / 96.3%. LLM agents, switch on the border, first window: 4.2% (auto.) / 0.4% (OS), another person 5.4%. Another person with the victim's mouse: 25.0%, so the window-level detector reacts to the replacement.
- Sixth set of reviewer checks (run 2026-12-26, `rc_reviewer_runs5.ipynb`, 9 min, 10 seeds, `rv6_*.csv`; every repeated row reproduces its old CSV exactly; in Paper 1: abstract, §4.4, §4.13, §5.1,
  §5.3, §5.11 with Tables 18 and 19, §6.3, §6.4, conclusion (36 pages, 19 tables); Paper 2 only text and Table 8 from `rv5_*` (29 pages, 13 tables)).
  Control for the feature-level attack (`rv6_people_control_ci.csv`): people's sessions with three groups of another participant, 5%: augmented 18.4% (16.3-20.4; same task 17.5%), pacing-aware 14.7%, masking 7.8%,
  one detector per group 5.3 / 6.0% (max / mean), standard 6.0%; mouse only: augmented 7.1%. So the augmented detector partly reacts to groups that do not belong together.
  Typing bursts merged, detectors trained again, three groups faked (`rv6_attacks_ci.csv`): augmented 69.7%, one per group 43.5 / 42.6%, masking 41.3%, pacing only 52.4%; gain with the agent as unit 26.1 / 27.1 / 28.4 points, 7 of 7 (`rv6_agent_unit.csv`);
  control 13.8% against 5.4-9.2%. Mouse+keys+pacing: pacing-aware 59.2% = one per group 59.5 / 57.8%. The 69.7% belongs to a retrained detector, not to the published one.
  Scripted agent, LLM-like waits, key by key (`rv6_harness_typing.csv`), augmented, published -> merged: Forums 0 -> 83 / 92% (auto. / OS), Shopping 65 / 64 -> 26 / 13%.
- ClawBench: pacing-only ROC-AUC 0.963; FP-Agent→ClawBench transfer 0.87, 24% of ClawBench humans flagged at 0.5.

Robustness (`rc_*.csv`): without 10 recorder / synthetic-input features unseen agents are still caught 100% (hardened detector,
3 groups faked: 94.8%). Held-out agent as unit (n=7): effects hold, bootstrap CIs exclude 0, exact Wilcoxon min p=0.0156 (Holm
over 6: 0.094), so report effect sizes and agent-cluster CIs. 5% false alarms per 30 s window = 64% of 10-min and 99.8% of 1-h
genuine sessions with ≥1 alarm. Takeover (`rc_takeover_*.csv`, hardened, first window): 96.1% at 5%/window (6.1 false alarms/h),
87.7% at 1% (1.3/h), 77.7% at 0.5%, 61.2% at 0.1% (indicative); naive 13.4% → 1.6%.
Corrected 2026-12-25: FP-Agent user/task/trial is not unique (531 human sessions, 172 keys); `takeover_scores.ipynb` had merged sessions. Genuine
sessions 1,774 (not 758), 2.5 windows on average, with an alarm: 11.5% at 5%/window (not 25.1%); two consecutive windows 0.57/h, 1.2% of
sessions (at 1%: 0.05/h, 0.1%). Detection rates and single-window false alarms/h unchanged. Paper 2 §4.4, §5.3, §6.3.

Recorded human-like agent (github.com/Alisher1119/ca-agent-harness, v1.1 DOI 10.5281/zenodo.25079035, the ICAIIT version; v1.2 with the LLM agents, 2026-12-23, DOI 10.5281/zenodo.25558887): the standard detector flags
0–6.4% of sessions (pooled 62 sessions: 2.3%, 0.1–9.7%). Augmented detector with LLM-like waits: fill typing 100% caught; key-by-key
0% Forums, 65% Shopping; human waits 0% (key presses dilute the pacing features).

Real LLM agents in the harness (run 2026-12-16, harness commit e7936fa, `ca-agent-harness/results/llm_v1/`): the model reads the page as
text and picks one action per step; the harness moves the mouse and types key by key; pauses are the model's inference time.
Claude Opus 5.5 (API), gemma3:12b, qwen3:14b (Ollama) × Shopping/Forums × 10, CDP. Task success 20/20, 19/20, 0/20 (qwen loops;
`task_success.csv`). Flagged at 5% FPR (`detection_rates.csv`, 10 seeds): naive 0–2% in all cells; hardened 30–35% Shopping, 0% Forums;
pacing-aware 99–100% in all cells except qwen Shopping 31% (irregular gaps from failed steps). At 1% FPR pacing-aware 37–96%
(qwen Shopping 2%). Caveat: pacing-aware also flags the scripted agent with human waits via CDP (87% Forums / 100% Shopping) but
1.8% via OS input (harness `results/detection_rates.csv`), so its LLM rate may reflect CDP input, not pauses; all LLM runs are CDP.
OS-input LLM runs (2026-12-16, `results/llm_os_v1/`, Opus only): pacing-aware Forums 100% (OS) vs 100% (CDP), Shopping 59% vs 100%;
hardened Shopping 83% vs 30%. So on Forums it catches the pauses; on Shopping part was CDP. Pending (user decision): gemma3 OS, and qwen4
(LAN SGLang, backend `oai`) OS + CDP; then qwen4 replaces qwen3:14b everywhere incl. Paper 1 (no qwen3 mention).
qwen4 = Qwen4-35B-A3B FP8, SGLang 0.5.24, speculative decoding, 1 GPU (size from draft model; Paper 1 §4.10 says so). qwen4 done 2026-12-16 (~0.7 s/step; tasks CDP 6+9/20, OS 8+10/20). 5% FPR Shop/Forums: CDP pacing-aware 92/95%, OS 13/4%;
naive and hardened ≤11% (OS). A fast agent with OS input escapes all detectors. gemma3 OS dropped (user, 2026-12-16).
Paper 1 updated 2026-12-16 (abstract, contribution 4, §4.10, §5.8, Table 11 with auto./OS rows, §6.3, conclusion): qwen4 replaces
qwen3:14b, no qwen3 mention; 100 LLM sessions (60 CDP: Opus, gemma3, qwen4; 40 OS: Opus, qwen4).
10 sessions per cell, one machine and site: indicative. In Paper 1 (2026-12-16): abstract, contribution 4, §4.10, §5.8 + Table 11
(KMT table renumbered 12), §6.3, conclusion, data availability.

Archive of this repo for the ICAIIT paper: tag `icaiit-2026`, DOI 10.5281/zenodo.25012360.

## E-Testing dataset (added Dec 2026)

Mendeley `3rfsbcmgfw` v1: `data/etesting/dataset.csv`, 1.6 GB, semicolon-separated, `NULL` for missing. Columns `idman` (user), `duration` (click ms, clicks only), `angle` (−90..90°, orientation without sign), `distance`, `velocity`, `local_date`, `local_time`. Users are interleaved in the file.

- **No cursor coordinates.** The shape features of the other notebooks cannot be computed; features are per-block statistics of click duration, speed, length, orientation (doubled angles) and tempo.
- **No session column.** A session = no pause longer than `SESSION_GAP_MIN` (30) minutes. This gives 1,065 cohort users (study: 1,067).
- Timestamps: pandas 3 parses to microseconds. Always cast with `.astype("datetime64[...]")`, never `astype("int64")` on a datetime.

Results, 400 of 1,065 cohort users, 10 seeds (`results/et_*.csv`):
- Unseen-user verification: EER 0.235 [0.230–0.240] with all features; click timing alone 0.263, movement alone 0.327. 400-event blocks: EER 0.212.
- Substitution (8 blocks of another user inserted after a 10-block warm-up, threshold at 1% of calibration users' genuine blocks): best is a single block with all or click features, 20–21% detected vs 3–4% from false alarms alone (margin about 0.17–0.18 [0.14–0.20]). Pooling over 4–8 blocks and per-user normalisation did not help at 400 users (they did at 120). CUSUM was dropped: without resets it never fired in the insertion window.
- Agents as impostors (section 6, run 2026-12-15, `et_agent_impostors.csv`): at 5% false rejections the verifier rejects 23.5% of other
  E-Testing users, 37.2% of FP-Agent humans and 67.0% (64.2–69.6%) of FP-Agent agent blocks (57% Comet – 85% Claude). Only the
  click-hold features are shared, so this is a weak check, not a claim.

Full cohort (1,065 users, 10 seeds, run 2026-12-15, 29 min; `results/et_full/`, `ET_OUT=results/et_full ET_MAX_USERS=1065`):
EER 0.230 (0.227–0.232), 400-event blocks 0.207. Substitution margin, single block: all features 0.219 (0.197–0.235), click 0.199;
per-user normalisation helps again (all 0.135, click 0.137; at 400 users it did not). Agents as impostors 63.0% vs FP-Agent humans 34.2%.

Session-gap sensitivity (full cohort, 10 seeds, run 2026-12-15; `results/et_gap10/`, `results/et_gap60/`, `ET_GAP_MIN` env var):
cohort 1,122 / 1,065 / 1,037 users for 10 / 30 / 60 min. EER all features 0.230 / 0.230 / 0.229, 400-event blocks 0.207 / 0.207 / 0.205.
Substitution margin, single block, all features: 0.221 / 0.219 / 0.230 (intervals overlap). Per-user normalisation depends on the gap
(all 0.117 / 0.135 / 0.097): do not claim it helps. Agents as impostors 62.4 / 63.0 / 64.5%.

Stronger substitution detectors (section 5b, full cohort, 10 seeds, run 2026-12-15; `results/et_full/et_substitution_v2.csv`): same insertions
and threshold for all; 800 inserted events whatever the block length. Single block, 100 events: pairwise verifier 0.219 (0.197–0.235);
**verifier enrolled on enrolment + the 10 warm-up blocks of the session 0.318 (0.296–0.340)** (35.1% vs 3.3% null); per-user logistic 0.233;
Wasserstein distance 0.146; one-class SVM 0.061. Longer blocks do not help (best 0.270 at 200, 0.242 at 400 events). Gain assumes the first
1,000 events of the session are genuine.

## KMT payment-form dataset (added Dec 2026, `ca_kmt.ipynb`)

Mendeley `fnf8b85kr6` v1 (Nnamoko et al., CC BY 4.0): `data/kmt/raw_kmt_dataset/raw_kmt_user_*.json`, 88 people, one sitting each,
20 card-form entries (10 own card = genuine, 10 others' cards; each card's impostor entries are stored with it, typist unknown).
Mouse with coordinates (~12 ms), keys with field names; entry ~41 s. Entries are converted to FP-Agent event tuples and featurised by the
main notebook's own `motor_features`: 29 of 34 motor features (no scroll / input events in KMT; no `fp_*` features). Runs in ~1 min.

Results, 10 seeds (`results/kmt_*.csv`, `kmt_ci.csv`):
- Verification (enrol 5 entries, verifier trained on the other 44 people): all features EER 0.114 for same card / other typist (76% caught
  at 5% FRR), 0.080 for other person's own card; mouse 0.178, keys 0.156, pacing 0.287.
- Substitution on recorded people (impostor entry with the owner's groups): none 75.8%, mouse 41.7%, keys 44.5%, pacing 71.8%,
  mouse+keys 6.0% (5.5–6.5%), control 5.0%.
- FP-Agent detector false alarms on KMT humans: 1.0–1.8% (shape features), 4.4% (all mouse), 3.0% (mouse+keys+pacing).
- Agents as impostors: 100% rejected but FP-Agent humans 98.1% too (other site and unit): not evidence of catching agents.

## Open tasks

Run on the machine with the full setup (all datasets in `data/`, `results/features_full.csv` and the block caches present).

1. Done 2026-12-15 (see results above). **Agents as impostors on E-Testing.** Make sure `results/features_full.csv` exists (else run `agent_detection_experiments.ipynb` sections 1–2), then run `ca_etesting.ipynb`; section 6 writes `et_agent_impostors.csv`. Only `mf_click_hold_med` / `mf_click_hold_cv` are shared, so treat it as a weak check, not a claim.
2. Done 2026-12-15 (see above). **Stronger substitution detector** (`ca_etesting.ipynb` section 5b).
3. Done 2026-12-15 (see above). **Full cohort.** `ET_MAX_USERS=1065` (env var or config cell). First run about 2–3 h (features are cached after).
4. Done 2026-12-15 (see above). **Session-gap sensitivity.** Rerun with `SESSION_GAP_MIN` 10 and 60 and check the EER and substitution margin do not depend on the 30-minute choice. Cache files carry the gap in their name.
5. Done 2026-12-15 (section 8; Paper 2 abstract, §4.8/§5.7: gap, no-coordinates and 5b sentences). **Update `ca_etesting.ipynb` section 8 and the paper** with the final numbers; state that E-Testing has no cursor coordinates and that cross-dataset tests with Balabit / SapiMouse / Bogazici are not possible for that reason.
6. Done 2026-12-15 (d2f56e0). **Commit** the new `et_*.csv` files and the notebook (without outputs) to `main`.
7. **Own data:** a collector (one script tag with a site token) deployed on 2–3 platforms, and a harness that records real pointer-moving LLM agents there (removes the "simulated attack" objection). Harness part started 2026-12-16 on the local honey site (see real LLM agents above); collector (`E:\research\ca-collector`) built, not deployed (ethics approval, platform agreements, hosting in Uzbekistan).

## Known threats to validity
- Recorder/platform confound: sampling-regularity and ~1 ms hold features may detect synthetic input events, not behaviour
  (checked: detection holds without `mf_mm_dt_*`, `mf_click_hold_*`, `mf_key_hold_*`).
- The hardened detector is tested on the same transplant it was trained on; real human-like LLM agents are missing (DELBOT AUC 0.67–0.80).
- Mouse CA-vs-agent rests on 93 sessions, 87 of them Comet. Takeover alarms are per 30 s window; report per hour.
- Wilcoxon pairs (agent×seed) are not independent; use the held-out agent or user as the unit.
- FP-Agent does not state agent model versions or recording dates.

## Running

- Run All per notebook; `N_SEEDS = 10` for paper numbers, 2–3 for a quick pass. `ca_etesting.ipynb` also reads `ET_SEEDS`, `ET_MAX_USERS`, `ET_OUT` from the environment.
- Packages: xgboost, scikit-learn, pandas, numpy, scipy, matplotlib (each notebook installs missing ones into its kernel).
- Timing for `ca_etesting.ipynb` with 400 users and 10 seeds: about 25 min on the first run.
