# Week 2 - Lab: Methods and Arrays Practice

## Overview

This lab reinforces programming fundamentals by working with methods, single-dimensional arrays, and multi-dimensional arrays. Students will create utility methods for unit conversion, implement array validation, and perform matrix operations.

---

## Exercise 1: Unit Conversion (Pounds ↔ Kilograms)

### Problem Statement

Create a utility class that converts between pounds and kilograms using two static methods.

**Requirements:**

- Method `poundToKilogram(double pound)` - converts pounds to kilograms
- Method `kilogramToPound(double kilogram)` - converts kilograms to pounds
- Conversion formulas:
  - `kilogram = 0.453 × pound`
  - `pound = 2.204 × kilogram`
- Test program that displays conversion tables

**Sample Output:**

```
Kilograms    Pounds      |    Pounds        Kilograms
---------------------------------------------------------
1            2.2         |    20            9.1
3            6.6         |    25            11.3
5            11.0        |    30            13.6
...
```

---

## Exercise 2: Array Sorted Checker

### Problem Statement

Write a method that determines whether an array is sorted in ascending order.

**Requirements:**

- Method signature: `public static boolean isSorted(int[] list)`
- Returns `true` if array is sorted in ascending order, `false` otherwise
- Test program prompts user for input
- First number entered indicates array size (not part of the array)
- Remaining numbers are the array elements

**Sample Run:**

```
Enter the list: 5 1 2 3 4 5
The list is sorted

Enter the list: 6 10 1 5 3 2 9
The list is not sorted
```

---

## Exercise 3: Matrix Row Sum

### Problem Statement

Write a method that calculates the sum of all elements in a specific row of a matrix.

**Requirements:**

- Method signature: `public static double sumRow(double[][] m, int rowIndex)`
- Returns the sum of elements in the specified row
- Test program reads a 3-by-4 matrix
- Displays the sum for each row

**Sample Run:**

```
Enter the matrix:
1.5 2.0 3.5 4.0
5.5 6.0 7.5 8.0
9.5 10.0 11.5 12.0

Sum of row 0 is 11.0
Sum of row 1 is 27.0
Sum of row 2 is 43.0
```

---

## Implementation Guide

### Step 1: Understanding Static Methods

Before we start, let's understand what makes a method **static**:

```java
public static double poundToKilogram(double pound) {
    return 0.453 * pound;
}
```

**What is a static method?**

- Belongs to the class, not to an object
- Can be called without creating an object: `Conversions.poundToKilogram(100)`
- Cannot access instance variables (non-static fields)
- Perfect for utility functions that don't need object state

**Why use static here?**
Conversion methods are pure calculations - they don't need to remember anything or maintain state. They just take input and return output.

### Step 2: Exercise 1 - Creating Conversion Methods

Start by creating the conversion methods:

```java
public class Conversions {

    public static double poundToKilogram(double pounds) {
        return 0.453 * pounds;
    }

    public static double kilogramToPound(double kilograms) {
        return kilograms / 0.453;
    }
}
```

**Note the formulas:**

- Pounds to kg: multiply by 0.453
- Kg to pounds: divide by 0.453 (or multiply by 2.204)

### Step 3: Exercise 1 - Creating the Table Display

Now create a test program that displays conversion tables:

```java
public static void main(String[] args) {
    System.out.println("Kilograms\tPounds\t\t|\tPounds\t\tKilograms");
    System.out.println("---------------------------------------------------------");

    // Loop through values
    for (int i = 1, j = 20; i <= 199; i += 2, j += 5) {
        System.out.printf("%d\t\t%.1f\t\t|\t%d\t\t%.2f\n",
                         i, kilogramToPound(i),
                         j, poundToKilogram(j));
    }
}
```

**Understanding the loop:**

- `i = 1, j = 20`: Two loop variables initialized
- `i <= 199`: Loop continues while i is less than or equal to 199
- `i += 2, j += 5`: Increment i by 2 and j by 5 each iteration
- This creates two columns: kg→lb and lb→kg

**Formatting with printf:**

- `%d`: Integer
- `%.1f`: Float with 1 decimal place
- `%.2f`: Float with 2 decimal places
- `\t`: Tab character for alignment

### Step 4: Exercise 2 - Understanding Array Sorting Check

