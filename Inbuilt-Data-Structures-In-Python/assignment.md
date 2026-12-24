# Python Data Structures Assignment

## 1. Lists and Tuples

**Question:** Explain the key differences between lists and tuples in Python. Provide examples of scenarios where you would choose one over the other.

**Answer:** Lists are mutable, meaning their elements can be changed after creation. Tuples are immutable. Lists are suitable for dynamic collections that need modification, like a to-do list. Tuples are better for fixed collections, like coordinates or database records, because they help ensure data integrity. Tuples can also be slightly more performant for read operations due to their immutability.

## 2. Removing Duplicates with a Set

**Question:** Write a Python function that takes a list of numbers and returns a new list containing only the unique elements, using sets.

**Answer:**

```python
def get_unique_numbers(numbers):
    return list(set(numbers))
```

## 3. Dictionaries and Lists

**Question:** Describe how dictionaries are different from lists. When would you use a dictionary over a list?

**Answer:** Dictionaries store data in key-value pairs, allowing efficient lookups based on keys. Lists are ordered collections accessed by index. Use dictionaries when you need to associate values with specific keys, like storing student names and their grades. Lists are better for ordered sequences, like items in a shopping cart.

## 4. List Comprehension

**Question:** How can you use list comprehension to create a list of the squares of even numbers from 0 to 20?

**Instructions:** Provide the Python code and explain the syntax.

**Answer:**

```python
even_squares = [x**2 for x in range(21) if x % 2 == 0]
```

## 5. Set Intersection and Union

**Question:** Given two sets, `set1 = {1, 2, 3, 4}` and `set2 = {3, 4, 5, 6}`, explain and demonstrate how to find their intersection and union.

**Instructions:** Provide explanations and Python code for both operations.

**Answer:**

- The intersection contains elements common to both sets: `{3, 4}`.
- The union contains all distinct elements from both sets: `{1, 2, 3, 4, 5, 6}`.

```python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

intersection = set1.intersection(set2)
union = set1.union(set2)

print(intersection)  # {3, 4}
print(union)         # {1, 2, 3, 4, 5, 6}
```

## 6. Choosing a Tuple

**Question:** Describe a real-world scenario where using a tuple would be more appropriate than using a list. Explain your reasoning.

**Instructions:** Consider data integrity and immutability.

**Answer:** GPS coordinates are a good use for a tuple. Since the coordinates should not be accidentally modified, a tuple's immutability helps prevent accidental data changes.
