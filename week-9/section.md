# Week 9 - Section: Inheritance and Polymorphism with Employee System

## Overview

This section introduces **inheritance** - one of the fundamental pillars of object-oriented programming. Students will learn how to create class hierarchies, use the `extends` keyword, override methods, work with enums, and implement polymorphic behavior through a comprehensive employee management system.

---

## Problem Statement

### Employee Management System with Inheritance

Design an employee management system that demonstrates inheritance, method overriding, enums, and polymorphism.

**System Requirements:**

1. **Employee Class (Parent/Base Class)**

   - Attributes: `name`, `address`, `phone`, `dateHired`, `email`, `salary`
   - Constructor initializing all attributes
   - Getters and setters for all attributes
   - Override `toString()` method
   - Override `equals()` method (compare by email and phone)

2. **FullTimeEmployee Class (Child/Subclass)**

   - Extends Employee
   - Additional attribute: `status` (enum: junior or senior)
   - Constructor calling parent constructor
   - Override `toString()` to include status
   - Override `equals()` to include status comparison

3. **PartTimeEmployee Class (Child/Subclass)**

   - Extends Employee
   - Additional attribute: `workingHoursPerWeek` (double)
   - Constructor calling parent constructor
   - Override `toString()` to include working hours
   - Override `equals()` to include working hours comparison

4. **Status Enum**

   - Values: `junior`, `senior`

5. **HR Class (Management System)**

   - Attribute: `ArrayList<Employee>` - can hold any Employee type
   - Methods:
     - `addEmployee(Employee)` - add to list
     - `removeEmployee(Employee)` - remove from list
     - `exists(Employee)` - check if employee exists
     - `findHighestSalaryEmployee()` - return highest paid employee

6. **Test Program**
   - Create HR object
   - Add various FullTime and PartTime employees
   - Find and print highest salary employee
   - Test exists() method
   - Remove an employee
   - Filter and print only senior FullTimeEmployee names using polymorphism

**Deliverables:**

- Implement class hierarchy with inheritance
- Create enum for status
- Demonstrate polymorphism with ArrayList<Employee>
- Use instanceof and casting
- Test all functionalities

---

## UML Class Diagrams

### Class Hierarchy

```
┌─────────────────────────────────┐
│         Employee                │
├─────────────────────────────────┤
│ - name: String                  │
│ - address: String               │
│ - phone: String                 │
│ - dateHired: String             │
│ - email: String                 │
│ - salary: double                │
├─────────────────────────────────┤
│ + Employee(...)                 │
│ + getters/setters               │
│ + toString(): String            │
│ + equals(obj: Object): boolean  │
└─────────────────────────────────┘
              △
              │
       ┌──────┴──────┐
       │             │
┌──────▼──────────┐  ┌▼─────────────────┐
│ FullTimeEmployee│  │ PartTimeEmployee │
├─────────────────┤  ├──────────────────┤
│ - status: Status│  │ - workingHours   │
│                 │  │   PerWeek: double│
├─────────────────┤  ├──────────────────┤
│ + constructor   │  │ + constructor    │
│ + getStatus()   │  │ + toString()     │
│ + setStatus()   │  │ + equals()       │
│ + toString()    │  │                  │
│ + equals()      │  │                  │
└─────────────────┘  └──────────────────┘
```

### Status Enum

```
┌─────────────────┐
│  <<enum>>       │
│     Status      │
├─────────────────┤
│ junior          │
│ senior          │
└─────────────────┘
```

### HR Class

```
┌─────────────────────────────────┐
│             HR                  │
├─────────────────────────────────┤
│ ~ employees: ArrayList<Employee>│
├─────────────────────────────────┤
│ + HR()                          │
│ ~ addEmployee(emp: Employee)    │
│ ~ removeEmployee(emp: Employee) │
│ ~ exists(emp: Employee): boolean│
│ ~ findHighestSalaryEmployee():  │
│   Employee                      │
└─────────────────────────────────┘
         │
         │ contains
         ▼
┌─────────────────┐
│   Employee[]    │ ◄── Can hold FullTime and PartTime
└─────────────────┘
```

### Inheritance Visualization

```
        Employee (Parent)
        /              \
       /                \
FullTimeEmployee    PartTimeEmployee
    (Child)              (Child)

- Children inherit all fields and methods from parent
- Children can add their own fields and methods
- Children can override parent methods
- Children can access parent constructor with super()
```