The algorithm to check if an array is sorted:

```java
public static boolean isSorted(int[] list) {
    // Check each adjacent pair
    for (int i = 0; i < list.length - 1; i++) {
        if (list[i] > list[i + 1]) {
            return false;  // Found unsorted pair
        }
    }
    return true;  // All pairs are sorted
}
```

**Logic explanation:**

- Compare each element with the next: `list[i]` vs `list[i+1]`
- If any element is greater than the next, array is NOT sorted
- If we check all pairs without finding disorder, array IS sorted
- Loop runs to `length - 1` because we compare with `i + 1`

**Why this works:**
An array is sorted if: `element[0] ≤ element[1] ≤ element[2] ≤ ... ≤ element[n]`

### Step 5: Exercise 2 - Reading Array Input

Create the test program to read and check the array:

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);

    System.out.print("Enter the list: ");
    int size = sc.nextInt();  // First number is array size

    int[] list = new int[size];

    // Read the array elements
    for (int i = 0; i < size; i++) {
        list[i] = sc.nextInt();
    }

    if (isSorted(list)) {
        System.out.println("The list is sorted");
    } else {
        System.out.println("The list is not sorted");
    }

    sc.close();
}
```

**Input format:**

```
5 1 2 3 4 5
^---------^
|         |
size    elements
```

### Step 6: Exercise 3 - Understanding Matrix Row Sum

A matrix (2D array) in Java:

```java
double[][] matrix = {
    {1.5, 2.0, 3.5, 4.0},    // row 0
    {5.5, 6.0, 7.5, 8.0},    // row 1
    {9.5, 10.0, 11.5, 12.0}  // row 2
};
```

- `matrix[0]` is the first row (an array)
- `matrix[0][2]` is the element at row 0, column 2
- `matrix.length` is the number of rows (3)
- `matrix[0].length` is the number of columns in row 0 (4)

### Step 7: Exercise 3 - Implementing Row Sum Method

```java
public static double sumRow(double[][] matrix, int rowIndex) {
    double sum = 0;

    // Iterate through all columns in the specified row
    for (int i = 0; i < matrix[0].length; i++) {
        sum += matrix[rowIndex][i];
    }

    return sum;
}
```

**Breaking it down:**

- `matrix[rowIndex]` gets the entire row
- `matrix[0].length` gives us the number of columns
- `matrix[rowIndex][i]` accesses each element in that row
- We accumulate the sum and return it

**Alternative approach (shorter):**

```java
public static double sumRow(double[][] matrix, int rowIndex) {
    double sum = 0;
    for (double value : matrix[rowIndex]) {
        sum += value;
    }
    return sum;
}
```

This uses an enhanced for-loop (for-each) to iterate directly over the row.

### Step 8: Exercise 3 - Reading Matrix Input

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);

    double[][] matrix = new double[3][4];  // 3 rows, 4 columns

    System.out.println("Enter the matrix:");

    // Read matrix values
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 4; j++) {
            matrix[i][j] = sc.nextDouble();
        }
    }

    // Display sum for each row
    for (int i = 0; i < 3; i++) {
        System.out.printf("Sum of row %d is %.1f\n", i, sumRow(matrix, i));
    }

    sc.close();
}
```

**Nested loops explanation:**

- Outer loop (`i`): iterates through rows (0, 1, 2)
- Inner loop (`j`): iterates through columns (0, 1, 2, 3)
- `matrix[i][j]` fills the matrix row by row

---

## Complete Code Solutions

### Conversions.java

```java
public class Conversions {

    public static void main(String[] args) {
        System.out.println("Kilograms\tPounds\t\t|\tPounds\t\tKilograms");
        System.out.println("-----------------------------------------------------------------");

        for (int i = 1, j = 20; i <= 199; i += 2, j += 5) {
            System.out.printf("%d\t\t%.1f\t\t|\t%d\t\t%.2f\n",
                            i, kilogramToPound(i),
                            j, poundToKilogram(j));
        }
    }

    public static double poundToKilogram(double pounds) {
        return 0.453 * pounds;
    }

    public static double kilogramToPound(double kilograms) {
        return kilograms / 0.453;
    }
}
```

**Expected Output (first few lines):**

