# Hotel Booking Cancellation Prediction (SAS Enterprise Miner)

Predicting which hotel bookings will be cancelled, so a hotel can act early with confirmation calls, deposit checks and better capacity planning.

**MSc Data Analytics, De Montfort University (2026) · Data Mining module · Individual project**
**Tool:** SAS Enterprise Miner · **Method:** SEMMA (Sample, Explore, Modify, Model, Assess)

![SAS Enterprise Miner workflow](sas_workflow.png)

## Business problem

Late cancellations leave rooms empty, lower occupancy and make staffing and pricing decisions less reliable. The goal was to predict the binary target `IsCanceled` and find the booking features linked to higher cancellation risk.

## Data

- 9,875 bookings, 26 variables (provided for the module)
- Timing and price: `LeadTime`, `ADR` (average daily rate), arrival month, week and day
- Guest and reservation: adults, children, meal plan, customer type, market segment, distribution channel, deposit type, room types
- Behaviour: booking changes, days on waiting list, repeat guest, previous cancellations, parking spaces, special requests
- Target split: 28.2% cancelled, 71.8% not cancelled, so models were judged on ROC, lift and misclassification rather than accuracy alone

## Approach

**Sample:** 60% training, 30% validation, 10% test.

**Explore:** checked class balance, missing values (only `LeadTime`, `ADR` and `Adults`), skewness, outliers (lead times up to 471 days, ADR up to 426) and multicollinearity using a scatter plot matrix. `ArrivalDateYear` was rejected as it added little value.

**Modify:**
- Imputed missing values (mean for `LeadTime` and `ADR`, count for `Adults`)
- Standardised interval variables and transformed skewed ones (`LeadTime`, `ADR`, waiting list, previous bookings and cancellations)
- Kept outliers and handled them through transformation instead of removing rows

**Model:** two model families, four variations each.

| Logistic regression | Decision tree |
|---|---|
| Full (all predictors, baseline) | Default binary splits |
| Impute + transform, full | 3-way splits |
| Backward selection | Maximum depth 4 |
| Forward selection | Minimum leaf size 25 |

**Assess:** compared on validation ROC index, cumulative lift and misclassification rate, then checked on the test set.

## Results

### Regression models (validation)

| Model | ROC index | Cumulative lift | True negative % | True positive % |
|---|---|---|---|---|
| Full | 0.845 | 2.46 | 89.66 | 52.99 |
| Impute + transform | 0.862 | 2.51 | 88.99 | 57.42 |
| Backward | 0.815 | 2.42 | 89.98 | 46.77 |
| **Forward** | **0.864** | **2.54** | 89.04 | **58.61** |

![ROC curves for the four regression models](roc_regression_models.png)

### Decision tree models (validation)

| Model | ROC index | Cumulative lift | True negative % | True positive % |
|---|---|---|---|---|
| Default | 0.826 | 2.82 | 95.95 | 33.73 |
| **3-way** | **0.845** | 2.52 | 92.76 | **48.92** |
| Depth 4 | 0.785 | 2.19 | 94.97 | 32.30 |
| Leaf 25 | 0.798 | 2.22 | 95.77 | 32.06 |

### Final comparison

**Forward-selection logistic regression was chosen as the final model.** It had the highest ROC index (0.864 vs 0.845) and the lowest validation misclassification rate (0.195) among the regression models, and it caught more cancellations (higher true positive rate, fewer false negatives) than the best tree. The 3-way tree had slightly higher lift in the top 5% of bookings.

![Final ROC comparison: forward regression vs 3-way tree](roc_final_comparison.png)

![Cumulative % response](cumulative_response.png)

**Overfitting check:** the 3-way tree's misclassification was 0.193 (train), 0.196 (validation) and 0.185 (test), so it was not overfitted.

## What the tree found

![3-way decision tree](decision_tree_3way.png)

- **Lowest-risk path:** lead time under about 15 days, no deposit, and one parking space requested. All 183 validation bookings on this path were kept.
- **Highest-risk path:** group bookings made more than about 15 days ahead with a non-refundable deposit. All 30 validation bookings on this path were cancelled.

## Recommendations

- Score new bookings and flag high-risk ones for a **confirmation call** before arrival
- Review **deposit and group-booking policy**, as those combinations carried the highest risk
- Use predicted cancellations in **capacity planning and overbooking limits** to protect occupancy and revenue

## What I learned

Model performance depended as much on data preparation (handling missing values, transforming skewed variables and using a proper validation split) as on the algorithm. It also showed the trade-off between a more accurate model (regression) and a more explainable one (decision tree).

## Files

| File | Description |
|---|---|
| `sas_workflow.png` | SAS Enterprise Miner process flow |
| `roc_regression_models.png` | ROC curves for the four regression models |
| `roc_final_comparison.png` | ROC: forward regression vs 3-way tree |
| `cumulative_response.png` | Cumulative % response for the two best models |
| `decision_tree_3way.png` | The 3-way decision tree |

## Author

**Affan Ahmad Khan** · [LinkedIn](https://www.linkedin.com/in/affanahmad66/) · [Other projects](https://github.com/affanahmad66)
