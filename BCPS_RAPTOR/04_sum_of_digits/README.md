# Sum of Digits

**Aim:** Develop a RAPTOR flowchart for sum of digits.

**Input assumptions:** Non-negative integers, including zero.

## Flowchart

![Sum of Digits](flowchart.svg)

## RAPTOR build steps

Begin with the default Start and End symbols. Add the following symbols in order.

- Input: prompt `"Enter a non-negative integer:"`; variable `n`.
- Assignment: Set `total` to `0`.
- Loop: exit condition `n = 0`. Leave the section above the diamond empty; place these symbols **below** the diamond (No/repeat path):
  - Assignment: Set `digit` to `n mod 10`.
  - Assignment: Set `total` to `total + digit`.
  - Assignment: Set `n` to `floor(n / 10)`.
- Output: expression `total` (end current line).

Save as `04_sum_of_digits.rap` and run in RAPTOR.

## Sample test (expected)

- Input: n = 1234
- Output: 10
