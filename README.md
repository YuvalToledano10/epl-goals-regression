# ⚽ Do More Shots Mean More Goals? A Regression Analysis of 9,379 Premier League Matches

A statistical modeling project in **R** that uses multiple linear regression to estimate how shots, corners and red cards relate to the total number of goals scored in English Premier League (EPL) matches.

> Team project for the Statistical Models course, Ben-Gurion University of the Negev.

---

## 🎯 Research Question

What factors are associated with the total number of goals in a Premier League match, and is there a linear relationship between the number of shots and the number of goals?

## 📊 Data

| | |
|---|---|
| **Source** | Public Premier League match dataset from Kaggle (seasons from 2000/01 onward) |
| **Unit of observation** | A single Premier League match |
| **Sample size** | 9,379 matches (no missing or invalid values were found) |
| **Dependent variable (y)** | Total goals per match (home + away) |
| **Main explanatory variable (x)** | Total shots per match (home + away) |
| **Control variables** | Total corners, total red cards |

Control variables were chosen **a priori**, based on football reasoning, before estimating the model — not by searching for significant p-values.

**Descriptive highlights:** an average match has about 2.72 goals (range 0–11), about 24 shots and about 11 corners. Red cards are rare (mean 0.14 per match, max 3).

![Variable distributions](figures/variable_distributions.png)

## 🔬 Model

$$
TotalGoals_i = \beta_0 + \beta_1 TotalShots_i + \beta_2 TotalCorners_i + \beta_3 TotalRedCards_i + u_i
$$

Estimated with OLS in R.

## 📈 Results

| Variable | Coefficient | Std. Error | t | p-value | 95% CI |
|---|---|---|---|---|---|
| Intercept | 1.4879 | 0.0800 | 18.61 | < 0.001 | [1.331, 1.645] |
| **Total Shots** | **0.0716** | 0.0030 | 24.09 | < 0.001 | [0.066, 0.077] |
| Total Corners | −0.0492 | 0.0048 | −10.22 | < 0.001 | [−0.059, −0.040] |
| Total Red Cards | 0.0957 | 0.0421 | 2.27 | 0.023 | [0.013, 0.178] |

**R² = 0.0604 · Adjusted R² = 0.0601**

### Key findings

- **Shots → goals:** holding corners and red cards constant, each additional shot is associated with **+0.072 goals** on average. In football terms, it takes about **14 extra shots** (13–15 by the confidence interval) to produce one additional goal.
- **Corners have a negative effect (−0.049):** likely reflecting closed, defensive matches where defenders clear many balls out for corners instead of conceding.
- **Red cards matter:** each red card is associated with about +0.096 goals (significant at 5%).
- **Omitted variable bias:** the shots coefficient rose from 0.0638 in the simple model (shots only) to 0.0716 in the multiple model. Leaving out corners, which correlate positively with shots but negatively with goals, biased the simple estimate downward.
- **Model fit:** the model explains about 6% of the variance in goals. This is low in absolute terms but typical for football data, which is noisy and shaped by many unobserved factors (tactics, goalkeeper quality, finishing quality).

## 🩺 Diagnostics & Robustness

![Residual diagnostics](figures/residual_diagnostics.png)

- **Linearity:** residuals are centered around zero across fitted values, shots and red cards, with no curved pattern.
- **Heteroskedasticity:** some evidence of non-constant variance, partly due to goals being a bounded, discrete count variable.
- **Robustness check:** re-estimating the model with **log(goals + 1)** as the dependent variable reduced the residual standard error from 1.618 to 0.492. The shots effect stayed positive and highly significant (p < 2e-16): about **+2% goals per additional shot**, with Adjusted R² = 0.051.

## ⚠️ Limitations

- **Endogeneity and reverse causality:** goals also change shooting behavior. A team leading 3–0 may stop attacking, while a team trailing may shoot more out of desperation.
- **Omitted variables:** team quality, chance quality (xG) and conditions such as weather are not in the model.
- Results should therefore be read as a **conditional association**, not a causal effect.

**What better data would add:**
- **Shot quality (xG)** instead of raw shot counts, since a shot from 30 metres is not worth the same as one from the six-yard box.
- **Minute-by-minute data** (e.g. shots until the first goal or red card) to separate cause from effect and address reverse causality.
- **Team-level variables** such as possession, league position and key injuries to reduce noise from quality gaps between clubs.

**Possible next steps:** a Poisson or negative binomial model for count data.

📄 The full report (Hebrew) is available in [`reports/final_report.pdf`](reports/final_report.pdf).

## 📁 Repository Structure

```
├── part_a_simple_regression.R     # Part A: data preparation and simple regression
├── part_b_multiple_regression.R   # Part B: multiple regression, diagnostics, robustness
├── reports/
│   └── final_report.pdf           # Full final project report (Hebrew)
├── figures/
│   ├── variable_distributions.png
│   └── residual_diagnostics.png
└── README.md
```

## ▶️ How to Run

1. Install R (≥ 4.0) and the packages loaded at the top of each script.
2. Download the Premier League match dataset from Kaggle and place it in the project folder.
3. Run `part_a_simple_regression.R`, then `part_b_multiple_regression.R`.

## 🛠 Tools

R · OLS regression · Hypothesis testing · Residual diagnostics · Data visualization

## 👥 Contributors

- **Yuval Toledano** — [GitHub](https://github.com/YuvalToledano10)
- **Yuval Matyovis** — [GitHub](https://github.com/YuvalMatyovis)
- **Arad Neus**