```
Kilograms    Pounds      |    Pounds        Kilograms
-----------------------------------------------------------------
1            2.2         |    20            9.06
3            6.6         |    25            11.33
5            11.0        |    30            13.59
...
```

### Sorted.java

```java
import java.util.Scanner;

public class Sorted {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the list: ");
        int size = sc.nextInt();

        int[] list = new int[size];

        // Read the list elements
        for (int i = 0; i < size; i++) {
            list[i] = sc.nextInt();
        }

        if (isSorted(list)) {
            System.out.println("The list is sorted");
        } else {
            System.out.println("The list is not sorted");
        }

        sc.close();
    }

    public static boolean isSorted(int[] list) {
        for (int i = 0; i < list.length - 1; i++) {
            if (list[i] > list[i + 1]) {
                return false;
            }
        }
        return true;
    }
}
```

**Test Cases:**

```
Input: 5 1 2 3 4 5
Output: The list is sorted

Input: 4 1 3 2 4
Output: The list is not sorted

Input: 3 5 5 5
Output: The list is sorted (equal elements are allowed)
```

### SumElements.java

```java
import java.util.Scanner;

public class SumElements {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        double[][] matrix = new double[3][4];

        System.out.println("Enter the matrix:");

        // Read matrix values
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 4; j++) {
                matrix[i][j] = sc.nextDouble();
            }
        }

        // Display sum for each row
        for (int i = 0; i < 3; i++) {
            System.out.printf("Sum of row %d is %.1f\n", i, sumRow(matrix, i));
        }

        sc.close();
    }

    public static double sumRow(double[][] matrix, int rowIndex) {
        double sum = 0;

        for (int i = 0; i < matrix[0].length; i++) {
            sum += matrix[rowIndex][i];
        }

        return sum;
    }
}
```

**Expected Output:**

```
Enter the matrix:
1.5 2.0 3.5 4.0
5.5 6.0 7.5 8.0
9.5 10.0 11.5 12.0

Sum of row 0 is 11.0
Sum of row 1 is 27.0
Sum of row 2 is 43.0
```

---

## Bonus: Simple GUI Versions

### Unit Converter GUI

```java
import javax.swing.*;
import java.awt.*;

public class ConversionsGUI extends JFrame {
    private JTextField inputField;
    private JLabel resultLabel;
    private JRadioButton poundToKg, kgToPound;

    public ConversionsGUI() {
        setTitle("Weight Converter");
        setSize(400, 200);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(5, 1, 10, 10));

        // Title
        JLabel titleLabel = new JLabel("Weight Unit Converter", SwingConstants.CENTER);
        titleLabel.setFont(new Font("Arial", Font.BOLD, 16));
        add(titleLabel);

        // Input field
        JPanel inputPanel = new JPanel(new FlowLayout());
        inputPanel.add(new JLabel("Enter value:"));
        inputField = new JTextField(15);
        inputPanel.add(inputField);
        add(inputPanel);

        // Radio buttons for conversion direction
        JPanel radioPanel = new JPanel(new FlowLayout());
        ButtonGroup group = new ButtonGroup();
        poundToKg = new JRadioButton("Pounds → Kilograms", true);
        kgToPound = new JRadioButton("Kilograms → Pounds");
        group.add(poundToKg);
        group.add(kgToPound);
        radioPanel.add(poundToKg);
        radioPanel.add(kgToPound);
        add(radioPanel);

        // Convert button
        JButton convertButton = new JButton("Convert");
        convertButton.addActionListener(e -> convert());
        add(convertButton);

        // Result label
        resultLabel = new JLabel("Result: --", SwingConstants.CENTER);
        resultLabel.setFont(new Font("Arial", Font.BOLD, 14));
        add(resultLabel);

        setVisible(true);
    }

    private void convert() {
        try {
            double value = Double.parseDouble(inputField.getText());
            double result;
            String unit;

            if (poundToKg.isSelected()) {
                result = poundToKilogram(value);
                unit = "kg";
            } else {
                result = kilogramToPound(value);
                unit = "lbs";
            }

            resultLabel.setText(String.format("Result: %.2f %s", result, unit));
            resultLabel.setForeground(Color.BLUE);
        } catch (NumberFormatException ex) {
            resultLabel.setText("Error: Please enter a valid number");
            resultLabel.setForeground(Color.RED);
        }
    }

    private double poundToKilogram(double pounds) {
        return 0.453 * pounds;
    }

    private double kilogramToPound(double kilograms) {
        return kilograms / 0.453;
    }

    public static void main(String[] args) {
        new ConversionsGUI();
    }
}
```

