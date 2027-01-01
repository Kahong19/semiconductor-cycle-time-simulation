# V3 Fab Queueing & Validation Model

Validated `G/G/c` serial queueing upgrade of the semiconductor wafer fab simulation project (`fab_cycle_time_v3.ipynb`).

## Focus
- True `G/G/c` serial queueing (`Litho → Etch → Clean → Test`) with strict FIFO tool scheduling
- Process time vs. queue wait decomposition & tail-risk planning (P90 / P95)
- Steady-state (`ρ < 1`) vs. overloaded (`ρ > 1`) stability verification
- Simulation validation via Little's Law (`L = λW`) and clipped tool utilization
- Common Random Numbers (CRN) scenario sensitivity & bottleneck shift analysis

## Key Improvements over V2
- Coupled tool capacities (`num_tools`) into lot cycle times—queue wait now drives **62.2%** of mean cycle time
- Replaced the disconnected WIP proxy with true steady-state WIP, aligning bottleneck `Clean` across utilization, wait, and WIP
- Separated steady-state baseline (`Clean ρ = 88.9%`) from overloaded regime (`Clean ρ = 160%`) to prove queue divergence visually
- Validated simulation physics against **Little's Law (0.00% system error)** after removing warm-up and drain-down bias
- Added bottleneck `Clean` scenarios (`-5%` mean & `+1 tool`) with locked CRN to compare bottleneck vs. non-bottleneck ROI

## Key Results (Steady-State Baseline)
- **Cycle Time:** Mean = **100.48** (Process: `38.00` | Queue Wait: `62.48`) → **P95 = 216.61**
- **Validation:** `Clean` leads in utilization (`88.9%` theo / `92.3%` sim), wait (`40.46`), and WIP (`5.58`); Little's Law = **0.00% error**
- **P95 Sensitivity:**
  - `High Variability (+50% std)`: **+11.3%** (`+24.44`)
  - `Etch -5% Mean` (Non-BN): **-0.5%** (`-1.05`)
  - `Clean -5% Mean` (Bottleneck): **-44.6%** (`-96.58`)
  - `Clean +1 Tool` (`1 → 2`): **-53.7%** (`-116.32`, bottleneck shifts to `Etch` at `83.3%`)

## Core Insight
At high utilization, fab cycle time and tail risk are governed by **bottleneck queue dynamics**, not raw machine speeds.  
Improving a non-bottleneck yields negligible P95 gain (`-0.5%`), while relieving the bottleneck delivers orders-of-magnitude risk reduction (`-44.6%` to `-53.7%`).

## Tech Stack
Python • NumPy • Pandas • Matplotlib