---

## Implementation Guide

### Step 1: Understanding Inheritance

**What is Inheritance?**
Inheritance is an "is-a" relationship where a child class inherits properties and behaviors from a parent class.

**Real-world analogy:**

- **Parent class**: Vehicle (has: wheels, engine, color)
- **Child classes**: Car, Motorcycle (inherit wheels, engine, color + add specific features)

**Benefits:**

- **Code reuse**: Write common code once in parent
- **Extensibility**: Add new employee types easily
- **Polymorphism**: Treat different types uniformly

**Key concepts:**

```java
class Parent {
    // Parent code
}

class Child extends Parent {
    // Child inherits everything from Parent
    // Child can add new features
    // Child can override parent methods
}
```

### Step 2: Employee Class - The Base Class

```java
public class Employee {
    private String name, address, phone, dateHired, email;
    private double salary;

    public Employee(String name, String address, String phone,
                   String dateHired, String email, double salary) {
        this.name = name;
        this.address = address;
        this.phone = phone;
        this.dateHired = dateHired;
        this.email = email;
        this.salary = salary;
    }
}
```

**Design decisions:**

- **Private fields**: Encapsulation - subclasses access via getters/setters
- **All fields initialized in constructor**: Ensures valid state
- **Six parameters**: All employee types need this basic information

**Why private and not protected?**

- `protected` allows subclasses direct access
- `private` enforces encapsulation
- Use getters/setters for controlled access

### Step 3: Overriding toString() in Employee

```java
@Override
public String toString() {
    return "Employee [name=" + name + ", address=" + address +
           ", phone=" + phone + ", dateHired=" + dateHired +
           ", email=" + email + ", salary=" + salary + "]";
}
```

**Purpose of toString():**

- Provides human-readable representation
- Called automatically by `System.out.println()`
- Essential for debugging and display
- Default (without override) shows memory address

### Step 4: Overriding equals() in Employee

```java
@Override
public boolean equals(Object obj) {
    if (obj == null)
        return false;

    if (this == obj)
        return true;

    if (!(obj instanceof Employee))
        return false;

    Employee emp2 = (Employee) obj;

    return this.email.equals(emp2.email) &&
           this.phone.equals(emp2.phone);
}
```

**Step-by-step logic:**

**Check 1: null check**

```java
if (obj == null) return false;
```

Can't be equal to null.

**Check 2: reference equality**

```java
if (this == obj) return true;
```

If same object in memory, definitely equal.

**Check 3: type compatibility**

```java
if (!(obj instanceof Employee)) return false;
```

Can only compare with Employee objects.

**Check 4: field comparison**

```java
Employee emp2 = (Employee) obj;
return this.email.equals(emp2.email) && this.phone.equals(emp2.phone);
```

Business logic: Two employees are equal if they have same email AND phone.

**Why not compare all fields?**
Email and phone are typically unique identifiers. Name, address, etc. can change.

### Step 5: Getters and Setters

```java
public String getName() {
    return name;
}

public void setName(String name) {
    this.name = name;
}

// ... repeat for all fields ...

public double getSalary() {
    return salary;
}

public void setSalary(double salary) {
    this.salary = salary;
}
```

**Why needed?**

- Private fields aren't accessible to subclasses directly
- Provides controlled access
- Can add validation in setters if needed

### Step 6: Status Enum - Defining Constants

```java
public enum Status {
    junior, senior
}
```

**What is an enum?**

- Special class for defining constants
- Type-safe: can't assign invalid values
- Values: `Status.junior`, `Status.senior`

**Why use enum instead of String?**

```java
// Bad: using String
String status = "senoir";  // Typo! Won't be caught

// Good: using enum
Status status = Status.senoir;  // Compile error! Typo caught
```

**Enum benefits:**

- Compile-time safety
- Auto-completion in IDEs
- Can't have invalid values
- Efficient comparison with `==`

### Step 7: FullTimeEmployee - First Subclass

```java
public class FullTimeEmployee extends Employee {
    private Status status;

    FullTimeEmployee(String name, String address, String phone,
                    String dateHired, String email, double salary,
                    Status status) {
        super(name, address, phone, dateHired, email, salary);
        this.status = status;
    }
}
```

**Understanding `extends`:**

