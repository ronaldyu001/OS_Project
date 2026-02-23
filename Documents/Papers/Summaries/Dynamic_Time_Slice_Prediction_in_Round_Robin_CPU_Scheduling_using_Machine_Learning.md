## 1) What the experiment claims to solve

- Problem: Round Robin (RR) with a fixed time slice performs poorly under changing workloads, increasing waiting time (WT) and turnaround time (TAT).
- Why it matters (stated motivation): RR is widely used for fairness, but poor time-slice selection causes extra context switching or FCFS-like behavior and hurts system performance.
- Claimed contribution / novelty: Proposes dynamic time slicing (DTS) for RR using machine learning (especially ANN), and compares multiple regression and ANN variants across several RR algorithm variants using a large workload dataset.

## 2) Method used to solve it

- Approach type: machine learning + simulation / scheduling optimization (hybrid)
- High-level method summary (2–4 bullets): Build RR/DTS variants and a proposed RR scheduler using average burst-time-based DTS updates; preprocess GWA-T-4 workload data and engineer WT/TAT-related features; train LR, Decision Tree, Random Forest, and ANN models; compare scheduling outcomes (WT/TAT) and predictive metrics (MSE, R2).
- System / architecture (if applicable): Proposed RR algorithm computes DTS from average burst time and threshold-based factor increase/decrease; ANN models tested with 0-3 hidden layers.
- Baselines compared against: TRR, MRRA, SARR, ORR, and Proposed RR; model families: Linear Regression, Decision Tree, Random Forest, ANN(0/1/2/3).

## 3) If machine learning was used

- ML used?: Yes
- Task type: regression / prediction for dynamic time slicing and scheduling outcomes
- Model / algorithm: Linear Regression, Decision Tree Regression, Random Forest Regression, Artificial Neural Networks (0-3 hidden layers)
- Input data / features: GWA-T-4 AuverGrid job-scheduling attributes (after preprocessing), plus engineered features including WT and TAT; feature importance highlights `AverageCPUTimeUsed`, `ReqMemory`, and `ReqTime`.
- Labels / targets / reward signal: Paper reports target column as `RunTime` after preprocessing and evaluates predicted scheduling outcomes/metrics (WT, TAT, MSE, R2) across RR variants.
- Dataset source: public dataset (GWA-T-4 AuverGrid)
- Train/val/test split or evaluation protocol: Dataset split into `80%` train / `20%` test; feature standardization with standard scaler; comparisons reported across multiple RR variants and model families.
- Training details: ANN params reported: batch size `32`, hidden layers `0/1/2/3`, activations `ReLU` (hidden) plus `Sigmoid/Tanh`, optimizer `Adam`, learning rate `0.001`, epochs `50`, loss `MSE` (R2 also reported).

## 4) Experimental setup

- Environment / simulator / platform: Data-driven RR scheduling evaluation using GWA-T-4 workload data (software platform/hardware not specified).
- Scenario description: Source dataset has `404,176` rows and `29` columns; after preprocessing it becomes `347,611` rows and `15` columns; models are evaluated across TRR/MRRA/SARR/ORR/Proposed RR methods.
- Key assumptions: DTS can be modeled from workload features and average burst-time behavior; ANN complexity beyond shallow models may or may not improve outcomes.
- Hardware / runtime (if stated): Not specified.

## 5) Results (include explicit metrics)

- Primary metrics reported:

**  **- Average Waiting Time (WT): lower is better
**  **- Average Turnaround Time (TAT): lower is better
**  **- Mean Squared Error (MSE): lower is better
**  **- R-squared (R2): higher is better

- Best result achieved: For Proposed RR, `ANN (0 Layer)` achieved the best reported combination with `Avg WT = 7138.7`, `Avg TAT = 22858.3`, `MSE = 1461920621.7`, and `R2 = 0.2962`.
- Baseline results (numbers if provided): Proposed RR with Linear Regression `WT 11554.6`, `TAT 28010.1`, `MSE 1935243004.6`, `R2 0.1235`; Random Forest `WT 11566.4`, `TAT 28008.1`, `MSE 1623356406.3`, `R2 0.2644`; Decision Tree `WT 11696.1`, `TAT 28144.5`, `MSE 2407632821.4`, `R2 -0.0279`.
- Statistical reporting: No CI/std/p-values reported
- Ablations / Variants:

**  **- ANN depth (0,1,2,3 hidden layers): `ANN(0)` outperformed deeper ANN variants on Proposed RR for WT/TAT/MSE/R2
**  **- RR method variants (TRR/MRRA/SARR/ORR/Proposed RR): DTS-based methods generally improved WT/TAT over TRR, with Proposed RR best overall in reported tables

## 6) Conclusion: did it work?

- Authors’ conclusion (1–3 bullets): DTS improves RR scheduling metrics over traditional RR; the proposed RR with DTS was the most effective among tested methods; a simple ANN (`0` hidden layer) produced the best predictive performance.
- Evidence strength: Moderate based only on reported experiments
- Main limitations / failure cases mentioned: More ANN layers gave only marginal gains; no hardware/system deployment results reported.
- Open questions / future work stated: Combine DTS with other scheduling algorithms; explore hybrid models integrating regression and ML approaches for better scheduling predictions.

## 7) One-sentence takeaway

- Takeaway: Using GWA-T-4 workload data, the paper reports that a DTS-based Proposed RR method paired with a shallow ANN substantially lowers WT/TAT and yields the best MSE/R2 among tested ML models.
