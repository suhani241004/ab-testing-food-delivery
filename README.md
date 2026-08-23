A/B Testing: Free Delivery Banner Impact on Checkout Conversion

A simulated A/B testing project analyzing whether a "Free Delivery Above ₹149" banner on a food-delivery checkout page increases the conversion rate, using a two-proportion Z-test and a statistical power analysis to validate the result.

Business Question

Does showing a "Free Delivery Above ₹149" banner on the checkout page increase the checkout conversion rate?

Metric: Conversion Rate = Completed Orders / Users who reached checkout

Hypotheses
H₀ (Null): The banner has no effect on conversion rate.
H₁ (Alternative): The banner increases conversion rate.

Significance level: α = 0.05

Experiment Setup
	Control	Variant
Checkout page	No banner	Banner shown
Purpose	Baseline	Test the banner
Users	5,000	5,000
Note on Data

This project uses a simulated dataset, since real food-delivery experiment data isn't available. Conversion probabilities (12% control / 14% variant) were set as simulation parameters to create a detectable, realistic effect — they are not real-world findings. The approach, tests, and reasoning applied below are the same as would be used on real experiment data.

Results
Observed Conversion Rates
Group	Conversions	Users	Conversion Rate
Control	582	5,000	11.64%
Variant	733	5,000	14.66%
Absolute lift: +3.02 percentage points
Relative lift: +25.95%

In simple terms: for every 100 checkout users, approximately 3 additional users converted in the variant compared with the control.

Order Value (among 1,315 converted users)
Statistic	Value
Mean	₹353.05
Median	₹351.81
Std. deviation	₹83.44
Minimum	₹66.76
Maximum	₹590.97
Statistical Test

A two-proportion Z-test was used to compare conversion rates between groups (chosen over a T-test because conversion is a proportion, not a continuous metric).

	Value
Z-statistic	−4.468
P-value	0.00000789
α	0.05

Conclusion: Since p < 0.05, we reject the null hypothesis. The difference in conversion rates is statistically significant, with the variant group showing a higher conversion rate than the control.

Power Analysis
	Value
Baseline conversion rate	12%
Minimum detectable effect	2 percentage points
Target conversion rate	14%
Desired power	80%
Significance level (α)	0.05
Required sample size (per group)	4,433
Actual sample size (per group)	5,000

Conclusion: The experiment had sufficient sample size to provide 80% statistical power for detecting a 2-percentage-point improvement in conversion rate at α = 0.05. This confirms the result above is reliable and not an artifact of an undersized test.

(Note: 4,433 is the number of users needed per group to participate in the experiment — not the number of users who converted.)

Business Impact (Illustrative)

Using an illustrative baseline of 100,000 monthly checkout users:

100,000 × 3.02% ≈ 3,020 additional orders per month

⚠️ This estimate is illustrative, since the underlying dataset is simulated — it demonstrates how the result would translate to business impact at scale, not an actual projected outcome.

Recommendation

The variant showed a higher conversion rate, the difference was statistically significant, and the experiment had sufficient sample size to reliably detect the improvement.

Recommendation: Consider rolling out the free-delivery banner, while validating the result with a real-world experiment before permanent implementation.

Tech Used

Python, pandas, numpy, statsmodels, matplotlib/seaborn
