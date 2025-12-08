# Week 5 - Lab: Static Variables and Encapsulation Practice

## Overview

This lab reinforces static variables, getters/setters, and the toString() method through two practical exercises: a hotel room booking system and a course enrollment manager.

---

## Exercise 1: Hotel Room Booking System

### Problem Statement

Create a `HotelRoom` class that manages room bookings and calculates prices with tax.

**Requirements:**

- **Private fields**:
  - `number` (int) - room number
  - `type` (String) - room type (e.g., "Single", "Double", "Suite")
  - `price` (double) - room price per night
  - `isBooked` (boolean) - booking status
- **Static field**: `tax` (double) - tax percentage applied to all rooms
- **Constructor**: Accepts room number, type, and price
- **Methods**:
  - `bookRoom()` - marks room as booked
  - `isBooked()` - returns booking status
  - Getters and setters for all fields
  - Static getter/setter for tax
  - `toString()` method

**Test Program Requirements:**

1. Create an array of 3 HotelRoom objects
2. Set a tax rate (e.g., 10%)
3. Fill array with user input
4. Book some rooms
5. Calculate and display total price including tax for booked rooms only

---

## Exercise 2: Course Enrollment System

### Problem Statement

Create a `Course` class that manages student enrollments with a maximum capacity.

**Requirements:**

- **Private fields**:
  - `courseName` (String) - name of the course
  - `enrolledStudents` (int) - current number of students
  - `maxStudents` (int) - maximum capacity
- **Constructor**: Accepts course name and maximum capacity
- **Methods**:
  - `enrollStudent()` - enrolls a student if space available
  - `isFull()` - returns true if course is at capacity
  - `getCourseName()` - returns course name
  - `getEnrolledStudents()` - returns current enrollment
  - `getMaxStudents()` - returns maximum capacity
  - `toString()` method

**Test Program Requirements:**

1. Create an array of 3 Course objects
2. Fill array with course information
3. Enroll various numbers of students
4. Display names of courses that are fully booked

---

## UML Diagrams

### HotelRoom Class Diagram

```
┌────────────────────────────────┐
│        HotelRoom               │
├────────────────────────────────┤
│ - number: int                  │
│ - type: String                 │
│ - price: double                │
│ - isBooked: boolean            │
│ - tax: static double           │
├────────────────────────────────┤
│ + HotelRoom(number: int,       │
│   type: String, price: double) │
│ + getNumber(): int             │
│ + setNumber(number: int): void │
│ + getPrice(): double           │
│ + setPrice(price: double): void│
│ + isBooked(): boolean          │
│ + bookRoom(): void             │
│ + getTax(): static double      │
│ + setTax(tax: double): static void│
│ + toString(): String           │
└────────────────────────────────┘
```

### Course Class Diagram

```
┌────────────────────────────────┐
│          Course                │
├────────────────────────────────┤
│ - courseName: String           │
│ - enrolledStudents: int        │
│ - maxStudents: int             │
├────────────────────────────────┤
│ + Course(courseName: String,   │
│   maxStudents: int)            │
│ + enrollStudent(): boolean     │
│ + isFull(): boolean            │
│ + getCourseName(): String      │
│ + getEnrolledStudents(): int   │
│ + getMaxStudents(): int        │
│ + toString(): String           │
└────────────────────────────────┘
```

---

## Implementation Guide

### Step 1: Understanding the Hotel Room System

Before coding, let's understand the requirements:

**Key Concepts:**

- **Static tax**: All rooms share the same tax rate
- **Booking status**: Track which rooms are reserved
- **Selective pricing**: Only count booked rooms in total

**Real-world scenario:**
A hotel has multiple rooms. Some are booked, some aren't. When calculating the bill, we only charge for booked rooms and add tax to each.

### Step 2: HotelRoom Class - Fields and Constructor

Create the HotelRoom class structure:

