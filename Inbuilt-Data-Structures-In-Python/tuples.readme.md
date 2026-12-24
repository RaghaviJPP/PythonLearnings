# Python Tuple Operations - Quick Revision

Tuples are ordered collections that are immutable: once created, their elements cannot be reassigned. They can contain values of different types.

Notebook reference: [3.2-Tuples.ipynb](3.2-Tuples.ipynb)

## Creating Tuples

```python
empty_tuple = ()
another_empty_tuple = tuple()
numbers = (1, 2, 3, 4, 5, 6)
mixed_tuple = (1, "Hello World", 3.14, True)

# Convert between lists and tuples
tuple_from_list = tuple([1, 2, 3])
list_from_tuple = list((1, 2, 3))

# A one-element tuple needs a trailing comma
single_item = (42,)
```

## Accessing and Slicing

Tuples use zero-based indexing, support negative indexes, and can be sliced like lists. The slice's stop index is excluded.

```python
numbers = (1, 2, 3, 4, 5, 6)

numbers[2]    # 3
numbers[-1]   # 6
numbers[0:4]  # (1, 2, 3, 4)
numbers[::-1] # (6, 5, 4, 3, 2, 1)
```

## Tuple Operations

```python
first = (1, 2, 3)
second = ("a", "b")

first + second  # (1, 2, 3, "a", "b")
second * 3      # ("a", "b", "a", "b", "a", "b")
```

`+` concatenates tuples, and `*` repeats their elements. Both operations produce a new tuple.

## Immutability

Tuple items cannot be assigned to or removed after creation. Attempting item assignment raises `TypeError`.

```python
numbers = (1, 2, 3)
numbers[1] = 10  # TypeError
```

Use a list when you need to change the collection. Convert a tuple to a list, modify it, and convert it back if needed.

## Tuple Methods

Tuples provide two methods:

```python
values = (1, 2, 1, 3)

values.count(1)  # 2
values.index(3)  # 3
```

- `count(value)` returns the number of occurrences.
- `index(value)` returns the first matching index; it raises `ValueError` if the value is absent.

## Packing and Unpacking

Packing collects comma-separated values into a tuple. Unpacking assigns tuple values to variables.

```python
packed = 1, "Hello", 3.14
a, b, c = packed

numbers = (1, 2, 3, 4, 5, 6)
first, *middle, last = numbers
# first == 1, middle == [2, 3, 4, 5], last == 6
```

The number of unpacked values must match the tuple length, except where a starred target collects the remaining values into a list.

## Nested Tuples

Tuples can contain other tuples. Use multiple indexes to access nested values and nested loops to iterate through them.

```python
nested = ((1, 2, 3), ("a", "b", "c"), (True, False))

nested[0]      # (1, 2, 3)
nested[1][2]   # "c"

for group in nested:
    for item in group:
        print(item)
```
