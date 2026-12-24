# Python Control Flow - Quick Revision

This folder introduces conditional statements and loops through practical examples.

Notebooks:

- [Conditional Statements](Conditionalstatements.ipynb)
- [Loops](Loops.ipynb)

## `if`, `elif`, and `else`

Use conditions to choose which block of code runs. Conditions are checked in order; at most one matching branch runs.

```python
age = 17

if age < 13:
    print("Child")
elif age < 18:
    print("Teenager")
else:
    print("Adult")
```

Start each conditional block with a colon and indent its body consistently.

## Nested Conditions

An `if` or `else` block can contain another conditional. The notebook uses this to check whether a positive number is even or odd:

```python
number = 8

if number > 0:
    if number % 2 == 0:
        print("Positive and even")
    else:
        print("Positive and odd")
else:
    print("Zero or negative")
```

## Examples in the Notebook

- Check voting eligibility and categorize ages.
- Classify a number as positive/even/odd or zero/negative.
- Determine whether a year is a leap year.
- Choose a calculator operation and handle division by zero or an invalid operation.
- Calculate a ticket price using age and student status.
- Calculate an employee bonus using performance rating and years of service.
- Check a username and password using nested conditions.

## `for` Loops

Use a `for` loop to iterate over a sequence or a `range`. The `stop` value in `range(start, stop, step)` is excluded.

```python
for number in range(1, 6):
    print(number)  # 1 through 5

for character in "Python":
    print(character)
```

## `while` Loops

A `while` loop repeats while its condition is true. Update the state used in the condition to avoid an unintended infinite loop.

```python
count = 0
while count < 5:
    print(count)
    count += 1
```

## Loop Control Statements

- `break` exits the nearest loop.
- `continue` skips to the next iteration.
- `pass` does nothing; it can act as a placeholder where a statement is required.

```python
for number in range(10):
    if number == 5:
        break
    if number % 2 == 0:
        continue
    print(number)
```

## Nested Loops and Examples

A nested loop runs its inner loop for each iteration of its outer loop. The loops notebook demonstrates nested iteration, summing the first `n` natural numbers using both `for` and `while`, and finding prime numbers using a nested loop and `for ... else`.
