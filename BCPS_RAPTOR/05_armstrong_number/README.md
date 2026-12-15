# Armstrong Number

**Aim:** Develop a RAPTOR flowchart for armstrong number.

**Input assumptions:** Non-negative integers; supports any digit count within numeric precision.

## Flowchart

![Armstrong Number](flowchart.svg)

## RAPTOR build steps

Begin with the default Start and End symbols. Add the following symbols in order.

- Input: prompt `"Enter a non-negative integer:"`; variable `n`.
- Assignment: Set `temp` to `n`.
- Assignment: Set `digits` to `0`.
- Loop: exit condition `temp = 0`. Leave the section above the diamond empty; place these symbols **below** the diamond (No/repeat path):
  - Assignment: Set `digits` to `digits + 1`.
  - Assignment: Set `temp` to `floor(temp / 10)`.
- Selection: condition `digits = 0`.
  - Yes branch:
    - Assignment: Set `digits` to `1`.
  - No branch:
    - Leave empty.
- Assignment: Set `temp` to `n`.
- Assignment: Set `total` to `0`.
- Loop: exit condition `temp = 0`. Leave the section above the diamond empty; place these symbols **below** the diamond (No/repeat path):
  - Assignment: Set `digit` to `temp mod 10`.
  - Assignment: Set `total` to `total + digit ^ digits`.
  - Assignment: Set `temp` to `floor(temp / 10)`.
- Selection: condition `total = n`.
  - Yes branch:
    - Output: expression `"Armstrong number"` (end current line).
  - No branch:
    - Output: expression `"Not an Armstrong number"` (end current line).

Save as `05_armstrong_number.rap` and run in RAPTOR.

## Sample test (expected)

- Input: n = 153
- Output: Armstrong number