- `extends Employee`: FullTimeEmployee **is-a** Employee
- Inherits all fields and methods from Employee
- Adds new field: `status`

**The `super()` call:**

```java
super(name, address, phone, dateHired, email, salary);
```

- Calls parent class constructor
- **Must be first line** in child constructor
- Initializes inherited fields
- Child constructor then initializes its own fields

**Constructor pattern:**

1. Child receives all parent parameters + its own
2. Pass parent parameters to `super()`
3. Initialize child-specific fields

### Step 8: Overriding in FullTimeEmployee

```java
@Override
public String toString() {
    return super.toString() + ", Status: " + status;
}
```

**Using `super.toString()`:**

- Calls parent's toString() method
- Gets: "Employee [name=..., salary=...]"
- Appends: ", Status: senior"
- Result: Full information without duplicating code

**Method overriding rules:**

- Same method signature as parent
- `@Override` annotation verifies we're overriding
- Can call parent version with `super.methodName()`

### Step 9: FullTimeEmployee equals() Override

```java
@Override
public boolean equals(Object obj) {
    if (!super.equals(obj))
        return false;

    FullTimeEmployee emp2 = (FullTimeEmployee) obj;

    return status == emp2.status;
}
```

**Chaining to parent equals():**

1. First check parent's equality logic (email and phone)
2. If parent says not equal, return false
3. If parent says equal, additionally check status
4. Use `==` for enum comparison (efficient)

**Why this works:**

- FullTimeEmployee is MORE specific than Employee
- Must satisfy parent equality PLUS child conditions
- Maintains is-a relationship

### Step 10: PartTimeEmployee - Second Subclass

```java
public class PartTimeEmployee extends Employee {
    private double workingHoursPerWeek;

    public PartTimeEmployee(String name, String address, String phone,
                           String dateHired, String email, double salary,
                           double workingHoursPerWeek) {
        super(name, address, phone, dateHired, email, salary);
        this.workingHoursPerWeek = workingHoursPerWeek;
    }
}
```

**Same inheritance pattern:**

- Extends Employee
- Adds unique field: `workingHoursPerWeek`
- Constructor calls `super()` first
- Similar to FullTimeEmployee but different additional data

### Step 11: PartTimeEmployee Overrides

```java
@Override
public String toString() {
    return super.toString() + ", Working hrs: " + workingHoursPerWeek;
}

@Override
public boolean equals(Object obj) {
    if (!super.equals(obj))
        return false;

    PartTimeEmployee emp2 = (PartTimeEmployee) obj;

    return workingHoursPerWeek == emp2.workingHoursPerWeek;
}
```

**Parallel structure to FullTimeEmployee:**

- Override toString() to add working hours
- Override equals() to check working hours
- Both chain to parent methods
- Each subclass has its own equality criteria

### Step 12: HR Class - Polymorphic Collection

```java
public class HR {
    ArrayList<Employee> employees;

    public HR() {
        employees = new ArrayList<Employee>();
    }
}
```

**Polymorphism in action:**

```java
ArrayList<Employee> employees
```

- Can hold Employee objects
- Can hold FullTimeEmployee objects (is-a Employee)
- Can hold PartTimeEmployee objects (is-a Employee)
- Type: Employee, but actual objects can be subclasses

**Real-world analogy:**
A box labeled "Vehicles" can contain Cars, Motorcycles, Trucks - any Vehicle.

### Step 13: HR Methods - Add, Remove, Exists

```java
void addEmployee(Employee emp) {
    employees.add(emp);
}

void removeEmployee(Employee emp) {
    employees.remove(emp);
}

boolean exists(Employee emp) {
    return employees.contains(emp);
}
```

**Polymorphic parameters:**

```java
void addEmployee(Employee emp)
```

- Can pass FullTimeEmployee
- Can pass PartTimeEmployee
- Can pass Employee
- All work because of inheritance

**ArrayList methods:**

- `add()`: Appends to end
- `remove()`: Uses equals() to find and remove
- `contains()`: Uses equals() to check existence

**Why equals() matters:**
Without proper equals() override, these methods would only compare memory addresses!

### Step 14: Finding Highest Salary Employee

```java
Employee findHighestSalaryEmployee() {
    if (employees.size() == 0)
        return null;

    Employee highestSalary = employees.get(0);

    for (int i = 0; i < employees.size(); i++) {
        if (highestSalary.getSalary() < employees.get(i).getSalary())
            highestSalary = employees.get(i);
    }

    return highestSalary;
}
```

