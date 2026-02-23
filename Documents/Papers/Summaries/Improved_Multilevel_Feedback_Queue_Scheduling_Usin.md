## 1) What the experiment claims to solve

- Problem: Existing MLFQ approaches use assumed/fixed queue quanta that may perform poorly across workloads and can increase turnaround/waiting time and starvation risk.
- Why it matters (stated motivation): Time-quantum choice strongly affects MLFQ performance (turnaround time, average waiting time, throughput, starvation behavior).
- Claimed contribution / novelty: Proposes an improved MLFQ with dynamic time quantum based on mean/median burst-time statistics and multi-queue rescheduling of remaining burst times.

## 2) Method used to solve it

- Approach type: heuristic / simulation
- High-level method summary (2–4 bullets): Insert all processes into Q1; compute dynamic quanta for queues using burst-time statistics; demote unfinished processes and update remaining burst times; if processes exceed lower queues, sort residual bursts and reschedule back across queues.
- System / architecture (if applicable): 5-queue MLFQ architecture (`Q1`-`Q5`) with rescheduling after lower-level execution; higher burst-time processes progressively move downward.
- Baselines compared against: Power MLFQ and EMLFQ (Enhanced MLFQ).

## 3) If machine learning was used

- ML used?: No
- Task type: N/A
- Model / algorithm: N/A
- Input data / features: CPU burst time, arrival time, remaining burst time, queue-level mean and median burst statistics.
- Labels / targets / reward signal: N/A
- Dataset source: simulator / synthetic test cases (3 examples, each with 5 processes)
- Train/val/test split or evaluation protocol: Three hand-crafted test cases compared against prior MLFQ variants on turnaround time, average waiting time, and throughput.
- Training details: N/A

## 4) Experimental setup

- Environment / simulator / platform: Simulation/performance analysis with Gantt-chart-style examples (implementation platform not specified).
- Scenario description: 3 test cases of five processes with different arrival times and CPU burst times; performance compared via tables/graphs.
- Key assumptions: 5 queues are used; queue quanta are recursively expanded; remaining burst times are re-assigned to queues after sorting.
- Hardware / runtime (if stated): Not specified.

## 5) Results (include explicit metrics)

- Primary metrics reported:

**  **- Turnaround time: lower is better
**  **- Average waiting time: lower is better
**  **- Throughput: higher is better

- Best result achieved: Proposed approach beat both Power MLFQ and EMLFQ in all 3 reported cases, including Case 2 with `Turnaround time = 1944`, `Average waiting time = 608`, `Throughput = 0.00025`.
- Baseline results (numbers if provided): Case 1: Power MLFQ `2944 / 761 / 0.00016`, EMLFQ `2736 / 761 / 0.00018`, Proposed `2525 / 666 / 0.00019`; Case 2: Power `2535 / 662 / 0.00019`, EMLFQ `2535 / 662 / 0.00019`, Proposed `1944 / 608 / 0.00025`; Case 3: Power `4068 / 761 / 0.00012`, EMLFQ `3969 / 761 / 0.00012`, Proposed `3066 / 666 / 0.00016`.
- Statistical reporting: Not specified
- Ablations / Variants:

**  **- Three input test cases (different burst/arrival profiles): Proposed approach improved turnaround, waiting time, and throughput in each case
**  **- Comparator variants (Power MLFQ vs EMLFQ): Proposed approach outperformed both across all reported tables

## 6) Conclusion: did it work?

- Authors’ conclusion (1–3 bullets): Dynamic time quantum improves MLFQ performance over prior approaches; turnaround and waiting time decrease while throughput improves; approach is presented as useful for time-sharing and distributed systems.
- Evidence strength: Moderate based only on reported experiments
- Main limitations / failure cases mentioned: Validation is limited to small illustrative test cases and simulation-style comparisons.
- Open questions / future work stated: Continued research/application in time-sharing and distributed systems is mentioned.

## 7) One-sentence takeaway

- Takeaway: The paper’s mean/median-based dynamic-quantum MLFQ consistently outperformed Power MLFQ and EMLFQ on three 5-process test cases in turnaround time, average waiting time, and throughput.
