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

d = {'c': 'Apple', 'a': 'Cherry', 'b': 'Banana'}

by_keys = dict(sorted(d.items()))

by_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original dictionary:", d)
print("Sorted by keys:", by_keys)
print("Sorted by values:", by_values)

## Sample Output
Original dictionary: {'c': 'Apple', 'a': 'Cherry', 'b': 'Banana'}
Sorted by keys: {'a': 'Cherry', 'b': 'Banana', 'c': 'Apple'}
Sorted by values: {'c': 'Apple', 'b': 'Banana', 'a': 'Cherry'}

## Result
The Python program successfully sorts a dictionary alphabetically by both keys and values using the sorted() function.
