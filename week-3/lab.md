# Week 3 - Lab: Building a Student Class

## Overview

This lab reinforces Object-Oriented Programming concepts by creating a Student class that manages student academic information including GPA calculation.

---

## Exercise: Student GPA Calculator

### Problem Statement

Create a `Student` class that tracks a student's academic performance and calculates their Grade Point Average (GPA).

**Class Requirements:**

- Data fields:
  - `name` (String) - student's name
  - `creditHours` (int) - total credit hours taken
  - `points` (int) - total quality points earned
  - `gpa` (double) - Grade Point Average (default: 0.0)
- Constructor that accepts name, credit hours, and points
- Method `calculateGPA()` that computes and returns the GPA

**GPA Formula:**

```
GPA = Total Points / Total Credit Hours
```

**Test Program Requirements:**

1. Create a Student object with a user-defined name
2. Set credit hours to 6 and points to 20
3. Calculate the GPA
4. Print all student data

**Discussion Question:**
What would change if we modified the `calculateGPA()` method to update the GPA variable directly instead of returning the value?

---

## UML Diagram

```
┌────────────────────────────┐
│         Student            │
├────────────────────────────┤
│ - name: String             │
│ - creditHours: int         │
│ - points: int              │
│ - gpa: double              │
├────────────────────────────┤
│ + Student(name: String,    │
│   creditHours: int,        │
│   points: int)             │
│ + calculateGPA(): double   │
└────────────────────────────┘
```

---

## Implementation Guide

### Step 1: Understanding the Problem

Before coding, let's break down what we need:

- **Student Information**: We need to store personal and academic data
- **GPA Calculation**: We need a method to compute GPA from points and credit hours
- **Initialization**: We need a constructor to create student objects with initial data

**Real-world analogy**: Think of the Student class as a student record card that stores grades and automatically calculates the GPA.

### Step 2: Creating the Student Class - Data Fields

Define the class with all necessary data fields:

```java
public class Student {
    String name;
    int creditHrs, points;
    double gpa;
}
```

**Explanation:**

- `name`: Stores the student's name
- `creditHrs`: Total credit hours (e.g., taking 3 courses × 2 credits = 6 credits)
- `points`: Quality points earned (based on grades)
- `gpa`: The calculated Grade Point Average

### Step 3: Student Class - Constructor

Create a constructor to initialize student data:

```java
Student(String name, int creditHrs, int points) {
    this.name = name;
    this.creditHrs = creditHrs;
    this.points = points;
}
```

**Why use `this`?**
The `this` keyword distinguishes between:

- `this.name` - the instance variable (belongs to the object)
- `name` - the parameter (passed to the constructor)

Without `this`, Java wouldn't know which variable you're referring to.

### Step 4: Student Class - calculateGPA Method

Implement the GPA calculation:

```java
double calculateGPA() {
    return points / creditHrs;
}
```

**Wait, there's a problem!** This performs integer division. Let's fix it:

```java
double calculateGPA() {
    return (double) points / creditHrs;
}
```

Or better yet:

```java
double calculateGPA() {
    return points / (double) creditHrs;
}
```

**Why cast to double?**

- Integer division: `20 / 6 = 3` ❌
- Floating-point division: `20.0 / 6.0 = 3.333...` ✓

### Step 5: Creating the Test Program

Now let's create a program to test our Student class:

```java
public class Example1 {
    public static void main(String[] args) {
        // Create a student object
        Student s1 = new Student("Mohamed", 6, 20);

        // Calculate and store GPA
        s1.gpa = s1.calculateGPA();

        // Display all student information
        System.out.print("Name: " + s1.name + ", ");
        System.out.print("Credit Hrs: " + s1.creditHrs + ", ");
        System.out.print("Points: " + s1.points + ", ");
        System.out.print("GPA: " + s1.gpa);
    }
}
```

### Step 6: Alternative Approaches

**Approach 1: Method Returns GPA** (Current implementation)

```java
double calculateGPA() {
    return points / (double) creditHrs;
}

// Usage:
s1.gpa = s1.calculateGPA();
```

**Approach 2: Method Sets GPA** (Alternative)

```java
void calculateGPA() {
    this.gpa = points / (double) creditHrs;
}

// Usage:
s1.calculateGPA();  // GPA is automatically updated
```

**Which is better?**

- **Return approach**: More flexible - you can use the value without storing it
- **Setter approach**: More convenient - automatically updates the object

### Step 7: Enhanced Version with Input

Let's make the program interactive:

```java
import java.util.Scanner;

public class StudentTest {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Get student information from user
        System.out.print("Enter student name: ");
        String name = sc.nextLine();

        System.out.print("Enter credit hours: ");
        int creditHrs = sc.nextInt();

        System.out.print("Enter points: ");
        int points = sc.nextInt();

        // Create student and calculate GPA
        Student student = new Student(name, creditHrs, points);
        student.gpa = student.calculateGPA();

        // Display results
        System.out.println("\n--- Student Information ---");
        System.out.println("Name: " + student.name);
        System.out.println("Credit Hours: " + student.creditHrs);
        System.out.println("Points: " + student.points);
        System.out.printf("GPA: %.2f\n", student.gpa);

        sc.close();
    }
}
```

