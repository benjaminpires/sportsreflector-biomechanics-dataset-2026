# SportsReflector 2026 Athletic Form & Biomechanics Benchmark

An anonymized open dataset of **1,500 athletic movement trials** across **746 training sessions** and **31 sports**, featuring 0–100 AI biomechanical form scores and detected mechanical faults from [SportsReflector](https://sportsreflector.com).

* **Platform & Methodology:** [SportsReflector.com](https://sportsreflector.com)
* **Dataset File:** `sportsreflector_31_sports_benchmark_2026.csv`
* **Coverage:** 31 Sports (June 1, 2026 – November 27, 2026)
* **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Key Findings (2026 Benchmark)

* **Overall Benchmark:** The average biomechanical form score across all 1,500 trials is **70.9 / 100**, progressing from **61.7** (Beginner) to **76.4** (Intermediate) and **86.9** (Advanced).
* **Fault Frequency by Tier:** **95.7%** of Beginner trials and **79.7%** of Intermediate trials triggered a primary mechanical fault, while **52.1%** of Advanced trials still surfaced actionable micro-corrections.
* **In-Session Correction:** Across **433 multi-attempt sessions** (2–5 consecutive clips), **62.8%** of athletes improved their form score between their first and final attempt, averaging a **+2.0 point** gain within a single session.

### Top 6 Sports Breakdown

| Sport | Trials | Avg Form Score | Most Frequent Mechanical Fault |
|---|---:|---:|---|
| **Golf** | 180 | 70.0 | Over-the-top downswing path (26.7% of flagged trials) |
| **Soccer** | 170 | 71.1 | Leaning backward on strike (16.3%) |
| **Basketball** | 161 | 73.0 | Inconsistent guide-hand thumb flick (15.3%) |
| **Tennis** | 123 | 74.5 | Dominant arm overpowering stroke (15.8%) |
| **MMA** | 114 | 71.8 | Head positioned down instead of up (12.0%) |
| **Swimming** | 97 | 69.8 | Dropped elbow during catch phase (17.7%) |

## Dataset Schema

| Column | Type | Description |
|---|---|---|
| `trial_id` | string | Anonymized unique trial identifier |
| `session_id` | string | Anonymized session identifier grouping consecutive reps |
| `recorded_at` | string | UTC ISO-8601 timestamp (`YYYY-MM-DDTHH:MM:SSZ`) |
| `sport` | string | Sport category (31 sports covered) |
| `movement` | string | Specific athletic movement or drill analyzed |
| `skill_level` | string | Self-reported tier (`Beginner`, `Intermediate`, `Advanced`, or blank if skipped) |
| `form_score` | float | Overall AI biomechanical technique score (`0.0` to `100.0`) |
| `main_mistake` | string | Primary detected mechanical fault (or `None`) |

## How to Cite (CC BY 4.0)

This dataset is open for research, journalism, sports analytics, and machine learning projects with attribution to **[SportsReflector](https://sportsreflector.com)**.

**Plain Text:**
> SportsReflector (2026). *2026 Athletic Form & Biomechanics Benchmark Dataset (31 Sports)* [Data set]. https://sportsreflector.com

**BibTeX:**
```bibtex
@dataset{sportsreflector_2026_biomechanics,
  author       = {{SportsReflector}},
  title        = {2026 Athletic Form \& Biomechanics Benchmark Dataset (31 Sports)},
  year         = {2026},
  publisher    = {SportsReflector},
  url          = {[https://sportsreflector.com](https://sportsreflector.com)}
}
