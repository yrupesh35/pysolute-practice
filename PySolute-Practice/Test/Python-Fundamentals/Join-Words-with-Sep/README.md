# Join words with sep

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Your first program: print, comments and indentation |
| **Stage** | Programming from absolute zero |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Use a single `print()` with the values `2026`, `12` and `06` and the `sep` argument so the output is `2026-12-06`.

## Approach

`print(a, b, c)` puts a space between values by default; `sep` changes that separator.

## Complexity

- Time: `O(1)`
- Space: `O(1)`

## Solution

```python
# Read the input with input() and print the answer.
print("2026", "12", "06", sep="-")
```
