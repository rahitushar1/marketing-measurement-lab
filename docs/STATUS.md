# Marketing Measurement Lab — Project Status

Last verified: 2026-11-29
**Portfolio technical focus:** All three observed-data exploratory methods executed; M3 public, M4/M5 release pending. Freeze M5 and complete blind M6 before truth reveal; scientific gates remain open.
**Foundation track:** M0 continues in progress; native Projects board and V2 source integration are not complete.

## 2026-11-29 — M5 observed-data analysis executed; blind M6 next

- Owner-executed Colab results documented in 05_INCREMENTALITY_TO_HQ_HANDOFF(1).md; saved M5 notebook and freeze/export files not supplied or verified. No independent rerun.
- Existing synthetic V2 randomized Social normal vs holdout: 24 pairs / 48 geos, baseline 2025-02-24 through 2025-06-15, pulse 2025-06-16 through 2025-09-21, follow-up through 2025-10-05 (inclusive). All-order revenue, 112-day post window. No exclusions reported. Aggregate holdout Social delivery zero during pulse.
- Primary chosen before post revenue inspection: unadjusted paired difference; fixed-coefficient additive paired DiD is sensitivity only. Historical median unadjusted MDE 7.91%; no consistent precision improvement from adjustment. Keep primary designation regardless of significance or truth proximity.
- Primary: $28,926 incremental revenue (24-geo equivalent scale), observed +5.30% lift, 95% revenue CI [-$5,950.98, $63,802.98], paired t p=.0997; within-pair sign-flip RI p=.098609 (100,000 draws, seed 42). DiD sensitivity: $65,589.69, CI [$28,564.50, $102,614.88], p=.0013. Adjustment increases estimate, not precision. Pulse Social spend contrast $11,670.35; primary/sensitivity iROAS 2.48x/5.62x, approximate 95% CIs [-0.53,5.48]/[2.51,8.73]. Full-window spend $11,760; iROAS 2.46x/5.58x. Primary inconclusive at two-sided alpha .05, not proof of zero effect.
- **Owner-directed next sequence:** dedicated Ground Truth Reveal & Measurement Triangulation chat: verify/save observed notebook and freeze exports; perform blind M6 triangulation and record decision, confidence and testable expectations; only then unseal truth for aligned M5 validation and post-reveal evaluation. Preserve original decision and estimators; label post hoc analyses. No truth opened or triangulation performed in HQ. Do not average unlike ROAS metrics, infer other channels' causal returns from Social holdout, or claim live campaign results.
- Remaining: confirm timestamped freeze and notebook; essential pair-level delivery/coverage checks; repair stale cells and clean rerun for release; aligned truth evaluation; M6 blind decision and post-reveal review. M5 #8 and M6 #9 remain open. No regeneration, rematching, estimator shopping or mandatory MMM refit before interview-ready core.

## 2026-11-28 — M4 exploratory MTA executed; M5 is next priority

