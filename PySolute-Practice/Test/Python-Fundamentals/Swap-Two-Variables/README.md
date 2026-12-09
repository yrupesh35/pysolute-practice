# Swap two variables

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Variables and data types |
| **Stage** | Python fundamentals |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Given `a = 3` and `b = 8`, swap their values, then print `a` and `b` on one line separated by a space (`8 3`).

## Approach

`a, b = b, a` builds the pair (8, 3) first, then unpacks it into a and b.

## Complexity

- Time: `O(1)`
- Space: `O(1)`

## Solution

```python
# Read the input with input() and print the answer.
a = 3
b = 8
a , b = b , a
print(a , b)
```