```java
public class HotelRoom {
    private int number;
    private String type;
    private double price;
    private boolean isBooked;
    private static double tax;

    public HotelRoom(int number, String type, double price) {
        this.number = number;
        this.type = type;
        this.price = price;
        // isBooked is false by default
    }
}
```

**Why is isBooked not in the constructor?**
Rooms start as available (unbooked). We'll book them later using `bookRoom()`.

### Step 3: HotelRoom Class - Booking Methods

Add methods to manage booking status:

```java
public void bookRoom() {
    isBooked = true;
}

public boolean isBooked() {
    return isBooked;
}
```

**Method naming:**

- `bookRoom()` - verb, performs an action
- `isBooked()` - question format for boolean getters

### Step 4: HotelRoom Class - Getters and Setters

Add standard getters and setters:

```java
public int getNumber() {
    return number;
}

public void setNumber(int number) {
    this.number = number;
}

public double getPrice() {
    return price;
}

public void setPrice(double price) {
    this.price = price;
}
```

**Static tax methods:**

```java
public static double getTax() {
    return tax;
}

public static void setTax(double tax) {
    HotelRoom.tax = tax;
}
```

**Why `HotelRoom.tax`?**
In static methods, we use the class name to access static fields for clarity, although just `tax` would also work.

### Step 5: HotelRoom Class - toString() Method

```java
@Override
public String toString() {
    return "HotelRoom [number=" + number + ", type=" + type +
           ", price=" + price + ", isBooked=" + isBooked + "]";
}
```

### Step 6: HotelRoom Test Program - Setup and Input

Create the test program:

```java
import java.util.Scanner;

public class Test {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        HotelRoom.setTax(10);  // Set 10% tax for all rooms
        HotelRoom[] rooms = new HotelRoom[3];

        for (int i = 0; i < rooms.length; i++) {
            System.out.println((i + 1) + ") Enter number: ");
            int number = sc.nextInt();

            sc.nextLine();  // Consume newline

            System.out.println("Enter type:");
            String type = sc.nextLine();

            System.out.println("Enter price:");
            double price = sc.nextDouble();

            rooms[i] = new HotelRoom(number, type, price);

            System.out.println("-----------------");
        }
    }
}
```

### Step 7: HotelRoom Test Program - Calculate Total with Tax

Book some rooms and calculate total:

```java
// Book specific rooms
rooms[1].bookRoom();  // Book second room
rooms[0].bookRoom();  // Book first room

double totalPrice = 0;

// Calculate total for booked rooms only
for (int i = 0; i < rooms.length; i++) {
    if (rooms[i].isBooked()) {
        totalPrice += rooms[i].getPrice();  // Add base price
        double tax = rooms[i].getPrice() * (HotelRoom.getTax() / 100);
        totalPrice += tax;  // Add tax
    }
}

System.out.println("Total price: " + totalPrice);
```

**Tax calculation:**

- Formula: `tax = price × (tax% / 100)`
- Example: $100 room with 10% tax = $100 + ($100 × 0.10) = $110

**Alternative (more concise):**

```java
for (HotelRoom room : rooms) {
    if (room.isBooked()) {
        totalPrice += room.getPrice() * (1 + HotelRoom.getTax() / 100);
    }
}
```

### Step 8: Understanding the Course System

**Key Concepts:**

- **Capacity management**: Limit enrollments to maximum
- **Enrollment tracking**: Count current students
- **Full detection**: Identify courses at capacity

**Real-world scenario:**
A university has courses with limited seats. Students enroll until the course is full. We need to know which courses can't accept more students.

### Step 9: Course Class - Implementation

Create the Course class:

