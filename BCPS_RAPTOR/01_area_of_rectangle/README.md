# Area of a Rectangle

**Aim:** Develop a RAPTOR flowchart for area of a rectangle.

**Input assumptions:** Non-negative dimensions.

## Flowchart

![Area of a Rectangle](flowchart.svg)

## RAPTOR build steps

Begin with the default Start and End symbols. Add the following symbols in order.

- Input: prompt `"Enter length:"`; variable `length`.
- Input: prompt `"Enter breadth:"`; variable `breadth`.
- Assignment: Set `area` to `length * breadth`.
- Output: expression `area` (end current line).

Save as `01_area_of_rectangle.rap` and run in RAPTOR.

## Sample test (expected)

- Input: length = 10, breadth = 5
- Output: 50
