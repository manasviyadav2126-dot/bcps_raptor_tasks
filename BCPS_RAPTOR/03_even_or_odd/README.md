# Even or Odd

**Aim:** Develop a RAPTOR flowchart for even or odd.

**Input assumptions:** Any integer.

## Flowchart

![Even or Odd](flowchart.svg)

## RAPTOR build steps

Begin with the default Start and End symbols. Add the following symbols in order.

- Input: prompt `"Enter an integer:"`; variable `n`.
- Selection: condition `n mod 2 = 0`.
  - Yes branch:
    - Output: expression `"Even"` (end current line).
  - No branch:
    - Output: expression `"Odd"` (end current line).

Save as `03_even_or_odd.rap` and run in RAPTOR.

## Sample test (expected)

- Input: n = 7
- Output: Odd
