---
name: "blind-survivorship-bias"
description: "Use before drawing conclusions from metrics, feedback, success stories, benchmarks, churn or error logs: the data was filtered by a survival process, and the filter is the finding (Wald)."
---

# Blind Survivorship Bias

Abraham Wald (Statistical Research Group memoranda, 1943; explained in Mangel and Samaniego, *JASA* 1984): estimating aircraft vulnerability from returning planes is wrong unless you account for the planes that never came back. Returning planes survived their hits; the unhit areas on survivors mark where hits were fatal. (The scene of commanders wanting to armor the bullet holes is a later retelling, not in Wald's papers, but it dramatizes his math faithfully.)

**Every dataset arrived through a filter. Analyzing the data without modeling the filter analyzes the survivors, not the population.**

## When to use
- User feedback, NPS, reviews (only non-churned, non-silent users answer)
- Error logs and crash reports (crashes that prevent reporting don't report)
- "What do successful X do?" studies (failures often did the same things, unobserved)
- Benchmarks, case studies, testimonials, A/B results, retention metrics
- Any "our users want..." or "top performers all..." conclusion

## Procedure
1. **Name the filter:** what process decided which data reached you? (Self-selection, churn, crash-before-report, publication, sales pipeline.)
2. **Describe the ghosts:** who or what would not appear? Estimate how big that invisible group is; it can dwarf the visible one.
3. **Ask Wald's question:** does the conclusion flip if the missing data is systematically different? If churned users hated the feature survey respondents love, the survey is inverted evidence.
4. **Hunt one ghost directly:** interview churned users, log the failure path, find those who followed the same playbook and failed. One recovered non-survivor beats 100 more survivors.

## Quick reference
| Visible | Invisible counterpart to check |
|---|---|
| Feature requests from active users | Why departed users left |
| Errors in the log | Failures that never reached logging |
| Practices of successful projects | Same practices among failed ones |
| 5-star and 1-star reviews | The silent middle who just left |
| Long-tenured staff love the culture | Everyone who quit in year one |

## Common mistakes
- Adding more survivor data to fix a survivorship problem (bigger N, same filter).
- Treating absence from the data as absence in reality ("no complaints about X", or no channel that captures them?).
- Studying only failures instead; you need both tails to find what actually discriminates.