# Validation and evidence

This document separates **visual observations**, **team-reported tests**, **design targets**, and **unverified metrics**. Neither a short edited reel nor the final report alone is a complete statistical validation data set.

| Requirement / risk | Available evidence | Status / limit |
|---|---|---|
| Wait / start in response to signal | IMG_5528 from 0 to 14 s: green signal appears; robot begins moving. Report describes red/green vision/FSM tests. | Visual demonstration; no latency or classification-accuracy metric. |
| Station positioning and pickup | IMG_5527 and IMG_5546: robot approaches ingredient table and actuates mechanism; disk visible in container. | Visual demonstration of handling; no per-pick success rate. |
| Retain components during transport | IMG_5546 shows visible carried component during station sequence; report describes grip-retention and drop tests. | Visual and team-reported testing; drop height and repetitions unavailable. |
| Ramp/course traversal | IMG_5524 from 105 to 122 s: robot crosses ramp; 145 to 168 s: maneuvers through cone field. | Visual demonstration; no measured collision count or path-error statistics. |
| Customer-zone approach | IMG_5524 193–203 and 215–225 s: robot travels near marked customer station. Report describes customer identification and deposition mission testing. | Approach visible; successful final release and correct matching not established from the edited excerpt. |
| Motion-control friction / deadband | Report Section 4.1 documents PWM values near 100 (starting) and 90 (moving), and PI retune. | Approximate team-reported measurements; raw deadband/PI comparison traces not available; [separate open-loop motor traces](../validation/open-loop-motor-test/) were recovered. |
| Localization and obstacle avoidance | Report describes LiDAR/map comparison and waypoint tests; visual navigation footage. | Qualitative; pose tolerance and ~350 mm repulsion are design parameters, not demonstrated performance metrics. |
| Switch-based homing / stop | Report Sections 6–7 describe physical contact/homing and claw switch used to stop closure. | Team-reported behavior; no time-series switch state or overtravel test log. |
| Energy budget | Report Section 3.1 provides component estimate of 96.5 W and 12 V/3 Ah battery. | Analytical estimate only; no current log or measured battery runtime. |
| Full mission completion | Report describes integrated mission tests and sequence. | No repeat-run denominator, mission timing, intervention log or validated competition ranking available. |

## Recovered test data

The original [open-loop motor test CSVs and plot](../validation/open-loop-motor-test/) document 790 samples across two runs at PWM 150, with a 1 s command step. Velocity units were not documented. The traces establish recorded motor response, not a controlled before/after PI tuning comparison.

## What would establish repeatability?

A future validation run or archived data recovery should record the following. The table is a proposed test protocol, not an assertion that these tests were performed to this exact plan.

| Test | Method | Record |
|---|---|---|
| Limit-switch and homing repeatability | Cycle lift and gripper through relevant extremes in bench test | Command, switch edge, stop time, position error, unexpected stalls |
| Serial hardware integration | Send legal commands, monitor firmware acknowledgement and observable response; test safe timeout behavior | Command ID, transmitted/received bytes, acknowledgement latency, response, timeout |
| Grip retention | Repeat each disk type/stack height with offset and ramp transport | Trials, successes, offset, disk type, releases/drops |
| Velocity control | Step commands from rest and while moving; compare compensated and uncompensated versions if available | Time-series command, encoder response, rise time, overshoot, steady-state error |
| Localization | Repeat known waypoint routes from varied starts, with independent reference measurement | Position/heading error, route, collisions, start pose, lighting |
| Full mission | Preserve unedited recordings; run identical course multiple times | Run IDs, completion state, elapsed time, interventions, collisions, pickup count, correct customer |
| Power | Log battery voltage/current and rail behavior during drive, lift and grip | Minimum rail voltage, peak current, average power, Wh used |

A practical run log template is included as [run-log-template.csv](run-log-template.csv). It is intentionally empty rather than populated with invented results.

## Sources

- Group 7, [*MAE 162E Capstone Final Report*, technical sections](MAE-162E-Technical-Report.pdf), 2026: requirements (Sections 1–2), power and control (Sections 3–4), software and integration (Sections 5–6), tests and limitations (Section 7).
- User-provided demonstration recordings (IMG_5524, IMG_5527, IMG_5528, IMG_5546); see [edit log](demo-edit-log.md).
- Original team code: [Project-NUEVO](https://github.com/jkep-chun/Project-NUEVO).

The original recordings remain separate source materials. The technical sections of the report are included; internal course assessment is omitted from the public copy.
