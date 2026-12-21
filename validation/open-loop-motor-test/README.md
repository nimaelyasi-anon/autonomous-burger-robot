# Open-loop motor velocity test

Original Group 7 measurements from the Firmware / Open Loop Velocity Data folder.

**Recorded test condition:** PWM = 150; command step at 1.0 s; nominal duration 10.0 s (source test README).

![Recorded velocity response of two motors](velocity-response.png)

| Metric | Motor 1 | Motor 2 |
|---|---:|---:|
| Samples | 397 | 393 |
| Last timestamp (s) | 9.9951 | 9.9763 |
| Median logged velocity, 2–9 s | 1,143 | 1,270 |
| Peak logged velocity | 1,200 | 1,319 |

The recorded velocity fields do not have documented engineering units in the supplied data. These numbers are reported in the source units; do not interpret them as RPM or physical linear speed. The plots illustrate distinct motor responses at the documented open-loop command; they do not establish closed-loop tracking accuracy, mechanical efficiency or repeatability across trials.

Raw data: [Motor 1](motor1_test_data.csv) · [Motor 2](motor2_test_data.csv). No smoothing or invented points were added; the graph connects the recorded samples.

Both CSV files are unchanged from the original team logs. The plot and descriptive statistics were generated for this portfolio.