**Algorithm:**

1. Handle empty list case
2. Assume first employee has highest salary
3. Iterate through all employees
4. If current employee has higher salary, update highest
5. Return highest salary employee

**Return type: Employee**

- Might actually return FullTimeEmployee object
- Might actually return PartTimeEmployee object
- Polymorphism: caller can use as Employee or cast to specific type

### Step 15: Test Program - Creating Diverse Employees

```java
public static void main(String[] args) {
    HR hr = new HR();

    Employee emp1 = new Employee("Emp1", "test addr", "012312312",
                                "12-10-25", "test@gmail.com", 12000);

    FullTimeEmployee emp3 = new FullTimeEmployee("Emp3", "test addr",
                            "0122131123213", "12-10-25", "test3@gmail.com",
                            11000, Status.senior);

    PartTimeEmployee emp5 = new PartTimeEmployee("Emp5", "test addr",
                            "012399124324312", "12-10-25", "test5@gmail.com",
                            20000, 10);

    hr.addEmployee(emp1);
    hr.addEmployee(emp3);
    hr.addEmployee(emp5);
}
```

**Polymorphism at work:**

```java
hr.addEmployee(emp1);   // Employee object
hr.addEmployee(emp3);   // FullTimeEmployee object
hr.addEmployee(emp5);   // PartTimeEmployee object
```

All work with same method! This is the power of polymorphism.

### Step 16: Testing and Using Results

```java
System.out.println(hr.findHighestSalaryEmployee());
System.out.println("EMP 6 exists? " + hr.exists(emp6));

hr.removeEmployee(emp4);
```

**Output will use toString():**

```
Employee [name=Emp5, ...], Working hrs: 10
```

Even though return type is Employee, the actual object is PartTimeEmployee, so PartTimeEmployee's toString() is called!

### Step 17: instanceof and Casting - Type Checking

```java
for (Employee emp : hr.employees) {
    if (emp instanceof FullTimeEmployee) {
        FullTimeEmployee fullEmp = (FullTimeEmployee) emp;
        if (fullEmp.getStatus() == Status.senior)
            System.out.println(fullEmp.getName());
    }
}
```

**Breaking it down:**

**Enhanced for loop:**

```java
for (Employee emp : hr.employees)
```

Iterates through ArrayList, each element is Employee type.

**Type checking with instanceof:**

```java
if (emp instanceof FullTimeEmployee)
```

- Returns true if emp is FullTimeEmployee (or its subclass)
- Safe way to check before casting

**Casting:**

```java
FullTimeEmployee fullEmp = (FullTimeEmployee) emp;
```

- Converts Employee reference to FullTimeEmployee reference
- Now can access FullTimeEmployee-specific methods like getStatus()

**Accessing subclass features:**

```java
if (fullEmp.getStatus() == Status.senior)
```

- Can't call getStatus() on Employee type
- Need to cast to FullTimeEmployee first

**Complete flow:**

1. Loop through all employees (mixed types)
2. Check if current employee is FullTimeEmployee
3. Cast to access FullTimeEmployee methods
4. Check if status is senior
5. Print name of senior full-time employees

---

## Complete Code Solutions

### Status.java

```java
public enum Status {
    junior, senior
}
```

### Employee.java

```java
public class Employee {
    private String name, address, phone, dateHired, email;
    private double salary;

    public Employee(String name, String address, String phone,
                   String dateHired, String email, double salary) {
        this.name = name;
        this.address = address;
        this.phone = phone;
        this.dateHired = dateHired;
        this.email = email;
        this.salary = salary;
    }

    @Override
    public String toString() {
        return "Employee [name=" + name + ", address=" + address +
               ", phone=" + phone + ", dateHired=" + dateHired +
               ", email=" + email + ", salary=" + salary + "]";
    }

    @Override
    public boolean equals(Object obj) {
        if (obj == null)
            return false;

        if (this == obj)
            return true;

        if (!(obj instanceof Employee))
            return false;

        Employee emp2 = (Employee) obj;

        return this.email.equals(emp2.email) &&
               this.phone.equals(emp2.phone);
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getAddress() {
        return address;
    }

    public void setAddress(String address) {
        this.address = address;
    }

    public String getPhone() {
        return phone;
    }

    public void setPhone(String phone) {
        this.phone = phone;
    }

    public String getDateHired() {
        return dateHired;
    }

    public void setDateHired(String dateHired) {
        this.dateHired = dateHired;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public double getSalary() {
        return salary;
    }

    public void setSalary(double salary) {
        this.salary = salary;
    }
}
```

