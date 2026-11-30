# MarketLane service recovery

At the start of each month, MarketLane needs to prioritize service review within 900 outreach attempts at INR 300 each. We estimated the probability that each previously registered customer would place a qualifying order that month.

## What the data showed

- **Inactivity was often temporary.** Of 1,609 November 2024 buyers, 866 skipped December. Among December buyers absent in November, 684 had a prior purchasing history and 172 had older accounts with no prior qualifying purchase in the data.
- **The recorded process left capacity unused.** The busiest month used 791 attempts against the 900-slot cap, and the 24-month total was 10,944 unused slots. This is a workload gap under the stated capacity assumption. Additional attempts would carry additional cost.
- **Timing changed reporting.** 812 qualifying orders placed in November or December 2024 were delivered in a later month. Assigning targets by placement preserves the month in which the customer acted.

## Offline results and decision

Logistic regression converged using 63,870 development rows and was evaluated on 15,600 customer-months from October through December 2025. ROC-AUC was 0.650, versus 0.565 for prior order count. Brier score was 0.230 versus 0.247 for a constant development-rate forecast.

Both outreach policies filled 2,700 customer-month outreach slots across the three months at an estimated INR 810,000. Service rules identified 1,714 non-buyers (63.5%). Risk-assisted ranking identified 1,946 (72.1%), a difference of +232 non-buyers. Test risk-assisted ranking in a controlled outreach experiment before changing policy.

The data are synthetic, the evaluation spans three months, and the same customer may appear more than once. The model estimates purchase propensity under historical conditions. Contact selection depended on service history and other factors, so subsequent purchasing differences cannot establish incremental purchases or outreach ROI.
