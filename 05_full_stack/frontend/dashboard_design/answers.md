# Dashboard Design — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Who is the primary user of a dashboard and what decision must they make?

**Answer**  
Start by naming the single decision owner and the concrete action the dashboard triggers before choosing any chart. For example, in loan underwriting, the reviewer needs to decide which applications merit manual investigation right now, not admire aggregate approval volume. Dashboards built around vague "monitoring" goals devolve into cluttered KPI walls that force users to export data elsewhere.

## 2. How do you choose between a metric card, chart and table?

**Answer**  
Match the visualization to the user's cognitive task: use a metric card to surface one decisive headline number and its target or delta, a chart to expose trends, distributions, or anomalies over time, and a table to compare exact values across multiple attributes or trigger row-level actions. A common pitfall is cramming ten multi-series lines onto a chart when reviewers actually need a sortable table to pick the next case.

## 3. How do you display the denominator behind a percentage?

**Answer**  
Always pair a percentage with its numerator and sample size so reviewers can judge statistical reliability and scale at a glance—for example, `12% (60 of 500 applications)` instead of a bare `12%`. A 50% spike across 2 cases requires a completely different reaction than 50% across 2,000 cases. Displaying the base also surfaces silent filtering mistakes immediately when a denominator drops unexpectedly.

## 4. How would you distinguish no results, incomplete results and a failed request?

**Answer**  
Model them as three distinct UI states so users never mistake an outage for a quiet day. Show a clear empty state ("No applications match these filters") with a reset action for a successful zero-row query, a partial-data warning banner listing which source or window is missing when results are truncated or degraded, and an explicit error state with a retry button and request ID when fetching fails.

## 5. How should a dashboard indicate stale data?

**Answer**  
Display the last successful refresh timestamp (with timezone), the data coverage period, and the expected refresh cadence near the header. When age exceeds a defined freshness threshold, escalate with a visible warning banner and disable or flag high-stakes actions rather than silently showing outdated figures. Remember to distinguish "last fetched by the browser" from "last updated in the source warehouse," since polling a stale table changes nothing.

## 6. How would you keep filters synchronized across charts and tables?

**Answer**  
Maintain a single canonical filter state—ideally mirrored in URL query parameters for shareability and reload resilience—and derive every widget's API query, active-filter chips, and export link from that model. When users apply a filter, reset pagination to page 1 and clear incompatible selections cleanly. Avoid letting individual widgets hold private copies of shared filters, which quickly causes contradictory numbers on the same screen.

## 7. How would you prevent a previous response appearing under new filters?

**Answer**  
Track the active request with an incrementing sequence ID or a canonical filter snapshot and abort superseded fetches with `AbortController`. Before committing any response to state, verify it still matches the latest request ID or active filter signature, discarding late arrivals silently. This eliminates the classic race condition where a broad, slow query returns after a narrow, fast query and overwrites accurate results with stale data.

## 8. What should a drill-down preserve from the overview?

**Answer**  
Carry forward the exact time range, timezone, active filters, sorting context, and units/currency so the zoomed-in rows strictly sum to the headline number the user clicked. Provide a clear breadcrumb or back control that restores the overview's scroll position and filter state intact. Dropping a hidden filter during drill-down is one of the fastest ways to erode stakeholder trust in dashboard accuracy.

## 9. How would you present a risk score alongside the decision threshold?

**Answer**  
Display the numeric score, the active threshold, the comparison operator (for example, `≥ 0.72 → manual review`), and the resulting decision together, alongside an explicit label stating what the positive class means (such as probability of default within 90 days). Show the distance from the threshold—ideally on a linear marker bar—so reviewers immediately see borderline cases versus clear outliers.

## 10. How would you label a profit estimate calculated on historical data?

**Answer**  
Explicitly label it as an estimate—such as "Estimated holdout profit (backtest)"—rather than realized profit, and display the evaluation window, key assumptions (costs, approval rate, slippage), and the comparison baseline side by side. Adding a concise qualifier prevents executives from treating modeled projections as booked revenue. Where uncertainty is material, show a range or sensitivity interval rather than a single falsely precise figure.

## 11. How would you show a flagged outlier without implying the value is incorrect?

**Answer**  
Describe the anomaly factually relative to a named reference range—for example, "Flagged: 4.2× above 30-day median ($1,240)"—using neutral wording and a distinct icon rather than an error red X. Preserve and allow direct inspection of the raw record and any source metadata so reviewers can judge whether it is a data-entry error or a genuine high-value event.

## 12. What belongs in the mobile view of a wide dashboard?

**Answer**  
Lead with the critical decision summary, top KPIs, and urgent actions, keeping primary filters accessible inside a compact drawer or chip row. Replace dense multi-column charts with simpler stacked trends or summary callouts, and keep wide tables usable via pinned identifier columns, horizontal scrolling, or card-per-row disclosure. Defer secondary diagnostics behind progressive disclosure rather than shrinking desktop layouts to unreadable micro-text.

## 13. How would you reconcile an exported CSV with the totals shown on screen?

**Answer**  
Generate the export from the exact same query filters, inclusive/exclusive date boundaries, timezone, deduplication rules, and permission scope as the on-screen view. Reconcile both row counts and unrounded sums before formatting, and note in metadata whether displayed KPIs aggregate raw records or sum already-rounded values (which creates minor rounding drift). Including a brief filter summary or export timestamp makes stakeholder audits trivial.

## 14. How would you test whether a dashboard helps users make faster decisions?

**Answer**  
Run moderated task-based evaluations with representative users performing the same realistic decision scenarios before and after a redesign. Measure time-to-decision, decision accuracy, filter/click errors, and comprehension checks (asking users to state what a metric means and whether data is fresh) rather than relying on subjective satisfaction scores. A faster dashboard that leads users to the wrong conclusion is a net regression.
