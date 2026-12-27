CAPACITY DESK

Open capacity-desk-wizard.html directly in Chrome. The single-file wizard
works offline. In-app previews may not run its JavaScript.

Today -> Past -> Your plan. Five must-have answers; all other questions
can be skipped. Results are available at any time.

NEW BUYER INPUTS
- Current self-hosted token share.
- Active inference GPU-hours, excluding idle/rented time and training.
- Tasks per day, for context and tokens per task, not extra demand.
- Training GPUs per run and concurrent runs, as dedicated capacity.

Measured active hours replace the benchmark only when you confirm the
same model, GPU type, and token mix as your plan. The plan retains
existing self-hosted traffic first. Extra API traffic uses the benchmark.
Changing an existing model/GPU choice clears that confirmation.

Active-hour inference calculation:
GPU-hours / 720 hours per month * retained share of self-hosted work
* peak multiple / operating utilization.

Benchmark and measured GPU needs are combined, rounded to full model
copies, then given one spare copy (unless disabled). Dedicated training
GPUs are added afterward. Compatible reserved GPUs offset the total
until their reservation expires. Training capacity stays constant in
the historical reconstruction and simple growth outlook.

RESULTS
- Token mix versus estimated GPU work.
- Inference / spare / training capacity breakdown.
- Benchmark-only GPU comparison, not an equal-price or equal-quality offer.
- Historical capacity and the existing simple 12-month trend.
- Capacity brief, with browser Print / Save as PDF.

No email is generated or sent. Answers are held in page memory and clear
on reload. Copy summary copies text to your clipboard only when clicked.
No external libraries, analytics, storage, or background network calls.
Source links open external pages only if clicked.

LIMITATIONS
Indicative throughput sizing only. A cached token is assumed to take
10% of uncached input work, not measured from API discounts. Linear
token conversion uses a 20k-input / 2k-output benchmark request shape.
Actual prefill/decode costs, response times, model quality, training
memory/topology, rack granularity, and available power need validation.
B300/GB300 throughput is scaled, with no validated error range.
Power uses system-rated load and excludes external cluster networking.

Rollouts, task-level growth, and efficiency improvements are not modeled
yet. The Outlook is a simple trend, not a workload forecast.

capacity-desk-preview.html is the older calculator, kept for reference.