### FullTimeEmployee.java

```java
public class FullTimeEmployee extends Employee {
    private Status status;

    FullTimeEmployee(String name, String address, String phone,
                    String dateHired, String email, double salary,
                    Status status) {
        super(name, address, phone, dateHired, email, salary);
        this.status = status;
    }

    @Override
    public String toString() {
        return super.toString() + ", Status: " + status;
    }

    @Override
    public boolean equals(Object obj) {
        if (!super.equals(obj))
            return false;

        FullTimeEmployee emp2 = (FullTimeEmployee) obj;

        return status == emp2.status;
    }

    public Status getStatus() {
        return status;
    }

    public void setStatus(Status status) {
        this.status = status;
    }
}
```

### PartTimeEmployee.java

```java
public class PartTimeEmployee extends Employee {
    private double workingHoursPerWeek;

    public PartTimeEmployee(String name, String address, String phone,
                           String dateHired, String email, double salary,
                           double workingHoursPerWeek) {
        super(name, address, phone, dateHired, email, salary);
        this.workingHoursPerWeek = workingHoursPerWeek;
    }

    @Override
    public String toString() {
        return super.toString() + ", Working hrs: " + workingHoursPerWeek;
    }

    @Override
    public boolean equals(Object obj) {
        if (!super.equals(obj))
            return false;

        PartTimeEmployee emp2 = (PartTimeEmployee) obj;

        return workingHoursPerWeek == emp2.workingHoursPerWeek;
    }
}
```

### HR.java

```java
import java.util.ArrayList;

public class HR {
    ArrayList<Employee> employees;

    public HR() {
        employees = new ArrayList<Employee>();
    }

    void addEmployee(Employee emp) {
        employees.add(emp);
    }

    void removeEmployee(Employee emp) {
        employees.remove(emp);
    }

    boolean exists(Employee emp) {
        return employees.contains(emp);
    }

    Employee findHighestSalaryEmployee() {
        if (employees.size() == 0)
            return null;

        Employee highestSalary = employees.get(0);

        for (int i = 0; i < employees.size(); i++) {
            if (highestSalary.getSalary() < employees.get(i).getSalary())
                highestSalary = employees.get(i);
        }

        return highestSalary;
    }
}
```

### Program.java

```java
public class Program {
    public static void main(String[] args) {
        HR hr = new HR();

        Employee emp1 = new Employee("Emp1", "test addr", "012312312",
                                    "12-10-25", "test@gmail.com", 12000);
        Employee emp2 = new Employee("Emp2", "test addr", "0123123123212",
                                    "12-10-25", "test2@gmail.com", 13000);

        FullTimeEmployee emp3 = new FullTimeEmployee("Emp3", "test addr",
                               "0122131123213", "12-10-25", "test3@gmail.com",
                               11000, Status.senior);

        FullTimeEmployee emp4 = new FullTimeEmployee("Emp4", "test addr",
                               "0123124324312", "12-10-25", "test4@gmail.com",
                               9000, Status.senior);

        PartTimeEmployee emp5 = new PartTimeEmployee("Emp5", "test addr",
                               "012399124324312", "12-10-25", "test5@gmail.com",
                               20000, 10);

        PartTimeEmployee emp6 = new PartTimeEmployee("Emp6", "test addr",
                               "012395124324312", "12-10-25", "test6@gmail.com",
                               12000, 9);

        FullTimeEmployee emp7 = new FullTimeEmployee("Emp7", "test addr",
                               "0122412424312", "12-10-25", "test7@gmail.com",
                               12000, Status.senior);

        hr.addEmployee(emp1);
        hr.addEmployee(emp2);
        hr.addEmployee(emp3);
        hr.addEmployee(emp4);
        hr.addEmployee(emp5);
        hr.addEmployee(emp6);
        hr.addEmployee(emp7);

        System.out.println(hr.findHighestSalaryEmployee());
        System.out.println("EMP 6 exists? " + hr.exists(emp6));

        hr.removeEmployee(emp4);

        for (Employee emp : hr.employees) {
            if (emp instanceof FullTimeEmployee) {
                FullTimeEmployee fullEmp = (FullTimeEmployee) emp;
                if (fullEmp.getStatus() == Status.senior)
                    System.out.println(fullEmp.getName());
            }
        }
    }
}
```

