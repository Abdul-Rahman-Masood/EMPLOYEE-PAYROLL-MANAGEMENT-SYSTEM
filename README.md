<div align="center">

# 💼 Employee Payroll Management System

**A menu-driven C++ application that calculates salaries, prints salary slips and keeps employee records safe in a file.**

![C++](https://img.shields.io/badge/C++-Turbo%20C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![OOP](https://img.shields.io/badge/Concept-OOP-8A2BE2?style=for-the-badge)
![File Handling](https://img.shields.io/badge/Storage-File%20Handling-2E8B57?style=for-the-badge)
![Type](https://img.shields.io/badge/Interface-Console-orange?style=for-the-badge)

</div>

---

## 📖 About the project

Calculating salaries by hand takes time and mistakes are easy to make. This project does the work on the computer. You enter an employee's basic salary, and the program works out **HRA, DA, gross salary, deductions and net salary** automatically. It handles **permanent** and **contractual** employees, each with a different salary structure, and saves everything to a file so the data is still there the next time you run it.

It is an Object-Oriented Programming project written in **Turbo C++**.

---

## ✨ Features

- ➕ **Add** a new employee (permanent or contractual)
- 📋 **Display** all employees in a neat table
- 🔍 **Search** an employee by ID
- ✏️ **Update** an employee's details (salary is recalculated automatically)
- 🗑️ **Delete** an employee record
- 🧾 **Print an individual salary slip**
- 💾 **Permanent storage** using file handling (`EMP.DAT`)
- ✅ **Input validation** for IDs, salary, menu choices and duplicate IDs

---

## 💰 Salary structure

| Component | 👔 Permanent | 📝 Contractual |
|-----------|--------------|----------------|
| **HRA** | 20% of basic | 10% of basic |
| **DA** | 40% of basic | 10% of basic |
| **Deduction** | PF: 12% of basic | Tax: 10% of gross |

```
Gross Salary = Basic + HRA + DA
Net Salary   = Gross Salary − Deductions
```

---

## 🧠 OOP concepts used

| Concept | Where it is used |
|---------|------------------|
| **Class & objects** | `Employee` class holds the common data and functions |
| **Constructors** | Default and parameterized constructors in `Employee`; derived classes call the base constructor |
| **Encapsulation** | Data members are `protected`; accessed through member functions |
| **Inheritance** | `Permanent` and `Contractual` are derived from `Employee` |
| **Polymorphism** | Each derived class defines its own `calculate()` with its own salary rules |
| **Array of objects** | All records are kept in `Employee emp[50]` |
| **Scope resolution** | Member functions are defined outside the class with `Employee::` |
| **File handling** | `ifstream` / `ofstream` with binary `read()` and `write()` |

### Class design

```mermaid
classDiagram
    Employee <|-- Permanent
    Employee <|-- Contractual

    class Employee {
        #int id
        #char type
        #float basic
        #float hra
        #float da
        #float gross
        #float ded
        #float net
        +getId() int
        +getType() char
        +getData() void
        +showRow() void
        +showSlip() void
    }
    class Permanent {
        +calculate() void
    }
    class Contractual {
        +calculate() void
    }
```

---

## 🖥️ Screenshots

### Main menu
```
===== EMPLOYEE PAYROLL SYSTEM =====
1. Add Employee
2. Display All Employees
3. Search Employee
4. Update Employee
5. Delete Employee
6. Print Salary Slip
7. Exit
Enter your choice:
```

### All employees
```
   ID  Type            Name     Designation     Basic     Gross       Net
  101     P    Rahul Sharma           Clerk  20000.00  32000.00  29600.00
  102     C     Priya Verma          Typist  15000.00  18000.00  16200.00
  103     P       Amit Khan         Manager  50000.00  80000.00  74000.00
```

### Salary slip
```
------------ SALARY SLIP ------------
Employee ID  : 101
Name         : Rahul Sharma
Designation  : Clerk
Type         : Permanent
-------------------------------------
Basic Salary : 20000.00
HRA          : 4000.00
DA           : 8000.00
Gross Salary : 32000.00
Deductions   : 2400.00
-------------------------------------
Net Salary   : 29600.00
-------------------------------------
```

---

## 🚀 Getting started

### Requirements
- **Turbo C++** (the program uses Turbo C++ headers such as `iostream.h` and `conio.h`)
- On modern Windows, you can run Turbo C++ through **DOSBox**

### Run it
1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open `PAYROLL.CPP` in Turbo C++
3. Compile and run with **Ctrl + F9**
4. Use the menu by typing a number from 1 to 7

> 📁 The data file `EMP.DAT` is created automatically in the working folder the first time you add an employee.

> ⚠️ Modern compilers (g++, MSVC) will not compile this code as it is, because Turbo C++ headers like `conio.h` and `iostream.h` are not available there.

---

## 🛡️ Input validation

The program checks for:
- Invalid menu choices
- Non-numeric or non-positive employee IDs
- Non-numeric or non-positive salaries
- Duplicate employee IDs
- Employees that are not found (search, update, delete, salary slip)
- A full employee list (maximum 50 records)
- A data file that cannot be opened

---

## 📂 Project structure

```
Employee-Payroll-Management-System/
├── PAYROLL.CPP     # complete source code
├── README.md       # project documentation
└── EMP.DAT         # employee records (created when you run the program)
```

---

## 🔮 Future improvements

- Search employees by name
- Monthly salary slips with date and month
- Income tax slabs instead of a fixed rate
- Sorting employees by salary
- A password-protected login for the admin

---

## 👨‍💻 Author

**Abdul Rahman Masood**
Diploma in Computer Engineering, University Polytechnic, Jamia Millia Islamia, New Delhi

⭐ If you found this project useful, consider giving it a star!
