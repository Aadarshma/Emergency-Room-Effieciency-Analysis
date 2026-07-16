# Decoding ER Delays: Emergency Room Efficiency Analysis
## Overview
This project analyzes Emergency Room (ER) operations at a hospital to uncover why patient wait times were inconsistent and how staffing could be better aligned with actual patient demand. Framed as a real-world business case study, it walks through the full analyst thought process — from defining the problem to translating findings into concrete recommendations — rather than just presenting a dashboard.
## The Problem
Hospital leadership had no centralized way to monitor ER performance. Wait times were rising, patient satisfaction was inconsistent, and there was no visibility into when patient volume spiked or which patient segments were driving it. This made it difficult to manage staffing, patient experience, and referral routing proactively.
## Approach
The analysis was structured in three layers, moving from what was happening to why:

### Headline KPIs — 
patient volume, average wait time, satisfaction score, referral volume
### Operational drivers —
timing patterns (day/hour demand) and % of patients seen within target wait times
### Segment cuts — 
admission status, age, gender, race, and referral source, to identify which groups disproportionately affected the top-line numbers

Every pattern was cross-validated against at least one other data cut before being treated as a real finding, rather than trusted from a single chart.
Key Findings

A meaningful share of patients weren't seen within the target wait-time window, concentrated around specific peak hours and days
Patient demand was unevenly distributed across the week, pointing to a staffing-to-demand mismatch
A large share of visits came through General Practice referrals rather than emergency-specific channels, suggesting some volume could be redirected to outpatient care

## Recommendations
Realign staffing to peak demand windows, explore redirecting low-acuity referrals to outpatient/urgent care, and move from manual monthly reporting to a live, self-serve dashboard.
## Tech Stack / Extension
Built as an interactive dashboard (Tableau/Power BI). The repo also includes a proposed SQL + Python layer — SQL for extracting and aggregating raw metrics, Python (Pandas) for statistically validating patterns before they're surfaced — turning this from a static report into a repeatable analytics pipeline.