**Expected Output:**

```
Employee [name=Emp5, address=test addr, phone=012399124324312, dateHired=12-10-25, email=test5@gmail.com, salary=20000.0], Working hrs: 10.0
EMP 6 exists? true
Emp3
Emp7
```

---

## Bonus: GUI Employee Management System

```java
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.util.ArrayList;

public class EmployeeManagementGUI extends JFrame {
    private HR hr;
    private JTable employeeTable;
    private DefaultTableModel tableModel;
    private JTextArea statsArea;

    public EmployeeManagementGUI() {
        hr = new HR();

        setTitle("Employee Management System");
        setSize(1000, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        createComponents();
        addSampleData();

        setVisible(true);
    }

    private void createComponents() {
        // Table panel
        JPanel tablePanel = new JPanel(new BorderLayout());
        tablePanel.setBorder(BorderFactory.createTitledBorder("Employees"));

        String[] columns = {"Name", "Email", "Phone", "Salary", "Type", "Details"};
        tableModel = new DefaultTableModel(columns, 0);
        employeeTable = new JTable(tableModel);
        employeeTable.setFont(new Font("Monospaced", Font.PLAIN, 12));

        JScrollPane scrollPane = new JScrollPane(employeeTable);
        tablePanel.add(scrollPane, BorderLayout.CENTER);

        // Button panel
        JPanel buttonPanel = new JPanel(new FlowLayout());

        JButton addFullTimeBtn = new JButton("Add Full-Time");
        addFullTimeBtn.addActionListener(e -> addFullTimeEmployee());

        JButton addPartTimeBtn = new JButton("Add Part-Time");
        addPartTimeBtn.addActionListener(e -> addPartTimeEmployee());

        JButton removeBtn = new JButton("Remove Selected");
        removeBtn.addActionListener(e -> removeEmployee());

        JButton highestSalaryBtn = new JButton("Find Highest Salary");
        highestSalaryBtn.addActionListener(e -> findHighestSalary());

        JButton filterSeniorBtn = new JButton("Show Senior Full-Time");
        filterSeniorBtn.addActionListener(e -> filterSeniorFullTime());

        JButton refreshBtn = new JButton("Refresh");
        refreshBtn.addActionListener(e -> refreshTable());

        buttonPanel.add(addFullTimeBtn);
        buttonPanel.add(addPartTimeBtn);
        buttonPanel.add(removeBtn);
        buttonPanel.add(highestSalaryBtn);
        buttonPanel.add(filterSeniorBtn);
        buttonPanel.add(refreshBtn);

        tablePanel.add(buttonPanel, BorderLayout.SOUTH);

        // Stats panel
        JPanel statsPanel = new JPanel(new BorderLayout());
        statsPanel.setBorder(BorderFactory.createTitledBorder("Statistics"));
        statsPanel.setPreferredSize(new Dimension(250, 0));

        statsArea = new JTextArea();
        statsArea.setEditable(false);
        statsArea.setFont(new Font("Monospaced", Font.PLAIN, 12));
        updateStats();

        JScrollPane statsScroll = new JScrollPane(statsArea);
        statsPanel.add(statsScroll, BorderLayout.CENTER);

        add(tablePanel, BorderLayout.CENTER);
        add(statsPanel, BorderLayout.EAST);
    }

    private void addFullTimeEmployee() {
        JTextField nameField = new JTextField();
        JTextField addressField = new JTextField();
        JTextField phoneField = new JTextField();
        JTextField emailField = new JTextField();
        JTextField salaryField = new JTextField();
        JComboBox<Status> statusCombo = new JComboBox<>(Status.values());

        Object[] message = {
            "Name:", nameField,
            "Address:", addressField,
            "Phone:", phoneField,
            "Email:", emailField,
            "Salary:", salaryField,
            "Status:", statusCombo
        };

        int option = JOptionPane.showConfirmDialog(this, message,
                     "Add Full-Time Employee", JOptionPane.OK_CANCEL_OPTION);

        if (option == JOptionPane.OK_OPTION) {
            try {
                String name = nameField.getText();
                String address = addressField.getText();
                String phone = phoneField.getText();
                String email = emailField.getText();
                double salary = Double.parseDouble(salaryField.getText());
                Status status = (Status) statusCombo.getSelectedItem();

                FullTimeEmployee emp = new FullTimeEmployee(name, address, phone,
                                       java.time.LocalDate.now().toString(),
                                       email, salary, status);
                hr.addEmployee(emp);
                refreshTable();
                updateStats();

            } catch (NumberFormatException ex) {
                JOptionPane.showMessageDialog(this, "Invalid salary!",
                    "Error", JOptionPane.ERROR_MESSAGE);
            }
        }
    }

    private void addPartTimeEmployee() {
        JTextField nameField = new JTextField();
        JTextField addressField = new JTextField();
        JTextField phoneField = new JTextField();
        JTextField emailField = new JTextField();
        JTextField salaryField = new JTextField();
        JTextField hoursField = new JTextField();

        Object[] message = {
            "Name:", nameField,
            "Address:", addressField,
            "Phone:", phoneField,
            "Email:", emailField,
            "Salary:", salaryField,
            "Hours/Week:", hoursField
        };

        int option = JOptionPane.showConfirmDialog(this, message,
                     "Add Part-Time Employee", JOptionPane.OK_CANCEL_OPTION);

        if (option == JOptionPane.OK_OPTION) {
            try {
                String name = nameField.getText();
                String address = addressField.getText();
                String phone = phoneField.getText();
                String email = emailField.getText();
                double salary = Double.parseDouble(salaryField.getText());
                double hours = Double.parseDouble(hoursField.getText());

                PartTimeEmployee emp = new PartTimeEmployee(name, address, phone,
                                       java.time.LocalDate.now().toString(),
                                       email, salary, hours);
                hr.addEmployee(emp);
                refreshTable();
                updateStats();

            } catch (NumberFormatException ex) {
                JOptionPane.showMessageDialog(this, "Invalid input!",
                    "Error", JOptionPane.ERROR_MESSAGE);
            }
        }
    }

    private void removeEmployee() {
        int selectedRow = employeeTable.getSelectedRow();
        if (selectedRow >= 0) {
            Employee emp = hr.employees.get(selectedRow);
            hr.removeEmployee(emp);
            refreshTable();
            updateStats();
        } else {
            JOptionPane.showMessageDialog(this, "Please select an employee.",
                "Warning", JOptionPane.WARNING_MESSAGE);
        }
    }

    private void findHighestSalary() {
        Employee highest = hr.findHighestSalaryEmployee();
        if (highest != null) {
            JOptionPane.showMessageDialog(this,
                "Highest Paid Employee:\n" + highest.toString(),
                "Result", JOptionPane.INFORMATION_MESSAGE);
        } else {
            JOptionPane.showMessageDialog(this, "No employees found.",
                "Result", JOptionPane.INFORMATION_MESSAGE);
        }
    }

    private void filterSeniorFullTime() {
        StringBuilder result = new StringBuilder("Senior Full-Time Employees:\n\n");
        int count = 0;

        for (Employee emp : hr.employees) {
            if (emp instanceof FullTimeEmployee) {
                FullTimeEmployee fullEmp = (FullTimeEmployee) emp;
                if (fullEmp.getStatus() == Status.senior) {
                    result.append(fullEmp.getName()).append("\n");
                    count++;
                }
            }
        }

        result.append("\nTotal: ").append(count);

        JOptionPane.showMessageDialog(this, result.toString(),
            "Filtered Results", JOptionPane.INFORMATION_MESSAGE);
    }

    private void refreshTable() {
        tableModel.setRowCount(0);

        for (Employee emp : hr.employees) {
            String type = "";
            String details = "";

            if (emp instanceof FullTimeEmployee) {
                type = "Full-Time";
                FullTimeEmployee fullEmp = (FullTimeEmployee) emp;
                details = "Status: " + fullEmp.getStatus();
            } else if (emp instanceof PartTimeEmployee) {
                type = "Part-Time";
                PartTimeEmployee partEmp = (PartTimeEmployee) emp;
                details = "Hours: " + partEmp.getWorkingHoursPerWeek();
            } else {
                type = "Base";
                details = "-";
            }

            tableModel.addRow(new Object[]{
                emp.getName(),
                emp.getEmail(),
                emp.getPhone(),
                String.format("$%.2f", emp.getSalary()),
                type,
                details
            });
        }
    }

    private void updateStats() {
        int total = hr.employees.size();
        int fullTime = 0;
        int partTime = 0;
        int senior = 0;
        double totalSalary = 0;

        for (Employee emp : hr.employees) {
            totalSalary += emp.getSalary();

            if (emp instanceof FullTimeEmployee) {
                fullTime++;
                FullTimeEmployee fullEmp = (FullTimeEmployee) emp;
                if (fullEmp.getStatus() == Status.senior) {
                    senior++;
                }
            } else if (emp instanceof PartTimeEmployee) {
                partTime++;
            }
        }

        double avgSalary = total > 0 ? totalSalary / total : 0;

        StringBuilder stats = new StringBuilder();
        stats.append("═══ STATISTICS ═══\n\n");
        stats.append(String.format("Total Employees: %d\n", total));
        stats.append(String.format("Full-Time: %d\n", fullTime));
        stats.append(String.format("Part-Time: %d\n", partTime));
        stats.append(String.format("Senior: %d\n\n", senior));
        stats.append(String.format("Total Salary: $%.2f\n", totalSalary));
        stats.append(String.format("Avg Salary: $%.2f\n", avgSalary));

        statsArea.setText(stats.toString());
    }

    private void addSampleData() {
        hr.addEmployee(new FullTimeEmployee("Alice Johnson", "123 Main St",
            "555-0101", "2020-01-15", "alice@company.com", 75000, Status.senior));
        hr.addEmployee(new FullTimeEmployee("Bob Smith", "456 Oak Ave",
            "555-0102", "2021-03-20", "bob@company.com", 60000, Status.junior));
        hr.addEmployee(new PartTimeEmployee("Carol White", "789 Pine Rd",
            "555-0103", "2022-06-10", "carol@company.com", 35000, 20));
        hr.addEmployee(new FullTimeEmployee("David Brown", "321 Elm St",
            "555-0104", "2019-11-05", "david@company.com", 85000, Status.senior));

        refreshTable();
        updateStats();
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new EmployeeManagementGUI());
    }
}
```