---

## Complete Code Solutions

### Student.java (Version 1: Return GPA)

```java
public class Student {

    String name;
    int creditHrs, points;
    double gpa;

    Student(String name, int creditHrs, int points) {
        this.name = name;
        this.creditHrs = creditHrs;
        this.points = points;
    }

    double calculateGPA() {
        return points / (double) creditHrs;
    }
}
```

### Student.java (Version 2: Set GPA)

```java
public class Student {

    String name;
    int creditHrs, points;
    double gpa;

    Student(String name, int creditHrs, int points) {
        this.name = name;
        this.creditHrs = creditHrs;
        this.points = points;
    }

    void calculateGPA() {
        this.gpa = points / (double) creditHrs;
    }
}
```

### Example1.java (Basic Test)

```java
public class Example1 {

    public static void main(String[] args) {
        Student s1 = new Student("Mohamed", 6, 20);
        s1.gpa = s1.calculateGPA();

        System.out.print("Name: " + s1.name + ", ");
        System.out.print("Credit Hrs: " + s1.creditHrs + ", ");
        System.out.print("Points: " + s1.points + ", ");
        System.out.print("GPA: " + s1.gpa);
    }
}
```

**Expected Output:**

```
Name: Mohamed, Credit Hrs: 6, Points: 20, GPA: 3.3333333333333335
```

### StudentTest.java (Interactive Version)

```java
import java.util.Scanner;

public class StudentTest {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter student name: ");
        String name = sc.nextLine();

        System.out.print("Enter credit hours: ");
        int creditHrs = sc.nextInt();

        System.out.print("Enter points: ");
        int points = sc.nextInt();

        Student student = new Student(name, creditHrs, points);
        student.gpa = student.calculateGPA();

        System.out.println("\n--- Student Information ---");
        System.out.println("Name: " + student.name);
        System.out.println("Credit Hours: " + student.creditHrs);
        System.out.println("Points: " + student.points);
        System.out.printf("GPA: %.2f\n", student.gpa);

        sc.close();
    }
}
```

---

## Bonus: Simple GUI Version

### Student GPA Calculator GUI

```java
import javax.swing.*;
import java.awt.*;

public class StudentGUI extends JFrame {
    private JTextField nameField, creditHrsField, pointsField;
    private JLabel gpaLabel;

    public StudentGUI() {
        setTitle("Student GPA Calculator");
        setSize(400, 250);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(5, 2, 10, 10));

        // Input fields
        add(new JLabel("Student Name:"));
        nameField = new JTextField();
        add(nameField);

        add(new JLabel("Credit Hours:"));
        creditHrsField = new JTextField();
        add(creditHrsField);

        add(new JLabel("Points:"));
        pointsField = new JTextField();
        add(pointsField);

        // Calculate button
        JButton calculateButton = new JButton("Calculate GPA");
        calculateButton.addActionListener(e -> calculateGPA());
        add(calculateButton);
        add(new JLabel("")); // Empty cell

        // Result label
        add(new JLabel("GPA:"));
        gpaLabel = new JLabel("--");
        gpaLabel.setFont(new Font("Arial", Font.BOLD, 16));
        add(gpaLabel);

        setVisible(true);
    }

    private void calculateGPA() {
        try {
            String name = nameField.getText().trim();
            int creditHrs = Integer.parseInt(creditHrsField.getText());
            int points = Integer.parseInt(pointsField.getText());

            if (creditHrs <= 0) {
                gpaLabel.setText("Error: Credit hours must be > 0");
                gpaLabel.setForeground(Color.RED);
                return;
            }

            Student student = new Student(name, creditHrs, points);
            double gpa = student.calculateGPA();

            gpaLabel.setText(String.format("%.2f", gpa));

            // Color code based on GPA
            if (gpa >= 3.5) {
                gpaLabel.setForeground(new Color(0, 128, 0)); // Dark green
            } else if (gpa >= 2.5) {
                gpaLabel.setForeground(Color.BLUE);
            } else if (gpa >= 2.0) {
                gpaLabel.setForeground(Color.ORANGE);
            } else {
                gpaLabel.setForeground(Color.RED);
            }

        } catch (NumberFormatException ex) {
            gpaLabel.setText("Error: Invalid input");
            gpaLabel.setForeground(Color.RED);
        }
    }

    public static void main(String[] args) {
        new StudentGUI();
    }
}
```

### Student Records Manager GUI

