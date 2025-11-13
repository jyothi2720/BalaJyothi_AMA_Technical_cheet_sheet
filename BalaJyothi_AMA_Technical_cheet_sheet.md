# Python & CLI Technical Cheat Sheet

## 1. Check File Permissions in Octal Format (CLI)

To check the permission of a file in octal format:

**stat -c "%a %n" filename**

### Example:
``` c
$ stat -c "%a %n" a1.txt
644 a1.txt
```

**644 means:**
```
Owner: read & write (6)
Group: read (4)
Others: read (4)
``` 
## 2. Creating Multiple Files at Once

To create files like a1.txt, a2.txt, … a10.txt:
``` c
touch a{1..10}.txt
```

### Example:
``` c
$ touch a{1..10}.txt
$ ls
a1.txt a2.txt a3.txt … a10.txt
```
#### Example Explanation:

{1..10} generates numbers from 1 to 10.

touch creates empty files.

## 3. Append vs Extend in Python Lists

**append():** Adds a single element to the list.

**extend():** Adds elements from an iterable (like another list) to the list.

### Example:
``` python
lst = [1, 2]

lst.append([3,4])
print(lst)  # Output: [1, 2, [3, 4]]

lst.extend([5,6])
print(lst)  # Output: [1, 2, [3, 4], 5, 6]
```

#### Example Explanation:

append() treats the argument as a single item.

extend() iterates over the argument and adds each element individually.


## 4. f-Strings vs .format()

**f-strings:** Python 3.6+, faster and easier to read.

**.format():** Compatible with older Python versions.

### Example:
``` python
name = "Alice"
age = 25
```
## f-string
``` python
print(f"My name is {name} and I am {age} years old.")
```
## .format()
``` python
print("My name is {} and I am {} years old.".format(name, age))
```

**Use Case:** Embed expressions directly:
``` python
print(f"Next year, I will be {age + 1} years old.")
```
## 5. What is a Module

A module is a Python file (.py) containing variables, functions, or classes that can be imported and reused.

### Example:
``` python
# my_module.py
def greet(name):
    return f"Hello, {name}!"

# main.py
import my_module
print(my_module.greet("Alice"))  # Output: Hello, Alice!
```
## 6. Class vs Object

**Class:** Blueprint or template for objects.

**Object:** Instance of a class.

### Example:
``` python
class Car:
    def __init__(self, brand, color):
        self.brand = brand
        self.color = color

my_car = Car("Toyota", "Red")
print(my_car.brand)  # Output: Toyota
```

###  Difference Between Class and Object

| **Feature**   | **Class**                 | **Object**                    |
|---------------|---------------------------|-------------------------------|
| **Definition** | Blueprint / template      | Instance of a class           |
| **Memory**     | Not allocated             | Allocated at runtime          |
| **Purpose**    | Defines attributes & behavior | Represents a real entity      |


## 7. For Loop vs While Loop

| **Feature** | **For Loop**                    | **While Loop**                   |
|-------------|---------------------------------|---------------------------------|
| **Use**     | Iterate over a sequence         | Repeat until a condition is False |
| **Syntax**  | `for i in range(5):`           | `while condition:`              |


## 8. Accessing Nested Dictionary
### Example:
``` python
data = {"person": {"name": "Alice", "age": 25}}
print(data["person"]["name"])  # Output: Alice
```

### Example Explanation:

Use successive square brackets to access nested keys.

## 9. is vs == ?

**== →** checks value equality

**is →** checks identity (memory address)
### Example:
``` python
a = [1,2]
b = [1,2]

print(a == b)  # True (values are equal)
print(a is b)  # False (different objects)
```

## 10. Mutable vs Immutable Datatypes
### Difference Between Mutable and Immutable 

| **Feature**            | **Mutable**                               | **Immutable**                             |
|------------------------|-------------------------------------------|-------------------------------------------|
| **Definition**         | Objects whose **value can be changed** after creation | Objects whose **value cannot be changed** after creation |
| **Examples**           | `list`, `dict`, `set`                     | `tuple`, `str`, `int`, `float`           |
| **Memory**             | Can be modified in place                  | Modification creates a **new object**    |
| **Operations**         | Can add, remove, or update elements      | Cannot modify elements; must create a new object |
| **Use Case**           | When data needs to be updated frequently | When data must remain constant or hashable (like dictionary keys) |

---

### Example:

```python
# Mutable
lst = [1, 2, 3]
lst.append(4)     # lst becomes [1, 2, 3, 4]

# Immutable
tup = (1, 2, 3)
# tup[0] = 10    #  This will raise a TypeError
```

## 11. Local vs Global Variable

**Local Variable:** Defined inside a function, accessible only there.

**Global Variable:** Defined outside functions, accessible everywhere.

### Example:
``` python
x = 10  # global

def func():
    y = 5  # local
    print(x, y)

func()  # Output: 10 5
# print(y) -> Error, y is local
```
## 12. Sorting Dictionary by Values

### Example:
``` python
data = {"a": 3, "b": 1, "c": 2}
### Sort by values ascending
sorted_data = dict(sorted(data.items(), key=lambda item: item[1]))
print(sorted_data)  # Output: {'b': 1, 'c': 2, 'a': 3}

### Sort by values descending
sorted_data_desc = dict(sorted(data.items(), key=lambda item: item[1], reverse=True))
print(sorted_data_desc)  # Output: {'a': 3, 'c': 2, 'b': 1}
```

#### Example Explanation:

sorted() sorts based on a key function.

lambda item: item[1] sorts by dictionary values.