---

## Key Concepts Covered

### Inheritance Fundamentals

- **extends keyword**: Creating subclasses
- **is-a relationship**: Subclass is a type of parent class
- **super() call**: Invoking parent constructor
- **super.method()**: Calling parent methods
- **Method overriding**: Replacing parent method implementation
- **@Override annotation**: Compile-time verification

### Polymorphism

- **Polymorphic collections**: ArrayList<Parent> holding Child objects
- **Polymorphic parameters**: Methods accepting parent type
- **Dynamic method dispatch**: Correct overridden method called at runtime
- **Polymorphic return types**: Returning subclass as parent type

### Type System

- **instanceof operator**: Checking object type at runtime
- **Casting**: Converting parent reference to child reference
- **Type safety**: Why instanceof before casting
- **Reference vs object**: Variable type vs actual object type

### Method Overriding

- **toString() override**: Custom string representation
- **equals() override**: Custom equality logic
- **Chaining overrides**: Calling super.method() in override
- **@Override benefits**: Catching typos and signature mismatches

### Enums

- **enum declaration**: Defining constants
- **Type safety**: Compile-time checking
- **enum comparison**: Using == operator
- **enum in switch**: Pattern matching on constants

### Object-Oriented Design

- **Code reuse**: Common code in parent class
- **Extensibility**: Easy to add new employee types
- **Encapsulation**: Private fields with getters/setters
- **Single Responsibility**: Each class has one purpose

### ArrayList Operations

- **Generic collections**: ArrayList<Type>
- **add() method**: Adding elements
- **remove() method**: Removing by object (uses equals())
- **contains() method**: Checking existence (uses equals())
- **get() method**: Accessing by index
- **Enhanced for loop**: Iterating collections

### GUI Programming (Bonus)

- **instanceof in GUI**: Filtering and displaying different types
- **JComboBox with enum**: Dropdown of enum values
- **Dynamic table updates**: Refreshing after changes
- **Type-specific dialogs**: Different forms for different employee types
- **Polymorphic display**: Showing mixed types in one table
- **Statistics calculation**: Aggregating data across types
