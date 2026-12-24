# Python Basics - Quick Revision

This guide summarizes the introductory notebooks in this folder.

## [1.0 - Python Basics](1.0-basic.ipynb)

Covers Python syntax and semantics, including:

- Comments, case sensitivity, and indentation
- Line continuation and multiple statements on one line
- Variable assignment and basic type inference
- Common syntax and name errors

```python
age = 32
if age > 30:
    print(age)
```

## [1.1 - Variables](1.1-Variables.ipynb)

Covers variable assignment, naming conventions, dynamic typing, type checking and conversion, and reading input.

```python
age = 25
age_text = str(age)
age_number = int(age_text)

print(type(age), type(age_text))
```

The notebook also demonstrates reading numeric input and using variables in a simple calculator. Conversions require compatible values; for example, `int("Krish")` raises a `ValueError`.

## [1.2 - Data Types](1.2-Datatypes.ipynb)

Introduces the basic types `int`, `float`, `str`, and `bool`, and surveys collection types: lists, tuples, sets, and dictionaries. It demonstrates checking values with `type()` and converting a number to text before concatenating it with a string.

```python
age = 35              # int
height = 5.11         # float
name = "Krish"        # str
is_student = True     # bool

message = "Hello" + str(age)
```

## [1.3 - Operators](1.3-operators.ipynb)

Covers arithmetic, comparison, and logical operators.

| Category | Operators |
|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `//`, `%`, `**` |
| Comparison | `==`, `!=`, `>`, `<`, `>=`, `<=` |
| Logical | `and`, `or`, `not` |

```python
a, b = 10, 5

print(a / b)   # 2.0
print(a // b)  # 2
print(a % b)   # 0
print(a ** b)  # 100000
print(a > b)   # True
```

The notebook also applies these operators in a simple calculator.
