# AcademicDashboard

Interactive study analytics and planning dashboard for tracking credits, weighted averages, exam what-if scenarios, weekly study hours, and academic milestones.

[![Status](https://img.shields.io/badge/STATUS-PROTOTYPE-blue)](https://github.com/Arpi4/AcademicDashboard/tree/main/web)
[![Stack](https://img.shields.io/badge/STACK-HTML%20%7C%20CSS%20%7C%20JS-yellow)](https://github.com/Arpi4/AcademicDashboard/blob/main/web/index.html)
[![Data](https://img.shields.io/badge/DATA-LOCAL%20JSON-informational)](https://github.com/Arpi4/AcademicDashboard/blob/main/data/sample.json)

## Overview

A lightweight, client-side workspace designed to give a clear visual overview of academic progress without relying on heavy spreadsheets:

* **Credits & Averages:** Visual credit grid (completed vs. in-progress vs. remaining), degree target tracking, weighted average, credit index, and corrected credit index per semester.
* **Course Tracker:** Manage completed and in-progress courses with credits, grades, and statuses, including real-time *what-if* grade projections.
* **Final Exam What-If Simulator:** Calculate final grades using custom percentage weights and configurable grading thresholds.
* **Weekly Study Hours:** Bar-chart visualization and editable log for tracking weekly study workload.
* **Deadlines & Milestones:** Simple checklist for key academic dates (e.g., thesis drafts, exams).
* **Data Portability:** Full client-side **Export / Import JSON** support and a one-click sample data restore.

## Project Structure

```text
academic-dashboard/
├── web/          # Interactive dashboard UI & client-side logic (index.html)
├── data/         # Sample JSON datasets & schemas
├── docs/         # Documentation, metrics definitions, and mockups
└── README.md     # Project overview
```

## Quick Start

1. Clone or download the repository:
   ```bash
   git clone https://github.com/Arpi4/AcademicDashboard.git
   ```
2. Open `web/index.html` directly in any modern browser (no build step or server required).
3. Use **Restore sample data** to explore the dashboard, or import your own `.json` file via **Import JSON**.

## Author

**Árpád Zsolt Tóth** — [github.com/Arpi4](https://github.com/Arpi4)
