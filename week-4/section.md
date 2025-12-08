# Week 4 - Section: Static Members, Getters/Setters, and Method Overloading

## Overview

This section explores advanced OOP concepts including static variables and methods, accessor and mutator methods (getters/setters), method overloading, and the toString() method. Students will build classes that track object counts and calculate distances between points.

---

## Exercise 1: The MyPoint Class

### Problem Statement

Design a class named `MyPoint` to represent a point with x and y coordinates in 2D space.

**Requirements:**

- Private data fields `x` and `y` representing coordinates
- Getter methods for x and y
- No-arg constructor that creates point (0, 0)
- Parameterized constructor for specific coordinates
- Instance method `distance(MyPoint p2)` - returns distance to another MyPoint
- Instance method `distance(double x2, double y2)` - returns distance to coordinates
- Static method `distance(MyPoint p1, MyPoint p2)` - returns distance between two points

**Distance Formula:**

```
distance = √[(x2 - x1)² + (y2 - y1)²]
```

**Test Program:**
Create points (0, 0) and (10, 30.5) and display the distance between them.

---

## Exercise 2: The Bicycle Class

### Problem Statement

Create a `Bicycle` class that models a bicycle with gears and speed control.

**Requirements:**

- Private field `gears` - number of gears (initialized in constructor)
- Private field `speed` - current speed (must be between 0 and MAX_SPEED)
- Constant `MAX_SPEED` - maximum speed the bicycle can reach
- Static counter to track total bicycles created
- Getters and setters for all fields
- Method `speedup(int value)` - increases speed (respecting MAX_SPEED)
- Method `applyBrake(int value)` - decreases speed (minimum 0)
- Override `toString()` method

**Test Program:**
Create 2 Bicycle objects, call speedup() on one and applyBrake() on the other, display both using toString(), and show the total count.

---

## UML Diagrams

### MyPoint Class Diagram

```
┌─────────────────────────────────┐
│          MyPoint                │
├─────────────────────────────────┤
│ - x: double                     │
│ - y: double                     │
├─────────────────────────────────┤
│ + MyPoint()                     │
│ + MyPoint(x: double, y: double) │
│ + getX(): double                │
│ + getY(): double                │
│ + distance(p2: MyPoint): double │
│ + distance(x2: double,          │
│   y2: double): double           │
│ + distance(p1: MyPoint,         │
│   p2: MyPoint): double {static} │
└─────────────────────────────────┘
```

### Bicycle Class Diagram

```
┌──────────────────────────────┐
│        Bicycle               │
├──────────────────────────────┤
│ - gears: int                 │
│ - speed: int                 │
│ - MAX_SPEED: int {final}     │
│ - counter: int {static}      │
├──────────────────────────────┤
│ + Bicycle(gears: int)        │
│ + getGears(): int            │
│ + setGears(gears: int): void │
│ + getSpeed(): int            │
│ + setSpeed(speed: int): void │
│ + speedup(value: int): void  │
│ + applyBrake(value: int): void│
│ + toString(): String         │
└──────────────────────────────┘
```

---

## Implementation Guide

### Step 1: Understanding Private Fields and Encapsulation

**Encapsulation** is one of the core principles of OOP:

```java
public class MyPoint {
    private double x, y;  // Private = can only be accessed within this class
}
```

**Why use private?**

- **Data Protection**: Prevents external code from directly modifying internal state
- **Control**: You can add validation in setter methods
- **Flexibility**: Internal implementation can change without affecting external code

**Accessing private fields:**

```java
// Wrong: myPoint.x = 5;  // Won't compile - x is private
// Right: double xValue = myPoint.getX();  // Use getter method
```

### Step 2: MyPoint Class - Constructors

Create both no-arg and parameterized constructors:

```java
public class MyPoint {
    private double x, y;

    // No-arg constructor - creates point at origin
    MyPoint() {
        x = 0;
        y = 0;
    }

    // Parameterized constructor - creates point at specific location
    MyPoint(double x, double y) {
        this.x = x;
        this.y = y;
    }
}
```

**The `this` keyword** distinguishes between:

- `this.x` - the instance variable
- `x` - the parameter

### Step 3: MyPoint Class - Getter Methods

Getters provide read-only access to private fields:

```java
double getX() {
    return x;
}

double getY() {
    return y;
}
```

**Naming convention:**

- `get` + FieldName (capitalized)
- Returns the field's value
- No parameters needed

### Step 4: Understanding Method Overloading

**Method Overloading**: Multiple methods with the same name but different parameters.

