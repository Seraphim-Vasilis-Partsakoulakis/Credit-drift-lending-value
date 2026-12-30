# Credit-drift-lending-value
Monthly PSI drift diagnosis, Kitagawa default-rate decomposition, 50%-volume lending rule comparison, and +15% loss stress testing on credit applicants.


# Week 9 — Diagnose Drift and Compare Lending Value

Analysis of population shift, default-rate decomposition, lending policy comparison at 50% volume, and loss stress testing.

## What's Inside
1. **Explain the Shift:** Frozen reference window (`Dec 2022–Mar 2023`) compared with `Jul–Oct 2023` and `Nov 2023–Mar 2024`, monthly fixed-bin `PSI` with counts, connected monthly default-rate plot (mature labels), and `Kitagawa` decomposition (`composition` vs. `within-segment`).
2. **Compare Two Rules at 50% Volume:** Mature `Jul–Sep 2024` applicants comparing lowest frozen logistic `PD` vs. highest expected contribution using June-fitted recalibrated `PDs` (`500`/month with deterministic `app_id` tie break). Reports `ROC AUC`, `Brier`, `O/E`, volumes, exposure, defaults, realized gain/loss, net contribution, and euros per eligible applicant.
3. **Stress the Loss Assumption:** Fixed approvals and outcomes with a `+15%` loss increase, exact reconciliation of net contribution change, plus next action, limitation, and evidence needed before deployment.

## Tech Stack
Python · pandas · numpy · scikit-learn · matplotlib · Google Colab
