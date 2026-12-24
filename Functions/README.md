# Python Functions - Quick Revision

This guide summarizes the function concepts in [4.1-functions.ipynb](4.1-functions.ipynb).

## Define and Call a Function

Use `def` to define a reusable block of code. Call it by writing its name followed by parentheses and any required arguments.

```python
def even_or_odd(number):
    if number % 2 == 0:
        print("The number is even")
    else:
        print("The number is odd")

even_or_odd(24)
```

## Parameters and Default Values

Parameters receive values passed to a function. A default value makes an argument optional.

```python
def add(a, b):
    return a + b

def greet(name="Guest"):
    print(f"Hello, {name}!")

print(add(2, 4))
greet()
greet("Krish")
```

## Variable-Length Arguments

- `*args` collects extra positional arguments into a tuple.
- `**kwargs` collects extra keyword arguments into a dictionary.
- Use both when a function needs to accept positional and named values.

```python
def print_details(*args, **kwargs):
    for value in args:
        print(value)
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_details(1, 2, name="Krish", age=32)
```

## Return Values

`return` sends a result back to the caller. A function can return multiple values; Python packs them into a tuple.

```python
def multiply(a, b):
    return a * b

def multiply_and_return_first(a, b):
    return a * b, a

product = multiply(2, 3)
product_and_first = multiply_and_return_first(2, 3)
# product_and_first is (6, 2)
```

Use `print()` to display a value; use `return` when the caller needs to use the result.
