# Jira Flow Metrics Cheatsheet

A quick-reference guide for Scrum Masters and Delivery Managers analyzing Jira data.

## 1. Core Metric Boundaries
* **System Lead Time:** Total elapsed time from a ticket entering the Jira Backlog until it reaches "Done".
* **Customer Lead Time:** Total elapsed time from the point of *commitment* (e.g., pulled into Sprint Backlog) until "Done".
* **Cycle Time:** Strictly active execution. Starts when a ticket enters "In Progress" and ends when it reaches "Done".

## 2. The Flow Efficiency Formula
Flow efficiency reveals the percentage of time a ticket was actively worked on versus sitting idle in wait states.
* **Formula:** `(Cycle Time / Lead Time) x 100`
* *Example:* If Cycle Time is 2 days, and Lead Time is 10 days, Flow Efficiency is 20%. (80% of the time was spent sitting in queues).

## 3. Reading Percentiles (Histograms)
Averages are easily skewed by outliers. Use frequency distribution histograms to read percentiles.
* **50th Percentile (Median):** Half of your tickets finish in this time or less.
* **85th Percentile (The SLE):** 85% of tickets finish in this time or less. Use this number to make mathematical, predictable delivery commitments to stakeholders.
* **95th Percentile:** Your absolute worst-case scenario buffer.

## 4. Native Control Chart Pitfalls
When calculating cycle time natively in Jira without plugins, beware:
* Jira calculates absolute elapsed time and does not natively exclude weekends or holidays.
* Jira defaults to grouping Lead Time and Cycle time together unless you explicitly deselect queue columns (like "To Do") in the chart configuration.
* Jira relies on rolling averages (the blue line), which mask dangerous systemic outliers.
