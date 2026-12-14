# Evaluating Sustained Quarterback Performance in the NFL (2016–2025)

**Tanner Smits | SEIS 631 — Data Preparation & Analysis | Choose Your Own Hypothesis Project**

## Project Overview

This project examines whether passing EPA (Expected Points Added) per attempt is useful not only for evaluating current NFL quarterback performance, but also for identifying quarterbacks who sustain high-level performance in the following season. EPA measures the change in a team's expected points associated with a play.

**Key finding:** Higher baseline EPA was associated with better next-season passer ratings, but both groups experienced similar average declines. The permutation test (p = 0.0681) and bootstrap confidence intervals do not provide sufficient evidence to establish EPA as a reliable standalone indicator of sustained performance.

### Project Files

- [NFL_QB_Final_Analysis.ipynb](NFL_QB_Final_Analysis.ipynb) — final analysis, including data preparation, visualizations, statistical testing, robustness checks and the BS-Audit.
- [NFL_QB_EDA.ipynb](NFL_QB_EDA.ipynb) — original exploratory analysis used to develop the research question.
- `stats_player_reg_2016_2025.csv` — regular-season player statistics used in the analysis (the notebook also accepts `stats_player_reg_2016_2025(1).csv`).
- `requirements.txt` — Python dependencies for reproducing the analysis.

## 1. Research Question

Among high-performing NFL quarterbacks, how does passing EPA per attempt relate to passer rating within a season, and is it an indicator of sustained high-level performance in subsequent seasons?

My initial exploratory analysis identified a strong relationship between passing EPA and passer rating. I wanted to see whether that relationship carried over into the following season. From a football perspective, there is a difference between evaluating how well a quarterback has performed and determining whether that performance is likely to continue.

## 2. Hypothesis

The same-season relationship is explored descriptively. The formal hypothesis test focuses on future performance among quarterbacks who were high-performing in their baseline season and recorded at least 300 passing attempts in the following season.

- **Null hypothesis (H₀):** Baseline EPA group is not associated with next-season passer rating in this population.
- **Alternative hypothesis (H₁):** Baseline EPA group is associated with next-season passer rating in this population.

I use a two-sided permutation test with a significance level of 0.05.

## 3. Data Description

