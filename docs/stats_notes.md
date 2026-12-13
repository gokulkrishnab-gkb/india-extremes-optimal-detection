# Statistics notes: testing for a trend

*Reference notes for the statistical ideas used in this project, written for a collider physicist. The notes follow an 8-step workflow. Under each step: what we do, the formula, the full calculation, and what the result indicates. The short version of the workflow lives in `journal/day_06.md`; the day-by-day record stays in `journal/`.*

> **Honest note on the numbers.** To write the calculation out by hand I read the 20 yearly values off the Day 6 plot, so they are accurate to about 0.01. They reproduce the notebook closely, but the last digit can differ: the notebook (`linregress`) gives slope 0.016, standard error 0.014 and p = 0.264; the hand calculation below gives 0.0165, 0.0142 and 0.259. The method is identical.

---

## The workflow at a glance

| Step | What we do | Result (by hand) |
|---|---|---|
| 1 | Collect the data | 20 yearly values, n = 20 |
| 2 | Formulate the hypotheses | H0: b = 0 (no trend), H1: b is not 0 |
| 3 | Fit a straight line | slope b = 0.01654 per year |
| 4 | Calculate the residuals and the scatter | SSE = 2.4074, s = 0.366 |
| 5 | Calculate the standard error of the slope | SE(b) = 0.01418 |
| 6 | Calculate the t-statistic | t = 1.17, df = 18 |
| 7 | Calculate the p-value | p = 0.259 |
| 8 | Make the decision | p is above 0.05: fail to reject H0 |

How this maps to a collider analysis:

| Collider analysis | This project |
|---|---|
| Event counts in a signal region | Extreme-day counts per season |
| Background-only hypothesis | H0: no trend |
| Statistical uncertainty on a yield | Standard error of the slope |
| Significance in sigma | t-statistic and p-value |
| Toy Monte Carlo under the null | Shuffling the years (Step 7) |
| Look-elsewhere effect | Multiple testing over grid cells (Extra C) |

---

## Step 1: Collect the data

**What we do.** Take the 20 yearly values `y`: the all-India mean number of extreme days per season (Day 4), one per year `x` from 2001 to 2020.

| Year | y | Year | y |
|---|---|---|---|
| 2001 | 2.41 | 2011 | 3.01 |
| 2002 | 2.09 | 2012 | 2.95 |
| 2003 | 2.64 | 2013 | 3.08 |
| 2004 | 2.18 | 2014 | 2.49 |
| 2005 | 3.05 | 2015 | 2.66 |
| 2006 | 3.44 | 2016 | 2.68 |
| 2007 | 3.26 | 2017 | 2.67 |
| 2008 | 2.77 | 2018 | 2.50 |
| 2009 | 2.37 | 2019 | 3.31 |
| 2010 | 2.90 | 2020 | 2.94 |

**Calculation.** The two means needed later:

$$\bar{x} = \frac{2001 + 2020}{2} = 2010.5 \qquad \bar{y} = \frac{\sum y}{n} = \frac{55.40}{20} = 2.770$$

**What it indicates.** The data are one sample of 20 seasons from a noisy process. Replay the monsoons and the numbers would differ. Every conclusion below has to allow for that.

---

## Step 2: Formulate the hypotheses

**What we do.** State what "no trend" and "trend" mean before looking at the result.

- **Null hypothesis H0:** the true slope is zero (b = 0). Any slope in the data is a chance fluctuation.
- **Alternative H1:** the true slope is not zero (b is not 0). It is **two-sided**: an increase or a decrease would both count.
- **Significance level:** alpha = 0.05, chosen in advance. It is the chance of a false alarm that we are willing to accept.

**What it indicates.** The test asks one question: *if H0 were true, how surprising would my data be?* It does not ask how likely H0 is. This is like a background-only hypothesis in a collider search.

---

## Step 3: Fit a straight line

**What we do.** Find the line `y_hat = y_bar + b (x - x_bar)` that minimises the sum of squared distances to the points.

**Formula.**

$$b = \frac{S_{xy}}{S_{xx}}, \qquad S_{xy} = \sum (x - \bar{x})(y - \bar{y}), \qquad S_{xx} = \sum (x - \bar{x})^2$$

**Calculation.** The working table (the third column times the fourth gives the fifth):

