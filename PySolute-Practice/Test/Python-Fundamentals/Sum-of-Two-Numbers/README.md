# Sum of two numbers

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Variables and data types |
| **Stage** | Python fundamentals |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Read two integers on separate lines and print their sum.

## Approach

Convert each input with `int()` before adding, or you'd join two strings.

## Complexity

- Time: `O(n)`
- Space: `O(1)`

## Solution

```python
# Read the input with input() and print the answer.
a = int(input())
b = int(input())
print(a+b)
```
