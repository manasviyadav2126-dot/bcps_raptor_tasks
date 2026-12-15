# Simple Interest

**Aim:** Develop a RAPTOR flowchart for simple interest.

**Input assumptions:** Rate is a percentage and time is in years.

## Flowchart

![Simple Interest](flowchart.svg)

## RAPTOR build steps

Begin with the default Start and End symbols. Add the following symbols in order.

- Input: prompt `"Enter principal amount:"`; variable `principal`.
- Input: prompt `"Enter annual interest rate (%):"`; variable `rate`.
- Input: prompt `"Enter time in years:"`; variable `time`.
- Assignment: Set `interest` to `(principal * rate * time) / 100`.
- Output: expression `interest` (end current line).

Save as `02_simple_interest.rap` and run in RAPTOR.

## Sample test (expected)

- Input: principal = 1000, rate = 5, time = 2
- Output: 100