| Year x | x - x_bar | y - y_bar | (x - x_bar)(y - y_bar) |
|---|---|---|---|
| 2001 | -9.5 | -0.36 | 3.420 |
| 2002 | -8.5 | -0.68 | 5.780 |
| 2003 | -7.5 | -0.13 | 0.975 |
| 2004 | -6.5 | -0.59 | 3.835 |
| 2005 | -5.5 | 0.28 | -1.540 |
| 2006 | -4.5 | 0.67 | -3.015 |
| 2007 | -3.5 | 0.49 | -1.715 |
| 2008 | -2.5 | 0.00 | 0.000 |
| 2009 | -1.5 | -0.40 | 0.600 |
| 2010 | -0.5 | 0.13 | -0.065 |
| 2011 | 0.5 | 0.24 | 0.120 |
| 2012 | 1.5 | 0.18 | 0.270 |
| 2013 | 2.5 | 0.31 | 0.775 |
| 2014 | 3.5 | -0.28 | -0.980 |
| 2015 | 4.5 | -0.11 | -0.495 |
| 2016 | 5.5 | -0.09 | -0.495 |
| 2017 | 6.5 | -0.10 | -0.650 |
| 2018 | 7.5 | -0.27 | -2.025 |
| 2019 | 8.5 | 0.54 | 4.590 |
| 2020 | 9.5 | 0.17 | 1.615 |
| **Sum** | | | **S_xy = 11.000** |

For 20 consecutive years, S_xx has a closed form:

$$S_{xx} = \frac{n(n^2 - 1)}{12} = \frac{20 \times 399}{12} = 665$$

Slope:

$$b = \frac{11.000}{665} = 0.01654 \text{ extreme days per season, per year}$$

Per decade: 0.01654 x 10 = **0.165 days**. Relative to the mean: 0.165 / 2.77 = **6% per decade**.

Total change of the line over the record (19 years apart): 0.01654 x 19 = **0.314 days**.

**What it indicates.** The line rises slightly. But the slope alone says nothing about whether the rise is real: that needs its uncertainty (Steps 4 to 6).

---

## Step 4: Calculate the residuals and the scatter

**What we do.** Measure how far the points sit from the line.

**Formulas.**

$$\hat{y} = \bar{y} + b\,(x - \bar{x}), \qquad e = y - \hat{y}, \qquad SSE = \sum e^2$$

$$s^2 = \frac{SSE}{n - 2}, \qquad s = \sqrt{s^2}$$

**Calculation.** Fitted values, residuals and squared residuals:

| Year | y | Fitted y_hat | Residual e | e squared |
|---|---|---|---|---|
| 2001 | 2.41 | 2.613 | -0.203 | 0.0412 |
| 2002 | 2.09 | 2.629 | -0.539 | 0.2910 |
| 2003 | 2.64 | 2.646 | -0.006 | 0.0000 |
| 2004 | 2.18 | 2.662 | -0.482 | 0.2328 |
| 2005 | 3.05 | 2.679 | 0.371 | 0.1376 |
| 2006 | 3.44 | 2.696 | 0.744 | 0.5542 |
| 2007 | 3.26 | 2.712 | 0.548 | 0.3002 |
| 2008 | 2.77 | 2.729 | 0.041 | 0.0017 |
| 2009 | 2.37 | 2.745 | -0.375 | 0.1408 |
| 2010 | 2.90 | 2.762 | 0.138 | 0.0191 |
| 2011 | 3.01 | 2.778 | 0.232 | 0.0537 |
| 2012 | 2.95 | 2.795 | 0.155 | 0.0241 |
| 2013 | 3.08 | 2.811 | 0.269 | 0.0722 |
| 2014 | 2.49 | 2.828 | -0.338 | 0.1142 |
| 2015 | 2.66 | 2.844 | -0.184 | 0.0340 |
| 2016 | 2.68 | 2.861 | -0.181 | 0.0328 |
| 2017 | 2.67 | 2.878 | -0.208 | 0.0431 |
| 2018 | 2.50 | 2.894 | -0.394 | 0.1553 |
| 2019 | 3.31 | 2.911 | 0.399 | 0.1595 |
| 2020 | 2.94 | 2.927 | 0.013 | 0.0002 |
| **Sum** | | | | **SSE = 2.4074** |

Example of one fitted value (2001): 2.770 + 0.01654 x (-9.5) = 2.613.

Scatter around the line:

$$s^2 = \frac{2.4074}{18} = 0.1337, \qquad s = \sqrt{0.1337} = 0.366 \text{ days}$$

**Why divide by n - 2 and not n.** Two numbers were estimated from the data (the level and the slope), which uses up 2 of the 20 pieces of information. The **degrees of freedom** are what remains: 20 - 2 = **18**.

**What it indicates.** A typical season sits about **0.37 days** away from the line. Compare that with the total change of the line over the record (0.31 days): the change is smaller than the noise. That already hints at the answer.

---

