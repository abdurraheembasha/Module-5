# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.


## AIM
To write a Python program that uses multilevel inheritance to get and display a person's name, age, and location.

## ALGORITHM
1. Create a parent class `Person` to initialize the name.
2. Create a child class `Details` that inherits the parent class and initializes age using `super()`.
3. Create a grandchild class `Location` that inherits the child class and initializes location using `super()`.
4. Get name, age, and location from the user.
5. Create an object of the `Location` class.
6. Display the name, age, and location using class methods.

## PROGRAM

```python
class Person:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name


class Details(Person):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age


class Location(Details):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location


name = input("Enter name: ")
age = int(input("Enter age: "))
location = input("Enter location: ")

obj = Location(name, age, location)

print("Name:", obj.getName())
print("Age:", obj.getAge())
print("Location:", obj.getLocation())
```

## OUTPUT

```text
Enter name: Abdur Raheem
Enter age: 18
Enter location: Chennai
Name: Abdur Raheem
Age: 18
Location: Chennai
```

## RESULT
Thus, the Python program using multilevel inheritance to get and display a person's name, age, and location was executed successfully.
