## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'c': 40, 'd': 50}

def merge(d1, d2):
    return {**d1, **d2}

result = merge(dict1, dict2)
print(result)
## Output
{'a': 10, 'b': 20, 'c': 40, 'd': 50}
## Result
The program defined two dictionaries and a function merge() that combines them using the ** unpacking operator. The key 'c' is present in both dictionaries, so its value from dict2 (40) overwrote the value from dict1 (30). The merged dictionary contains all the keys from both dictionaries. Thus, the program was executed successfully and the output was verified.