## Step 5: Calculate the standard error of the slope

**What we do.** Work out how much the slope would change if I had a different set of 20 years.

**Formula.**

$$SE(b) = \frac{s}{\sqrt{S_{xx}}}$$

**Where it comes from.** The slope is a weighted sum of the yearly values:

$$b = \sum w_i\, y_i, \qquad w_i = \frac{x_i - \bar{x}}{S_{xx}}$$

Each yearly value carries independent noise of size about s, so the noise on the slope adds up as

$$\mathrm{Var}(b) = s^2 \sum w_i^2 = s^2\,\frac{S_{xx}}{S_{xx}^2} = \frac{s^2}{S_{xx}}$$

and taking the square root gives the formula above.

**Calculation.**

$$\sqrt{665} = 25.79, \qquad SE(b) = \frac{0.366}{25.79} = 0.01418 \text{ per year}$$

**What it indicates.** The standard error is the **precision of the slope**: the typical amount it would move between repeats of the 20 years. It gets:
- **bigger** when the scatter s is bigger (noisier data)
- **smaller** when there are more years, or when the years are more spread out (S_xx larger)

Compare with the slope itself: 0.01654 versus 0.01418. The slope is about the same size as its own uncertainty.

---

## Step 6: Calculate the t-statistic

**What we do.** Express the slope in units of its own uncertainty.

**Formula and calculation.**

$$t = \frac{b}{SE(b)} = \frac{0.01654}{0.01418} = 1.17, \qquad df = n - 2 = 18$$

**What it indicates.** The slope is only **1.17 standard errors from zero**. This is the same idea as "significance in sigma" in a collider analysis.

| Absolute t | Reading |
|---|---|
| below 1 | indistinguishable from no trend |
| about 1 to 2 | weak hint, not convincing |
| about 2 to 3 | borderline |
| above 3 | fairly strong, if the assumptions hold |

Our t is in the weak-hint range, close to the bottom.

---

## Step 7: Calculate the p-value

**What we do.** Convert t into a probability under H0.

**Definition.** The **p-value** is the probability, *if H0 were true*, of getting a result at least as extreme as the one observed. For our two-sided test:

$$p = 2 \times P(T_{18} > 1.17)$$

where `T_18` is a random variable following the t distribution with 18 degrees of freedom. This distribution looks like a Gaussian but with heavier tails, because s was itself estimated from only 20 points.

**Calculation.** The area under the tail is evaluated by software:

$$p = 0.259$$

It can be bracketed from a table of two-sided critical values for 18 degrees of freedom:

| Two-sided p | Critical absolute t |
|---|---|
| 0.30 | 1.067 |
| 0.20 | 1.330 |
| 0.10 | 1.734 |
| 0.05 | 2.101 |
| 0.01 | 2.878 |
| 0.001 | 3.922 |

Our t = 1.17 lies between 1.067 (p = 0.30) and 1.330 (p = 0.20), so **p is between 0.2 and 0.3**, consistent with 0.259. To reach p = 0.05 we would need an absolute t of at least 2.10.

**A physicist's check: a toy Monte Carlo.** Shuffle the 20 yearly values randomly among the 20 years, which destroys any real trend, and compute the slope each time. Repeat 200,000 times. The fraction of shuffles whose slope is at least as large as the observed one, in either direction, is the p-value. With the values above this gives **0.258**, essentially the same as 0.259.

**What it indicates.** If there were truly no trend, a slope this large would arise by chance about **26% of the time**. That is not surprising at all.

| p-value | Reading |
|---|---|
| above 0.1 | consistent with chance |
| 0.05 to 0.1 | weak hint |
| below 0.05 | chance is unlikely (a convention, not a law) |
| below 0.003 | strong |

Link to sigma (two-sided Gaussian):

| Sigma | p-value |
|---|---|
| 1 | 0.32 |
| 2 | 0.046 |
| 3 | 0.0027 |
| 5 | 5.7e-7 |

**What the p-value is NOT.**
- It is **not** the probability that there is no trend.
- A **large p-value does not prove there is no trend.** It says the data cannot tell.
- A **small p-value does not mean the effect is large.** Always report the effect size too.

---

## Step 8: Make the decision

**What we do.** Compare the p-value with the significance level chosen in Step 2.

**Decision rule.**
- If p is below alpha = 0.05, reject H0.
- Otherwise, **fail to reject H0**.

Equivalent form: reject H0 if the absolute t exceeds the critical value 2.101.

**Calculation.** p = 0.259 is above 0.05. Equivalently, 1.17 is below 2.101.

**Decision: fail to reject H0.**