```java
public class Course {
    private String courseName;
    private int enrolledStudents;
    private int maxStudents;

    public Course(String courseName, int maxStudents) {
        this.courseName = courseName;
        this.maxStudents = maxStudents;
        this.enrolledStudents = 0;  // Start with no students
    }

    public boolean enrollStudent() {
        if (enrolledStudents < maxStudents) {
            enrolledStudents++;
            return true;  // Enrollment successful
        }
        return false;  // Course is full
    }

    public boolean isFull() {
        return enrolledStudents >= maxStudents;
    }

    public String getCourseName() {
        return courseName;
    }

    public int getEnrolledStudents() {
        return enrolledStudents;
    }

    public int getMaxStudents() {
        return maxStudents;
    }

    @Override
    public String toString() {
        return "Course [name=" + courseName + ", enrolled=" +
               enrolledStudents + "/" + maxStudents + "]";
    }
}
```

**Why return boolean from enrollStudent()?**
It tells the caller whether enrollment succeeded or failed, allowing the program to handle full courses appropriately.

### Step 10: Course Test Program

Create a test program for the course system:

```java
import java.util.Scanner;

public class CourseTest {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Course[] courses = new Course[3];

        // Create courses
        for (int i = 0; i < courses.length; i++) {
            System.out.println("Course " + (i + 1) + ":");
            System.out.print("Enter course name: ");
            String name = sc.nextLine();

            System.out.print("Enter maximum students: ");
            int max = sc.nextInt();
            sc.nextLine();  // Consume newline

            courses[i] = new Course(name, max);
        }

        // Enroll students
        System.out.println("\n--- Enrollment Phase ---");
        for (int i = 0; i < courses.length; i++) {
            System.out.print("How many students to enroll in " +
                           courses[i].getCourseName() + "? ");
            int count = sc.nextInt();

            for (int j = 0; j < count; j++) {
                if (!courses[i].enrollStudent()) {
                    System.out.println("Course is full! Could only enroll " +
                                     courses[i].getEnrolledStudents() + " students.");
                    break;
                }
            }
        }

        // Display all courses
        System.out.println("\n--- All Courses ---");
        for (Course course : courses) {
            System.out.println(course);
        }

        // Display fully booked courses
        System.out.println("\n--- Fully Booked Courses ---");
        for (Course course : courses) {
            if (course.isFull()) {
                System.out.println(course.getCourseName());
            }
        }

        sc.close();
    }
}
```

---

## Complete Code Solutions

### HotelRoom.java

```java
public class HotelRoom {
    private int number;
    private String type;
    private double price;
    private boolean isBooked;
    private static double tax;

    public HotelRoom(int number, String type, double price) {
        this.number = number;
        this.type = type;
        this.price = price;
    }

    public double getPrice() {
        return price;
    }

    public void setPrice(double price) {
        this.price = price;
    }

    public int getNumber() {
        return number;
    }

    public void setNumber(int number) {
        this.number = number;
    }

    public boolean isBooked() {
        return isBooked;
    }

    public void bookRoom() {
        isBooked = true;
    }

    public static double getTax() {
        return tax;
    }

    public static void setTax(double tax) {
        HotelRoom.tax = tax;
    }

    @Override
    public String toString() {
        return "HotelRoom [number=" + number + ", type=" + type +
               ", price=" + price + ", isBooked=" + isBooked + "]";
    }
}
```

### HotelRoomTest.java

```java
import java.util.Scanner;

public class Test {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        HotelRoom.setTax(10);
        HotelRoom[] rooms = new HotelRoom[3];

        for (int i = 0; i < rooms.length; i++) {
            System.out.println((i + 1) + ") Enter number: ");
            int number = sc.nextInt();

            sc.nextLine();

            System.out.println("Enter type:");
            String type = sc.nextLine();

            System.out.println("Enter price:");
            double price = sc.nextDouble();

            rooms[i] = new HotelRoom(number, type, price);

            System.out.println("-----------------");
        }

        rooms[1].bookRoom();
        rooms[0].bookRoom();

        double totalPrice = 0;

        for (int i = 0; i < rooms.length; i++) {
            if (rooms[i].isBooked()) {
                totalPrice += rooms[i].getPrice();
                double tax = rooms[i].getPrice() * (HotelRoom.getTax() / 100);
                totalPrice += tax;
            }
        }

        System.out.println("Total price: " + totalPrice);

        sc.close();
    }
}
```