```java
// Version 1: Takes a MyPoint object
double distance(MyPoint p2) {
    return Math.sqrt(Math.pow(p2.x - x, 2) + Math.pow(p2.y - y, 2));
}

// Version 2: Takes individual coordinates
double distance(double x2, double y2) {
    return Math.sqrt(Math.pow(x2 - x, 2) + Math.pow(y2 - y, 2));
}
```

Java determines which method to call based on the arguments:

- `point.distance(anotherPoint)` → calls version 1
- `point.distance(10, 20)` → calls version 2

### Step 5: MyPoint Class - Static Method

A **static method** belongs to the class, not to instances:

```java
static double distance(MyPoint p1, MyPoint p2) {
    return Math.sqrt(Math.pow(p2.x - p1.x, 2) + Math.pow(p2.y - p1.y, 2));
}
```

**Usage:**

```java
// Instance method: point1.distance(point2)
// Static method: MyPoint.distance(point1, point2)
```

**When to use static:**

- Method doesn't need access to instance state
- Method is a utility function
- Method operates on parameters only

### Step 6: Understanding the Distance Formula

The Euclidean distance formula:

```
distance = √[(x2 - x1)² + (y2 - y1)²]
```

**In Java:**

```java
Math.sqrt(Math.pow(x2 - x, 2) + Math.pow(y2 - y, 2))
```

**Breaking it down:**

- `Math.pow(value, 2)` - squares a value
- `x2 - x` - difference in x coordinates
- `y2 - y` - difference in y coordinates
- `Math.sqrt()` - square root of the sum

### Step 7: Testing MyPoint Class

```java
public class TestMyPoint {
    public static void main(String[] args) {
        // Create two points
        MyPoint p1 = new MyPoint();           // (0, 0)
        MyPoint p2 = new MyPoint(10, 30.5);   // (10, 30.5)

        // Test instance method
        System.out.println("Distance using instance method: " + p1.distance(p2));

        // Test overloaded method
        System.out.println("Distance using coordinates: " + p1.distance(10, 30.5));

        // Test static method
        System.out.println("Distance using static method: " + MyPoint.distance(p1, p2));
    }
}
```

All three approaches should give the same result: **32.0156...**

### Step 8: Bicycle Class - Understanding Final and Static

```java
public class Bicycle {
    private int gears, speed;

    static int counter = 0;      // Shared across all Bicycle objects
    final int MAX_SPEED = 25;    // Cannot be changed after initialization
}
```

**`static` keyword:**

- Variable belongs to the class, not instances
- All objects share the same variable
- Perfect for counting objects

**`final` keyword:**

- Value cannot be changed after initialization
- Convention: Use UPPERCASE for final constants
- Makes the code safer and clearer

### Step 9: Bicycle Class - Constructor and Counter

```java
public Bicycle(int gears) {
    this.gears = gears;
    counter++;  // Increment count each time a Bicycle is created
}
```

**How counter works:**

```java
Bicycle b1 = new Bicycle(7);  // counter = 1
Bicycle b2 = new Bicycle(8);  // counter = 2
System.out.println(Bicycle.counter);  // Prints: 2
```

### Step 10: Bicycle Class - Speed Control Methods

Implement speedup with boundary checking:

```java
void speedup(int value) {
    if (speed + value <= MAX_SPEED)
        speed += value;
    else
        speed = MAX_SPEED;  // Cap at maximum
}
```

Implement applyBrake with minimum checking:

```java
void applyBrake(int value) {
    if (speed - value >= 0)
        speed -= value;
    else
        speed = 0;  // Can't go below 0
}
```

**Why boundary checking?**

- Prevents invalid states (negative speed or exceeding maximum)
- Makes the class more robust
- Follows real-world constraints

### Step 11: Overriding toString()

The `toString()` method converts an object to a string representation:

```java
@Override
public String toString() {
    return "Bicycle [gears=" + gears + ", speed=" + speed + "]";
}
```

**The `@Override` annotation:**

- Tells Java you're overriding a parent class method
- Helps catch errors if method signature is wrong
- Improves code readability

**Usage:**

```java
Bicycle bike = new Bicycle(7);
System.out.println(bike);  // Automatically calls toString()
// Output: Bicycle [gears=7, speed=0]
```

---

## Complete Code Solutions

### MyPoint.java

