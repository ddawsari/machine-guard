# Experiments, recorded by hand

Fill one row **after every model you train**, before you try the next idea.
Use the same split every time: `test_size=0.2`, `stratify=y`, `random_state=42` (68 failures in the test set).

| Run | Time | Model | Settings | Features | Accuracy | Precision | Recall | F1 | Missed breakdowns | False alarms | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | Baseline (always no failure) | `strategy="most_frequent"` | none | 0.966 | 0 | 0 | 0 | 68 | 0 | |
| 2 | | Logistic regression | `max_iter=1000`, scaled | 8 base columns | 0.9675 | 0.636 | 0.103 | 0.177 | 7 | 61 | 4 |
| 3 | | Decision tree | `max_depth=6` | 8 base columns | 0.975 | 0.7878 | 0.382 | 0.515 | 26 |42 |7 |
| 4 | | Random forest |`n_estimator=200` | 8 base columns | 0.98 | 0.897 | 0.515 |0.654 | 35 | 33 | 4 |
| 5 | | logistic regression, balanced	| | |0.825 |0.142 |0.824 |0.242 |56 | 12|338 |
| 6 | | random forest, balanced	| | |0.974 |0.584 |0.765 |0.662 |52 |16 |37 |
| 7 | | random forest, balanced + features| | |0.990 |0.851 |0.838 |0.844 |57 |11 |10 |
| 8 | | | | | | | | | | | |

## Three questions about this table (answer at 16:15)

1. Could someone else rerun your run 4 and get exactly the same numbers from this table alone? What is missing?
2. Which run's model would you deploy? Where is that model saved right now?
3. How long did filling this table take you, and how many typos did you catch?

Answers:

1. ...
2. ...
3. ...
