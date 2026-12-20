## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

def merge(dict1, dict2):
    return {**dict1, **dict2}

dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

result = merge(dict1, dict2)

print(result)

## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fedbc878-e962-42b8-9699-17b717c6f86a" />

## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator was executed successfully.
