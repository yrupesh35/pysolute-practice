# Change a variable's value

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Variables and data types |
| **Stage** | Python fundamentals |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Set `score = 10`, then add 5 to it with `score = score + 5` (or `+=`), then print `score`.

## Approach

The right side is worked out first (10 + 5), then the result is stored back in `score`.

## Complexity

- Time: `O(1)`
- Space: `O(1)`

## Solution

```python
# Read the input with input() and print the answer.
score = 10
score += 5
print(score)
```
