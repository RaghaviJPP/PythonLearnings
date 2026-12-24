# Python Set Operations - Quick Revision

Sets store only unique values. They are unordered, do not allow duplicate elements, and are useful for membership tests and mathematical set operations.

Notebook reference: [3.3-Sets.ipynb](3.3-Sets.ipynb)

## Creating Sets

```python
my_set = {1, 2, 3, 4, 5}

# Create an empty set ({} creates a dictionary)
my_empty_set = set()

# Create a set from a list
my_set = set([1, 2, 3, 4, 5, 6])

# Duplicate values are removed
my_empty_set = set([1, 2, 3, 6, 5, 4, 5, 6])
print(my_empty_set)  # {1, 2, 3, 4, 5, 6}
```

## Adding and Removing Elements

```python
my_set = {1, 2, 3, 4, 5, 6}

my_set.add(7)       # Add one element
my_set.add(7)       # Adding an existing element has no effect

my_set.remove(3)    # Removes 3; raises KeyError if 3 is missing
my_set.discard(11)  # Removes 11 if present; does nothing if missing

removed = my_set.pop()  # Removes and returns an arbitrary element

my_set.clear()      # Removes all elements
print(my_set)       # set()
```

### `remove()` vs `discard()`

| Method | If the element is present | If the element is missing |
|---|---|---|
| `remove()` | Removes it | Raises `KeyError` |
| `discard()` | Removes it | Does nothing |
| `pop()` | Removes and returns an arbitrary element | Raises `KeyError` on an empty set |
| `clear()` | Removes all elements | No effect |

## Membership Test

```python
my_set = {1, 2, 3, 4, 5}

print(3 in my_set)   # True
print(10 in my_set)  # False
```

## Mathematical Set Operations

```python
set1 = {1, 2, 3, 4, 5, 6}
set2 = {4, 5, 6, 7, 8, 9}
```

### Union

Returns all elements from both sets.

```python
union_set = set1.union(set2)
print(union_set)  # {1, 2, 3, 4, 5, 6, 7, 8, 9}
```

### Intersection

Returns elements present in both sets.

```python
intersection_set = set1.intersection(set2)
print(intersection_set)  # {4, 5, 6}

set1.intersection_update(set2)
print(set1)  # {4, 5, 6}
```

`intersection_update()` updates `set1` in place instead of returning a new set.

### Difference

Returns elements in the first set that are not in the second set.

```python
set1 = {1, 2, 3, 4, 5, 6}
set2 = {4, 5, 6, 7, 8, 9}

print(set1.difference(set2))  # {1, 2, 3}
print(set2.difference(set1))  # {7, 8, 9}
```

### Symmetric Difference

Returns elements found in exactly one of the two sets.

```python
set1.symmetric_difference(set2)
# {1, 2, 3, 7, 8, 9}
```

## Set Relationship Methods

```python
set1 = {1, 2, 3, 4, 5}
set2 = {3, 4, 5}

print(set1.issubset(set2))   # False
print(set1.issuperset(set2)) # True
```

- `set1.issubset(set2)` returns `True` if every element in `set1` is in `set2`.
- `set1.issuperset(set2)` returns `True` if `set1` contains every element in `set2`.

## Useful Built-in Operations

```python
lst = [1, 2, 2, 3, 4, 4, 5]
unique_values = set(lst)
print(unique_values)  # {1, 2, 3, 4, 5}

text = "In this tutorial we are discussing about sets"
words = text.split()
unique_words = set(words)

print(unique_words)
print(len(unique_words))
```

- `set(iterable)` creates a set from another iterable and removes duplicates.
- `len(set)` returns the number of unique elements.