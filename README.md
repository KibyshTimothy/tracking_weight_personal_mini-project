# Weight Tracking Pipeline & Dashboard

[Leer en español](README.es.md)

A lightweight, personal data pipeline that turns daily weight notes into an automated Excel-to-Python-to-Power BI workflow.

![Dashboard for Tracking Weight Changes](images\weight_dashboard_capture.png)

## Introduction & Problem

This mini-project started from a very practical annoyance: logging my weight in a phone notepad during a diet was getting messy, manual, and hard to interpret. As someone transitioning into data analytics, leaving raw notes in a text file felt like a crime—so I built a small, repeatable pipeline to track the metrics that actually matter to me.

## Process & Architecture

1. **Manual Backfill & Master Workbook (`weight_log.xlsx`)**  
   I converted my original notepad entries into a CSV and imported them into Excel to create `weight_log.xlsx` (included in the repository). Day to day, this is the file I touch the most: I enter the scale reading and let the remaining columns auto-calculate.

2. **Weekly Partitioning & Guardrail (`weekly_weight_log_partitioner.ipynb`)**  
   When I want to refresh the snapshots, I run this notebook to read the `weight_log` sheet, clear previous exports in `./generated_excel_files`, and write one Excel file per week (`weight_log_w<N>.xlsx`).  
   - **Why partition into weekly files?** Even though Power BI eventually combines the folder back together, I personally liked keeping weekly snapshots in that format—no strict objective criterion, just a preference.
   - **7-day completeness guard:** Earlier weeks are exported directly, while the latest week is only exported once all 7 daily entries exist. That prevents a half-finished week from polluting DAX calculations such as the comparison between initial weight and the most recent weekly average.

3. **Reporting Layer (`dashboard.pbix`)**  
   Power BI reads from `./generated_excel_files`, combines the weekly files, and renders the dashboard above using DAX measures for the weekly average line, cumulative/weekly-average delta cards, and ascent/loss averages. Refreshing the report updates the visuals whenever a new complete week lands.

## Key Analytical Takeaway: Signal vs. Noise

Daily weigh-ins are noisy, and this chart illustrates why reacting to a single reading can be misleading. A recurring sawtooth pattern shows up across the timeline: after 1–2 days of upward movement (often water retention, sodium, sleep shifts, or normal glycogen fluctuations), the following drop tends to break below the previous low. The weekly average line smooths out those short-term spikes so progress is judged by trend rather than isolated days.

## Conclusions & Reflections

This was a genuinely fun and useful build that let me connect Excel, Python, and Power BI around a real habit I still use today. It is not the flashiest dashboard in a portfolio, nor does it try to be—it surfaces the exact numbers I need, keeps friction low, and reflects practical trade-offs (like guarding data integrity upstream in Python instead of fighting edge cases in DAX).