### Array Sorted Checker GUI

```java
import javax.swing.*;
import java.awt.*;

public class SortedGUI extends JFrame {
    private JTextField arrayField;
    private JLabel resultLabel;
    private JTextArea displayArea;

    public SortedGUI() {
        setTitle("Array Sorted Checker");
        setSize(500, 300);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Top panel
        JPanel topPanel = new JPanel(new GridLayout(3, 1, 5, 5));
        topPanel.add(new JLabel("Enter array elements (space-separated):", SwingConstants.CENTER));

        arrayField = new JTextField();
        topPanel.add(arrayField);

        JButton checkButton = new JButton("Check if Sorted");
        checkButton.addActionListener(e -> checkSorted());
        topPanel.add(checkButton);

        // Center panel - display area
        displayArea = new JTextArea();
        displayArea.setEditable(false);
        displayArea.setFont(new Font("Monospaced", Font.PLAIN, 12));
        JScrollPane scrollPane = new JScrollPane(displayArea);
        scrollPane.setBorder(BorderFactory.createTitledBorder("Array Visualization"));

        // Bottom panel - result
        resultLabel = new JLabel("Enter an array to check", SwingConstants.CENTER);
        resultLabel.setFont(new Font("Arial", Font.BOLD, 14));

        add(topPanel, BorderLayout.NORTH);
        add(scrollPane, BorderLayout.CENTER);
        add(resultLabel, BorderLayout.SOUTH);

        setVisible(true);
    }

    private void checkSorted() {
        try {
            String[] tokens = arrayField.getText().trim().split("\\s+");
            int[] array = new int[tokens.length];

            for (int i = 0; i < tokens.length; i++) {
                array[i] = Integer.parseInt(tokens[i]);
            }

            // Display array
            StringBuilder sb = new StringBuilder();
            sb.append("Array: [");
            for (int i = 0; i < array.length; i++) {
                sb.append(array[i]);
                if (i < array.length - 1) sb.append(", ");
            }
            sb.append("]\n\nComparisons:\n");

            // Show comparisons
            boolean sorted = true;
            for (int i = 0; i < array.length - 1; i++) {
                sb.append(String.format("%d vs %d: ", array[i], array[i + 1]));
                if (array[i] <= array[i + 1]) {
                    sb.append("✓ OK\n");
                } else {
                    sb.append("✗ Not sorted\n");
                    sorted = false;
                }
            }

            displayArea.setText(sb.toString());

            if (sorted) {
                resultLabel.setText("✓ The array is sorted");
                resultLabel.setForeground(new Color(0, 128, 0));
            } else {
                resultLabel.setText("✗ The array is NOT sorted");
                resultLabel.setForeground(Color.RED);
            }

        } catch (NumberFormatException ex) {
            resultLabel.setText("Error: Please enter valid integers");
            resultLabel.setForeground(Color.RED);
            displayArea.setText("");
        }
    }

    public static void main(String[] args) {
        new SortedGUI();
    }
}
```

### Matrix Row Sum GUI

