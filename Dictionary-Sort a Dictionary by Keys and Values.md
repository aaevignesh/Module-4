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
         d = {'b': '3', 'a': '4', 'd': '1', 'c': '2'}
         print("Original Dictionary:", d)
         
         print("Sorted by Keys:", dict(sorted(d.items())))
         
         print("Sorted by Values:", dict(sorted(d.items(), key=lambda item: item[1])))

## Sample Output
         Original Dictionary: {'b': '3', 'a': '4', 'd': '1', 'c': '2'}
         Sorted by Keys: {'a': '4', 'b': '3', 'c': '2', 'd': '1'}
         Sorted by Values: {'d': '1', 'c': '2', 'b': '3', 'a': '4'}

## Result
Thus the Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order has been done and the output is verified.
