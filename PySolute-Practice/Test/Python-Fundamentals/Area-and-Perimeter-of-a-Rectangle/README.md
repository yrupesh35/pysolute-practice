# Area and perimeter of a rectangle

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Variables and data types |
| **Stage** | Python fundamentals |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Return a tuple `(area, perimeter)` for a rectangle with the given `length` and `width`.

## Approach

Store intermediate results in well-named variables, then return them together.

## Complexity

- Time: `O(n)`
- Space: `O(1)`

## Solution

```python
def rectangle(length, width):
    area = length*width
    perimeter = 2*(length+width)
    return(area, perimeter)
```
