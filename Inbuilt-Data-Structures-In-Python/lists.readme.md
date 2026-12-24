# Python List Operations - Quick Revision

Lists are ordered, mutable collections. They can contain duplicate values and items of different data types.

Notebook reference: [3.1-Lists.ipynb](../3.1-Lists.ipynb)

For practical applications, see [3.1.1-ListExamples.ipynb](3.1.1-ListExamples.ipynb), with examples for to-do lists, student grades, inventory, and user feedback.

## Creating Lists

```python
empty_list = []
names = ["Krish", "Jack", "Jacob", 1, 2, 3]
mixed_list = [1, "Hello", 3.14, True]
```

## Accessing Elements

Lists use zero-based indexing. Negative indexes count backward from the end.

```python
fruits = ["apple", "banana", "cherry", "kiwi", "guava"]

print(fruits[0])   # "apple"
print(fruits[2])   # "cherry"
print(fruits[-1])  # "guava"
```

## Slicing

Use `list[start:stop:step]`. The `stop` index is excluded; omitted values default to the beginning, end, or a step of `1`.

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

numbers[2:5]   # [3, 4, 5]
numbers[:5]    # [1, 2, 3, 4, 5]
numbers[5:]    # [6, 7, 8, 9, 10]
numbers[::2]   # [1, 3, 5, 7, 9]
numbers[::3]   # [1, 4, 7, 10]
numbers[::-1]  # [10, 9, 8, ..., 1] (reversed)
numbers[::-2]  # [10, 8, 6, 4, 2]
```

## Modifying Lists

```python
fruits = ["apple", "banana", "cherry", "kiwi", "guava"]

fruits[1] = "watermelon"              # Replace one element
fruits[1:] = ["pear", "orange"]       # Replace a slice with an iterable
```

Slice assignment replaces the selected range with the iterable's elements. For example, assigning `"watermelon"` directly to `fruits[1:]` inserts its individual characters into the list.

## List Methods

```python
fruits = ["apple", "banana", "banana", "cherry", "kiwi", "guava"]

fruits.append("orange")    # Add one item to the end
fruits.insert(1, "pear")   # Insert at an index
index = fruits.index("cherry")  # Index of the first matching value
count = fruits.count("banana")  # Number of matching values
fruits.remove("banana")    # Remove the first matching value
last_fruit = fruits.pop()  # Remove and return the last item

fruits.sort()     # Sort in ascending order (in place)
fruits.reverse()  # Reverse the current order (in place)
fruits.clear()    # Remove all items
```

`remove()` and `index()` raise `ValueError` if the value is not present. `pop()` without an index removes the last item and raises `IndexError` if the list is empty.

## Iterating Over Lists

```python
numbers = [1, 2, 3]

for number in numbers:
    print(number)

for index, number in enumerate(numbers):
    print(index, number)
```

Use `enumerate()` to iterate over both each item's index and its value.

## List Comprehensions

Basic form: `[expression for item in iterable]`

```python
squares = [number**2 for number in range(10)]
even_numbers = [number for number in range(10) if number % 2 == 0]
lengths = [len(word) for word in ["hello", "world", "python"]]
```

Nested form: `[expression for item1 in iterable1 for item2 in iterable2]`

```python
numbers = [1, 2]
letters = ["a", "b"]
pairs = [[number, letter] for number in numbers for letter in letters]
# [[1, "a"], [1, "b"], [2, "a"], [2, "b"]]
```

The comprehension's `for` clauses run from left to right; the example pairs every number with every letter.
