# Factorial Function

A recursive implementation of the factorial function in Python.

## Features

- Handles 0 correctly (`0! = 1`)
- Raises a clear error for negative numbers
- No external dependencies

## Usage

```python
def factorial(n):
    if n < 0:
        raise ValueError("Factorial is not defined for negative numbers")
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

print("-------------------------------------")
print(f"Factorial of 4 is: {factorial(4)}")
print(f"Factorial of 0 is: {factorial(0)}")
print(f"Factorial of 5 is: {factorial(5)}")
