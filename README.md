# Impact of a Modified Phone Case on Charging Temperature

A small experimental project evaluating whether a simple DIY modification to a smartphone case can improve thermal performance during charging.

---

##  Problem

My phone was taking significantly longer than expected to charge. Despite hardware specifications suggesting faster charging, I observed inconsistent current flow and increased charging time.

After investigating, the issue pointed toward **thermal throttling** — where increased temperature reduces charging efficiency.

---

##  Experiment

Instead of treating it as an assumption, I approached it as a data problem.

### Setup:
- Device: Redmi 13C
- Conditions:
  - **Before:** Standard phone case
  - **After:** Modified case (perforated over heat zone)
- Data collected at ~5-minute intervals during charging
- Battery range controlled to **35%–80%** (stable charging zone)
- Multiple days recorded for each condition

---

## Methodology

- Daily mean temperatures computed for each condition
- Independent two-sample **Welch t-test** applied
- One-tailed hypothesis:
  
  **H₀:** μ_before = μ_after  
  **H₁:** μ_after < μ_before  

- Effect size measured using **Cohen’s d**

---

##  Results

- Mean Temperature (Before): **38.18°C**
- Mean Temperature (After): **37.68°C**
- Reduction: **~0.5°C**

- p-value (one-tailed): **0.066**  
- Effect Size (Cohen’s d): **0.79 (large)**

---

##  Interpretation

While the result was not statistically significant at the 5% level, the **large effect size indicates a meaningful practical improvement**.

This suggests the modification likely improves heat dissipation, but a larger sample size is needed for stronger statistical confirmation.

---

## ⚠️ Limitations

- Sequential (non-paired) design  
- Small sample size (n = 8 per group)  
- Minor variation in charging conditions  

---

## Key Takeaway

This project demonstrates how basic statistical concepts can be applied to real-world problems:

- Define a change  
- Collect data  
- Test whether it matters  

This is the same thinking used in:
- A/B testing  
- product experimentation  
- data-driven decision making  