**Expected Output:**

```
1) Enter number:
101
Enter type:
Single
Enter price:
100
-----------------
2) Enter number:
102
Enter type:
Double
Enter price:
150
-----------------
3) Enter number:
103
Enter type:
Suite
Enter price:
300
-----------------
Total price: 275.0
```

**Calculation:** Room 101 ($100) + Room 102 ($150) = $250 + 10% tax ($25) = $275

### Course.java

```java
public class Course {
    private String courseName;
    private int enrolledStudents;
    private int maxStudents;

    public Course(String courseName, int maxStudents) {
        this.courseName = courseName;
        this.maxStudents = maxStudents;
        this.enrolledStudents = 0;
    }

    public boolean enrollStudent() {
        if (enrolledStudents < maxStudents) {
            enrolledStudents++;
            return true;
        }
        return false;
    }

    public boolean isFull() {
        return enrolledStudents >= maxStudents;
    }

    public String getCourseName() {
        return courseName;
    }

    public int getEnrolledStudents() {
        return enrolledStudents;
    }

    public int getMaxStudents() {
        return maxStudents;
    }

    @Override
    public String toString() {
        return "Course [name=" + courseName + ", enrolled=" +
               enrolledStudents + "/" + maxStudents + "]";
    }
}
```

### CourseTest.java

```java
import java.util.Scanner;

public class CourseTest {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Course[] courses = new Course[3];

        for (int i = 0; i < courses.length; i++) {
            System.out.println("Course " + (i + 1) + ":");
            System.out.print("Enter course name: ");
            String name = sc.nextLine();

            System.out.print("Enter maximum students: ");
            int max = sc.nextInt();
            sc.nextLine();

            courses[i] = new Course(name, max);
        }

        System.out.println("\n--- Enrollment Phase ---");
        for (int i = 0; i < courses.length; i++) {
            System.out.print("How many students to enroll in " +
                           courses[i].getCourseName() + "? ");
            int count = sc.nextInt();

            for (int j = 0; j < count; j++) {
                if (!courses[i].enrollStudent()) {
                    System.out.println("Course is full! Could only enroll " +
                                     courses[i].getEnrolledStudents() + " students.");
                    break;
                }
            }
        }

        System.out.println("\n--- All Courses ---");
        for (Course course : courses) {
            System.out.println(course);
        }

        System.out.println("\n--- Fully Booked Courses ---");
        for (Course course : courses) {
            if (course.isFull()) {
                System.out.println(course.getCourseName());
            }
        }

        sc.close();
    }
}
```

**Expected Output:**

```
Course 1:
Enter course name: Object-Oriented Programming
Enter maximum students: 30
Course 2:
Enter course name: Data Structures
Enter maximum students: 25
Course 3:
Enter course name: Algorithms
Enter maximum students: 20

--- Enrollment Phase ---
How many students to enroll in Object-Oriented Programming? 30
How many students to enroll in Data Structures? 28
Course is full! Could only enroll 25 students.
How many students to enroll in Algorithms? 15

--- All Courses ---
Course [name=Object-Oriented Programming, enrolled=30/30]
Course [name=Data Structures, enrolled=25/25]
Course [name=Algorithms, enrolled=15/20]

--- Fully Booked Courses ---
Object-Oriented Programming
Data Structures
```

---

## Bonus: Simple GUI Versions

### Hotel Booking System GUI

