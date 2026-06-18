# 7-Step Cycle Time Reduction Checklist

Use this diagnostic checklist to target systemic wait states and reduce your 85th percentile cycle time by up to 30%. 

## Phase 1: Expose the Queues
- [ ] **Map Explicit Wait States:** Audit your Jira board. If "In Testing" contains both tickets actively being tested *and* tickets waiting for a tester, split the column into "Ready for QA" and "In QA".
- [ ] **Track the Outliers:** Open the Jira Control Chart. Identify the highest dots (outliers) on the scatterplot and bring those specific tickets to the Retrospective for root-cause analysis.
- [ ] **Establish a Trend:** Ensure you have at least 3-4 sprints of data to prove whether your cycle time is currently rising (degrading) or falling.

## Phase 2: Restrict the System
- [ ] **Enforce WIP Limits:** Apply hard Work In Progress (WIP) limits to your active columns (e.g., "In Progress"). Force developers to finish open work before pulling new tickets from the backlog.
- [ ] **Shrink Batch Sizes:** During Backlog Refinement, ruthlessly slice large user stories into the smallest possible increments of independently releasable value.

## Phase 3: Eliminate Friction
- [ ] **Kill Handoffs:** Identify any workflow step that requires handing a ticket to an external team (e.g., external DBA or QA). Embed those skills into your cross-functional team to eliminate external queue times.
- [ ] **Implement Swarming:** Train the team to instantly use Jira's "Flag" feature when blocked. Establish a rule that the team must swarm and clear the blocker before starting any new development.