- **Evidence:** Owner-uploaded `03_MTA_Attribution.ipynb` (865,912 bytes; SHA-256 `f630dbbccfc6d7b7ed7793e05ab9f1a3024ecd10ceee22ab88006e18a145e204`), source and saved outputs inspected in HQ; 51/51 code cells output-bearing, zero stored error outputs. Notebook and accompanying HQ/technical handoffs are not yet public. No independent rerun or inspection of exported CSV bytes; final cell reports 18 CSV exports.
- **Scope:** Same 120 pre-experiment weeks as MMM (2023-01-02 through 2025-04-21 exclusive), 48 geos, 125,056 purchases, $8,304,661.38 ledger revenue, $396,886.80 paid spend. 86,450 purchases identity-linked (69.13%).
- **Executed:** First/last/linear/time-decay attribution; click-based Markov and presence benchmark; retrospective grouped logistic regression and exact grouped Shapley; impression, lookback, tracking and new/returning sensitivity.
- **Findings:** Display leads attributed ROAS in all ten allocation specifications; Social leads exploratory MMM modeled average ROI. Social's linear attributed ROAS changes from 1.28x (clicks plus organic) to 16.76x (impressions included); Markov gives 3.96x. Paid-channel removal effects nearly vanish when termination is replaced by proportional rerouting. These are descriptive/model-dependent allocations, not causal lift.
- **Publication blockers:** Cell 33 overwrites the orders DataFrame with permutation list; cell 38 accesses DataFrame before repair cell 39 (saved execution order differs). Rename permutation variable, clean fresh-runtime rerun, clarify episode/window and tie conventions, verify exports and portable approved inputs. Keep original notebook unchanged as evidence. Scientific M4 acceptance remains open under [#7](https://github.com/rahitushar1/marketing-measurement-lab/issues/7).
- **Priority decision:** Freeze exploratory MTA modeling. Run M5 existing paired randomized Social on/off experiment under [#8](https://github.com/rahitushar1/marketing-measurement-lab/issues/8), then M6 aligned triangulation under [#9](https://github.com/rahitushar1/marketing-measurement-lab/issues/9) before upcoming measurement interviews. Defer expanded MTA tuning and foundation backlog; short MTA release cleanup can proceed separately. Preserve sealed truth until estimator and observed results are frozen. Do not represent this simulation as a real campaign.

## 2026-11-22 — M3 exploratory MMM published to main

- **Executed:** A regression benchmark and Google Meridian 2.2.0 exploratory MMM were run in Colab on 48 simulated markets × 120 pre-experiment weeks (5,760 geo-weeks), using Search, Social and Display. Two MCMC chains × 1,000 posterior draws were saved in NetCDF.
- **Verified fast reproduction:** A clean Colab run fetched checksummed **public GitHub inputs**, restored the saved posterior without resampling, and regenerated the three Google Meridian HTML reports. All 12 code cells contained outputs and no execution errors were recorded. Evidence: [merged PR #12](https://github.com/rahitushar1/marketing-measurement-lab/pull/12), [portable notebook](../notebooks/02_Meridian_MMM_Portable.ipynb), and [M3 reproduction guide](M3_FAST_REPRODUCIBILITY.md).
- **After-run change:** The notebook's input reference was pinned from a mutable branch name to immutable GitHub commit `5da3b61c19aeef8a722cc49eb617064ade990507`; hashes and the same input asset blobs can be checked independently, but **the owner reports a subsequent successful Colab run with the pinned URL; no separate post-pin executed notebook has been archived**.
- **Findings (exploratory):** National test R² ≈ 0.8803, test wMAPE ≈ 6.14%; Social mean modeled ROI ≈ 6.43×. The $396,900 historical fixed-budget scenario projects +$68,228 (+3.74%) modeled incremental revenue under Meridian's original default ±30% channel constraints.
- **Scientific blockers:** Strict rank-normalized R-hat reaches ≈ 1.3781; full independent Bayesian refit, aligned synthetic counterfactual-truth comparison, and causal calibration are not complete. Prediction quality or official health score does **not** establish true channel incrementality. No simulated model output should be described as a live campaign result.
- **Milestone state:** M3 **IN PROGRESS** (execution and fast restoration verified; all formal exit gates not met). At that date M4 MTA, M5 independent geo-incrementality analysis and M6 triangulation remained planned; see the 2026-11-28 update above. M7 visibility may proceed on correctly labeled exploratory evidence.

## Earlier foundation and synthetic-V2 audit (verified 2026-11-13)


## Verified completed / evidence
- Public repository, canonical project charter, roadmap, collaboration instructions, GitHub Issues.
- Decision and evidence logs; experiment/model register, methods/claims ledger, publication plan, technical acceptance criteria, workflow/board instructions, issue/PR templates.
- Recovered 2026-11-05 **V2 synthetic retailer archive** from personal file Library; verified **45/45 manifest hashes**.
- Ran source archive `qa.py` against saved release: **PASS 40/40**, exit code 0.
- Generated a new pilot with saved seed `62027`; QA rerun **PASS 40/40**, exactly matching archived QA report.
- Reran full experiment-power validation: **PASS**; validation JSON exactly matches archived report (95.6% detection, 4.5% A/A false positives, 96.5% coverage; weak-effects detection 67.4%).
- Regenerated complete 156-week release with seed `62189`; QA **PASS 40/40** and **21/21 files byte-identical** after diagnostics and geo-probe generation.
- Ran mechanism tests: zero-delivery sales survive, three zero-effect world comparisons match, 17/17 mini replay files hash-identical, 4/4 adversarial corruptions detected.
- Independently checked ledger/daily/weekly revenue equality (1,089,355,666 cents), 164,196 orders, 48 markets and 24 randomized pairs.
- Created and seeded actionable issues [#2–#10](https://github.com/rahitushar1/marketing-measurement-lab/issues), one per next technical or visibility deliverable.

## Remaining / boundaries
- **M0 native GitHub Projects board:** NOT CREATED. Current GitHub connection supports GitHub files/issues but does not expose Projects creation. [Issue #3](https://github.com/rahitushar1/marketing-measurement-lab/issues/3) describes the required owner UI step and target five statuses.
- **M0 historical V2 audit:** **COMPLETED** for archive recovery, saved and regenerated pilot QA, full multi-world validation, full-release byte reproduction. **Source integration into GitHub remains a separate M1 task** under [Issue #4](https://github.com/rahitushar1/marketing-measurement-lab/issues/4).
- **Scientific limitations:** tests establish internal synthetic invariants, not real-market realism, model parameter recovery, lack of interference, or production deployment.
- **ChatGPT UI Project instructions:** collaboration file read; UI application was not independently verified.
- **MMM:** Exploratory fit and public-input fast restoration verified 2026-11-22 (see current update above). **MTA:** saved exploratory execution inspected; independent clean run/public release pending. **Geo-experiment estimates:** owner-executed observed results recorded; freeze, clean run and truth validation pending.

## Milestone table
| Milestone | State | Next gate |
|---|---|---|
| M0 Foundation + recovery | **In progress** | Historical audit complete; owner creates Projects board |
| M1 Unified synthetic DGP | **Verified source candidate, not yet imported** | Commit source, tests, environment and reproducibility |
| M2 QA automation | **Prior V2 QA verified, CI not implemented** | Review independent tests and establish CI |
| M3 MMM | **In progress — public fast restoration verified** | Resolve convergence, independent full refit, aligned synthetic truth evaluation |
| M4 MTA | **Exploratory execution complete; scientific gate open** | Correct cell-order bug, clean rerun, portable release |
| M5 Incrementality | **Observed analysis executed; validation open** | Confirm freeze, then truth comparison after blind M6 |
| M6 Triangulation | **Next — P0** | Blind evidence alignment and frozen decision, then reveal and evaluate |
| M7 Publication + practitioner feedback | **In progress** | M3 merged; prepare M4/M5/M6 portfolio and interview narrative |

## Priority queue
1. **P0:** Confirm M5 freeze and saved notebook; [M6 #9](https://github.com/rahitushar1/marketing-measurement-lab/issues/9) blind triangulation, commit decision/uncertainty before truth.
2. **P0:** [M5 #8](https://github.com/rahitushar1/marketing-measurement-lab/issues/8) aligned truth validation and M6 post-reveal evaluation in dedicated chat; interview narrative.
3. **P1:** M4/M5 minimal notebook repair, clean rerun and portable release; [M7 #10](https://github.com/rahitushar1/marketing-measurement-lab/issues/10) reviewed portfolio.
4. **Deferred:** Expanded attribution optimization, M3 full convergence/refit, M1 V2 source import, M2 CI, M0 Projects board. No new data generation.

## Durable documents
- [Charter](PROJECT_CHARTER.md), [roadmap](ROADMAP.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md)
- [V2 recovery audit](SYNTHETIC_V2_AUDIT.md), [evidence](EVIDENCE.md), [experiment register](EXPERIMENT_REGISTER.md)
- [Decision log](DECISIONS.md), [methods & claims](METHODS_AND_CLAIMS.md)
- [Publication plan](RELEASE_PLAN.md), [workflow / board instructions](WORKFLOW.md)

## Operating rules
- Distinguish **completed / planned / blocked** with exact evidence.
- Record tests and scientific caveats; simulations are not deployed real-world experiments.
- Never publish private contacts, secrets or proprietary employer data.
- Update status and linked issue at meaningful handoffs.