**What it indicates.** The data show no detectable trend. "Fail to reject" is **not the same as "H0 is true"**. It means the evidence was too weak to rule out no trend. The confidence interval shows how much was left open.

**The conclusion in words.**

> No detectable trend in 20 seasons. The data are compatible with anything from a slight decrease to a moderate increase.

---

## Extra A: Confidence interval

**Formula.**

$$b \pm t_{crit} \times SE(b), \qquad t_{crit} = 2.101 \ (95\%,\ df = 18)$$

**Calculation.**

$$0.01654 \pm 2.101 \times 0.01418 = 0.01654 \pm 0.02980 = -0.0133 \text{ to } +0.0463 \text{ per year}$$

Per decade: **about -0.13 to +0.46 days**.

**What it indicates.** The range of slopes that are compatible with the data. Zero is inside it, matching the decision in Step 8. It also shows how large a trend could have been missed: up to about +0.46 days per decade, which is about 17% of the mean per decade.

## Extra B: How much of the variation the line explains (r squared)

**Formula and calculation.**

$$r^2 = 1 - \frac{SSE}{SST}, \qquad SST = \sum (y - \bar{y})^2 = 2.5894$$

$$r^2 = 1 - \frac{2.4074}{2.5894} = 0.070$$

**What it indicates.** The line explains about **7%** of the year-to-year variation. The other 93% is the zigzag of individual monsoons.

## Extra C: Multiple testing (the look-elsewhere effect)

Everything above tests **one** trend, the all-India mean. If I test every one of the **4,964 grid cells** at the 5% level, then even if nothing is going on, about 5% of them, around **250 cells**, will look "significant". This is the look-elsewhere effect.

Standard remedies:
- a stricter threshold (Bonferroni: divide 0.05 by the number of tests)
- controlling the **false discovery rate** (the expected share of false positives among the declared discoveries)
- looking at the *pattern* over many cells, not at individual cells

Neighbouring cells are correlated, so the effective number of independent tests is smaller than 4,964, but still large. This matters on Day 7, when the trend is computed for every cell.

## Extra D: Assumptions behind the numbers (why caution)

| Assumption | Problem here |
|---|---|
| Points are independent | Monsoon seasons are linked through climate cycles (for example El Nino and La Nina), so neighbouring years can resemble each other. This makes the p-value look better than it should. |
| A straight line is the right shape | Real changes may be steps, cycles or nonlinear. |
| Constant scatter around the line | Not checked. |
| Residuals roughly Gaussian | Hard to judge with 20 points. |
| Enough data | 20 points is a short record. |

So any p-value from 20 seasons is approximate and should be called **exploratory**.

---

## Comparison with the notebook

| Quantity | By hand (values read off the plot) | Notebook (`linregress`) |
|---|---|---|
| slope per year | 0.0165 | 0.016 |
| standard error | 0.0142 | 0.014 |
| t-statistic | 1.17 | about 1.1 |
| p-value | 0.259 | 0.264 |

## Optional: check it in the notebook

```python
x = years - years.mean()                      # years from the Day 6 cell
y = yearly.values
b = (x * (y - y.mean())).sum() / (x**2).sum()           # slope
resid = y - (y.mean() + b * x)                          # residuals
s = np.sqrt((resid**2).sum() / (len(y) - 2))            # scatter around the line
se = s / np.sqrt((x**2).sum())                          # standard error of the slope
t = b / se
p = 2 * stats.t.sf(abs(t), len(y) - 2)                  # two-sided p-value
print(b, se, t, p)                                      # should match linregress
```

## Glossary

| Term | Meaning |
|---|---|
| Null hypothesis (H0) | The "nothing is going on" assumption that the p-value is computed under |
| Alternative (H1) | What I conclude if H0 is rejected |
| Significance level (alpha) | The false-alarm probability I accept, set in advance (0.05) |
| Residual | A data point minus the fitted line |
| SSE, SST | Sum of squared residuals; total sum of squares around the mean |
| Degrees of freedom | Points minus fitted parameters: 20 - 2 = 18 |
| t distribution | Like a Gaussian with heavier tails, used when the scatter is estimated from few points |
| Standard error | The standard deviation of an estimate over hypothetical repeats of the data |
| Confidence interval | A range of values compatible with the data |
| Effect size | How large the effect is, in its own units |
| False discovery rate | Expected share of false positives among the results declared significant |
| Exploratory | A first look that does not establish a result |

## Template for stating a result

> The [quantity] changed by [slope] [units] per decade (standard error [x], p = [p], 95% interval [a, b]); this is [consistent with / evidence against] no change. The analysis is exploratory ([n] points, [main caveat]).