```java
import javax.swing.*;
import java.awt.*;
import java.util.ArrayList;

public class StudentManagerGUI extends JFrame {
    private ArrayList<Student> students;
    private DefaultListModel<String> listModel;
    private JList<String> studentList;
    private JTextField nameField, creditHrsField, pointsField;
    private JLabel statsLabel;

    public StudentManagerGUI() {
        students = new ArrayList<>();
        listModel = new DefaultListModel<>();

        setTitle("Student Records Manager");
        setSize(600, 450);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Input panel
        JPanel inputPanel = new JPanel(new GridLayout(4, 2, 5, 5));
        inputPanel.setBorder(BorderFactory.createTitledBorder("Add Student"));

        inputPanel.add(new JLabel("Name:"));
        nameField = new JTextField();
        inputPanel.add(nameField);

        inputPanel.add(new JLabel("Credit Hours:"));
        creditHrsField = new JTextField();
        inputPanel.add(creditHrsField);

        inputPanel.add(new JLabel("Points:"));
        pointsField = new JTextField();
        inputPanel.add(pointsField);

        JButton addButton = new JButton("Add Student");
        addButton.addActionListener(e -> addStudent());
        inputPanel.add(addButton);

        JButton clearButton = new JButton("Clear All");
        clearButton.addActionListener(e -> clearStudents());
        inputPanel.add(clearButton);

        // List panel
        studentList = new JList<>(listModel);
        JScrollPane scrollPane = new JScrollPane(studentList);
        scrollPane.setBorder(BorderFactory.createTitledBorder("Student Records"));

        // Statistics panel
        JPanel statsPanel = new JPanel(new FlowLayout());
        statsPanel.setBorder(BorderFactory.createTitledBorder("Statistics"));
        statsLabel = new JLabel("Total Students: 0 | Average GPA: --");
        statsPanel.add(statsLabel);

        add(inputPanel, BorderLayout.NORTH);
        add(scrollPane, BorderLayout.CENTER);
        add(statsPanel, BorderLayout.SOUTH);

        setVisible(true);
    }

    private void addStudent() {
        try {
            String name = nameField.getText().trim();
            int creditHrs = Integer.parseInt(creditHrsField.getText());
            int points = Integer.parseInt(pointsField.getText());

            if (name.isEmpty()) {
                JOptionPane.showMessageDialog(this, "Please enter a name");
                return;
            }

            if (creditHrs <= 0) {
                JOptionPane.showMessageDialog(this, "Credit hours must be positive");
                return;
            }

            Student student = new Student(name, creditHrs, points);
            student.gpa = student.calculateGPA();
            students.add(student);

            String displayText = String.format("%s - GPA: %.2f (CH: %d, P: %d)",
                                              name, student.gpa, creditHrs, points);
            listModel.addElement(displayText);

            updateStatistics();

            // Clear input fields
            nameField.setText("");
            creditHrsField.setText("");
            pointsField.setText("");

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter valid numbers");
        }
    }

    private void clearStudents() {
        students.clear();
        listModel.clear();
        updateStatistics();
    }

    private void updateStatistics() {
        if (students.isEmpty()) {
            statsLabel.setText("Total Students: 0 | Average GPA: --");
            return;
        }

        double totalGPA = 0;
        for (Student s : students) {
            totalGPA += s.gpa;
        }
        double avgGPA = totalGPA / students.size();

        statsLabel.setText(String.format("Total Students: %d | Average GPA: %.2f",
                                        students.size(), avgGPA));
    }

    public static void main(String[] args) {
        new StudentManagerGUI();
    }
}
```

---

## Discussion: Return vs. Set Methods

### Return Approach (Current Implementation)

```java
double calculateGPA() {
    return points / (double) creditHrs;
}

// Usage:
s1.gpa = s1.calculateGPA();
```

**Advantages:**

- ✓ Flexible - can use the value without storing it
- ✓ Can use in expressions: `if (s1.calculateGPA() > 3.0)`
- ✓ Doesn't modify object state automatically
- ✓ Functional programming style

**Disadvantages:**

- ✗ Must manually assign to `gpa` field
- ✗ Extra step required

### Setter Approach (Alternative)

```java
void calculateGPA() {
    this.gpa = points / (double) creditHrs;
}

// Usage:
s1.calculateGPA();
```

**Advantages:**

- ✓ Convenient - one step updates the field
- ✓ Clear intent - "calculate and store"
- ✓ Less code in test program

**Disadvantages:**

- ✗ Less flexible - can't use value directly
- ✗ Side effect - modifies object state
- ✗ Can't use in expressions

### Best Practice

**Use return approach when:**

- The value might be used without storing
- You want flexibility
- You follow functional programming principles

**Use setter approach when:**

- The value should always be stored
- You want simplicity
- The calculation is expensive and should be cached

---

## Key Concepts Covered

### Object-Oriented Programming

- Class design and structure
- Constructor usage
- Method implementation
- The `this` keyword
- Object instantiation

### Java Fundamentals

- Data type casting (int to double)
- Integer vs. floating-point division
- Method return types (`void` vs. `double`)
- String formatting with `printf`

### GUI Programming

- Interactive form creation
- Input validation
- Dynamic list management
- ArrayList for collections
- Statistics calculation
- Color-coded feedback

### Software Design

- Difference between return and setter methods
- Method design considerations
- Code organization
- User experience design

### Real-World Application

- Academic record management
- GPA calculation systems
- Student information systems
- Grade tracking applications
