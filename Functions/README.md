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

## Practical Function Examples

See [4.2-examplesfunctions.ipynb](4.2-examplesfunctions.ipynb) for functions applied to common tasks:

- **Temperature conversion:** use `if`/`elif` branches to convert Celsius and Fahrenheit.
- **Password strength:** combine `len()`, `any()`, string checks such as `.isdigit()` and `.islower()`, and character membership tests.
- **Shopping cart total:** loop through a list of item dictionaries and accumulate each item's price multiplied by its quantity.
- **Palindrome check:** normalize text with `.lower()` and `.replace()`, then compare it with its reverse using slicing.
- **Factorial:** use recursion with a base case to stop the recursive calls.
- **Word frequency:** read a file with `with open()`, split and normalize words with `.lower()` and `.strip()`, and count them in a dictionary using `.get()`.
- **Email validation:** use `re.match()` with a regular expression to check an address's format.
