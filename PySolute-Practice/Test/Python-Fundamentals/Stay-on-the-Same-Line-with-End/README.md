# Stay on the same line with end

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Your first program: print, comments and indentation |
| **Stage** | Programming from absolute zero |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Print `Loading` and then `...` using two `print()` calls, so the output is the single line `Loading...`.

## Approach

`end` is what print adds after the text; it's a newline by default. `end=""` keeps the cursor on the same line.

## Complexity

- Time: `O(1)`
- Space: `O(1)`

## Solution

```python
# Read the input with input() and print the answer.
print("Loading...", end="")
```