```java
public class MyPoint {
    private double x, y;

    MyPoint() {
        x = 0;
        y = 0;
    }

    MyPoint(double x, double y) {
        this.x = x;
        this.y = y;
    }

    double distance(MyPoint p2) {
        return Math.sqrt(Math.pow(p2.x - x, 2) + Math.pow(p2.y - y, 2));
    }

    double distance(double x2, double y2) {
        return Math.sqrt(Math.pow(x2 - x, 2) + Math.pow(y2 - y, 2));
    }

    static double distance(MyPoint p1, MyPoint p2) {
        return Math.sqrt(Math.pow(p2.x - p1.x, 2) + Math.pow(p2.y - p1.y, 2));
    }

    double getX() {
        return x;
    }

    double getY() {
        return y;
    }
}
```

### TestMyPoint.java

```java
public class TestMyPoint {

    public static void main(String[] args) {
        MyPoint p1 = new MyPoint();
        MyPoint p2 = new MyPoint(10, 30.5);

        System.out.println("Point 1: (" + p1.getX() + ", " + p1.getY() + ")");
        System.out.println("Point 2: (" + p2.getX() + ", " + p2.getY() + ")");

        System.out.println("\nDistance using instance method: " + p1.distance(p2));
        System.out.println("Distance using coordinates: " + p1.distance(10, 30.5));
        System.out.println("Distance using static method: " + MyPoint.distance(p1, p2));
    }
}
```

**Expected Output:**

```
Point 1: (0.0, 0.0)
Point 2: (10.0, 30.5)

Distance using instance method: 32.01562118716424
Distance using coordinates: 32.01562118716424
Distance using static method: 32.01562118716424
```

### Bicycle.java

```java
public class Bicycle {
    private int gears, speed;
    static int counter = 0;
    final int MAX_SPEED = 25;

    public Bicycle(int gears) {
        this.gears = gears;
        counter++;
    }

    public int getGears() {
        return gears;
    }

    public void setGears(int gears) {
        this.gears = gears;
    }

    public int getSpeed() {
        return speed;
    }

    public void setSpeed(int speed) {
        this.speed = speed;
    }

    void speedup(int value) {
        if (speed + value <= MAX_SPEED)
            speed += value;
        else
            speed = MAX_SPEED;
    }

    void applyBrake(int value) {
        if (speed - value >= 0)
            speed -= value;
        else
            speed = 0;
    }

    @Override
    public String toString() {
        return "Bicycle [gears=" + gears + ", speed=" + speed + "]";
    }
}
```

### Example1.java (Bicycle Test)

```java
public class Example1 {

    public static void main(String[] args) {
        Bicycle b1 = new Bicycle(7);
        Bicycle b2 = new Bicycle(8);

        // Test speedup - trying to go over max
        b1.speedup(10);
        b1.speedup(10);
        b1.speedup(10);  // Total: 30, but capped at MAX_SPEED

        System.out.println(b1);

        // Test brake - trying to go below 0
        b2.speedup(10);
        b2.applyBrake(20);  // Would be -10, but capped at 0
        System.out.println(b2);

        System.out.println("Bicycle count: " + Bicycle.counter);
    }
}
```

**Expected Output:**

```
Bicycle [gears=7, speed=25]
Bicycle [gears=8, speed=0]
Bicycle count: 2
```

---

## Bonus: Simple GUI Versions

### MyPoint Distance Calculator GUI

```java
import javax.swing.*;
import java.awt.*;

public class MyPointGUI extends JFrame {
    private JTextField x1Field, y1Field, x2Field, y2Field;
    private JLabel distanceLabel;

    public MyPointGUI() {
        setTitle("Distance Calculator");
        setSize(400, 300);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(6, 2, 10, 10));

        // Point 1 inputs
        add(new JLabel("Point 1 X:"));
        x1Field = new JTextField("0");
        add(x1Field);

        add(new JLabel("Point 1 Y:"));
        y1Field = new JTextField("0");
        add(y1Field);

        // Point 2 inputs
        add(new JLabel("Point 2 X:"));
        x2Field = new JTextField("10");
        add(x2Field);

        add(new JLabel("Point 2 Y:"));
        y2Field = new JTextField("30.5");
        add(y2Field);

        // Calculate button
        JButton calculateButton = new JButton("Calculate Distance");
        calculateButton.addActionListener(e -> calculateDistance());
        add(calculateButton);
        add(new JLabel("")); // Empty cell

        // Result label
        add(new JLabel("Distance:"));
        distanceLabel = new JLabel("--");
        distanceLabel.setFont(new Font("Arial", Font.BOLD, 14));
        add(distanceLabel);

        setVisible(true);
    }

    private void calculateDistance() {
        try {
            double x1 = Double.parseDouble(x1Field.getText());
            double y1 = Double.parseDouble(y1Field.getText());
            double x2 = Double.parseDouble(x2Field.getText());
            double y2 = Double.parseDouble(y2Field.getText());

            MyPoint p1 = new MyPoint(x1, y1);
            MyPoint p2 = new MyPoint(x2, y2);

            double distance = p1.distance(p2);

            distanceLabel.setText(String.format("%.2f units", distance));
            distanceLabel.setForeground(Color.BLUE);
        } catch (NumberFormatException ex) {
            distanceLabel.setText("Error: Invalid input");
            distanceLabel.setForeground(Color.RED);
        }
    }

    public static void main(String[] args) {
        new MyPointGUI();
    }
}
```

