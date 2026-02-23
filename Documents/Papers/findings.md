
# Table Column Definitions

> **Name**
> Paper Name

> **Year**
> Paper Publication Year

> **Data Used**
> What information was used to calculate the quantum

> **Quantum Calculation Method**
> How was the quantum calculated.

> **Results**
> What were the result metrics from the experiment that supports their claim?

> **Dataset Provided**
> Is a dataset provided for simulating and/or training?


| Name | Year | Data Used | Quantum Calculation Method | Results | Dataset Provided |
| ---- | ---- | --------- | -------------------------- | ------- | ---------------- |
| Advanced Multi Level Feedback Queue Scheduling Algorithm using Machine Learning | 2024 | Process arrival time + burst/remaining time; k-means clusters (`k=3`) form queues | Per-queue dynamic RR quantum based on queue statistics (median remaining time scaled by queue priority); queues re-cluster on new arrivals | AMLFQML best in all 3 cases; e.g., Case1 Avg TAT/WT `100 / 53.8`, Case2 `151.57 / 105.86`, Case3 `175.38 / 124.63` | No (3 synthetic test cases only) |
| Analysis of Improved Neural MLFQ Scheduler | 2014 | Program run-trace features (`bt`, `.data`, `.rodata`, `.text`) from 15 programs; 300 training instances; generated test instances | Queue quantum starts from `TQ=(Bsp*n)/(AVpr*Prh)`, `Bsp=(Bi+Bm+Bl)/3`, then RNN adjusts quanta using turnaround-time feedback | Reports average TAT reduction about `4%`-`30%`; best-case before/after `TaTAv` examples (e.g., `7440->7337`, `2522->2414`) | No (authors built dataset; not provided) |
| Dynamic Time Slice Prediction in Round Robin CPU Scheduling using Machine Learning | 2025 | Public GWA-T-4 AuverGrid workload (`404,176x29` -> `347,611x15` after preprocessing), engineered WT/TAT-related features | Dynamic Time Slice (DTS) predicted/evaluated using LR, D-Tree, RF, ANN models; proposed RR also uses average-BT threshold-based DTS adjustment | Best reported (Proposed RR + ANN0): Avg WT `7138.7`, Avg TAT `22858.3`, MSE `1461920621.7`, R2 `0.2962` | No (uses public GWA-T-4 dataset) |
| Improved Multilevel Feedback Queue Scheduling Using Dynamic Time Quantum and Its Performance Analysis | 2012 | CPU burst time, arrival time, remaining burst time, mean and median burst statistics (3 synthetic 5-process cases) | `tq1=|Mean-Median|/3`; subsequent queue quanta scale recursively (e.g., `tq2=2*tq1`, `tq3=2*tq2`), with residual-burst rescheduling | Proposed approach beats Power MLFQ and EMLFQ in 3 cases; e.g., Case2 TAT/AWT/Throughput `1944 / 608 / 0.00025` | No (illustrative test cases only) |
| Intelligent Dynamic Time Quantum Allocation in MLFQ Scheduling | 2013 | Conceptual run traces + program features (`bt`, priorities, `.text`, `.data`, `.rodata`, input/program size), burst-span terms | `TQ(Qx)=(Bsp*n)/(AVpr*Prh)`, `Bsp=(Bi+Bm+Bl)/3`, then neural network adjusts queue quanta recursively | Qualitative claim of better TAT than static-slice MLFQ; no explicit numeric benchmark table reported | No (Pro-log/labeled data mentioned, not provided) |
| Multilevel feedback queue: Efficient scheduling and implementation by using dynamic quantum | 2023 | 7-process example (`P0`-`P6`) with arrival/burst times; remaining bursts in lower queues | Queue1 RR with fixed `q=10`; Queue2 dynamic quantum = average burst time of remaining processes (after SJF-based step); Queue3 FCFS | Static vs dynamic: Waiting Time `186 -> 114 ms`; Turnaround Time `255 -> 224 ms`; paper also claims ~`70%` execution in Queue2 | No (single illustrative example) |
| Time Quantum Optimization in Round Robin algorithm | 2023 | Synthetic RR schedules with engineered features (avg/max/min arrival, avg/max/min burst, #processes, total completion time); target optimal quantum `5-15` | ML prediction of optimum RR quantum (regression + classification); Random Forest Classifier reported best | RF classifier: training accuracy `90.5%`, test accuracy `89.2%`; Table III RF accuracy `0.892`; KNN `0.863`; best regression R2 `0.840` | No (synthetic data generation described, dataset not provided) |
