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
data = {'banana': 'yellow', 'apple': 'red', 'cherry': 'dark red', 'grape': 'purple'}

sorted_by_keys = dict(sorted(data.items()))
sorted_by_values = dict(sorted(data.items(), key=lambda item: item[1]))

print("Original dictionary:", data)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)

## Sample Output
Original dictionary: {'banana': 'yellow', 'apple': 'red', 'cherry': 'dark red', 'grape': 'purple'}
Sorted by keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'dark red', 'grape': 'purple'}
Sorted by values: {'cherry': 'dark red', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
## Result
The program defined a dictionary and sorted it in two ways. Sorting with sorted(data.items()) orders the pairs alphabetically by key, and sorting with key=lambda item: item[1] orders them alphabetically by value. In both cases dict() converts the sorted list of pairs back into a dictionary. Thus, the program was executed successfully and the output was verified.
