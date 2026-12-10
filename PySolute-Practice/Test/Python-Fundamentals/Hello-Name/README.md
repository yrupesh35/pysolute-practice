# Hello, name

> Solved with PySolute — *From Zero to Engineering Confidence.*

| | |
|---|---|
| **Topic** | Variables and data types |
| **Stage** | Python fundamentals |
| **Difficulty** | Beginner |
| **Python version** | 3.14.10 |

## Question

Read a name and print `Hello, <name>!`.

## Approach

`input()` returns a string; an f-string inserts it into the message.

## Complexity

- Time: `O(n)`
- Space: `O(1)`

## Solution

```python
# Read the input with input() and print the answer.
name = str(input())
print (f"Hello, {name}!")
```