```java
import javax.swing.*;
import java.awt.*;

public class SumElementsGUI extends JFrame {
    private JTextField rowsField, colsField;
    private JTextArea matrixArea, resultArea;

    public SumElementsGUI() {
        setTitle("Matrix Row Sum Calculator");
        setSize(600, 450);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Top panel - dimensions
        JPanel topPanel = new JPanel(new FlowLayout());
        topPanel.add(new JLabel("Rows:"));
        rowsField = new JTextField("3", 5);
        topPanel.add(rowsField);
        topPanel.add(new JLabel("Columns:"));
        colsField = new JTextField("4", 5);
        topPanel.add(colsField);

        JButton calculateButton = new JButton("Calculate Row Sums");
        calculateButton.addActionListener(e -> calculateSums());
        topPanel.add(calculateButton);

        // Center panel - matrix input
        JPanel centerPanel = new JPanel(new GridLayout(1, 2, 10, 10));

        JPanel inputPanel = new JPanel(new BorderLayout());
        inputPanel.setBorder(BorderFactory.createTitledBorder("Enter Matrix (space-separated, row by row)"));
        matrixArea = new JTextArea();
        matrixArea.setFont(new Font("Monospaced", Font.PLAIN, 12));
        inputPanel.add(new JScrollPane(matrixArea), BorderLayout.CENTER);

        JPanel outputPanel = new JPanel(new BorderLayout());
        outputPanel.setBorder(BorderFactory.createTitledBorder("Results"));
        resultArea = new JTextArea();
        resultArea.setEditable(false);
        resultArea.setFont(new Font("Monospaced", Font.PLAIN, 12));
        outputPanel.add(new JScrollPane(resultArea), BorderLayout.CENTER);

        centerPanel.add(inputPanel);
        centerPanel.add(outputPanel);

        add(topPanel, BorderLayout.NORTH);
        add(centerPanel, BorderLayout.CENTER);

        setVisible(true);
    }

    private void calculateSums() {
        try {
            int rows = Integer.parseInt(rowsField.getText());
            int cols = Integer.parseInt(colsField.getText());

            String[] tokens = matrixArea.getText().trim().split("\\s+");

            if (tokens.length != rows * cols) {
                resultArea.setText("Error: Expected " + (rows * cols) + " values, got " + tokens.length);
                return;
            }

            double[][] matrix = new double[rows][cols];
            int index = 0;

            for (int i = 0; i < rows; i++) {
                for (int j = 0; j < cols; j++) {
                    matrix[i][j] = Double.parseDouble(tokens[index++]);
                }
            }

            // Display results
            StringBuilder sb = new StringBuilder();
            sb.append("Matrix:\n");
            for (int i = 0; i < rows; i++) {
                sb.append("Row " + i + ": ");
                for (int j = 0; j < cols; j++) {
                    sb.append(String.format("%6.1f ", matrix[i][j]));
                }
                sb.append("\n");
            }

            sb.append("\nRow Sums:\n");
            sb.append("─────────────────\n");

            double totalSum = 0;
            for (int i = 0; i < rows; i++) {
                double sum = sumRow(matrix, i);
                totalSum += sum;
                sb.append(String.format("Row %d: %.2f\n", i, sum));
            }

            sb.append("─────────────────\n");
            sb.append(String.format("Total: %.2f\n", totalSum));

            resultArea.setText(sb.toString());

        } catch (NumberFormatException ex) {
            resultArea.setText("Error: Please enter valid numbers");
        }
    }

    private double sumRow(double[][] matrix, int rowIndex) {
        double sum = 0;
        for (int i = 0; i < matrix[0].length; i++) {
            sum += matrix[rowIndex][i];
        }
        return sum;
    }

    public static void main(String[] args) {
        new SumElementsGUI();
    }
}
```

---

## Key Concepts Covered

### Methods and Functions

- Static methods and when to use them
- Method parameters and return types
- Method signature and calling conventions
- Utility methods for reusable code

### Arrays (Single-Dimensional)

- Array declaration and initialization
- Array traversal with loops
- Array length property
- Reading array input from user
- Array comparison and validation

### Arrays (Multi-Dimensional)

- 2D array (matrix) declaration
- Nested loops for matrix operations
- Accessing matrix elements: `matrix[row][col]`
- Row and column operations
- Matrix dimensions: `length` vs `[0].length`

### Loop Techniques

- Multiple loop variables: `for (int i = 1, j = 20; ...)`
- Enhanced for-loop (for-each): `for (double value : array)`
- Loop boundaries and off-by-one errors
- Nested loops for 2D structures

### Input/Output

- Scanner for user input
- `printf` for formatted output
- Tab alignment with `\t`
- Decimal place formatting: `%.2f`

### GUI Programming

- JFrame and layout managers (GridLayout, BorderLayout, FlowLayout)
- JTextField for numeric input
- JRadioButton and ButtonGroup for options
- JTextArea for multi-line display
- Error handling and validation
- Visual feedback with colors
- Monospaced fonts for alignment

### Best Practices

- Input validation and error handling
- Clear method naming
- Proper loop boundaries
- Resource cleanup (closing Scanner)
- User-friendly error messages
- Code reusability with methods
