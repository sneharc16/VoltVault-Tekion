# Proposal: replace selection rule 9 (17 Dec 2026)

**Not agreed and not live.** For Vamika to review. This branch, `proposal/rule9`, is not merged into anything. The app on `semifinal` and PR #3 does not change.

**What would change:** one model switches on in the app, the hybrid health model (LightGBM under 7 years, the current linear model from 7). Its average error on 549 held-out cars is **1.44 points, against 1.69 today**. Model L stays off. Offers change on **4 of 38 demo cars**.

**Recommendation:** do not switch before today's presentation. It changes what the EV-2505 demo says, and cars aged 5 to 7 need a closer look first (see Cautions).

## The rule tested

The "Proposed replacement" in `docs/TECH_PLAN.md`, rule 9, with two additions.

| Test | Health and price models | Model L (remaining life) |
| --- | --- | --- |
| Accuracy | Average error at least 5% lower, and the 95% interval of the gain excludes zero | Lower interval score, instead of average error |
| Range | No wider | **Addition 1:** may be wider |
| Coverage, target 80% | Within 3 points overall, and within 5 in every age group with 100 or more cars | Within 3 points overall |
| Test cars | No minimum | **Addition 2:** at least 30 |

Health models must pass twice: on the 549 held-out cars, and in cross-validation on all 2,742.

## Which models would switch on

Error and width are in points of health. Coverage is how often the true value fell inside the 80% range.

| Model | Error | Coverage | Width | Error in cross-validation | Verdict |
| --- | --- | --- | --- | --- | --- |
| Linear plus reading correction, in use today | 1.69 | 77.0% | 4.79 | 1.587 | Being replaced under 7 years |
| **Hybrid with reading** | **1.44** | 80.9% | 4.56 | 1.363 | **Passes. The app would use it** |
| LightGBM with reading | 1.35 | 81.6% | 4.37 | 1.302 | Passes, but the app has no code that reads it |
| LightGBM, no reading | 2.07 | 81.4% | 7.17 | 2.05 | Fails: wider, and two age groups are off target |
| Reading correction per pack size | 1.58 | 80.3% | 4.74 | 1.507 | Fails: 85.8% at 4 to 5 years |
| Reading correction per age group | 1.60 | 77.6% | 4.47 | 1.455 | Fails: 74.7% at 5 to 7 years |
| Bayesian, no reading | 2.17 | 88.2% | 8.65 | 2.129 | Fails: gain under 5%, and wider |
| Bayesian with reading | 1.66 | 86.7% | 5.86 | 1.533 | Fails: gain under 5%, and wider |
| Model L version 2 | 3.26 | 7 of 9 | 12.87 | Not run | **Stays off: 9 cars, fewer than 30.** It passes the other two tests (interval score 17.3 against 27.1) |
| Model L, Kalman filter | 5.43 | 7 of 9 | 17.29 | Not run | Stays off: 9 cars, and a worse interval score |

## Inside the app

The app combines the model with the car's history, so the whole path matters more than the model alone. Same 549 cars, one reading each (`docs/ml/reports/h_app_path.json`):

| | Today | With the hybrid |
| --- | --- | --- |
| Average error | 1.75 | 1.57 |
| Coverage of the 80% range | 85.4% | 83.4% |
| Range width | 5.64 | 4.77 |
| Coverage, 5 to 7 years (182 cars) | 76.4% | **74.2%** |

## EV-2505, the demo car

After the demo reading of 84%:

| Figure | Today | With the hybrid |
| --- | --- | --- |
| Health now | 85.0% (82–88%) | 85.1% (82–88%) |
| Health from readings | 81–87% | 81–87% |
| Weight of its own readings | 77% (47% before the reading) | 54% (32% before) |
| Reaches 80% | 2.5 years (1.1–4.3) | 2.6 years (0.9–5.0) |
| Chance above 80% in 3 years | 34% | 40% |
| Battery adjustment | -$473 to -$194 | -$525 to -$134 |
| Suggested offer | $10,727 – $11,006 | $10,675 – $11,066 |
| Adjustment before the reading | -$452 to -$31 | -$519 to -$41 |
| Second-life supply by 2036 | 1.18 MWh (1.00–1.35) | 1.17 MWh (1.00–1.35) |

**The story also changes:**
- The range gets **wider** for this car, although it gets narrower on average.
- **Test these next** starts as EV-2505, EV-2506, EV-2507. After the reading, EV-2505 falls only to second, not last, and still shows +16 points.

## The 38 car prices

34 keep the same price. These 4 change (reset demo, with the EV-2505 reading added):

| Stock | Adjustment today | With the hybrid | Offer today | With the hybrid |
| --- | --- | --- | --- | --- |
| EV-2505 | -$473 to -$194 | -$525 to -$134 | $10,727 – $11,006 | $10,675 – $11,066 |
| EV-2506 | -$698 to -$28 | -$827 to $51 | $14,602 – $15,272 | $14,473 – $15,351 |
| EV-2507 | -$724 to $25 | -$658 to -$77 | $16,176 – $16,925 | $16,242 – $16,823 |
| EV-2509 | -$538 to -$126 | -$554 to -$84 | $26,862 – $27,274 | $26,846 – $27,316 |

Fleet totals stay the same: 3 second-life packs, 2–2.25 MWh, 134.4–261.5 t CO₂e.

## Cautions

1. **The rule came after the scores.** The plan says to agree the rule before scoring any model with it. These scores were already known, so this is weaker evidence than a fresh test. The US test set, 0 of 200 cars today, is the clean check.
2. **Cars aged 5 to 7.** Inside the app, coverage is 74.2%. That is more than 5 points from the 80% target, so this group would fail the new rule if the rule judged the app path. Today it is 76.4%. Decide whether the rule should judge the app path.
3. **The Bayesian fits were not rerun.** The laptop ran out of memory. Their saved results, on the same data version, were judged again with the new rule. They fail on a gain under 5%, which the old rule also requires.
4. **Four tests fail on this branch:** 490 passed, 4 failed. One exists to stop this switch until you both agree (`test_h_hybrid.py`). Two check the old rule (`test_ml_evaluation.py`), and one checks the old model list (`test_model_registry.py`). I left them alone.

## What was changed and run

- **Code:** only `apps/api/app/ml/metrics.py`. `RULE` is now `"proposed"`, plus the Model L part, because the existing proposed rule had no separate test for it.
- **Data:** the training database was rebuilt from the open files: `health-bev-6c39779101dc` (2,742 cars) and `life-rwth-6870633f5192` (9 cars).
- **Run:** the steps of `run_h_challengers.sh` except the Bayesian fits, then `evaluate_model_l`, `train_model_l` and `build_registry`.
- **Price comparison:** the same reset demo on this branch and on `work/app-database`, clock 17 Dec 2026.

## If you both agree

1. Decide caution 2.
2. Rerun on a computer with more memory, including the Bayesian fits.
3. Correct the generated note in `scripts/ml/h_summary.py`, which still says no model passed.
4. Update the four tests and `docs/demo-script.md`, then open a PR.
