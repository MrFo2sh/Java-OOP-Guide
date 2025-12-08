# Week 1 - Lab: Input/Output Practice

## Overview

This lab provides hands-on practice with Java input/output operations, unit conversions, and geometric calculations.

---

## Exercise 1: Average Speed in Kilometers

### Problem Statement

A runner runs 24 miles in 1 hour, 40 minutes, and 35 seconds. Write a program that displays the average speed in kilometers per hour.

**Note:** 1 mile = 1.6 kilometers

**Expected Output:**

```
AVG speed: 23.01 km/h
```

---

## Exercise 2: BMI Calculator

### Problem Statement

Body Mass Index (BMI) is a measure of health based on weight. It can be calculated by taking your weight in kilograms and dividing by the square of your height in meters.

**Requirements:**

- Prompt the user to enter weight in pounds
- Prompt the user to enter height in inches
- Calculate and display the BMI

**Conversion Factors:**

- 1 pound = 0.45359237 kilograms
- 1 inch = 0.0254 meters

**Sample Run:**

```
Enter weight in pounds: 95.5
Enter height in inches: 50
BMI is 26.8573
```

---

## Exercise 3: Point Position (Geometry)

### Problem Statement

Given a directed line from point p0(x0, y0) to p1(x1, y1), determine whether a point p2(x2, y2) is on the left of the line, on the right, or on the same line.

**Formula:**

```
position = (x1 - x0) × (y2 - y0) - (x2 - x0) × (y1 - y0)
```

**Interpretation:**

- If position > 0: p2 is on the left side
- If position == 0: p2 is on the line
- If position < 0: p2 is on the right side

---

## Implementation Guide

### Step 1: Average Speed - Convert Distance to Kilometers

Start by defining the distance and converting it from miles to kilometers:

```java
public class AverageSpeed {
    public static void main(String[] args) {
        double distance = 24; // miles
        distance *= 1.6; // convert to kilometers
        // distance is now 38.4 km
    }
}
```

### Step 2: Average Speed - Convert Time to Hours

Convert the time from hours, minutes, and seconds into total hours:

```java
double time = 1 + (40.0 / 60.0) + (35.0 / 3600.0);
// time = 1 + 0.6667 + 0.0097 = 1.6764 hours
```

**Important:** Use `40.0` instead of `40` to ensure floating-point division.

### Step 3: Average Speed - Calculate and Display Result

Calculate speed using the formula: speed = distance / time

```java
System.out.printf("AVG speed: %.2f km/h", (distance / time));
```

The `%.2f` format specifier displays the result with 2 decimal places.

### Step 4: BMI Calculator - Set Up Input

Import Scanner and create input fields:

```java
import java.util.Scanner;

public class BMI {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter weight in pounds: ");
        double weight = sc.nextDouble();

        System.out.print("Enter height in inches: ");
        double height = sc.nextDouble();
    }
}
```

### Step 5: BMI Calculator - Convert Units

Convert pounds to kilograms and inches to meters:

```java
weight *= 0.45359237; // convert to kilograms
height *= 0.0254;     // convert to meters
```

### Step 6: BMI Calculator - Calculate BMI

Use the BMI formula: BMI = weight / (height²)

```java
double bmi = weight / Math.pow(height, 2);
System.out.printf("BMI is %.4f", bmi);
```

`Math.pow(height, 2)` calculates height squared (height × height).

### Step 7: Geometry - Define Points

Store the coordinates of the three points:

```java
public class Geometry {
    public static void main(String[] args) {
        // Define points as arrays: [x, y]
        double[] p0 = {1, 1};
        double[] p1 = {1, 3};
        double[] p2 = {0, 2};
    }
}
```

### Step 8: Geometry - Apply Position Formula

Calculate the position using the cross product formula:

```java
double condition = (p1[0] - p0[0]) * (p2[1] - p0[1])
                 - (p2[0] - p0[0]) * (p1[1] - p0[1]);
```