### Bicycle Speed Control GUI

```java
import javax.swing.*;
import java.awt.*;

public class BicycleGUI extends JFrame {
    private Bicycle bicycle;
    private JLabel speedLabel, gearLabel, statusLabel;
    private JTextField speedChangeField;

    public BicycleGUI() {
        bicycle = new Bicycle(7);  // Create a 7-gear bicycle

        setTitle("Bicycle Speed Controller");
        setSize(400, 350);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Info panel
        JPanel infoPanel = new JPanel(new GridLayout(3, 1, 5, 5));
        infoPanel.setBorder(BorderFactory.createTitledBorder("Bicycle Info"));

        gearLabel = new JLabel("Gears: " + bicycle.getGears(), SwingConstants.CENTER);
        gearLabel.setFont(new Font("Arial", Font.BOLD, 14));

        speedLabel = new JLabel("Current Speed: 0 km/h", SwingConstants.CENTER);
        speedLabel.setFont(new Font("Arial", Font.BOLD, 18));
        speedLabel.setForeground(Color.BLUE);

        statusLabel = new JLabel("Ready", SwingConstants.CENTER);

        infoPanel.add(gearLabel);
        infoPanel.add(speedLabel);
        infoPanel.add(statusLabel);

        // Control panel
        JPanel controlPanel = new JPanel(new GridLayout(3, 1, 5, 5));
        controlPanel.setBorder(BorderFactory.createTitledBorder("Controls"));

        JPanel inputPanel = new JPanel(new FlowLayout());
        inputPanel.add(new JLabel("Speed Change:"));
        speedChangeField = new JTextField("5", 10);
        inputPanel.add(speedChangeField);

        JPanel buttonPanel = new JPanel(new FlowLayout());
        JButton speedupButton = new JButton("⬆ Speed Up");
        JButton brakeButton = new JButton("⬇ Apply Brake");
        JButton resetButton = new JButton("⟲ Reset");

        speedupButton.addActionListener(e -> speedUp());
        brakeButton.addActionListener(e -> applyBrake());
        resetButton.addActionListener(e -> reset());

        buttonPanel.add(speedupButton);
        buttonPanel.add(brakeButton);
        buttonPanel.add(resetButton);

        controlPanel.add(inputPanel);
        controlPanel.add(buttonPanel);
        controlPanel.add(new JLabel("Max Speed: " + bicycle.MAX_SPEED + " km/h",
                                   SwingConstants.CENTER));

        add(infoPanel, BorderLayout.NORTH);
        add(controlPanel, BorderLayout.CENTER);

        setVisible(true);
    }

    private void speedUp() {
        try {
            int value = Integer.parseInt(speedChangeField.getText());
            int oldSpeed = bicycle.getSpeed();
            bicycle.speedup(value);
            int newSpeed = bicycle.getSpeed();

            updateDisplay();

            if (newSpeed == bicycle.MAX_SPEED && oldSpeed != newSpeed) {
                statusLabel.setText("⚠ Maximum speed reached!");
                statusLabel.setForeground(Color.RED);
            } else {
                statusLabel.setText("Speed increased by " + (newSpeed - oldSpeed));
                statusLabel.setForeground(Color.BLACK);
            }
        } catch (NumberFormatException ex) {
            statusLabel.setText("Error: Invalid input");
            statusLabel.setForeground(Color.RED);
        }
    }

    private void applyBrake() {
        try {
            int value = Integer.parseInt(speedChangeField.getText());
            int oldSpeed = bicycle.getSpeed();
            bicycle.applyBrake(value);
            int newSpeed = bicycle.getSpeed();

            updateDisplay();

            if (newSpeed == 0 && oldSpeed != 0) {
                statusLabel.setText("🛑 Bicycle stopped");
                statusLabel.setForeground(Color.RED);
            } else {
                statusLabel.setText("Speed decreased by " + (oldSpeed - newSpeed));
                statusLabel.setForeground(Color.BLACK);
            }
        } catch (NumberFormatException ex) {
            statusLabel.setText("Error: Invalid input");
            statusLabel.setForeground(Color.RED);
        }
    }

    private void reset() {
        bicycle.setSpeed(0);
        updateDisplay();
        statusLabel.setText("Bicycle reset");
        statusLabel.setForeground(Color.BLACK);
    }

    private void updateDisplay() {
        int speed = bicycle.getSpeed();
        speedLabel.setText("Current Speed: " + speed + " km/h");

        // Color code based on speed
        if (speed == 0) {
            speedLabel.setForeground(Color.GRAY);
        } else if (speed < 10) {
            speedLabel.setForeground(Color.GREEN);
        } else if (speed < 20) {
            speedLabel.setForeground(Color.BLUE);
        } else {
            speedLabel.setForeground(Color.RED);
        }
    }

    public static void main(String[] args) {
        new BicycleGUI();
    }
}
```

