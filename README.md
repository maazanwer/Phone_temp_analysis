# Impact of a Modified Phone Case on Charging Temperature

**Independent Experimental Study | Applied Statistics | Hypothesis Testing | Microsoft Excel**

An independent statistical investigation evaluating whether a simple physical modification to a smartphone case can reduce the temperature recorded during charging.

## Project Background

My smartphone was taking approximately 40% longer than expected to charge. After investigating the inconsistent charging current and elevated temperatures, thermal throttling emerged as a potential explanation for the reduced charging performance.

Rather than relying solely on assumptions, I designed an experiment to investigate whether modifying the phone case around its primary heat-generating area could reduce charging temperatures.

This project represents a self-directed application of statistical knowledge to a practical problem, involving primary data collection, experimental design, hypothesis testing, and interpretation.

## Research Question

**Does a perforated smartphone case reduce the mean temperature recorded during charging compared with a standard case?**

## Key Results

| Statistical Measure | Result |
|---|---:|
| Standard Case Mean | 38.18°C |
| Modified Case Mean | 37.68°C |
| Observed Mean Reduction | 0.50°C |
| Sample Size | 8 sessions per condition |
| Welch's t-statistic | 1.5963 |
| One-tailed p-value | 0.0664 |
| Cohen's d | 0.80 |
| 95% Confidence Interval for Reduction | −0.17°C to +1.17°C |
| Significance Level | 0.05 |

The modified case demonstrated lower average charging temperatures and a relatively large standardized effect size. However, the result did not reach the predetermined 5% statistical significance threshold.

## Experimental Design

| Component | Description |
|---|---|
| Device | Redmi 13C |
| Baseline Condition | Standard smartphone case |
| Intervention | Modified case with perforations over the primary heat zone |
| Recording Frequency | Approximately five-minute intervals |
| Target Battery Range | 35%–80% |
| Data Collection | 10 recorded days per condition |
| Primary Analytical Sample | 8 retained days per condition |
| Analytical Unit | Daily mean charging temperature |
| Experimental Design | Sequential, non-randomized, unpaired comparison |

The same smartphone, charger, device placement, and general environment were maintained throughout the experiment.

## Data Collection and Preparation

The temperature and battery data were collected using Android-based monitoring software connected to a laptop.

The analytical workflow involved:

- Collecting primary data across multiple charging sessions.
- Restricting observations to a targeted battery range to improve comparability between charging sessions.
- Applying a minimum daily observation requirement.
- Calculating daily mean temperatures.
- Preparing descriptive statistics for both experimental conditions.
- Comparing temperature distributions before conducting statistical inference.

Daily means were used as the analytical unit to avoid treating repeated temperature readings within the same charging session as independent observations.

## Statistical Methodology

### Hypothesis Testing

An independent two-sample Welch's t-test was selected to compare mean charging temperatures without assuming equal population variances.

The directional hypotheses were:

**H₀:** μ_before = μ_after

**H₁:** μ_after < μ_before

A one-tailed test was used because the experimental objective was specifically to investigate a reduction in charging temperature.

### Effect Size

Cohen's d was calculated to evaluate the magnitude of the observed temperature difference relative to the variability within the two conditions.

This provides additional analytical context beyond the p-value alone.

### Uncertainty and Sensitivity Analysis

The analysis also considers:

- Confidence intervals for the estimated mean difference.
- Distribution of daily mean temperatures.
- Sensitivity of the results to alternative applications of the data inclusion criteria.
- Experimental limitations affecting statistical interpretation.

## Key Findings

### 1. Lower Mean Charging Temperature

The modified case recorded an average temperature of 37.68°C, compared with 38.18°C under the standard case.

This represents an observed mean reduction of approximately 0.50°C.

### 2. Downward Shift in Temperature Distribution

The distribution of daily mean temperatures provides additional evidence beyond the difference between group averages:

- Six of the eight modified-case session means were below the standard-case group mean.
- Two modified-case session means were below every standard-case session mean.
- The modified-case observations were generally concentrated toward the lower end of the temperature distribution.

Although the two distributions overlap, the observed pattern is consistent with a reduction in charging temperature.

### 3. Relatively Large Standardized Effect

Cohen's d of approximately 0.80 indicates a relatively large standardized difference between the two experimental conditions.

This suggests that the observed reduction is noteworthy relative to the variability in the recorded temperatures.

### 4. Statistical Uncertainty

The one-tailed p-value of 0.0664 exceeds the significance threshold of 0.05. Consequently, the null hypothesis cannot be rejected.

However, failure to reject the null hypothesis does not establish that the modification has no effect.

The observed mean reduction, standardized effect size, and distributional shift collectively provide encouraging, though inconclusive, evidence.

## Practical Implications

The findings suggest that the modified phone case may offer a potential thermal benefit during charging.

However, the experiment does not establish whether the observed temperature reduction is sufficient to prevent thermal throttling, increase charging current, shorten charging duration, or improve battery health.

These outcomes would require additional measurements and a more controlled follow-up experiment.

## Limitations

- Small sample size of eight charging sessions per condition.
- Sequential rather than randomized experimental design.
- Potential variation in ambient temperature and device usage.
- Minor differences in charging ranges between individual sessions.
- Results obtained from a single smartphone.
- Charging speed and thermal throttling were not directly evaluated as experimental outcomes.

## Future Improvements

A follow-up experiment could strengthen the evidence by:

- Increasing the number of charging sessions.
- Randomizing or alternating the phone case conditions.
- Recording ambient temperature.
- Monitoring charging current and charging duration alongside temperature.
- Establishing a practically meaningful temperature reduction before testing.
- Applying consistent and predefined data inclusion criteria.

## Tools and Skills Demonstrated

| Area | Techniques |
|---|---|
| Experimental Design | Independent before–after comparison |
| Data Collection | Primary temperature and battery measurements |
| Data Preparation | Filtering, aggregation, and session-level summarization |
| Descriptive Statistics | Mean, variance, standard deviation, and standard error |
| Inferential Statistics | One-tailed Welch's t-test |
| Effect Size | Cohen's d |
| Data Visualisation | Distribution plots and comparative temperature charts |
| Analytical Software | Microsoft Excel |

## Project Materials

The repository includes the supporting materials required to understand and review the experiment:

- **Experiment Report (PDF):** Detailed experimental design, statistical findings, visualisations, interpretation, and limitations.
- **Data.xlsx:** Raw observations, cleaned datasets, descriptive statistics, hypothesis testing calculations, and charts.
- **Supporting Code:** Additional analytical code, where included in the repository.
- **README.md:** Project overview and summary of findings.

## Project Significance

This project demonstrates the application of statistical reasoning beyond textbook exercises and predefined datasets.

Starting with a personal, real-world problem, the investigation progressed through research question formulation, experimental design, primary data collection, statistical analysis, and evidence-based interpretation.

The same analytical principles are applicable to:

- A/B testing.
- Product experimentation.
- Performance evaluation.
- Process improvement.
- Evidence-based decision-making.

The objective was not simply to obtain a statistically significant result, but to investigate a practical problem systematically and determine what the available evidence supports.

## Author

**Muhammad Maaz Anwer**

Independent Project | Applied Statistics & Data Analytics

[Connect on LinkedIn](https://www.linkedin.com/in/maaz-anwer-63105523a/)