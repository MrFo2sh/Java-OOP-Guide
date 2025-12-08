# Week 10 - Lab: Vehicle Polymorphism and Dynamic Method Dispatch

## Overview

This lab reinforces **dynamic method dispatch** and polymorphic method invocation through a vehicle inheritance hierarchy. Students will create a base Vehicle class and multiple subclasses, demonstrating how method overriding enables runtime polymorphism. The lab includes a complete Swing GUI implementation showing practical application of polymorphism.

---

## Problem Statement

### Vehicle Management System with GUI

Create a vehicle classification system demonstrating dynamic method dispatch, polymorphic ArrayLists, and static methods in inheritance hierarchies, with a full graphical user interface.

**System Requirements:**

1. **Vehicle Class (Base Class)**

   - Attributes: `brand` (String, private), `year` (int, private)
   - Constructor: Initialize brand and year
   - Method: `start()` - prints "Vehicle started."
   - Static Method: `printVehicleInfo(Vehicle v)` - prints vehicle details

2. **Car Class (Subclass)**

   - Extends Vehicle
   - Constructor: Accepts brand and year
   - Override `start()` method - prints "Car started."

3. **Motorcycle Class (Subclass)**

   - Extends Vehicle
   - Constructor: Accepts brand and year
   - Override `start()` method - prints "Motorcycle started."

4. **Bicycle Class (Subclass)**

   - Extends Vehicle
   - Constructor: Accepts brand and year
   - Override `start()` method - prints "Bicycle started."

5. **GUI Requirements:**

   - Main window with vehicle type buttons
   - Text area displaying output
   - Buttons for: Car, Motorcycle, Bicycle, Show All, ArrayList Demo
   - Clear button for output area

6. **ArrayList Operations:**
   - Create polymorphic ArrayList<Vehicle>
   - Add instances of all vehicle types
   - Iterate and call start() method polymorphically
   - Pass vehicles to static printVehicleInfo() method

**Deliverables:**

- Implement Vehicle base class with instance and static methods
- Create three subclasses overriding start()
- Demonstrate polymorphic method calls
- Build full Swing GUI with action listeners
- Show dynamic method dispatch in action

---

## UML Class Diagrams

### Vehicle Hierarchy

```
┌─────────────────────────────────┐
│          Vehicle                │
├─────────────────────────────────┤
│ - brand: String                 │
│ - year: int                     │
├─────────────────────────────────┤
│ + Vehicle(brand: String,        │
│           year: int)            │
│ + start(): void                 │
│ + <<static>> printVehicleInfo   │
│   (v: Vehicle): void            │
└─────────────────────────────────┘
              △
              │
      ┌───────┴──────┬──────────┐
      │              │          │
┌─────▼─────┐ ┌──────▼─────┐ ┌─▼────────┐
│    Car    │ │ Motorcycle │ │ Bicycle  │
├───────────┤ ├────────────┤ ├──────────┤
│ + Car     │ │+ Motorcycle│ │+ Bicycle │
│   (brand, │ │  (brand,   │ │  (brand, │
│    year)  │ │   year)    │ │   year)  │
│ + start() │ │+ start()   │ │+ start() │
└───────────┘ └────────────┘ └──────────┘
```

### Dynamic Method Dispatch Flow

```
Compile Time:         Runtime:
┌──────────┐         ┌──────────┐
│ Vehicle  │         │   Car    │
│ reference│ ────→   │  object  │
└──────────┘         └──────────┘
     │                    │
     │ v.start()          │
     │                    │
     └────────────────────▶  "Car started."

Vehicle v = new Car("Toyota", 2024);
v.start();  // Calls Car's start() at RUNTIME
```

### Polymorphic ArrayList

```
ArrayList<Vehicle> vehicles
        │
        ├─ Car("Toyota", 2024)
        ├─ Motorcycle("Harley", 2023)
        ├─ Bicycle("Trek", 2025)
        └─ Car("Honda", 2022)

for(Vehicle v : vehicles)
    v.start();  // Each calls its own overridden start()

Output:
  Car started.
  Motorcycle started.
  Bicycle started.
  Car started.
```

### Static Method Access

