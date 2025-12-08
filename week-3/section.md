# Week 3 - Section: Introduction to Object-Oriented Programming

## Overview

This section introduces the fundamental concepts of Object-Oriented Programming (OOP) in Java, including classes, objects, constructors, and methods.

---

## Exercise 1: The Rectangle Class

### Problem Statement

Design a class named `Rectangle` to represent a rectangle with the following specifications:

**Class Requirements:**

- Two `double` data fields: `width` and `height`
- Default values: 1 for both width and height
- A no-arg constructor that creates a default rectangle
- A constructor that accepts width and height parameters
- Method `getArea()` that returns the area
- Method `getPerimeter()` that returns the perimeter

**Test Program:**
Create two Rectangle objects:

1. First rectangle: width = 4, height = 40
2. Second rectangle: width = 3.5, height = 35.9

Display the width, height, area, and perimeter of each rectangle.

---

## Exercise 2: The Stock Class

### Problem Statement

Design a class named `Stock` that contains the following:

**Class Requirements:**

- `String` data field: `symbol` (stock's symbol)
- `String` data field: `name` (stock's name)
- `double` data field: `previousClosingPrice` (previous day's price)
- `double` data field: `currentPrice` (current price)
- Constructor that creates a stock with specified symbol and name
- Method `getChangePercent()` that returns the percentage change

**Test Program:**

- Create a Stock object with symbol "ORCL" and name "Oracle Corporation"
- Set previous closing price to 34.5
- Set current price to 34.35
- Display the price-change percentage

---

## UML Diagrams

### Rectangle Class Diagram

```
┌─────────────────────────┐
│      Rectangle          │
├─────────────────────────┤
│ - width: double         │
│ - height: double        │
├─────────────────────────┤
│ + Rectangle()           │
│ + Rectangle(w: double,  │
│   h: double)            │
│ + getArea(): double     │
│ + getPerimeter(): double│
└─────────────────────────┘
```

### Stock Class Diagram

```
┌──────────────────────────────┐
│         Stock                │
├──────────────────────────────┤
│ - symbol: String             │
│ - name: String               │
│ - previousClosingPrice: double│
│ - currentPrice: double       │
├──────────────────────────────┤
│ + Stock(symbol: String,      │
│   name: String)              │
│ + getChangePercent(): double │
└──────────────────────────────┘
```

---

## Implementation Guide

### Step 1: Understanding Classes and Objects

Before we start coding, let's understand the key concepts:

- **Class**: A blueprint or template for creating objects (like a cookie cutter)
- **Object**: An instance of a class (like a cookie made from the cutter)
- **Data Fields**: Variables that hold the state of an object
- **Methods**: Functions that define the behavior of an object
- **Constructor**: A special method that initializes objects when they're created

### Step 2: Creating the Rectangle Class - Data Fields

Start by defining the class and its data fields:

```java
public class Rectangle {
    double width;
    double height;
}
```

These are instance variables - each Rectangle object will have its own width and height.

### Step 3: Rectangle Class - No-Arg Constructor

Add a constructor that creates a rectangle with default values:

```java
public class Rectangle {
    double width;
    double height;

    // No-argument constructor
    Rectangle() {
        width = 1;
        height = 1;
    }
}
```

When you create a Rectangle with `new Rectangle()`, both width and height will be 1.

### Step 4: Rectangle Class - Parameterized Constructor

Add a constructor that accepts custom width and height:

```java
Rectangle(double w, double h) {
    width = w;
    height = h;
}
```

This allows creating rectangles like `new Rectangle(4, 40)`.

### Step 5: Rectangle Class - Methods

Add methods to calculate area and perimeter:

```java
double getArea() {
    return width * height;
}

double getPerimeter() {
    return 2 * (height + width);
}
```

**Area Formula**: width × height  
**Perimeter Formula**: 2 × (width + height)

### Step 6: Testing the Rectangle Class

Create a test program to use the Rectangle class:

```java
public class Example1 {
    public static void main(String[] args) {
        // Create first rectangle using no-arg constructor
        Rectangle r1 = new Rectangle();
        r1.width = 4;   // Modify the width
        r1.height = 40; // Modify the height

        // Create second rectangle using parameterized constructor
        Rectangle r2 = new Rectangle(3.5, 35.9);

        // Display information for both rectangles
        System.out.print("Width: " + r1.width + ", Height: " + r1.height);
        System.out.print(", Area: " + r1.getArea() + ", Perimeter: " + r1.getPerimeter() + "\n");

        System.out.print("Width: " + r2.width + ", Height: " + r2.height);
        System.out.print(", Area: " + r2.getArea() + ", Perimeter: " + r2.getPerimeter() + "\n");
    }
}
```

### Step 7: Creating the Stock Class - Structure

Define the Stock class with its data fields:

```java
public class Stock {
    String symbol;
    String name;
    double previousClosingPrice;
    double currentPrice;
}
```

### Step 8: Stock Class - Constructor

Add a constructor that initializes the symbol and name:

```java
Stock(String symbol, String name) {
    this.symbol = symbol;
    this.name = name;
}
```

**The `this` keyword**: Refers to the current object. We use `this.symbol` to distinguish the instance variable from the parameter `symbol`.

### Step 9: Stock Class - getChangePercent Method

Calculate the percentage change in stock price:

```java
double getChangePercent() {
    return ((currentPrice - previousClosingPrice) / previousClosingPrice) * 100;
}
```

**Formula**: ((current - previous) / previous) × 100

### Step 10: Testing the Stock Class

```java
public class Example2 {
    public static void main(String[] args) {
        // Create a Stock object
        Stock s = new Stock("ORCL", "Oracle Corporation");

        // Set the prices
        s.previousClosingPrice = 34.5;
        s.currentPrice = 34.35;

        // Display the change percentage
        System.out.println("The price-change percentage is: " + s.getChangePercent());
    }
}
```

---

## Complete Code Solutions

### Rectangle.java

```java
public class Rectangle {
    double width, height;

    Rectangle() {
        width = 1;
        height = 1;
    }

    Rectangle(double w, double h) {
        width = w;
        height = h;
    }

    double getArea() {
        return width * height;
    }

    double getPerimeter() {
        return 2 * (height + width);
    }
}
```

### Example1.java (Rectangle Test)

```java
public class Example1 {

    public static void main(String[] args) {
        Rectangle r1 = new Rectangle();
        r1.width = 4;
        r1.height = 40;

        Rectangle r2 = new Rectangle(3.5, 35.9);

        System.out.print("Width: " + r1.width + ", Height: " + r1.height);
        System.out.print(", Area: " + r1.getArea() + ", Perimeter: " + r1.getPerimeter() + "\n");

        System.out.print("Width: " + r2.width + ", Height: " + r2.height);
        System.out.print(", Area: " + r2.getArea() + ", Perimeter: " + r2.getPerimeter() + "\n");
    }
}
```

**Expected Output:**

```
Width: 4.0, Height: 40.0, Area: 160.0, Perimeter: 88.0
Width: 3.5, Height: 35.9, Area: 125.65, Perimeter: 78.8
```

### Stock.java

```java
public class Stock {
    String symbol, name;
    double previousClosingPrice, currentPrice;

    Stock(String symbol, String name) {
        this.symbol = symbol;
        this.name = name;
    }

    double getChangePercent() {
        return ((currentPrice - previousClosingPrice) / previousClosingPrice) * 100;
    }
}
```

### Example2.java (Stock Test)

```java
public class Example2 {

    public static void main(String[] args) {
        Stock s = new Stock("ORCL", "Oracle Corporation");
        s.previousClosingPrice = 34.5;
        s.currentPrice = 34.35;

        System.out.println("The price-change percentage is: " + s.getChangePercent());
    }
}
```

**Expected Output:**

```
The price-change percentage is: -0.43478260869565216
```

---

## Bonus: Simple GUI Version

### Rectangle Calculator GUI

```java
import javax.swing.*;
import java.awt.*;

public class RectangleGUI extends JFrame {
    private JTextField widthField, heightField;
    private JLabel areaLabel, perimeterLabel;

    public RectangleGUI() {
        setTitle("Rectangle Calculator");
        setSize(400, 250);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(5, 2, 10, 10));

        // Input fields
        add(new JLabel("Width:"));
        widthField = new JTextField();
        add(widthField);

        add(new JLabel("Height:"));
        heightField = new JTextField();
        add(heightField);

        // Calculate button
        JButton calculateButton = new JButton("Calculate");
        calculateButton.addActionListener(e -> calculate());
        add(calculateButton);
        add(new JLabel("")); // Empty cell

        // Result labels
        add(new JLabel("Area:"));
        areaLabel = new JLabel("--");
        add(areaLabel);

        add(new JLabel("Perimeter:"));
        perimeterLabel = new JLabel("--");
        add(perimeterLabel);

        setVisible(true);
    }

    private void calculate() {
        try {
            double width = Double.parseDouble(widthField.getText());
            double height = Double.parseDouble(heightField.getText());

            Rectangle rect = new Rectangle(width, height);

            areaLabel.setText(String.format("%.2f", rect.getArea()));
            perimeterLabel.setText(String.format("%.2f", rect.getPerimeter()));
        } catch (NumberFormatException ex) {
            areaLabel.setText("Error!");
            perimeterLabel.setText("Invalid input");
        }
    }

    public static void main(String[] args) {
        new RectangleGUI();
    }
}
```

### Stock Price Tracker GUI

```java
import javax.swing.*;
import java.awt.*;

public class StockGUI extends JFrame {
    private JTextField symbolField, nameField, previousPriceField, currentPriceField;
    private JLabel changeLabel;

    public StockGUI() {
        setTitle("Stock Price Tracker");
        setSize(450, 300);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(6, 2, 10, 10));

        // Input fields
        add(new JLabel("Stock Symbol:"));
        symbolField = new JTextField();
        add(symbolField);

        add(new JLabel("Company Name:"));
        nameField = new JTextField();
        add(nameField);

        add(new JLabel("Previous Closing Price:"));
        previousPriceField = new JTextField();
        add(previousPriceField);

        add(new JLabel("Current Price:"));
        currentPriceField = new JTextField();
        add(currentPriceField);

        // Calculate button
        JButton calculateButton = new JButton("Calculate Change");
        calculateButton.addActionListener(e -> calculateChange());
        add(calculateButton);
        add(new JLabel("")); // Empty cell

        // Result label
        add(new JLabel("Price Change %:"));
        changeLabel = new JLabel("--");
        changeLabel.setFont(new Font("Arial", Font.BOLD, 14));
        add(changeLabel);

        setVisible(true);
    }

    private void calculateChange() {
        try {
            String symbol = symbolField.getText();
            String name = nameField.getText();
            double previousPrice = Double.parseDouble(previousPriceField.getText());
            double currentPrice = Double.parseDouble(currentPriceField.getText());

            Stock stock = new Stock(symbol, name);
            stock.previousClosingPrice = previousPrice;
            stock.currentPrice = currentPrice;

            double changePercent = stock.getChangePercent();

            String result = String.format("%.2f%%", changePercent);
            changeLabel.setText(result);

            // Color code the change
            if (changePercent > 0) {
                changeLabel.setForeground(Color.GREEN);
            } else if (changePercent < 0) {
                changeLabel.setForeground(Color.RED);
            } else {
                changeLabel.setForeground(Color.BLUE);
            }
        } catch (NumberFormatException ex) {
            changeLabel.setText("Error: Invalid input");
            changeLabel.setForeground(Color.RED);
        }
    }

    public static void main(String[] args) {
        new StockGUI();
    }
}
```

### Enhanced Stock Tracker with Multiple Stocks

```java
import javax.swing.*;
import java.awt.*;
import java.util.ArrayList;

public class StockPortfolioGUI extends JFrame {
    private ArrayList<Stock> portfolio;
    private DefaultListModel<String> listModel;
    private JList<String> stockList;
    private JTextField symbolField, nameField, prevPriceField, currPriceField;

    public StockPortfolioGUI() {
        portfolio = new ArrayList<>();
        listModel = new DefaultListModel<>();

        setTitle("Stock Portfolio Tracker");
        setSize(600, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Input panel
        JPanel inputPanel = new JPanel(new GridLayout(5, 2, 5, 5));
        inputPanel.add(new JLabel("Symbol:"));
        symbolField = new JTextField();
        inputPanel.add(symbolField);

        inputPanel.add(new JLabel("Name:"));
        nameField = new JTextField();
        inputPanel.add(nameField);

        inputPanel.add(new JLabel("Previous Price:"));
        prevPriceField = new JTextField();
        inputPanel.add(prevPriceField);

        inputPanel.add(new JLabel("Current Price:"));
        currPriceField = new JTextField();
        inputPanel.add(currPriceField);

        JButton addButton = new JButton("Add Stock");
        addButton.addActionListener(e -> addStock());
        inputPanel.add(addButton);

        JButton clearButton = new JButton("Clear All");
        clearButton.addActionListener(e -> clearPortfolio());
        inputPanel.add(clearButton);

        // List panel
        stockList = new JList<>(listModel);
        JScrollPane scrollPane = new JScrollPane(stockList);
        scrollPane.setBorder(BorderFactory.createTitledBorder("Portfolio"));

        add(inputPanel, BorderLayout.NORTH);
        add(scrollPane, BorderLayout.CENTER);

        setVisible(true);
    }

    private void addStock() {
        try {
            String symbol = symbolField.getText().trim();
            String name = nameField.getText().trim();
            double prevPrice = Double.parseDouble(prevPriceField.getText());
            double currPrice = Double.parseDouble(currPriceField.getText());

            Stock stock = new Stock(symbol, name);
            stock.previousClosingPrice = prevPrice;
            stock.currentPrice = currPrice;

            portfolio.add(stock);

            String displayText = String.format("%s (%s) - Change: %.2f%%",
                                              name, symbol, stock.getChangePercent());
            listModel.addElement(displayText);

            // Clear input fields
            symbolField.setText("");
            nameField.setText("");
            prevPriceField.setText("");
            currPriceField.setText("");

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter valid numbers for prices");
        }
    }

    private void clearPortfolio() {
        portfolio.clear();
        listModel.clear();
    }

    public static void main(String[] args) {
        new StockPortfolioGUI();
    }
}
```

---

## Key Concepts Covered

### Object-Oriented Programming Fundamentals

- **Classes**: Blueprint for creating objects
- **Objects**: Instances of classes
- **Data Fields**: Variables that store object state
- **Methods**: Functions that define object behavior
- **Constructors**: Special methods for object initialization

### Java Concepts

- No-argument constructors
- Parameterized constructors
- The `this` keyword
- Method return types
- Access to object fields
- Object creation with `new`

### GUI Concepts

- JFrame for window creation
- JTextField for user input
- JLabel for displaying information
- JButton for triggering actions
- ActionListener for event handling
- GridLayout and BorderLayout
- ArrayList for managing collections
- JList for displaying lists
- Color coding based on values

### Best Practices

- Clear naming conventions
- Proper constructor usage
- Encapsulation of data and behavior
- Simple and focused methods
- User-friendly GUI design
