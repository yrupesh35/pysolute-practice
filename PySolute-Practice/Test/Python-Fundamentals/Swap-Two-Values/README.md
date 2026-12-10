# Swap two values

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Variables and data types |
| **Stage** | Python fundamentals |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Write `swap(a, b)` that returns a **tuple** with the two values swapped: `swap(1, 2)` returns `(2, 1)`.

## Approach

`return b, a` builds the tuple `(b, a)`. Python packs comma-separated values into a tuple automatically.

## Complexity

- Time: `O(1)`
- Space: `O(1)`

## Solution

```python
def swap(a , b):
    a , b = b , a
    return a , b
```
