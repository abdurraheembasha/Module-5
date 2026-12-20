# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.
## 🎯 AIM

To write a Python program that demonstrates a **constructor and destructor** using the `__init__()` and `__del__()` methods.

## 🧠 ALGORITHM

1. Define a class named `Demo`.
2. Define the `__init__()` method.
3. Initialize an instance variable `status` with the value `"Alive"`.
4. Print the value of `status`.
5. Define the `__del__()` method to print a message when the object is destroyed.
6. Create an object of the `Demo` class.
7. Delete the object using the `del` keyword.
8. End the program.

## 💻 PROGRAM

```python
class Demo:
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    def __del__(self):
        print("Object Destroyed")

obj = Demo()
del obj
```

## 📤 OUTPUT

```text
Alive
Object Destroyed
```

## ✅ RESULT

Thus, the Python program to demonstrate **constructor and destructor** using the `__init__()` and `__del__()` methods was executed successfully.
