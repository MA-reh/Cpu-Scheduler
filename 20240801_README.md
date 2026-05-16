# CPU Scheduling Simulator
## Round Robin vs Preemptive Priority Scheduling

> **OS Project C3 — Algorithm Comparison**
> Team Leader ID: **20240801**

---

## Project Description

A web-based CPU Scheduling Simulator that implements and compares two scheduling algorithms side by side:

- **Round Robin (RR)** — time-sharing, fairness-focused
- **Preemptive Priority Scheduling (PP)** — urgency-driven, lower number = higher priority

The simulator accepts dynamic process input, runs both algorithms on the same workload, visualizes execution through Gantt charts, computes all performance metrics, and generates a full comparison with conclusion.

**Priority Rule:** Lower number = Higher priority. Priority `1` is the most important.
**Tie-break:** Equal priority → earlier arrival time wins.
**Aging:** Every 10 wait-units → effective priority improves by 1 (prevents starvation).

---

## How to Run

No installation. No setup. No internet required.

```
1. Download   20240801_cpu-scheduler.html
2. Double-click it
3. Opens in any browser — done
```

Compatible with Chrome, Firefox, Edge, and Safari.

---

## Project Structure

```
project-root/
│
├── 20240801_cpu-scheduler.html     ← Full simulator (HTML + CSS + JS in one file)
├── 20240801_README.md              ← This file
├── 20240801_test-cases.docx        ← Test cases document with expected outputs
│
└── screenshots/
    ├── scenario-A-rr.png           ← Scenario A Round Robin results
    ├── scenario-A-pr.png           ← Scenario A Priority results
    ├── scenario-A-cmp.png          ← Scenario A comparison
    ├── scenario-B-rr.png
    ├── scenario-B-pr.png
    ├── scenario-B-cmp.png
    ├── scenario-C-rr.png
    ├── scenario-C-pr.png
    ├── scenario-C-cmp.png
    ├── scenario-D-rr.png
    ├── scenario-D-pr.png
    ├── scenario-D-cmp.png
    └── scenario-E-error.png        ← Scenario E validation error
```

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Structure | HTML5 |
| Styling | CSS3 (CSS Variables, Flexbox, Grid, Animations) |
| Logic | Vanilla JavaScript (no frameworks, no libraries) |
| GUI | Standard Web Interface (HTML/CSS) |
| Dependencies | None — fully self-contained single file |

---

## Features

- **5 Preset Scenarios** (A → E) for instant testing
- **Dynamic process input** — add/remove processes at runtime
- **Full input validation** — duplicate IDs, negative values, invalid quantum all rejected
- **Gantt Charts** — proportional, animated, color-coded per process
- **4 Metric Tables** per algorithm — Completion Time, TAT, WT, RT with averages
- **Side-by-side Comparison** — winner badges per metric
- **Starvation Detection** — automatic alert when detected
- **Conclusion Section** — overall winner with recommendation
- **Dark Mode** — toggle with preference saved in localStorage
- **Responsive** — works on mobile from 320px width

---

## Algorithms

### Round Robin

```
Rule:     Each process gets exactly Quantum time units per turn
Queue:    FIFO ready queue — processes join when they arrive
On finish of quantum:
          If rem > 0  → re-queue at the back
          If rem = 0  → process complete
Ignores:  Priority entirely
```

### Preemptive Priority Scheduling

```
Rule:     At every time unit, run the process with the lowest priority number
Preempt:  If higher-priority process arrives → current process stops immediately
Tie-break: Equal priority → earlier arrival time wins
Aging:    Every 10 continuous wait-units → effectivePriority -= 1 (min = 1)
          Prevents indefinite starvation of low-priority processes
```

---

## Metrics

| Metric | Formula | Meaning |
|--------|---------|---------|
| CT — Completion Time | When process finished | Exact clock time of last execution |
| TAT — Turnaround Time | `CT − Arrival Time` | Total time spent in the system |
| WT — Waiting Time | `TAT − Burst Time` | Time spent waiting without running |
| RT — Response Time | `First Start − Arrival Time` | Time until first CPU access |

> Lower value = better for all four metrics.

---

## Test Scenarios

| Scenario | Quantum | Processes | Purpose |
|----------|---------|-----------|---------|
| **A — Normal** | 3 | 5 | Baseline mixed workload |
| **B — Urgency** | 4 | 5 | High-priority processes dominate Priority Scheduling |
| **C — Fairness** | 2 | 4 | Equal priorities — Round Robin distributes perfectly |
| **D — Starvation** | 3 | 5 | P5 (priority 5) at risk of starvation |
| **E — Invalid** | 0 | 3 | Demonstrates input validation and error handling |

---

## Input Validation Rules

The simulator rejects input and shows a clear error message before running if:

- No processes entered
- Time Quantum ≤ 0 or not a whole number
- Any field is empty
- Duplicate Process IDs (case-insensitive)
- Arrival Time < 0 or not an integer
- Burst Time ≤ 0 or not an integer
- Priority < 1 or not an integer

---

## Assumptions

- All times are discrete non-negative integers
- Context switching overhead is zero
- Processes are independent (no I/O or inter-process communication)
- CPU fast-forwards to next arrival when idle
- In Round Robin: newly arrived processes are enqueued before the current process is re-queued
- In Priority Scheduling: preemption is checked every single time unit
- Aging interval: 10 wait-units per priority level improvement

---

## Limitations

- Single-core CPU simulation only
- No I/O burst modeling
- No memory management
- Aging reduces starvation risk but cannot fully eliminate it in extreme cases
- Gantt chart merges consecutive same-process blocks for readability

---

## Key Differences

| | Round Robin | Priority Scheduling |
|--|------------|-------------------|
| **Selection rule** | FIFO queue order | Lowest priority number |
| **Uses priority** | No | Yes — core rule |
| **Fairness** | High — equal turns | Low — urgent first |
| **Starvation risk** | None | Yes (mitigated by aging) |
| **Best use case** | General-purpose OS | Real-time systems |
| **Quantum effect** | Critical | No effect |

---

## Team Information

| Field | Value |
|-------|-------|
| Project Title | Round Robin vs Priority Comparison Project |
| Course | Operating Systems 1 |
| Variant | C3 — Fairness vs Urgency |
| Team Leader ID | 20240801 |
| Language | Web — HTML, CSS, JavaScript |
| GUI | HTML/CSS Standard Web Interface |

---

## Required Checklist

- [x] Quantum value stated clearly — set per scenario, configurable by user
- [x] Priority rule stated clearly — lower number = higher priority (1 = highest)
- [x] Round Robin queue behavior correct — FIFO with arrival-time handling
- [x] At least one urgency-focused workload — Scenario B
- [x] Starvation discussed — Scenario D + automatic detection in comparison section
- [x] Same workload used for both algorithms
- [x] Preemptive Priority Scheduling implemented
- [x] 5 test scenarios included (A through E)
- [x] Input validation with clear error messages
- [x] Gantt charts for both algorithms
- [x] WT, TAT, RT calculated with averages
- [x] Comparison section with recommendation
- [x] Conclusion section