Breaking this down:

- `(p1[0] - p0[0])` = change in x from p0 to p1
- `(p2[1] - p0[1])` = change in y from p0 to p2
- `(p2[0] - p0[0])` = change in x from p0 to p2
- `(p1[1] - p0[1])` = change in y from p0 to p1

### Step 9: Geometry - Interpret Result

Use conditional statements to interpret the result:

```java
if (condition > 0) {
    System.out.println("On the left");
} else if (condition == 0) {
    System.out.println("On the line");
} else {
    System.out.println("On the right");
}
```

---

## Complete Code Solutions

### AverageSpeed.java

```java
public class AverageSpeed {

    public static void main(String[] args) {
        double distance = 24; // miles
        distance *= 1.6; // convert to kilometers

        double time = 1 + (40.0 / 60.0) + (35.0 / 3600.0);

        System.out.printf("AVG speed: %.2f km/h", (distance / time));
    }
}
```

### BMI.java

```java
import java.util.Scanner;

public class BMI {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        double weight, height;

        System.out.print("Enter weight in pounds: ");
        weight = sc.nextDouble(); // pounds
        weight *= 0.45359237; // convert to kilograms

        System.out.print("Enter height in inches: ");
        height = sc.nextDouble(); // inches
        height *= 0.0254; // convert to meters

        System.out.printf("BMI is %.4f", weight / Math.pow(height, 2));

        sc.close();
    }
}
```

### Geometry.java

```java
public class Geometry {

    public static void main(String[] args) {
        // Define three points
        double[] p0 = {1, 1};
        double[] p1 = {1, 3};
        double[] p2 = {0, 2};

        // Calculate position using cross product
        double condition = (p1[0] - p0[0]) * (p2[1] - p0[1])
                         - (p2[0] - p0[0]) * (p1[1] - p0[1]);

        // Interpret the result
        if (condition > 0) {
            System.out.println("On the left");
        } else if (condition == 0) {
            System.out.println("On the line");
        } else {
            System.out.println("On the right");
        }
    }
}
```

---

## Bonus: Simple GUI Versions

### Average Speed GUI

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class AverageSpeedGUI extends JFrame {
    private JTextField distanceField, hoursField, minutesField, secondsField;
    private JLabel resultLabel;

    public AverageSpeedGUI() {
        setTitle("Average Speed Calculator");
        setSize(400, 250);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(6, 2, 10, 10));

        add(new JLabel("Distance (miles):"));
        distanceField = new JTextField();
        add(distanceField);

        add(new JLabel("Hours:"));
        hoursField = new JTextField();
        add(hoursField);

        add(new JLabel("Minutes:"));
        minutesField = new JTextField();
        add(minutesField);

        add(new JLabel("Seconds:"));
        secondsField = new JTextField();
        add(secondsField);

        JButton calculateButton = new JButton("Calculate");
        calculateButton.addActionListener(e -> calculate());
        add(calculateButton);

        resultLabel = new JLabel("Result: ");
        add(resultLabel);

        setVisible(true);
    }

    private void calculate() {
        try {
            double distance = Double.parseDouble(distanceField.getText()) * 1.6;
            double hours = Double.parseDouble(hoursField.getText());
            double minutes = Double.parseDouble(minutesField.getText());
            double seconds = Double.parseDouble(secondsField.getText());

            double time = hours + (minutes / 60.0) + (seconds / 3600.0);
            double avgSpeed = distance / time;

            resultLabel.setText(String.format("AVG speed: %.2f km/h", avgSpeed));
        } catch (NumberFormatException ex) {
            resultLabel.setText("Error: Invalid input!");
        }
    }

    public static void main(String[] args) {
        new AverageSpeedGUI();
    }
}
```

### BMI Calculator GUI

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class BMIGUI extends JFrame {
    private JTextField weightField, heightField;
    private JLabel resultLabel, categoryLabel;

    public BMIGUI() {
        setTitle("BMI Calculator");
        setSize(400, 200);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(5, 2, 10, 10));

        add(new JLabel("Weight (pounds):"));
        weightField = new JTextField();
        add(weightField);

        add(new JLabel("Height (inches):"));
        heightField = new JTextField();
        add(heightField);

        JButton calculateButton = new JButton("Calculate BMI");
        calculateButton.addActionListener(e -> calculateBMI());
        add(calculateButton);
        add(new JLabel("")); // Empty cell

        add(new JLabel("BMI:"));
        resultLabel = new JLabel("--");
        add(resultLabel);

        add(new JLabel("Category:"));
        categoryLabel = new JLabel("--");
        add(categoryLabel);

        setVisible(true);
    }

    private void calculateBMI() {
        try {
            double weight = Double.parseDouble(weightField.getText()) * 0.45359237;
            double height = Double.parseDouble(heightField.getText()) * 0.0254;

            double bmi = weight / Math.pow(height, 2);
            resultLabel.setText(String.format("%.2f", bmi));

            // Determine BMI category
            String category;
            if (bmi < 18.5) category = "Underweight";
            else if (bmi < 25) category = "Normal";
            else if (bmi < 30) category = "Overweight";
            else category = "Obese";

            categoryLabel.setText(category);
        } catch (NumberFormatException ex) {
            resultLabel.setText("Error!");
            categoryLabel.setText("Invalid input");
        }
    }

    public static void main(String[] args) {
        new BMIGUI();
    }
}
```

