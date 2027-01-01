# Battery state of health on cells the model has never seen

Can a model estimate a battery's state of health (SOH) from its charging data, for a cell that was not in the training set? And how far can the estimate be trusted?

This is a small study on four lithium-ion cells (B0005, B0006, B0007, B0018) from the NASA Ames battery ageing data.

## Main findings

1. **Random splits are misleading.** A Random Forest has an error of 0.87 SOH points when cycles are split at random, but 2.64 points on an unseen cell.
2. **A simple law helps a little.** Adding a linear charge law before the forest lowers the average error to 2.46 points. It improves three cells and makes B0006 worse.
3. **Uncertainty fails when a cell ages differently.** A 90% prediction interval covered only 53% of the measurements for B0006, the fastest-ageing cell. Across all four cells it covered 88%, so the average hides the problem.
4. **An alarm can help, but only partly.** An alarm based on charging time caught all 13 cases where the model overestimated the health of B0006, starting 46 cycles before the first one. It missed most cases where the model was too pessimistic.

## Results

Mean absolute error in SOH percentage points. Each column is a cell left out of training.

| Model | B0005 | B0006 | B0007 | B0018 | Average |
|---|---|---|---|---|---|
| Cycle count (baseline) | 1.23 | 4.49 | 5.40 | 5.20 | 4.08 |
| Ridge | 2.49 | 7.61 | 3.80 | 14.18 | 7.02 |
| Gradient Boosting | 1.91 | 4.39 | 1.95 | 2.27 | 2.63 |
| Random Forest | 2.14 | **4.05** | 2.42 | 1.95 | 2.64 |
| Charge law only | 2.25 | 5.73 | 3.13 | 1.83 | 3.23 |
| **Charge law + forest** | **1.46** | 4.94 | **1.76** | **1.68** | **2.46** |

Bold marks the best charging-data model in each column. The cycle-count baseline is better still on B0005. An ageing curve in √cycle combined with the forest reached 2.51 on B0006, but was worse on average (3.36).

### Alarms on B0006

| Alarm | When it is known | Misses caught | On while the estimate was fine |
|---|---|---|---|
| **Early:** charging time outside the training range | before the capacity is measured | 23 of 77 (13 of 13 too high, 10 of 64 too low) | 47 of 88 |
| **Late:** the last measurement was outside its interval | after the capacity is measured | 67 of 77 | 9 of 88 |

Neither alarm switched on for the other three cells, where the interval never failed.

## Method

- **SOH** is measured discharge capacity divided by the rated 2.0 Ah.
- **Features** come only from the charge before each discharge: time from 3.9 V to 4.1 V, time for the current to fall from 1.2 A to 0.3 A, and mean and maximum temperature. Discharge duration is not used, because at constant current it almost equals the capacity.
- **Test:** train on three cells, test on the fourth, and repeat for each cell.
- **Hybrid model:** at constant current, stored charge is proportional to time, so a straight line maps the 3.9–4.1 V time to SOH. A Random Forest then learns the remaining error.
- **Intervals:** split conformal prediction, calibrated on held-out training cells.
- **Early alarm threshold:** the 95% quantile of the same signal on held-out training cells.

## Limitations

- Only four cells, one data source, room temperature and no fast charging. The gain from the hybrid (0.18 points) is too small to generalise from four cells.
- Models were compared on the same four cells used to report results, so the best score is slightly optimistic.
- The cells were discharged to different cut-off voltages.
- Only one cell failed, and the alarm signal was chosen after comparing several signals on the same cells. It needs a test on new cells.
- The features need a full constant-current, constant-voltage charge.
- The replacement-cost example in the notebook uses invented costs, for illustration only.

## Run it

Open `battery-soh.ipynb` in Kaggle with Internet switched on and choose **Run All**. The data are downloaded automatically from a public Kaggle copy (`utsavk02/battery-data-set`).

## Data

B. Saha and K. Goebel (2007). *Battery Data Set*, NASA Prognostics Data Repository, NASA Ames Research Center, Moffett Field, CA.

## Author

Sahar Mirzabaki · [LinkedIn](https://www.linkedin.com/in/sahar-mirzabaki)
