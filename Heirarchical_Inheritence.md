# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## AIM
To write a Python program that uses Hierarchical Inheritance to input and display Employee and Patient details.

## ALGORITHM
1. Create a base class `Details` with common attributes.
2. Create `Employee` class extending `Details`.
3. Create `Patient` class extending `Details`.
4. Get input for employee and patient details using labeled prompts.
5. Display the collected information.

## PROGRAM

```python
class Details:
    def getName(self):
        self.name = input("Enter Name: ")

    def getAge(self):
        self.age = input("Enter Age: ")

class Employee(Details):
    def getEmployeeDetails(self):
        print("Enter Employee Details")
        self.getName()
        self.getAge()
        self.employee_id = input("Enter Employee ID: ")
        self.department = input("Enter Department: ")

    def display(self):
        print("\nEmployee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)

class Patient(Details):
    def getPatientDetails(self):
        print("\nEnter Patient Details")
        self.getName()
        self.getAge()
        self.patient_id = input("Enter Patient ID: ")
        self.disease = input("Enter Disease: ")

    def display(self):
        print("\nPatient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)

e = Employee()
p = Patient()

e.getEmployeeDetails()
p.getPatientDetails()

e.display()
p.display()
```

## SAMPLE OUTPUT

```text
Enter Employee Details
Enter Name: Raheem
Enter Age: 21
Enter Employee ID: E101
Enter Department: Computer Science

Enter Patient Details
Enter Name: Ahmed
Enter Age: 45
Enter Patient ID: P101
Enter Disease: Fever

Employee Details
Name: Raheem
Age: 21
Employee ID: E101
Department: Computer Science

Patient Details
Name: Ahmed
Age: 45
Patient ID: P101
Disease: Fever
```

## RESULT
Thus, the Python program using Hierarchical Inheritance to input and display Employee and Patient details was executed successfully.