```
┌─────────────────────────────┐
│  Vehicle.printVehicleInfo() │ ← Static method
└─────────────────────────────┘
           │
           │ Accessible via:
           ├─ Vehicle.printVehicleInfo(car)
           ├─ Vehicle.printVehicleInfo(motorcycle)
           └─ Vehicle.printVehicleInfo(bicycle)

Accepts ANY Vehicle subtype (polymorphic parameter)
```

---

## Implementation Guide

### Step 1: Understanding Dynamic Method Dispatch

**What is Dynamic Method Dispatch?**

- Runtime decision of which method to call
- Based on **actual object type**, not reference type
- Enables polymorphism
- Overridden methods selected at runtime
- Core mechanism of inheritance

**Compile-time vs Runtime:**

```java
Vehicle v = new Car("Toyota", 2024);
```

- **Compile time**: v is Vehicle reference
- **Runtime**: v refers to Car object
- When calling `v.start()`:
  - Compiler sees Vehicle.start()
  - JVM calls Car.start() at runtime

**Real-world analogy:**

- Your phone contact says "Manager"
- You call the number
- At runtime, you connect to the actual person (CEO, not just manager)
- You get the specific implementation (CEO's response, not generic manager response)

**Why it matters:**

- Write generic code: `v.start()`
- Works for any vehicle type
- No need for if-else type checking
- Easy to extend with new types

### Step 2: Vehicle Base Class

```java
public class Vehicle {
    private String brand;
    private int year;

    public Vehicle(String brand, int year) {
        this.brand = brand;
        this.year = year;
    }

    public void start() {
        System.out.println("Vehicle started.");
    }

    public static void printVehicleInfo(Vehicle v) {
        System.out.println("Vehicle: " + v.brand + " Year: " + v.year);
    }
}
```

**Instance fields:**

```java
private String brand;
private int year;
```

- Inherited by all subclasses
- Private access - encapsulation
- Initialized by constructor

**Constructor:**

```java
public Vehicle(String brand, int year) {
    this.brand = brand;
    this.year = year;
}
```

- Called by subclass constructors with `super()`
- Initializes common attributes
- Standard constructor pattern

**Instance method - start():**

```java
public void start() {
    System.out.println("Vehicle started.");
}
```

- Default implementation
- Will be overridden by subclasses
- Demonstrates polymorphic behavior

**Static method - printVehicleInfo():**

```java
public static void printVehicleInfo(Vehicle v)
```

- Static: belongs to class, not instance
- Called via `Vehicle.printVehicleInfo()`
- Accepts any Vehicle (polymorphic parameter)
- Can access v's private fields (same class family)

**Key difference: Instance vs Static**

- **Instance method**: `vehicle.start()` - depends on object
- **Static method**: `Vehicle.printVehicleInfo(v)` - belongs to class

### Step 3: Car Subclass

```java
public class Car extends Vehicle {
    public Car(String brand, int year) {
        super(brand, year);
    }

    @Override
    public void start() {
        System.out.println("Car started.");
    }
}
```

**Inheritance:**

```java
class Car extends Vehicle
```

- Inherits brand and year fields
- Inherits printVehicleInfo() static method
- Must call parent constructor

**Constructor delegation:**

```java
public Car(String brand, int year) {
    super(brand, year);
}
```

- `super()` calls Vehicle constructor
- Must be first statement
- Initializes inherited fields

**Method overriding:**

```java
@Override
public void start() {
    System.out.println("Car started.");
}
```

- Replaces Vehicle's start() method
- **Same signature**: name, parameters, return type
- `@Override` annotation catches errors
- This method called at runtime for Car objects

**What happens at runtime:**

```java
Vehicle v = new Car("Toyota", 2024);
v.start();  // Prints: "Car started." (NOT "Vehicle started.")
```

- Reference type: Vehicle
- Actual type: Car
- Method called: Car.start()
- **This is dynamic method dispatch**

### Step 4: Motorcycle Subclass

```java
public class Motorcycle extends Vehicle {
    public Motorcycle(String brand, int year) {
        super(brand, year);
    }

    @Override
    public void start() {
        System.out.println("Motorcycle started.");
    }
}
```

**Same pattern as Car:**

- Extends Vehicle
- Constructor calls super()
- Overrides start() with specific message

**Different behavior:**

```java
Vehicle v1 = new Car("Toyota", 2024);
Vehicle v2 = new Motorcycle("Harley", 2023);

v1.start();  // "Car started."
v2.start();  // "Motorcycle started."
```

Both use Vehicle reference, but different runtime behavior!

### Step 5: Bicycle Subclass

```java
public class Bicycle extends Vehicle {
    public Bicycle(String brand, int year) {
        super(brand, year);
    }

    @Override
    public void start() {
        System.out.println("Bicycle started.");
    }
}
```

**Consistency in design:**

- All subclasses follow same pattern
- All override start()
- All provide specific implementation
- Makes system extensible

**Adding new vehicle types:**
To add Truck, Boat, Plane:

1. Extend Vehicle
2. Call super() in constructor
3. Override start() with specific message
4. Done - works with existing code!

### Step 6: Polymorphic ArrayList Operations

```java
ArrayList<Vehicle> vehicles = new ArrayList<Vehicle>();

vehicles.add(new Car("Toyota", 2024));
vehicles.add(new Motorcycle("Harley", 2023));
vehicles.add(new Bicycle("Trek", 2025));
```

**Polymorphic collection:**

- Declared as ArrayList<Vehicle>
- Stores different subclass objects
- All treated as Vehicle references
- Maintains type safety

**Why polymorphism is powerful here:**

```java
// Without polymorphism:
ArrayList<Car> cars = new ArrayList<>();
ArrayList<Motorcycle> motorcycles = new ArrayList<>();
ArrayList<Bicycle> bicycles = new ArrayList<>();
// Need three lists!

// With polymorphism:
ArrayList<Vehicle> vehicles = new ArrayList<>();
// One list holds all!
```

### Step 7: Iterating with Polymorphic Calls

```java
for (Vehicle v : vehicles) {
    v.start();
}
```

**Output:**

```
Car started.
Motorcycle started.
Bicycle started.
```

**What's happening:**

1. Loop iterates through vehicles list
2. Each element assigned to v (Vehicle reference)
3. `v.start()` is called
4. **Runtime determines actual type** (Car, Motorcycle, or Bicycle)
5. Appropriate start() method executed
6. Different output for each object

**This is the power of polymorphism:**

- One loop handles all types
- No if-else checks needed
- Easy to add new vehicle types
- Code stays simple and clean

**Without polymorphism:**

```java
for (Vehicle v : vehicles) {
    if (v instanceof Car) {
        System.out.println("Car started.");
    } else if (v instanceof Motorcycle) {
        System.out.println("Motorcycle started.");
    } else if (v instanceof Bicycle) {
        System.out.println("Bicycle started.");
    }
}
```

Messy, error-prone, hard to extend!

### Step 8: Static Method with Polymorphic Parameter

```java
for (Vehicle v : vehicles) {
    Vehicle.printVehicleInfo(v);
}
```

**Output:**

```
Vehicle: Toyota Year: 2024
Vehicle: Harley Year: 2023
Vehicle: Trek Year: 2025
```

**Static method polymorphism:**

- `printVehicleInfo()` is static
- Accepts Vehicle parameter
- Works with any Vehicle subclass
- Accesses private fields (same package/class hierarchy)

**Why this works:**

- Parameter type is Vehicle
- Car, Motorcycle, Bicycle are all Vehicles
- Method can accept any subtype
- **Polymorphic parameter passing**

**Static vs Instance:**

```java
// Instance method - different behavior per type
v.start();  // Calls overridden method

// Static method - same behavior for all types
Vehicle.printVehicleInfo(v);  // Same implementation
```

**Important note:**
Static methods are NOT overridden, they are hidden. If subclass defines same static method, it hides parent's version.

### Step 9: Console Test Program

```java
public class Program {
    public static void main(String[] args) {
        Car car = new Car("Toyota", 2024);
        Motorcycle motorcycle = new Motorcycle("Harley", 2023);
        Bicycle bicycle = new Bicycle("Trek", 2025);

        System.out.println("--- Individual Starts ---");
        car.start();
        motorcycle.start();
        bicycle.start();

        System.out.println("\n--- Polymorphic ArrayList ---");
        ArrayList<Vehicle> vehicles = new ArrayList<Vehicle>();
        vehicles.add(car);
        vehicles.add(motorcycle);
        vehicles.add(bicycle);

        for (Vehicle v : vehicles) {
            v.start();
        }

        System.out.println("\n--- Vehicle Info ---");
        for (Vehicle v : vehicles) {
            Vehicle.printVehicleInfo(v);
        }
    }
}
```

**Expected Output:**

```
--- Individual Starts ---
Car started.
Motorcycle started.
Bicycle started.

--- Polymorphic ArrayList ---
Car started.
Motorcycle started.
Bicycle started.

--- Vehicle Info ---
Vehicle: Toyota Year: 2024
Vehicle: Harley Year: 2023
Vehicle: Trek Year: 2025
```

---

## Complete Code Solutions

### Vehicle.java

```java
public class Vehicle {
    private String brand;
    private int year;

    public Vehicle(String brand, int year) {
        this.brand = brand;
        this.year = year;
    }

    public void start() {
        System.out.println("Vehicle started.");
    }

    public static void printVehicleInfo(Vehicle v) {
        System.out.println("Vehicle: " + v.brand + " Year: " + v.year);
    }
}
```

### Car.java

```java
public class Car extends Vehicle {
    public Car(String brand, int year) {
        super(brand, year);
    }

    @Override
    public void start() {
        System.out.println("Car started.");
    }
}
```

### Motorcycle.java

```java
public class Motorcycle extends Vehicle {
    public Motorcycle(String brand, int year) {
        super(brand, year);
    }

    @Override
    public void start() {
        System.out.println("Motorcycle started.");
    }
}
```

### Bicycle.java

```java
public class Bicycle extends Vehicle {
    public Bicycle(String brand, int year) {
        super(brand, year);
    }

    @Override
    public void start() {
        System.out.println("Bicycle started.");
    }
}
```

---

## GUI Implementation (Complete Solution)

### Program.java - Full Swing Application

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.ByteArrayOutputStream;
import java.io.PrintStream;
import java.util.ArrayList;

public class Program extends JFrame {
    private JTextArea outputArea;
    private ArrayList<Vehicle> vehicles;

    public Program() {
        setTitle("Vehicle Management System");
        setSize(600, 500);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        vehicles = new ArrayList<>();

        createComponents();

        setVisible(true);
    }

    private void createComponents() {
        // Title Panel
        JPanel titlePanel = new JPanel();
        titlePanel.setBackground(new Color(70, 130, 180));
        JLabel titleLabel = new JLabel("Vehicle Polymorphism Demo");
        titleLabel.setFont(new Font("Arial", Font.BOLD, 24));
        titleLabel.setForeground(Color.WHITE);
        titlePanel.add(titleLabel);

        // Button Panel
        JPanel buttonPanel = new JPanel();
        buttonPanel.setLayout(new GridLayout(6, 1, 5, 5));
        buttonPanel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));

        JButton carButton = createStyledButton("Start Car", new Color(46, 125, 50));
        JButton motorcycleButton = createStyledButton("Start Motorcycle", new Color(251, 140, 0));
        JButton bicycleButton = createStyledButton("Start Bicycle", new Color(3, 155, 229));
        JButton showAllButton = createStyledButton("Show All Vehicles", new Color(156, 39, 176));
        JButton arrayListButton = createStyledButton("ArrayList Demo", new Color(233, 30, 99));
        JButton clearButton = createStyledButton("Clear Output", new Color(96, 125, 139));

        // Action Listeners
        carButton.addActionListener(e -> {
            Car car = new Car("Toyota", 2024);
            displayOutput("--- Car Test ---");
            captureOutput(() -> car.start());
            captureOutput(() -> Vehicle.printVehicleInfo(car));
            displayOutput("");
        });

        motorcycleButton.addActionListener(e -> {
            Motorcycle motorcycle = new Motorcycle("Harley", 2023);
            displayOutput("--- Motorcycle Test ---");
            captureOutput(() -> motorcycle.start());
            captureOutput(() -> Vehicle.printVehicleInfo(motorcycle));
            displayOutput("");
        });

        bicycleButton.addActionListener(e -> {
            Bicycle bicycle = new Bicycle("Trek", 2025);
            displayOutput("--- Bicycle Test ---");
            captureOutput(() -> bicycle.start());
            captureOutput(() -> Vehicle.printVehicleInfo(bicycle));
            displayOutput("");
        });

        showAllButton.addActionListener(e -> showAllVehicles());

        arrayListButton.addActionListener(e -> arrayListDemo());

        clearButton.addActionListener(e -> outputArea.setText(""));

        buttonPanel.add(carButton);
        buttonPanel.add(motorcycleButton);
        buttonPanel.add(bicycleButton);
        buttonPanel.add(showAllButton);
        buttonPanel.add(arrayListButton);
        buttonPanel.add(clearButton);

        // Output Area
        outputArea = new JTextArea();
        outputArea.setEditable(false);
        outputArea.setFont(new Font("Monospaced", Font.PLAIN, 14));
        outputArea.setMargin(new Insets(10, 10, 10, 10));
        outputArea.setBackground(new Color(245, 245, 245));

        JScrollPane scrollPane = new JScrollPane(outputArea);
        scrollPane.setBorder(BorderFactory.createTitledBorder(
            BorderFactory.createLineBorder(Color.GRAY, 2),
            "Output",
            0,
            0,
            new Font("Arial", Font.BOLD, 14)
        ));

        // Layout
        add(titlePanel, BorderLayout.NORTH);
        add(buttonPanel, BorderLayout.WEST);
        add(scrollPane, BorderLayout.CENTER);
    }

    private JButton createStyledButton(String text, Color bgColor) {
        JButton button = new JButton(text);
        button.setFont(new Font("Arial", Font.BOLD, 14));
        button.setBackground(bgColor);
        button.setForeground(Color.WHITE);
        button.setFocusPainted(false);
        button.setBorderPainted(false);
        button.setPreferredSize(new Dimension(200, 50));
        button.setCursor(new Cursor(Cursor.HAND_CURSOR));

        // Hover effect
        button.addMouseListener(new java.awt.event.MouseAdapter() {
            public void mouseEntered(java.awt.event.MouseEvent evt) {
                button.setBackground(bgColor.darker());
            }
            public void mouseExited(java.awt.event.MouseEvent evt) {
                button.setBackground(bgColor);
            }
        });

        return button;
    }

    private void displayOutput(String message) {
        outputArea.append(message + "\n");
        outputArea.setCaretPosition(outputArea.getDocument().getLength());
    }

    private void captureOutput(Runnable action) {
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        PrintStream ps = new PrintStream(baos);
        PrintStream old = System.out;
        System.setOut(ps);

        action.run();

        System.out.flush();
        System.setOut(old);

        displayOutput(baos.toString().trim());
    }

    private void showAllVehicles() {
        if (vehicles.isEmpty()) {
            displayOutput("No vehicles in the list. Use ArrayList Demo first.");
            displayOutput("");
            return;
        }

        displayOutput("=== All Vehicles in ArrayList ===");
        for (Vehicle v : vehicles) {
            captureOutput(() -> {
                v.start();
                Vehicle.printVehicleInfo(v);
            });
        }
        displayOutput("=================================\n");
    }

    private void arrayListDemo() {
        displayOutput("=== ArrayList Polymorphism Demo ===");

        vehicles.clear();
        vehicles.add(new Car("Toyota", 2024));
        vehicles.add(new Motorcycle("Harley", 2023));
        vehicles.add(new Bicycle("Trek", 2025));
        vehicles.add(new Car("Honda", 2022));

        displayOutput("Created ArrayList<Vehicle> with 4 vehicles");
        displayOutput("\nIterating through ArrayList:");
        displayOutput("for(Vehicle v : vehicles) { v.start(); }\n");

        for (Vehicle v : vehicles) {
            captureOutput(() -> v.start());
        }

        displayOutput("\nCalling static method for each vehicle:");
        displayOutput("Vehicle.printVehicleInfo(v)\n");

        for (Vehicle v : vehicles) {
            captureOutput(() -> Vehicle.printVehicleInfo(v));
        }

        displayOutput("\n✓ ArrayList now contains " + vehicles.size() + " vehicles");
        displayOutput("✓ Use 'Show All Vehicles' to display them again");
        displayOutput("====================================\n");
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            try {
                UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
            } catch (Exception e) {
                e.printStackTrace();
            }
            new Program();
        });
    }
}
```

### GUI Features Explained

**Layout Structure:**

```
┌─────────────────────────────────────────┐
│      Vehicle Polymorphism Demo          │ ← Title Panel (North)
├──────────────┬──────────────────────────┤
│ Start Car    │                          │
│ Start Moto   │                          │
│ Start Bicycle│    Output Area           │ ← Center
│ Show All     │    (JTextArea)           │
│ ArrayList    │                          │
│ Clear        │                          │
└──────────────┴──────────────────────────┘
   ↑ Button Panel (West)
