# Semiconductor Manufacturing Cycle Time Simulation (V1 → V2 → V3)

## Overview
This repository contains an evolving simulation framework for semiconductor manufacturing cycle time analysis.

The project demonstrates how stochastic process variability affects production performance, evolving from process-level modeling (**V1**), to system-level dynamics (**V2**), to a validated `G/G/c` serial queueing and decision model (**V3**).

---

## Project Evolution

### V1 – Cycle Time Model
**Focus:** Process-level simulation
- Cycle time analysis per wafer lot
- Process variability modeling
- P90 / P95 planning metrics
- Sensitivity analysis under variability

*Insight:* Demonstrates how variability affects cycle time distribution at the process level.

### V2 – Fab System Model
**Focus:** System-level framing
- Capacity and utilization modeling
- Bottleneck identification under load
- Instability diagnosis under high utilization (>1)
- Planning-oriented decision framework

*Insight:* Introduces the shift from isolated process times to system capacity constraints and utilization pressure.

### V3 – Validated `G/G/c` Queueing Model *(Current)*
**Focus:** Coupled queueing physics, validation, and bottleneck ROI
- True `G/G/c` serial queueing (`Litho → Etch → Clean → Test`) with strict FIFO tool scheduling
- Process time vs. queue wait decomposition (queue wait accounts for **62.2%** of mean cycle time)
- Steady-state (`ρ < 1`) vs. overloaded (`ρ > 1`) trajectory comparison proving queue explosion
- Exact steady-state WIP tracking validated against **Little's Law (0.00% system error)**
- Common Random Numbers (CRN) scenario comparison including bottleneck `Clean` relief and bottleneck shifting

*Insight:* Quantifies real congestion-driven tail risk and proves that bottleneck relief (**-44.6% to -53.7%** on P95) vastly outperforms non-bottleneck optimization (**-0.5%**).

---

## Key Conceptual Shift
- **V1 →** Process Thinking
- **V2 →** System Thinking
- **V3 →** Validated Queueing & Decision Thinking

**From:** Independent process times and static utilization checks  
**To:** Coupled `G/G/c` queueing dynamics, mathematically validated WIP, and bottleneck-first capacity decisions

---

## Core Insights
- Mean cycle time severely underestimates delivery risk under congestion (`Mean = 100.48` vs. `P95 = 216.61`)
- P90 / P95 metrics are essential for commit-level planning buffers
- System congestion grows nonlinearly as utilization approaches 1 and diverges when `utilization > 1`
- Bottlenecks are dynamic under load and shift once relieved (`Clean → Etch` after adding 1 tool)
- Improving bottlenecks and controlling variability deliver far higher P95 ROI than optimizing non-bottlenecks

---

## Repository Structure
- `V1_Cycle_Time_Model/` — Original cycle time simulation (process-level model)
- `V2_Fab_System_Model/` — System-level capacity and bottleneck framing
- `V3_Cycle_Time_Model/` — Validated `G/G/c` queueing simulation (`fab_cycle_time_v3.ipynb`, `.html`, `.pdf`, `README.md`)

---

## Tech Stack
- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## How to Run
```bash
pip install numpy pandas matplotlib