### Geometry Point Position GUI

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class GeometryGUI extends JFrame {
    private JTextField p0x, p0y, p1x, p1y, p2x, p2y;
    private JLabel resultLabel;

    public GeometryGUI() {
        setTitle("Point Position Calculator");
        setSize(400, 300);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(8, 2, 10, 10));

        add(new JLabel("Point P0 (x):"));
        p0x = new JTextField();
        add(p0x);

        add(new JLabel("Point P0 (y):"));
        p0y = new JTextField();
        add(p0y);

        add(new JLabel("Point P1 (x):"));
        p1x = new JTextField();
        add(p1x);

        add(new JLabel("Point P1 (y):"));
        p1y = new JTextField();
        add(p1y);

        add(new JLabel("Point P2 (x):"));
        p2x = new JTextField();
        add(p2x);

        add(new JLabel("Point P2 (y):"));
        p2y = new JTextField();
        add(p2y);

        JButton calculateButton = new JButton("Calculate Position");
        calculateButton.addActionListener(e -> calculatePosition());
        add(calculateButton);

        resultLabel = new JLabel("Result: ");
        add(resultLabel);

        setVisible(true);
    }

    private void calculatePosition() {
        try {
            double x0 = Double.parseDouble(p0x.getText());
            double y0 = Double.parseDouble(p0y.getText());
            double x1 = Double.parseDouble(p1x.getText());
            double y1 = Double.parseDouble(p1y.getText());
            double x2 = Double.parseDouble(p2x.getText());
            double y2 = Double.parseDouble(p2y.getText());

            double condition = (x1 - x0) * (y2 - y0) - (x2 - x0) * (y1 - y0);

            String result;
            if (condition > 0) {
                result = "P2 is on the LEFT of the line";
            } else if (condition == 0) {
                result = "P2 is ON the line";
            } else {
                result = "P2 is on the RIGHT of the line";
            }

            resultLabel.setText(result);
        } catch (NumberFormatException ex) {
            resultLabel.setText("Error: Invalid input!");
        }
    }

    public static void main(String[] args) {
        new GeometryGUI();
    }
}
```

---

## Key Concepts Covered

- Basic input/output with Scanner
- Mathematical operations and formulas
- Unit conversions
- Floating-point arithmetic
- The `Math` class and its methods
- Formatting output with `printf`
- Arrays for storing coordinates
- Cross product calculation
- GUI components: JTextField, JLabel, JButton
- Event handling with ActionListener
- GridLayout for organizing components