```

**Output Capturing:**

```java
private void captureOutput(Runnable action) {
    ByteArrayOutputStream baos = new ByteArrayOutputStream();
    PrintStream ps = new PrintStream(baos);
    PrintStream old = System.out;
    System.setOut(ps);  // Redirect System.out

    action.run();  // Execute code that prints

    System.out.flush();
    System.setOut(old);  // Restore System.out

    displayOutput(baos.toString().trim());  // Show in GUI
}
```

**Why capture output?**

- Vehicle methods use System.out.println()
- GUI needs text in JTextArea
- ByteArrayOutputStream captures printed text
- Display in outputArea instead of console

**Lambda expressions:**

```java
carButton.addActionListener(e -> {
    // Button click code
});
```

- Concise syntax for ActionListener
- e is ActionEvent parameter
- Arrow `->` separates parameter from body

**Runnable interface:**

```java
captureOutput(() -> car.start());
```

- Lambda implementing Runnable
- No parameters: `()`
- Single method: `car.start()`
- Allows flexible output capturing

---

## Key Concepts Covered

### Dynamic Method Dispatch

- **Runtime method selection**: JVM determines which start() to call
- **Based on object type**: Actual type, not reference type
- **Core polymorphism mechanism**: Enables flexible code
- **Virtual method invocation**: Java's term for this feature
- **Performance**: Slight overhead, but negligible

### Method Overriding

- **Same signature**: Name, parameters, return type must match
- **@Override annotation**: Catches errors at compile time
- **Replaces parent method**: Subclass method called instead
- **Runtime polymorphism**: Different behavior per type
- **Cannot override static**: Static methods are hidden, not overridden

### Polymorphic Collections

- **ArrayList<Parent>**: Can hold any subclass
- **Type safety**: Compiler ensures only Vehicle subtypes added
- **Uniform access**: Treat all elements as Vehicle
- **Heterogeneous storage**: Different types in one list
- **Iteration**: Enhanced for loop works seamlessly

### Static Methods in Inheritance

- **Belong to class**: Not tied to instances
- **Cannot override**: Subclass hides, doesn't override
- **Polymorphic parameters**: Can accept any subtype
- **Accessed via class name**: Vehicle.printVehicleInfo()
- **Shared across hierarchy**: Same method for all types

### Reference vs Object Type

- **Reference type**: Variable's declared type (Vehicle)
- **Object type**: Actual object created (Car, Motorcycle)
- **Compile-time checking**: Uses reference type
- **Runtime binding**: Uses object type
- **Casting**: Converting reference types

### Inheritance Fundamentals

- **IS-A relationship**: Car is-a Vehicle
- **super() call**: Invoke parent constructor
- **Field inheritance**: Subclass gets parent's fields
- **Method inheritance**: Subclass gets parent's methods
- **Selective overriding**: Override only what needs to change

### GUI Programming Concepts

- **Swing components**: JFrame, JPanel, JButton, JTextArea
- **Layout managers**: BorderLayout, GridLayout
- **Event handling**: ActionListener, lambda expressions
- **Output redirection**: ByteArrayOutputStream, PrintStream
- **Thread safety**: SwingUtilities.invokeLater()
- **Look and Feel**: UIManager for native appearance

### Software Design Principles

- **Polymorphism benefits**: Flexible, extensible code
- **Uniform interface**: All vehicles have start()
- **Easy extension**: Add new types without changing existing code
- **Code reuse**: Common functionality in parent class
- **Single Responsibility**: Each class has clear purpose

### Java Language Features

- **Enhanced for loop**: Clean iteration syntax
- **Lambda expressions**: Concise anonymous functions
- **Interface implementation**: Runnable for output capture
- **Exception handling**: Try-catch for UI initialization
- **Access modifiers**: Private fields, public methods
- **Static vs instance**: Understanding member types

### Testing and Validation

- **Individual testing**: Test each vehicle type separately
- **Collection testing**: Test polymorphic ArrayList
- **Output verification**: Visual confirmation in GUI
- **Interactive testing**: Buttons trigger different scenarios
- **Clear functionality**: Reset output for new tests
