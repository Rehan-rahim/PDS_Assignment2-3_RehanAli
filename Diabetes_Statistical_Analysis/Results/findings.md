
# Bootstrap Analysis – Blood Pressure Findings

## Objective
In this part of the analysis, bootstrap sampling was used to better understand the behavior of the BloodPressure variable. A total of 500 samples (each containing 150 observations) were generated with replacement, and the results were compared with the original population statistics.

---

## Comparison of Results

| Statistic | Population Value | Bootstrap Average |
|----------|-----------------|------------------|
| Mean | 69.11 | 69.18 |
| Standard Deviation | 19.36 | 19.08 |
| 98th Percentile | 99.32 | 97.92 |

---

## Key Findings

- The bootstrap mean is very close to the actual population mean, showing that the sample is a good representation of the population.
- The standard deviation values are also quite similar, which indicates that the spread of data is being captured well through bootstrap sampling.
- The 98th percentile values are slightly different but still follow the same pattern as the population.
- Small differences are expected because each bootstrap sample is randomly selected with replacement.

---

## Final Conclusion

Overall, bootstrap sampling proved to be a useful technique for estimating population statistics. Even without using the full dataset, it was possible to get reliable and stable estimates for mean, standard deviation, and percentile values of BloodPressure.
