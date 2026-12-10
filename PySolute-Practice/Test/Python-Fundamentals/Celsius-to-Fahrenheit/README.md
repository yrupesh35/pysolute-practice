# Celsius to Fahrenheit

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Variables and data types |
| **Stage** | Python fundamentals |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Return the temperature in Fahrenheit for `c` degrees Celsius.

## Approach

F = C × 9/5 + 32.

## Complexity

- Time: `O(n)`
- Space: `O(1)`

## Solution

```python
def to_fahrenheit(c):
    to_fahrenheit = (c * 9/5) + 32
    return (to_fahrenheit)
    pass
```
