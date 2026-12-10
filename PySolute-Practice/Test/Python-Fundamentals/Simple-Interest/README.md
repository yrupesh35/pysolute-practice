# Simple interest

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Variables and data types |
| **Stage** | Python fundamentals |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Return the simple interest for `principal`, `rate` (% per year) and `years`, rounded to 2 decimals.

## Approach

SI = P × R × T / 100.

## Complexity

- Time: `O(n)`
- Space: `O(1)`

## Solution

```python
def simple_interest(principal, rate, years):
    simple_interest = (principal * rate * years) / 100
    return(simple_interest)
    pass
```
