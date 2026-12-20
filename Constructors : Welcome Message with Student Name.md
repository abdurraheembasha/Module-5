# # Constructors in Python: Welcome Message with Student Name

## 🎯 AIM

To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student's name provided by the user.

## 🧠 ALGORITHM

1. Get the student's name from the user.
2. Define a class named `Student`.
3. Create a default constructor `__init__()`.
4. Store the student's name in the instance variable `self.a`.
5. Define a method `show()` to display the constructor message and welcome message.
6. Create an object of the `Student` class.
7. Call the `show()` method.
8. End the program.

## 💻 PROGRAM

```python id="x8m2qa"
class Student:
    def __init__(self):
        self.a = input()

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)

obj = Student()
obj.show()
```

## 📤 OUTPUT

```text id="k4n9vb"
Raheem
This is non-parameterized constructor
Welcome Raheem
```

## ✅ RESULT

Thus, the Python program to create a **Student** class using a default constructor and display a welcome message with the student's name was executed successfully.