```java
import javax.swing.*;
import java.awt.*;
import java.util.ArrayList;

public class HotelGUI extends JFrame {
    private ArrayList<HotelRoom> rooms;
    private DefaultListModel<String> listModel;
    private JList<String> roomList;
    private JTextField numberField, typeField, priceField, taxField;
    private JLabel totalLabel;

    public HotelGUI() {
        rooms = new ArrayList<>();
        listModel = new DefaultListModel<>();
        HotelRoom.setTax(10);  // Default 10% tax

        setTitle("Hotel Booking System");
        setSize(700, 500);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Input panel
        JPanel inputPanel = new JPanel(new GridLayout(6, 2, 5, 5));
        inputPanel.setBorder(BorderFactory.createTitledBorder("Add Room"));

        inputPanel.add(new JLabel("Room Number:"));
        numberField = new JTextField();
        inputPanel.add(numberField);

        inputPanel.add(new JLabel("Room Type:"));
        typeField = new JTextField();
        inputPanel.add(typeField);

        inputPanel.add(new JLabel("Price per Night:"));
        priceField = new JTextField();
        inputPanel.add(priceField);

        inputPanel.add(new JLabel("Tax %:"));
        taxField = new JTextField("10");
        inputPanel.add(taxField);

        JButton addButton = new JButton("Add Room");
        addButton.addActionListener(e -> addRoom());
        inputPanel.add(addButton);

        JButton setTaxButton = new JButton("Update Tax Rate");
        setTaxButton.addActionListener(e -> updateTax());
        inputPanel.add(setTaxButton);

        // List panel with booking buttons
        JPanel centerPanel = new JPanel(new BorderLayout());

        roomList = new JList<>(listModel);
        JScrollPane scrollPane = new JScrollPane(roomList);
        scrollPane.setBorder(BorderFactory.createTitledBorder("Rooms"));

        JPanel buttonPanel = new JPanel(new FlowLayout());
        JButton bookButton = new JButton("Book Selected Room");
        bookButton.addActionListener(e -> bookSelectedRoom());
        buttonPanel.add(bookButton);

        JButton calculateButton = new JButton("Calculate Total");
        calculateButton.addActionListener(e -> calculateTotal());
        buttonPanel.add(calculateButton);

        centerPanel.add(scrollPane, BorderLayout.CENTER);
        centerPanel.add(buttonPanel, BorderLayout.SOUTH);

        // Total panel
        JPanel totalPanel = new JPanel();
        totalPanel.setBorder(BorderFactory.createTitledBorder("Total"));
        totalLabel = new JLabel("Total for booked rooms: $0.00");
        totalLabel.setFont(new Font("Arial", Font.BOLD, 16));
        totalPanel.add(totalLabel);

        add(inputPanel, BorderLayout.NORTH);
        add(centerPanel, BorderLayout.CENTER);
        add(totalPanel, BorderLayout.SOUTH);

        setVisible(true);
    }

    private void addRoom() {
        try {
            int number = Integer.parseInt(numberField.getText());
            String type = typeField.getText().trim();
            double price = Double.parseDouble(priceField.getText());

            if (type.isEmpty()) {
                JOptionPane.showMessageDialog(this, "Room type cannot be empty!");
                return;
            }

            HotelRoom room = new HotelRoom(number, type, price);
            rooms.add(room);
            updateRoomList();

            numberField.setText("");
            typeField.setText("");
            priceField.setText("");

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter valid numbers!");
        }
    }

    private void updateTax() {
        try {
            double tax = Double.parseDouble(taxField.getText());
            if (tax < 0 || tax > 100) {
                JOptionPane.showMessageDialog(this, "Tax must be between 0 and 100!");
                return;
            }
            HotelRoom.setTax(tax);
            JOptionPane.showMessageDialog(this, "Tax rate updated to " + tax + "%");
        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter a valid tax percentage!");
        }
    }

    private void bookSelectedRoom() {
        int selectedIndex = roomList.getSelectedIndex();
        if (selectedIndex == -1) {
            JOptionPane.showMessageDialog(this, "Please select a room to book!");
            return;
        }

        HotelRoom room = rooms.get(selectedIndex);
        if (room.isBooked()) {
            JOptionPane.showMessageDialog(this, "Room is already booked!");
        } else {
            room.bookRoom();
            updateRoomList();
            JOptionPane.showMessageDialog(this, "Room " + room.getNumber() + " booked successfully!");
        }
    }

    private void updateRoomList() {
        listModel.clear();
        for (HotelRoom room : rooms) {
            String status = room.isBooked() ? "BOOKED" : "Available";
            listModel.addElement(String.format("Room %d - %s - $%.2f - %s",
                                              room.getNumber(),
                                              room.toString().split("type=")[1].split(",")[0],
                                              room.getPrice(),
                                              status));
        }
    }

    private void calculateTotal() {
        double totalPrice = 0;
        int bookedCount = 0;

        for (HotelRoom room : rooms) {
            if (room.isBooked()) {
                double roomTotal = room.getPrice() * (1 + HotelRoom.getTax() / 100);
                totalPrice += roomTotal;
                bookedCount++;
            }
        }

        totalLabel.setText(String.format("Total for %d booked rooms (incl. %.1f%% tax): $%.2f",
                                        bookedCount, HotelRoom.getTax(), totalPrice));
    }

    public static void main(String[] args) {
        new HotelGUI();
    }
}
```

