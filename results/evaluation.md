# Machine Guard: Day 1 model evaluation

**Name:** `Daniyah`
**Date:** `21 Dec 2026`
**Notebook:** `notebooks/03_first_model.ipynb`

## 1. Best model

Which model, with which settings and features?

`random forest, balanced + features (n_estimators=200, min_samples_leaf=5)`

## 2. How good is it? (test set: 2,000 runs, 68 real failures)

| | Baseline (always no failure) | My best model |
|---|---|---|
| Accuracy | 96.6% | 98.95%|
| Precision on failures | 0% |85% |
| Recall on failures | 0% | 83.82%|
| Failures caught (of 68) | 0 | 57|
| Missed breakdowns | 68 | 11|
| False alarms | 0 |10 |

## 3. What this means on the shop floor

In plain words, for a maintenance manager. For example: "Out of 68 real breakdowns it caught N. For every 10 alarms it raises, about P are real."

The model caught 57 out of 68 real breakdowns and missed 11 breakdowns. Its precision was 85%, meaning that most alarms it raised were real failures. 
This helps maintenance managers identify machines that need attention before they break down.


## 4. One maintenance recommendation

A specific action backed by something you saw in the data (for example a tool wear or torque level at which to plan a check).

The Random Forest decision tree identifies a combination of tool wear above 202.5 minutes, air temperature above 296.95 K,
 and torque above 52.10 Nm as a failure-predicting condition. This is only one version of the random tree but could be used as an initial indicator

## 5. Would I trust it on the shop floor?

Yes / No / Yes, if... and one reason. What would you need to see before you let it trigger real work orders?

Yes, but initially as a decision-support tool rather than an automated maintenance trigger.

The Random Forest achieved 99% accuracy, 85.1% precision, and 83.8% recall. It identified 57 of 68 actual breakdowns but missed 11 and generated 10 false alarms.

While performance is promising, the missed breakdowns represent an operational risk. 
I would initially use the model to generate inspection alerts for maintenance teams to validate, before considering automated maintenance actions.
