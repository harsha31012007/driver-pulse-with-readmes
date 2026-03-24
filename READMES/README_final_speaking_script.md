# Driver Pulse Final Speaking Script (One Page)

Use this as the exact speaking script for the 5-minute final round.
Equal split: each member speaks about 1 minute 40 seconds.

## Member 1 (0:00 to 1:40) - Problem + Why This Matters
Spoken lines:
"Hi judges. We built Driver Pulse for drivers like Alex, who work long hours but still struggle with one big gap: there is no single tool that clearly connects driving behavior, safety risk, and earnings outcomes."

"Today, data exists in pieces. One app shows trips, another shows earnings, and unsafe moments are often discovered too late. That means drivers cannot quickly self-correct during the week."

"Driver Pulse solves this by combining trip data, accelerometer signals, and audio patterns into one practical intelligence layer. We turn raw signals into clear events, confidence scores, safety indicators, and actionable recommendations."

"In the next few minutes, we will show a working product and a fully traceable flow from raw event detection to dashboard insights."

Handoff line:
"I’ll now hand over to show the live product chain."

Show on screen:
1. Problem slide
2. Alex persona slide
3. One simple pipeline visual
4. Quick point to one row in [outputs/flagged_moments.csv](outputs/flagged_moments.csv)

---

## Member 2 (1:40 to 3:20) - Product Walkthrough + Traceability
Spoken lines:
"Here is the working flow. First, we ingest and clean data. Then we detect events from sensor streams, fuse confidence across signals, and generate trip-level summaries with recommendations."

"Let me show one traceable example. A harsh braking pattern appears in sensor data, the system validates it with cross-signal confidence, and that event is reflected in trip summary metrics and recommendation text."

"Now you can see the output row in flagged events and the linked result in trip summaries, including stress score and safety rating."

"Finally, in the dashboard, the same logic appears as driver-facing insights: performance trend, detected events, and recommended next actions."

Handoff line:
"You saw the complete data-to-insight path. Now let’s close with impact, limitations, and what comes next."

Show on screen:
1. [outputs/flagged_moments.csv](outputs/flagged_moments.csv) one event row
2. [outputs/trip_summaries.csv](outputs/trip_summaries.csv) linked summary row
3. Dashboard home
4. Performance analysis page
5. Driver details page

---

## Member 3 (3:20 to 5:00) - Impact + Limitation + Close
Spoken lines:
"If Driver Pulse ships, Alex gets three direct benefits: better safety awareness, better earnings consistency, and faster decision-making during the week."

"What changes practically? Unsafe patterns are visible earlier, earnings trends are easier to act on, and recommendations are specific instead of generic."

"Our weakest point today is that this version is batch-first and still uses rule-based thresholds in parts of the pipeline. We are calling that out clearly."

"Our next step is real-time alerting and adaptive personalization by driver context and city patterns."

"Driver Pulse is not only analytics. It is a practical co-pilot for safer and smarter earning decisions. Thank you."

Show on screen:
1. Before vs after impact slide
2. Outcomes slide
3. Limitations and roadmap slide
4. Final thank-you slide

---

## Timing Guardrails
1. Member 1 stop by 1:40
2. Member 2 stop by 3:20
3. Member 3 stop by 5:00
4. Internal rehearsal target: finish by 4:45

## Delivery Tips
1. One laptop controller only
2. One sentence handoff only
3. If interrupted by time, skip detail not product proof
4. Keep eye contact during close