The data comes from [NFLverse](https://github.com/nflverse) and contains regular-season player statistics from 2016 through 2025. The analysis uses the CSV snapshot included in this repository. Each row represents one player's combined statistics for an NFL regular season. The exact original download URL and acquisition date were not recorded in the available project materials.

| Data preparation step | Observations |
|---|---:|
| Original dataset (148 columns) | 19,531 player-seasons |
| Quarterback seasons before attempt filtering | 773 |
| Quarterback seasons with 300 or more attempts | 289 (82 unique QBs) |
| High-performing or elite seasons (2016–2025) | 77 |
| First observed high-performing season per QB (2016–2024) | 31 unique QBs |
| Qualified in immediately following season | 28 unique QBs |

I filtered the dataset to quarterbacks with at least 300 passing attempts. I calculated NFL passer rating from completions, attempts, passing yards, touchdowns and interceptions, clipping each of the four formula components to the required range of 0–2.375. I calculated passing EPA per attempt by dividing season-total `passing_epa` by official passing attempts. Because the EPA total includes sacks but official attempts exclude them, this is a project-specific normalized measure rather than EPA per dropback.

Performance groups are defined relative to qualifying quarterbacks within each season:

| Classification | Passer rating percentile threshold |
|---|---|
| Lower-performing | Below 25th |
| Middle-performing | 25th to below 50th |
| Good | 50th to below 75th |
| High-performing | 75th to below 90th |
| Elite | 90th and above |

For the future-performance analysis, I selected the first observed season at or above the 75th percentile for each quarterback from 2016 through 2024, then matched each player by ID to the immediately following season. I assigned baseline EPA groups using the median EPA per attempt across all 31 baseline quarterbacks (approximately 0.187). Quarterbacks at or above the median were assigned to the Higher EPA group (16), and those below the median were assigned to the Lower EPA group (15), before excluding players who did not qualify again. The final analysis has 15 Higher EPA and 13 Lower EPA quarterbacks. Three players did not reach 300 follow-up attempts: Aaron Rodgers, Sam Bradford and Jimmy Garoppolo. The primary analysis uses one record per quarterback to avoid counting multiple seasons from the same player as independent observations.

## 4. Methods

I first examined Pearson correlations and scatterplots for the same-season relationship between EPA and passer rating, then compared baseline EPA with follow-up passer rating. I also examined changes in passer rating and the proportion of quarterbacks maintaining high-performing or elite status.

### Only One Test framework

| Element | Application |
|---|---|
| Data | 28 unique quarterbacks: 15 Higher EPA and 13 Lower EPA |
| Test statistic | Mean next-season passer rating in Higher EPA minus Lower EPA |
| Observed value | +4.910 passer rating points |
| Null hypothesis | No association between EPA group and next-season passer rating |
| Simulated data | Shuffle EPA group labels, keeping follow-up ratings fixed and preserving group sizes |
| Reference distribution | 10,000 shuffled differences in means; random seed 631 |
| P-value | Proportion of absolute simulated differences at least as large as the observed absolute difference, with a +1 adjustment |

The permutation test assumes that group labels are exchangeable under the null. Because this is observational data and the groups differ in baseline performance and year, this is a simplified null model, not a randomized experiment.

### Bootstrap uncertainty

I resampled quarterbacks with replacement within their original EPA groups 10,000 times (random seed 632), keeping the original group sizes fixed. For each resample I calculated the difference in mean and median next-season passer rating. I used the 2.5th and 97.5th percentiles of each distribution for the 95% confidence interval. The median difference satisfies the course's non-CLT requirement because the standard sample-mean CLT does not directly give its sampling distribution.

## 5. Results

### Same-season vs. next-season performance

| Comparison | Pearson correlation |
|---|---:|
| EPA and passer rating, all 289 qualifying seasons | 0.884 |
| EPA and passer rating, 77 high-performing or elite seasons | 0.704 |
| Baseline EPA and baseline passer rating, final 28 QBs | 0.752 |
| Baseline EPA and next-season passer rating, final 28 QBs | 0.312 |
| Baseline passer rating and next-season passer rating, final 28 QBs | 0.302 |

The relationship was strong within the same season, but considerably weaker when comparing the same 28 quarterbacks' baseline EPA with their next-season ratings. The two metrics reward many of the same successful passing outcomes, so a strong same-season correlation is not necessarily evidence of future predictive value.

### Performance by EPA group

| Metric | Higher EPA | Lower EPA |
|---|---:|---:|
| Quarterbacks | 15 | 13 |
| Mean baseline passer rating | 106.94 | 101.75 |
| Mean follow-up passer rating | 97.22 | 92.31 |
| Median follow-up passer rating | 99.35 | 89.90 |
| Mean change in passer rating | −9.72 | −9.44 |
| Maintained high-performing or elite status | 7/15 (46.7%) | 2/13 (15.4%) |

The Higher EPA group averaged 4.91 more passer rating points in the following season, but its baseline advantage was already 5.19 points. Both groups experienced similar average declines. The retention comparison is descriptive, not a separate hypothesis test.

### Permutation test

- Observed difference: **+4.910 points**
- Extreme permutations: **680 out of 10,000**
- Two-sided p-value: **0.0681**
- Decision: **Fail to reject the null hypothesis** at α = 0.05.

The observed difference favors the Higher EPA group, but there is insufficient evidence to reject the null under our permutation model. This does not establish that no association exists.

### Robustness checks

Removing one quarterback at a time produced mean differences ranging from +3.99 to +6.08 points. The observed advantage was not driven entirely by one player. When all 31 baseline quarterbacks are included in the denominator, 7/16 (43.8%) of Higher EPA and 2/15 (13.3%) of Lower EPA quarterbacks both qualified and maintained high-level performance. This alternative definition includes availability as well as performance.

### Visualizations

The [final analysis notebook](NFL_QB_Final_Analysis.ipynb) includes visualizations throughout the research process, with brief explanations of what each figure shows and why it matters.

| Analysis stage | Visualizations |
|---|---|
| Data preparation | Dataset filtering diagram, qualifying QB seasons by year and performance classifications |
| Sample selection | Baseline seasons, median EPA split, final sample selection diagram and EPA group representation by year |
| Exploratory analysis | Same-season and next-season scatterplots, passer rating and rating change boxplots, and performance retention |
| Statistical inference | Permutation null distribution, bootstrap distributions and confidence interval comparisons |
| Results and robustness | Baseline-to-follow-up passer rating, comparison of baseline metrics, leave-one-out sensitivity and performance retention under two eligibility definitions |

Blue represents the Higher EPA group, orange represents the Lower EPA group, and gray is used for neutral comparisons. This consistent styling helps connect the figures across the notebook.

## 6. Uncertainty Estimation

| Bootstrap metric (Higher minus Lower EPA) | Observed difference | 95% percentile CI |
|---|---:|---:|
| Difference in mean follow-up passer rating | +4.910 | −0.113 to 9.692 |
| Difference in median follow-up passer rating | +9.448 | −1.930 to 13.862 |

The permutation reference distribution was centered close to zero (mean 0.021; standard deviation 2.691). The bootstrap mean differences were centered near the observed difference, while the median estimates were more variable and less smooth because of the small sample and repeated resampling of middle-ranked values.

Both 95% intervals include zero. The median interval is wider than the mean interval, suggesting less precision for that estimate. These intervals reflect resampling uncertainty conditional on the selected sample and fixed EPA groups; they do not account for uncertainty in the selection criteria or remove confounding or other biases.

## 7. Limitations and Conclusion

The final sample contains only 28 quarterbacks, limiting precision and statistical power. The groups already differed in baseline passer rating and were not evenly distributed across baseline seasons. Team quality, coaching, injuries and opposition may also affect performance. The observed declines could partly reflect regression to the mean because players were selected after strong seasons. Requiring 300 follow-up attempts may introduce survivorship bias, and the first observed high-performing season is not necessarily a player's first career high-performing season.

Overall, passing EPA per attempt had a strong positive same-season relationship with passer rating. Its association with future performance was weaker. Although the Higher EPA group maintained higher passer ratings and more often remained among the highest-performing quarterbacks, the permutation test and confidence intervals did not establish a statistically significant mean difference or a reliable standalone indicator of sustained success. The analysis does not establish causation, predictive accuracy on new data, or whether EPA adds predictive value beyond baseline passer rating. The scope is historical regular-season performance among qualifying quarterbacks over a one-season follow-up period.

### BS-Audit

**1. Question your source.** NFLverse makes historical football data available for statistical analysis, drawing on underlying game and play-by-play records. Passer rating is derived from recorded passing statistics, while EPA comes from an expected-points model. The statistics do not fully separate a quarterback's contributions from his supporting cast, coaching or opponents. Passing EPA includes sacks while the official attempt denominator excludes them, so the normalization also has a limitation.

**2. Check your comparisons.** I used the same attempt requirement, season-specific passer rating thresholds and one-season follow-up for each quarterback. One unfair comparison is that the Higher EPA group began with passer ratings 5.19 points higher on average. To guard against overstating the future advantage, I compared baseline and follow-up gaps and individual rating changes. Both groups declined by similar amounts. These checks help contextualize the difference but do not remove confounding.

**3. Interrogate a too-good or too-bad result.** The same-season correlation of 0.884 initially stood out. EPA and passer rating reward many of the same passing outcomes, so the strong association may partly reflect shared inputs rather than new predictive information. On the same final sample, the correlation decreased from 0.752 in the baseline season to 0.312 in the following season. The leave-one-out checks show the positive group difference is not entirely dependent on a single quarterback, but the permutation test and bootstrap intervals still show considerable uncertainty.

**4. Sanity-check the magnitude.** The observed difference of 4.91 passer rating points is comparable to seven extra touchdown passes over 500 attempts. Holding all other passing statistics constant and assuming the touchdown component is not capped, the rating change is (7 / 500 × 20 / 6) × 100 ≈ 4.67 points. That puts the observed difference in a reasonable football context without claiming touchdowns caused the difference.

**5. Name your confirmation bias.** I expected EPA to be a useful indicator of future performance because of the strong same-season relationship I observed during EDA. This expectation may have influenced my decision to focus on EPA. I established my research criteria before formal testing and used a two-sided test. A much weaker next-season relationship, similar declines across groups, a non-significant permutation result and intervals including zero are all evidence that would challenge my expectation. Those are the results I found, so I cannot confidently conclude that EPA is a reliable standalone indicator of sustained success.

## 8. References

- [NFLverse](https://github.com/nflverse) — player statistics data source.
- [NFLverse player statistics documentation](https://nflreadr.nflverse.com/reference/load_player_stats.html) and [data dictionary](https://nflreadr.nflverse.com/articles/dictionary_player_stats.html).
- [nflfastR](https://github.com/nflverse/nflfastR) — play-by-play and expected-points methodology.
- Bergstrom, C. T., & West, J. D. (2020). *Calling Bullshit: The Art of Skepticism in a Data-Driven World*, Chapter 10.
- SEIS 631 course materials — Only One Test, permutation testing and bootstrapping.
- Python, [pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/), [Matplotlib](https://matplotlib.org/), [seaborn](https://seaborn.pydata.org/) and [Jupyter](https://jupyter.org/).

## Reproducing the analysis

1. Clone or download this repository.
2. From its root folder, install the Python dependencies: `python -m pip install -r requirements.txt`.
3. Open `NFL_QB_Final_Analysis.ipynb` in Jupyter or VS Code with a Python kernel that has those dependencies installed. Keep `stats_player_reg_2016_2025.csv` (or `stats_player_reg_2016_2025(1).csv`) in the same folder as the notebook.
4. Restart the kernel, clear existing outputs, then run all cells from top to bottom. The fixed random seeds make the resampling reproducible for the same data and software versions.

The final notebook contains the complete analysis, with markdown explanations and interpretations accompanying the calculations and visualizations. The original exploration is preserved separately.
