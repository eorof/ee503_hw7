EE503 Homework Set #7

Dongran Lin

## PART ONE. Pressed Orange Juice

Let *X* be pectin content in parts per million (ppm), and let *Y* be the sweetness index. The sample consists of the 24 production runs in the assignment.

| Sample statistic | Value |
| :--- | ---: |
| X̄, mean pectin content | 256.9583 |
| Ȳ, mean sweetness index | 5.6583 |
| *s*<sub>x</sub>, standard deviation of pectin content | 49.5427 |
| *s*<sub>y</sub>, standard deviation of sweetness index | 0.23941 |
| *s*<sub>x</sub>², variance of pectin content | 2,454.4764 |
| *s*<sub>y</sub>², variance of sweetness index | 0.057319 |
| *s*<sub>xy</sub>, sample covariance | −5.67138 |
| *r*<sub>xy</sub>, Pearson correlation | −0.47815 |
| *r*<sub>xy</sub>², squared correlation | 0.22862 |

**Linear regression.** The least-squares slope is *b*<sub>1</sub> = *s*<sub>xy</sub> / *s*<sub>x</sub>², and the intercept is *b*<sub>0</sub> = Ȳ − *b*<sub>1</sub>X̄. Using the unrounded statistics gives

**Ŷ = 6.25207 − 0.00231063X.**

The fitted sweetness index decreases by about 0.231 points for each 100 ppm increase in pectin. The line explains 22.9% of the sample variation in sweetness. For the slope, *p* = .018 (two-sided).

![SPSS scatter diagram with pectin on the horizontal axis, sweetness on the vertical axis, and a downward fitted line](graphs/orange-juice.png)

*Figure 1. Sweetness index versus pectin content, with the SPSS least-squares line.*

## PART TWO. Regression on Online Datasets

### A. Old Faithful Geyser

The R `faithful` dataset (R Core Team, n.d.) contains 272 pairs from the Old Faithful geyser in Yellowstone National Park. Let *X* be eruption duration and *Y* the wait until the next eruption, both in minutes. The data came from the Rdatasets CSV.

| Sample statistic | Eruption duration (*X*) | Waiting time (*Y*) |
| :--- | ---: | ---: |
| Mean | 3.48778 | 70.89706 |
| Standard deviation | 1.14137 | 13.59497 |
| Variance | 1.30273 | 184.82331 |

Sample covariance *s*<sub>xy</sub> = 13.97781, Pearson correlation *r*<sub>xy</sub> = 0.90081, and *r*<sub>xy</sub>² = 0.81146.

**Pooled regression.** **Ŷ = 33.47440 + 10.72964X.** An eruption lasting one minute longer is associated with an estimated 10.73 additional minutes of waiting. The pooled line explains 81.1% of the variation in waiting time (*p* < .001 for the slope).

#### Regression by Eruption Duration

Figure 2 shows two clusters separated by a gap from 2.900 to 3.067 minutes. Separate fits use 3 minutes as the cutoff.

| Eruption duration | *n* | Fitted waiting time, Ŷ (minutes) | *R*² | Slope *p* |
| :--- | ---: | :--- | ---: | ---: |
| Short, *X* < 3 min | 97 | 41.552 + 6.351*X* | .084 | .004 |
| Long, *X* ≥ 3 min | 175 | 56.649 + 5.439*X* | .139 | < .001 |

Mean waits were 54.49 minutes for short eruptions and 79.99 minutes for long eruptions. Both slopes are positive. Each fit explains less than 14% of the variation within its group, so the separation between the groups accounts for much of the stronger pooled relationship.

![SPSS scatter diagram with separate lines for short and long eruptions and a third line fitted to the pooled sample](graphs/old-faithful-group-fits.png)

*Figure 2. Waiting time versus eruption duration, with SPSS fits for each group and the pooled sample.*

**Data source.** R Core Team. (n.d.). *Old Faithful Geyser Data* (R `datasets` package) [Data set]. <https://search.r-project.org/R/refmans/datasets/html/faithful.html>

### B. Auto MPG

The UCI Auto MPG dataset (Quinlan, 1993) provides 398 pairs of vehicle weight *X* (lb) and city-cycle fuel economy *Y* (MPG). The original fixed-width SPSS import truncated weights such as 3,504 lb to 350. The results below were recalculated independently from the complete weight and MPG fields in the source file.

| Sample statistic | Value |
| :--- | ---: |
| X̄, mean weight | 2,970.4246 |
| Ȳ, mean fuel economy | 23.5146 |
| *s*<sub>x</sub>, standard deviation of weight | 846.8418 |
| *s*<sub>y</sub>, standard deviation of fuel economy | 7.8160 |
| *s*<sub>x</sub>², variance of weight | 717,140.9905 |
| *s*<sub>y</sub>², variance of fuel economy | 61.08961 |
| *s*<sub>xy</sub>, sample covariance | −5,505.2117 |
| *r*<sub>xy</sub>, Pearson correlation | −0.83174 |
| *r*<sub>xy</sub>², squared correlation | 0.69179 |

**Linear regression.** **Ŷ = 46.31736 − 0.00767661X.** The line predicts 7.68 fewer MPG per additional 1,000 lb. In-sample *R*² is .6918 for the linear fit, .7068 for the inverse fit, and .7148 for the quadratic fit.

![Corrected Auto MPG scatter diagram with linear, inverse, and quadratic fits over the observed weight range](graphs/auto-mpg-corrected.png)

*Figure 3. Auto MPG observations and fits recalculated from the source data.*

**Data source.** Quinlan, R. (1993). *Auto MPG* [Data set]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5859H>

## APPENDICES

See <https://github.com/eorof/ee503_hw7> for SPSS printouts.
