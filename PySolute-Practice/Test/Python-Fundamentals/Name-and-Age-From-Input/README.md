# Name and age from input

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Variables and data types |
| **Stage** | Python fundamentals |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Read a name (first line) and an age (second line) with `input()`, then print `<name> is <age> years old`.

## Approach

Each `input()` reads one line. The age stays text here, which is fine because we only print it.

## Complexity

- Time: `O(1)`
- Space: `O(1)`

## Solution

```python
# Read the input with input() and print the answer.
name = str(input())
age = int(input())
print(f"{name} is {age} years old")
```
