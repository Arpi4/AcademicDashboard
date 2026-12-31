# Metrics
- Weighted average: Σ(credit × grade) / Σ credit, passed grades (2–5) only.
- Credit index (per semester): Σ(passed credit × grade) / 30.
- Corrected credit index: credit index × passed credits / registered credits.
- Final what-if: needed % = (grade limit − secured points) / open weight × 100.

Check these against your faculty's study regulations. Grade limits differ per course.

# Data schema
`target`, `limits[4]`, `courses[] {name, semester, credits, grade, status: done|active, parts[] {name, weight, score}}`, `weeks[] {week, hours}`, `deadlines[] {title, date, done}`
