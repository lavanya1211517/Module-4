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
sample_dict = {
    
    'banana': 'yellow',
    
    'apple': 'red',
    
    'cherry': 'crimson',
    
    'date': 'brown',

}

sorted_by_keys = dict(sorted(sample_dict.items()))

sorted_by_values = dict(sorted(sample_dict.items(), key=lambda item: item[1]))

print("Original Dictionary:", sample_dict)

print("Sorted by Keys:", sorted_by_keys)

print("Sorted by Values:", sorted_by_values)

## Sample Output
<img width="472" height="325" alt="image" src="https://github.com/user-attachments/assets/c33fefb0-41a9-477d-aa2a-ab49f390309f" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and by values was written, executed, and verified.
