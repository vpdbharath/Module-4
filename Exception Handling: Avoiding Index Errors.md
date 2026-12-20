# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
list1 = [10, 20, 30, 40]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
## Output
You're out of list range
## Result
The program defined a list list1 with four elements, whose valid indices are 0 to 3. Accessing list1[5] inside the try block raised an IndexError, which was caught by the except block, and the custom message was printed instead of the program crashing. Thus, the program was executed successfully and the output was verified.
