# Bithra (بذرة) 🌱

*An AI-Based Decision Support Platform for Monitoring and Prioritizing Urban Vegetation Enhancement in Riyadh*

IS 498 Graduation Project · Team 15 · Section 34153 · Track A (System/Product Development)
Department of Information Systems · CCIS · King Saud University · First Semester 1448 H (2026–2027)

| | |
|---|---|
| Advisor | Dr. Abdulaziz Almaslukh |
| Members | Mohammed Alkahtani (@Mohammedk05) · Faisal Almohsen (@FaisalMym) · Bandar Alshahrani (@bandar345) |

## What Bithra will do
1. Measure vegetation in each Riyadh neighbourhood from satellite images (Dynamic World), checked against hand-labelled points.
2. Rank neighbourhoods by need for greening from vegetation, land surface temperature (Landsat) and population (WorldPop), with weights that every user can see.
3. Estimate how much added vegetation could cool a neighbourhood, with a regression model learned from Riyadh's neighbourhoods.
4. Compare each neighbourhood's vegetation in 2019 and the latest complete year.

Planning analysts use a full dashboard; residents see every neighbourhood without signing in.

## Status
- *IS 498 (this semester):* problem, users, requirements, full system design and a clickable prototype. See the report in docs/.
- *IS 499 (next semester):* building and testing Bithra in four sprints.

## Repository structure
```text
docs/       Report, proposal and project documents
research/   Literature and data-source notes
data/       Small samples only (large data is not committed)
ai-log/     Record of AI tool use (Handbook 9.3, AI Use Declaration)
```
