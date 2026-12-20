# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## AIM
To write a Python program to calculate Addition, Subtraction and Division using Multiple Inheritance.

## ALGORITHM
1. Define a class `Calculation1` with a `Summation(a, b)` method to calculate addition.
2. Define a class `Calculation2` with a `Subtraction(a, b)` method to calculate subtraction.
3. Define a class `Derived` that inherits both `Calculation1` and `Calculation2`.
4. Define a `Division(a, b)` method to calculate division.
5. Get two numbers from the user.
6. Create an object of the `Derived` class.
7. Call all three methods and display the results.

## PROGRAM

```python
class Calculation1:
    def Summation(self, a, b):
        return a + b

class Calculation2:
    def Subtraction(self, a, b):
        return a - b

class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

obj = Derived()

print("Addition:", obj.Summation(a, b))
print("Subtraction:", obj.Subtraction(a, b))
print("Division:", obj.Division(a, b))
```

## OUTPUT

```text
Enter first number: 20
Enter second number: 10
Addition: 30
Subtraction: 10
Division: 2.0
```

## RESULT
Thus, the Python program to calculate Addition, Subtraction and Division using Multiple Inheritance was executed successfully.
