# Level Up: Python Data Modeling and Model Evaluation Metrics

**[Certificate PDF](CertificateOfCompletion_Level%20Up%20Python%20Data%20Modeling%20and%20Model%20Evaluation%20Metrics.pdf)** · [Verify on LinkedIn Learning](https://www.linkedin.com/learning/certificates/65b06629f4ca798df2d2957368306010c121bffd418b2254f4e63dfea98f0505/)

Completed December 24, 2026 · Seth Berry · 1 hour 13 minutes · 20 videos

## What precision means for an on-call engineer

Two models each catch 90 of 100 real failures. If I only look at recall, they appear equally useful. The difference becomes clear when I count how many alerts an engineer has to review.

| At one minute per alert | Model A | Model B |
| --- | ---: | ---: |
| True alerts | 90 | 90 |
| False alarms | 10 | 810 |
| Missed failures | 10 | 10 |
| Recall | 90% | 90% |
| Precision | 90% | 10% |
| Total review time | 1 h 40 min | 15 h |

In this example, Model B adds **13 hours and 20 minutes** of review without catching another failure. When choosing an alert threshold, I’d compare the cost of a missed failure with the time the team can spend investigating alerts.

## Course topics

The Python exercises covered data preparation, class imbalance, model evaluation, regression, decision trees, random forests, XGBoost and model deployment.

[Browse my coursework](../COURSES.md) · [Learning portfolio](../README.md)
