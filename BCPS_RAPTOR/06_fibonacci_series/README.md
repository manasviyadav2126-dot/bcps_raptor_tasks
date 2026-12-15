# Fibonacci Series

**Aim:** Develop a RAPTOR flowchart for fibonacci series.

**Input assumptions:** Non-negative integer term count; starts at zero.

## Flowchart

![Fibonacci Series](flowchart.svg)

## RAPTOR build steps

Begin with the default Start and End symbols. Add the following symbols in order.

- Input: prompt `"Enter number of terms:"`; variable `n`.
- Assignment: Set `a` to `0`.
- Assignment: Set `b` to `1`.
- Assignment: Set `i` to `0`.
- Loop: exit condition `i >= n`. Leave the section above the diamond empty; place these symbols **below** the diamond (No/repeat path):
  - Output: expression `a` (end current line).
  - Assignment: Set `next_term` to `a + b`.
  - Assignment: Set `a` to `b`.
  - Assignment: Set `b` to `next_term`.
  - Assignment: Set `i` to `i + 1`.

Save as `06_fibonacci_series.rap` and run in RAPTOR.

## Sample test (expected)

- Input: n = 7
- Output: 0, 1, 1, 2, 3, 5, 8 (one per line)
