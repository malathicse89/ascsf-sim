# ASCSF: Autonomous Sustainable Collaborative Scheduling Framework

Simulation code, workload inputs and result files for the paper
"ASCSF: A Bounded-Disclosure Autonomous Collaborative Scheduling Framework for Sustainable Geo-Distributed Cloud Computing"
(Malathi Selvaraj, Barakkath Nisha Usman, Dhiyaneswaran Jaganathan, Yasir Abdullah Rabi; Sri Krishna College of Engineering and Technology and Dr Mahalingam College of Engineering and Technology).

## Requirements
Java 17, Maven, CloudSim Plus 7.3.0 (see `pom.xml`), Python 3.10+ with pandas for the data scripts.

## Layout
- `src/main/java/sim/...`  simulator, ASCSF modules, baselines (RR, Min-Min, EAS, CASPER, C-NSGA-II, GREEDY-BLIND, GREEDY-CAP)
- `trace_data/trace_workload.csv`  Azure-derived workload (trial, idx, length_mi, ds), 30 trials x 2,000 tasks
- `results/`  per-trial result CSVs behind every table: `simulation_results.csv` (main centralized run), `decentralized_final_paired.csv` and `dsoffload_final_paired.csv` (main comparison, hosting-threshold and deadline-guard studies), `nocollab_paired.csv` (ablation), `scalability_final_paired.csv` and `scalability_tau_paired.csv` (3, 5 and 10 providers), `robustness.csv`, and `review_*_paired.csv` (validation studies: held-out, paired centralized rerun, fixed candidate sets, message loss, trace-driven study and its threshold sweep)
- `results/statistics/`  the paired-test, Holm and bootstrap summaries computed from those files
- `scripts/`  `build_trace_workload.py`, `build_trace_days.py`, `fetch_grid.py`

## Run
Set `RUN_MODE` and `REVIEW_SET` in `MainSimulation.java`
(`ALL | CENTRAL | FRESH | FIXEDK | LOSS | TRACE | TRACESWEEP`) and run `sim.MainSimulation` from the project root.

## Data
- **Azure Public Dataset V2** (Microsoft, CC-BY): https://github.com/Azure/AzurePublicDataset. `build_trace_workload.py` documents how the workload file was derived; the shipped `trace_workload.csv` is the file used in the paper.
- **Electricity Maps** carbon intensity and renewable share (2025; SE, DE, PL; hourly, flow-traced, lifecycle): licensed data, not redistributed here. Obtain your own API access, run `scripts/fetch_grid.py` (API key read from an environment variable, never stored in the repository) to create `carbon.csv` and `renewable.csv`, then `python scripts/build_trace_days.py carbon.csv renewable.csv trace_data/trace_days.csv`.

## What is and is not reproducible without extra access
- The per-trial result files for every table in the paper (including the trace-driven study, 900 runs, and the threshold sweep, 630 runs) are in `results/`.
- The Azure-derived workload (`trace_data/trace_workload.csv`) is included, so the Azure side of the trace study runs as shipped.
- The hourly grid file (`trace_data/trace_days.csv`) is derived from licensed Electricity Maps data and is not in the repository. Re-running the TRACE and TRACESWEEP sets requires generating it with your own Electricity Maps access (see Data above).
- The synthetic-profile studies use `src/main/resources/carbon.csv` and `renewable.csv`, which are included.

## Citation
See the paper. Licence: MIT (see LICENSE).