### Course Enrollment System GUI

```java
import javax.swing.*;
import java.awt.*;
import java.util.ArrayList;

public class CourseGUI extends JFrame {
    private ArrayList<Course> courses;
    private JTextArea displayArea;
    private JTextField nameField, maxField, courseComboIndex;
    private JComboBox<String> courseCombo;

    public CourseGUI() {
        courses = new ArrayList<>();

        setTitle("Course Enrollment System");
        setSize(700, 550);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Top panel - Add course
        JPanel topPanel = new JPanel(new GridLayout(3, 2, 5, 5));
        topPanel.setBorder(BorderFactory.createTitledBorder("Add New Course"));

        topPanel.add(new JLabel("Course Name:"));
        nameField = new JTextField();
        topPanel.add(nameField);

        topPanel.add(new JLabel("Maximum Students:"));
        maxField = new JTextField();
        topPanel.add(maxField);

        JButton addCourseButton = new JButton("Add Course");
        addCourseButton.addActionListener(e -> addCourse());
        topPanel.add(addCourseButton);

        JButton showFullButton = new JButton("Show Full Courses");
        showFullButton.addActionListener(e -> showFullCourses());
        topPanel.add(showFullButton);

        // Middle panel - Enrollment
        JPanel middlePanel = new JPanel(new FlowLayout());
        middlePanel.setBorder(BorderFactory.createTitledBorder("Enroll Students"));

        middlePanel.add(new JLabel("Select Course:"));
        courseCombo = new JComboBox<>();
        courseCombo.setPreferredSize(new Dimension(250, 25));
        middlePanel.add(courseCombo);

        JButton enrollButton = new JButton("Enroll 1 Student");
        enrollButton.addActionListener(e -> enrollStudent());
        middlePanel.add(enrollButton);

        JButton enroll5Button = new JButton("Enroll 5 Students");
        enroll5Button.addActionListener(e -> enrollMultiple(5));
        middlePanel.add(enroll5Button);

        // Display area
        displayArea = new JTextArea();
        displayArea.setEditable(false);
        displayArea.setFont(new Font("Monospaced", Font.PLAIN, 12));
        JScrollPane scrollPane = new JScrollPane(displayArea);
        scrollPane.setBorder(BorderFactory.createTitledBorder("Course Information"));

        add(topPanel, BorderLayout.NORTH);
        add(middlePanel, BorderLayout.CENTER);
        add(scrollPane, BorderLayout.SOUTH);

        updateDisplay();
        setVisible(true);
    }

    private void addCourse() {
        try {
            String name = nameField.getText().trim();
            int max = Integer.parseInt(maxField.getText());

            if (name.isEmpty()) {
                JOptionPane.showMessageDialog(this, "Course name cannot be empty!");
                return;
            }

            if (max <= 0) {
                JOptionPane.showMessageDialog(this, "Maximum students must be positive!");
                return;
            }

            Course course = new Course(name, max);
            courses.add(course);

            courseCombo.addItem(name);
            nameField.setText("");
            maxField.setText("");

            updateDisplay();
            JOptionPane.showMessageDialog(this, "Course added successfully!");

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter a valid number for max students!");
        }
    }

    private void enrollStudent() {
        enrollMultiple(1);
    }

    private void enrollMultiple(int count) {
        int selectedIndex = courseCombo.getSelectedIndex();
        if (selectedIndex == -1) {
            JOptionPane.showMessageDialog(this, "Please select a course!");
            return;
        }

        Course course = courses.get(selectedIndex);
        int enrolled = 0;

        for (int i = 0; i < count; i++) {
            if (course.enrollStudent()) {
                enrolled++;
            } else {
                break;
            }
        }

        if (enrolled < count) {
            JOptionPane.showMessageDialog(this,
                String.format("Course is full! Only enrolled %d out of %d students.",
                             enrolled, count));
        } else {
            JOptionPane.showMessageDialog(this,
                String.format("Successfully enrolled %d student(s)!", enrolled));
        }

        updateDisplay();
    }

    private void showFullCourses() {
        StringBuilder sb = new StringBuilder("Fully Booked Courses:\n\n");
        boolean found = false;

        for (Course course : courses) {
            if (course.isFull()) {
                sb.append("• ").append(course.getCourseName()).append("\n");
                found = true;
            }
        }

        if (!found) {
            sb.append("No courses are fully booked yet.");
        }

        JOptionPane.showMessageDialog(this, sb.toString());
    }

    private void updateDisplay() {
        StringBuilder sb = new StringBuilder();
        sb.append("═══════════════════════════════════════════════════════════\n");
        sb.append(String.format("%-35s %15s %10s\n", "COURSE NAME", "ENROLLED", "STATUS"));
        sb.append("═══════════════════════════════════════════════════════════\n");

        for (Course course : courses) {
            String status = course.isFull() ? "FULL" : "Open";
            sb.append(String.format("%-35s %4d/%-4d %14s\n",
                                   course.getCourseName(),
                                   course.getEnrolledStudents(),
                                   course.getMaxStudents(),
                                   status));
        }

        sb.append("═══════════════════════════════════════════════════════════\n");
        sb.append("Total Courses: ").append(courses.size()).append("\n");

        int fullCourses = 0;
        for (Course course : courses) {
            if (course.isFull()) fullCourses++;
        }
        sb.append("Fully Booked: ").append(fullCourses).append("\n");

        displayArea.setText(sb.toString());
    }

    public static void main(String[] args) {
        new CourseGUI();
    }
}
```

