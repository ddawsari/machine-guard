# Machine Guard: slice and explainability note

One page for a maintenance manager who must decide whether to trust the model on all three product lines.
Plain words. Every number from `notebooks/05_slices_fairness_shap.ipynb`, with its count next to it.

**Model:** `machine-guard` version `1`, alias `champion` (MLflow run `forest-balanced-features`)
**Data:** md5 `cdfa9d23a8478bd21857a5b17aca255a` (DVC tag `data-v1`), `10,000` runs, test set `2000` runs with `68` failures
**Date and author:** `Daniyah 22 Dec 2026`

## 1. Overall

Out of `68` real failures in the test period, the model caught `57` (recall `0.838`) and raised `8` false alarms (precision `0.877`).

## 2. Slices: product types L, M and H

| Type | Test runs | Failures | Recall | Missed | False alarms |
|---|---|---|---|---|---|
| L | 1,170| 38|0.842 | 6| 7|
| M | 616| 25| 0.840| 4| 1|
| H | 214| 5| 0.800| 1| 0|

Across all 10,000 runs (cross-validated), recall by type: L 0.821 (235 failures), M 0.795 (83), H 0.667 (21).

**What this means:** which product type does the model serve worst? Is the evidence strong (many failures) or weak (a handful)?

> Type H has the lowest recall in cross-validation, meaning the model misses a larger proportion of its failures. However, the evidence is weaker because H has only 21 failures, compared with 235 for L and 83 for M. The test-set difference is small (0.800 for H versus 0.842 for L), but cross-validation suggests that H deserves closer monitoring. The model should not be assumed to perform equally well across all product types.

## 3. Which failures does it miss?

| Failure mode | Caught | Missed |
|---|---|---|
| Tool wear (TWF) |1 |9 |
| Heat dissipation (HDF) | 29|0 |
| Power (PWF) | 13| 0|
| Overstrain (OSF) | 16| 0|
| Random (RNF) | 0|0 |

**What this means on the shop floor:**

> The biggest weakness is tool wear: the model caught only 1 of 10 recorded TWF cases and missed 9. It performed better on heat dissipation, power and overstrain, with no missed cases in these categories in the test set.Maintenance teams should not rely on the model alone to detect tool wear. Existing tool-wear inspection and preventive maintenance procedures should remain in place.

## 4. Explanations (SHAP)

- **Readings that matter most overall:** ...
- **One alarm, explained:** run 4661, probability 0.99. The readings that pushed it towards "fail": 
    - Rotational speed: 1,350 rpm (+0.258).
    - Temperature difference: 8 K (+0.256).
    - Air temperature: 303.3 K (+0.066).
    - Process temperature: 311.3 K (+0.017).
- **One miss, explained:** run 2864, probability 0.45. Why the model thought it was safe: power (6,878.8 W, -0.096), temperature difference (8.8 K, -0.070), torque (47.6 Nm, -0.065), process temperature (309.4 K, -0.053) and air temperature (300.6 K, -0.046) pushed the prediction towards safe

## 5. Fairness lesson from the people demo

One or two sentences: what did the lender example show, and what does it mean for any model you deploy?

> The lender example showed that good overall model performance does not guarantee fair or consistent performance across different groups of people. The same lesson applies to machine types: always examine performance by group, because an overall score can hide a group that the model serves poorly.

## 6. Recommendation

- **Trust the model on:** As a supporting early-warning system for heat dissipation, power and overstrain failures.
- **Don't rely on it for:** ool-wear detection. It missed 9 of the 10 recorded tool-wear failures. Also, do not assume performance on H products is reliable based on the small test sample of 5 failures
- **Do instead or as well:** Keep existing preventive maintenance and tool-wear inspection procedures. Use the model to prioritize inspections, not replace technician judgement or existing safety procedure
- **Watch after deployment (Day 4 monitoring):** 
1. Recall and missed failures overall and separately for L, M and H.
2. Tool-wear failures caught versus missed.
3. False alarms and precision to avoid unnecessary maintenance.
4. Changes in sensor readings and model input distributions.
5. Actual failures versus model predictions, with regular review and retraining when performance deteriorates.
