# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
# Program to sort dictionary keys and values alphabetically

dict1 = {
    'd': 'dog',
    'b': 'ball',
    'a': 'apple',
    'c': 'cat'
}

# Sorting keys
sorted_keys = sorted(dict1.keys())

# Sorting values
sorted_values = sorted(dict1.values())

print("Keys in alphabetical order:")
print(sorted_keys)

print("\nValues in alphabetical order:")
print(sorted_values)
```
## Sample Output

```
Keys in alphabetical order:
['a', 'b', 'c', 'd']

Values in alphabetical order:
['apple', 'ball', 'cat', 'dog']
```
## Result

Thus, the Python program to sort a dictionary's keys and values in alphabetical order was executed successfully, and the sorted keys and values were displayed correctly.