---

## Key Concepts Covered

### Object-Oriented Programming

- **Static variables**: Shared data across all instances (tax rate)
- **Encapsulation**: Private fields with controlled access
- **Boolean methods**: Methods returning true/false for status checks
- **Method return values**: Using return values to indicate success/failure
- **Object state management**: Tracking and modifying object properties

### Java Fundamentals

- Private access modifier for data protection
- Boolean fields and methods
- Static vs instance members
- Method naming conventions (is/get/set)
- Scanner buffer management
- Enhanced for-loop syntax

### Business Logic

- Tax calculation on prices
- Conditional pricing (only booked items)
- Capacity management and enrollment limits
- Status tracking (booked/available, full/open)
- Aggregate calculations (totals, counts)

### Data Structures

- Arrays of custom objects
- ArrayList for dynamic collections
- Filtering and searching through collections

### GUI Programming

- Multiple panel layouts
- JComboBox for selection lists
- Dynamic content updates
- Interactive enrollment system
- Real-time calculation display
- Status indicators and visual feedback
- Form validation and error handling

### Best Practices

- Input validation for negative values
- Capacity checking before enrollment
- Clear feedback messages
- Resource cleanup (Scanner.close())
- Meaningful variable and method names
- Separation of concerns (data vs presentation)
- User-friendly interfaces