### Multi-Bicycle Simulator GUI

```java
import javax.swing.*;
import java.awt.*;
import java.util.ArrayList;

public class BicycleFleetGUI extends JFrame {
    private ArrayList<Bicycle> fleet;
    private DefaultListModel<String> listModel;
    private JList<String> bicycleList;
    private JTextField gearsField;
    private JLabel countLabel;

    public BicycleFleetGUI() {
        fleet = new ArrayList<>();
        listModel = new DefaultListModel<>();

        setTitle("Bicycle Fleet Manager");
        setSize(600, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Top panel - add bicycle
        JPanel topPanel = new JPanel(new FlowLayout());
        topPanel.setBorder(BorderFactory.createTitledBorder("Add New Bicycle"));

        topPanel.add(new JLabel("Number of Gears:"));
        gearsField = new JTextField("7", 5);
        topPanel.add(gearsField);

        JButton addButton = new JButton("Add Bicycle");
        addButton.addActionListener(e -> addBicycle());
        topPanel.add(addButton);

        JButton clearButton = new JButton("Clear Fleet");
        clearButton.addActionListener(e -> clearFleet());
        topPanel.add(clearButton);

        // Center panel - list of bicycles
        bicycleList = new JList<>(listModel);
        JScrollPane scrollPane = new JScrollPane(bicycleList);
        scrollPane.setBorder(BorderFactory.createTitledBorder("Bicycle Fleet"));

        // Bottom panel - statistics
        JPanel bottomPanel = new JPanel(new FlowLayout());
        countLabel = new JLabel("Total Bicycles: 0");
        countLabel.setFont(new Font("Arial", Font.BOLD, 14));
        bottomPanel.add(countLabel);

        add(topPanel, BorderLayout.NORTH);
        add(scrollPane, BorderLayout.CENTER);
        add(bottomPanel, BorderLayout.SOUTH);

        setVisible(true);
    }

    private void addBicycle() {
        try {
            int gears = Integer.parseInt(gearsField.getText());

            if (gears < 1 || gears > 30) {
                JOptionPane.showMessageDialog(this,
                    "Please enter a valid number of gears (1-30)");
                return;
            }

            Bicycle bike = new Bicycle(gears);
            fleet.add(bike);

            listModel.addElement(String.format("Bicycle #%d - %s",
                                              fleet.size(), bike.toString()));

            countLabel.setText("Total Bicycles: " + Bicycle.counter);

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter a valid number");
        }
    }

    private void clearFleet() {
        fleet.clear();
        listModel.clear();
        countLabel.setText("Total Bicycles: " + Bicycle.counter);
    }

    public static void main(String[] args) {
        new BicycleFleetGUI();
    }
}
```

---

## Key Concepts Covered

### Object-Oriented Programming

- Encapsulation with private fields
- Accessor methods (getters)
- Mutator methods (setters)
- Method overloading
- Static vs instance members
- The `this` keyword
- Overriding `toString()`

### Java Fundamentals

- Private access modifier
- Final constants
- Static variables and methods
- The `@Override` annotation
- Math class methods (`sqrt`, `pow`)
- Constructor variations

### Design Patterns

- Counting objects with static variables
- Boundary validation in methods
- Multiple ways to access functionality (overloading)
- Providing both class-level and instance-level operations

### GUI Programming

- GridLayout for form-like interfaces
- BorderLayout for organized sections
- JTextField for numeric input
- Real-time updates based on object state
- Visual feedback with colors
- ArrayList for managing collections
- DefaultListModel and JList for displaying items

### Best Practices

- Validate input to maintain valid state
- Use meaningful method names
- Provide multiple convenient ways to use a class
- Keep related data and behavior together
- Use constants for unchanging values
- Implement toString() for debugging and display
