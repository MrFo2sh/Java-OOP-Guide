# Week 2 - Section: Methods and Arrays

## Overview

This section focuses on creating reusable methods and working with both single and multi-dimensional arrays in Java.

---

## Exercise 1: Password Validator

### Problem Statement

Write a method that checks whether a string is a valid password according to specific rules.

**Password Rules:**

- Must have at least 10 characters
- Must consist of only letters and digits
- Must contain at least 3 digits

**Method Signature:**

```java
public static boolean isValidPassword(String password)
```

**Sample Run:**

```
Enter a password: Welcome2024
Valid Password

Enter a password: hello
Invalid Password
```

---

## Exercise 2: Pattern Recognition - Consecutive Four

### Problem Statement

Write a method that tests whether an array has four consecutive numbers with the same value.

**Method Signature:**

```java
public static boolean isConsecutiveFour(int[] values)
```

**Requirements:**

- Prompt the user to enter the input size (number of values)
- Read the values into an array
- Check if there are four consecutive equal values
- Display the result

**Sample Run:**

```
Enter the number of values: 8
Enter the values: 3 4 5 5 5 5 4 0
The list has consecutive fours
```

---

## Exercise 3: Locate the Smallest Element

### Problem Statement

Write a method that returns the location of the smallest element in a two-dimensional array.

**Method Signature:**

```java
public static int[] locateSmallest(double[][] a)
```

**Requirements:**

- The return value is a one-dimensional array containing two elements
- The two elements indicate the row and column indices of the smallest element
- Prompt the user to enter a two-dimensional array
- Display the location of the smallest element

**Sample Run:**

```
Enter the number of rows and columns: 3 4
Enter the array:
23.5 35 2 10
4.5 3 45 3.5
35 44 5.5 9.6
The location of the smallest element is at (1, 1)
```

---

## Implementation Guide

### Step 1: Password Validator - Create the Method

Start by defining the method structure:

```java
public static boolean isValidPassword(String password) {
    // Check length
    if (password.length() < 10)
        return false;

    // Will add more checks
    return true;
}
```

### Step 2: Password Validator - Count Digits

Loop through the password to count digits and check for invalid characters:

```java
public static boolean isValidPassword(String password) {
    int digitCount = 0;

    if (password.length() < 10)
        return false;

    for (int i = 0; i < password.length(); i++) {
        char c = password.charAt(i);

        if (Character.isDigit(c)) {
            digitCount++;
            continue;
        }

        // Check if character is not a letter or digit
        if (!(Character.isAlphabetic(c) || Character.isDigit(c)))
            return false;
    }

    // Check if we have at least 3 digits
    if (digitCount < 3)
        return false;

    return true;
}
```

### Step 3: Password Validator - Main Method

Create the main method to test the password validator:

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);

    System.out.print("Enter a password: ");
    String pass = sc.next();

    boolean result = isValidPassword(pass);

    if (result) {
        System.out.println("Valid password.");
    } else {
        System.out.println("Invalid password.");
    }

    sc.close();
}
```

### Step 4: Pattern Recognition - Method Logic

The key is to track consecutive equal values:

```java
public static boolean isConsecutiveFour(int[] values) {
    int counter = 0;

    for (int i = 0; i < values.length - 1; i++) {
        if (values[i] == values[i + 1]) {
            counter++; // Increment if current equals next
        } else {
            counter = 0; // Reset if different
        }

        if (counter == 3) // 3 means 4 consecutive (0,1,2,3)
            return true;
    }

    return false;
}
```

**Why counter == 3?** When we find 4 consecutive equal values, we make 3 comparisons:

- 1st == 2nd (counter = 1)
- 2nd == 3rd (counter = 2)
- 3rd == 4th (counter = 3) ✓

### Step 5: Pattern Recognition - Reading Input

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);

    System.out.print("Enter the number of values: ");
    int size = sc.nextInt();

    int[] values = new int[size];

    System.out.print("Enter the values: ");
    for (int i = 0; i < size; i++) {
        values[i] = sc.nextInt();
    }

    boolean result = isConsecutiveFour(values);

    if (result) {
        System.out.println("The list has consecutive four");
    } else {
        System.out.println("The list has no consecutive four");
    }

    sc.close();
}
```

### Step 6: Locate Smallest - Method Implementation

Track the position of the smallest element:

```java
public static int[] locateSmallest(double[][] matrix) {
    int[] position = {0, 0}; // Start with first element

    // Iterate through all elements
    for (int i = 0; i < matrix.length; i++) {
        for (int j = 0; j < matrix[0].length; j++) {
            // If current element is smaller, update position
            if (matrix[i][j] < matrix[position[0]][position[1]]) {
                position[0] = i;
                position[1] = j;
            }
        }
    }

    return position;
}
```

### Step 7: Locate Smallest - Main Method

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);

    System.out.print("Enter the number of rows and cols: ");
    int rows = sc.nextInt();
    int cols = sc.nextInt();

    double[][] matrix = new double[rows][cols];

    System.out.print("Enter the Matrix: ");
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            matrix[i][j] = sc.nextDouble();
        }
    }

    int[] result = locateSmallest(matrix);

    System.out.printf("The location of the smallest element is at (%d, %d)",
                      result[0], result[1]);

    sc.close();
}
```

---

## Complete Code Solutions

### CheckPassword.java

```java
import java.util.Scanner;

public class CheckPassword {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter a password: ");
        String pass = sc.next();

        boolean result = isValidPassword(pass);

        if (result) {
            System.out.println("Valid password.");
        } else {
            System.out.println("Invalid password.");
        }

        sc.close();
    }

    public static boolean isValidPassword(String password) {
        int counter = 0;

        if (password.length() < 10)
            return false;

        for (int i = 0; i < password.length(); i++) {
            char c = password.charAt(i);
            if (Character.isDigit(c)) {
                counter++;
                continue;
            }
            if (!(Character.isAlphabetic(c) || Character.isDigit(c)))
                return false;
        }

        if (counter < 3)
            return false;

        return true;
    }
}
```

### PatternRecognition.java

```java
import java.util.Scanner;

public class PatternRecognition {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the number of values: ");
        int size = sc.nextInt();

        int[] values = new int[size];

        System.out.print("Enter the values: ");
        for (int i = 0; i < size; i++) {
            values[i] = sc.nextInt();
        }

        boolean result = isConsecutiveFour(values);

        if (result) {
            System.out.println("The list has consecutive four");
        } else {
            System.out.println("The list has no consecutive four");
        }

        sc.close();
    }

    public static boolean isConsecutiveFour(int[] values) {
        int counter = 0;
        for (int i = 0; i < values.length - 1; i++) {
            if (values[i] == values[i + 1])
                counter++;
            else
                counter = 0;

            if (counter == 3)
                return true;
        }

        return false;
    }
}
```

### LocateTheSmallest.java

```java
import java.util.Scanner;

public class LocateTheSmallest {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int rows, cols;

        System.out.print("Enter the number of rows and cols: ");

        rows = sc.nextInt();
        cols = sc.nextInt();

        double[][] matrix = new double[rows][cols];

        System.out.print("Enter the Matrix: ");

        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                matrix[i][j] = sc.nextDouble();
            }
        }

        int[] result = locateSmallest(matrix);

        System.out.printf("The location of the smallest element is at (%d, %d)",
                          result[0], result[1]);

        sc.close();
    }

    public static int[] locateSmallest(double[][] matrix) {
        int[] position = {0, 0};

        for (int i = 0; i < matrix.length; i++) {
            for (int j = 0; j < matrix[0].length; j++) {
                if (matrix[i][j] < matrix[position[0]][position[1]]) {
                    position[0] = i;
                    position[1] = j;
                }
            }
        }

        return position;
    }
}
```

---

## Bonus: Simple GUI Versions

### Password Validator GUI

```java
import javax.swing.*;
import java.awt.*;

public class CheckPasswordGUI extends JFrame {
    private JTextField passwordField;
    private JLabel resultLabel;
    private JTextArea rulesArea;

    public CheckPasswordGUI() {
        setTitle("Password Validator");
        setSize(400, 300);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Rules panel
        JPanel rulesPanel = new JPanel(new BorderLayout());
        rulesPanel.add(new JLabel("Password Rules:"), BorderLayout.NORTH);
        rulesArea = new JTextArea();
        rulesArea.setText("• At least 10 characters\n• Only letters and digits\n• At least 3 digits");
        rulesArea.setEditable(false);
        rulesArea.setBackground(Color.LIGHT_GRAY);
        rulesPanel.add(rulesArea, BorderLayout.CENTER);

        // Input panel
        JPanel inputPanel = new JPanel(new FlowLayout());
        inputPanel.add(new JLabel("Enter Password:"));
        passwordField = new JTextField(20);
        inputPanel.add(passwordField);

        JButton checkButton = new JButton("Validate");
        checkButton.addActionListener(e -> validatePassword());
        inputPanel.add(checkButton);

        // Result panel
        resultLabel = new JLabel("Enter a password to validate", SwingConstants.CENTER);
        resultLabel.setFont(new Font("Arial", Font.BOLD, 14));

        add(rulesPanel, BorderLayout.NORTH);
        add(inputPanel, BorderLayout.CENTER);
        add(resultLabel, BorderLayout.SOUTH);

        setVisible(true);
    }

    private void validatePassword() {
        String password = passwordField.getText();

        if (isValidPassword(password)) {
            resultLabel.setText("✓ Valid Password");
            resultLabel.setForeground(Color.GREEN);
        } else {
            resultLabel.setText("✗ Invalid Password");
            resultLabel.setForeground(Color.RED);
        }
    }

    private boolean isValidPassword(String password) {
        int counter = 0;

        if (password.length() < 10)
            return false;

        for (int i = 0; i < password.length(); i++) {
            char c = password.charAt(i);
            if (Character.isDigit(c)) {
                counter++;
                continue;
            }
            if (!(Character.isAlphabetic(c) || Character.isDigit(c)))
                return false;
        }

        return counter >= 3;
    }

    public static void main(String[] args) {
        new CheckPasswordGUI();
    }
}
```

### Pattern Recognition GUI

```java
import javax.swing.*;
import java.awt.*;

public class PatternRecognitionGUI extends JFrame {
    private JTextField inputField;
    private JLabel resultLabel;

    public PatternRecognitionGUI() {
        setTitle("Consecutive Four Detector");
        setSize(500, 200);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new GridLayout(4, 1, 10, 10));

        add(new JLabel("Enter numbers separated by spaces:", SwingConstants.CENTER));

        inputField = new JTextField();
        add(inputField);

        JButton checkButton = new JButton("Check for Consecutive Four");
        checkButton.addActionListener(e -> checkPattern());
        add(checkButton);

        resultLabel = new JLabel("Result will appear here", SwingConstants.CENTER);
        resultLabel.setFont(new Font("Arial", Font.BOLD, 14));
        add(resultLabel);

        setVisible(true);
    }

    private void checkPattern() {
        try {
            String[] tokens = inputField.getText().trim().split("\\s+");
            int[] values = new int[tokens.length];

            for (int i = 0; i < tokens.length; i++) {
                values[i] = Integer.parseInt(tokens[i]);
            }

            if (isConsecutiveFour(values)) {
                resultLabel.setText("✓ The list has consecutive four");
                resultLabel.setForeground(Color.GREEN);
            } else {
                resultLabel.setText("✗ The list has no consecutive four");
                resultLabel.setForeground(Color.RED);
            }
        } catch (NumberFormatException ex) {
            resultLabel.setText("Error: Please enter valid integers");
            resultLabel.setForeground(Color.RED);
        }
    }

    private boolean isConsecutiveFour(int[] values) {
        int counter = 0;
        for (int i = 0; i < values.length - 1; i++) {
            if (values[i] == values[i + 1])
                counter++;
            else
                counter = 0;

            if (counter == 3)
                return true;
        }
        return false;
    }

    public static void main(String[] args) {
        new PatternRecognitionGUI();
    }
}
```

### Matrix Smallest Element Locator GUI

```java
import javax.swing.*;
import java.awt.*;

public class LocateTheSmallestGUI extends JFrame {
    private JTextField rowsField, colsField;
    private JTextArea matrixArea;
    private JLabel resultLabel;

    public LocateTheSmallestGUI() {
        setTitle("Matrix Smallest Element Locator");
        setSize(500, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Top panel for dimensions
        JPanel topPanel = new JPanel(new FlowLayout());
        topPanel.add(new JLabel("Rows:"));
        rowsField = new JTextField(5);
        topPanel.add(rowsField);
        topPanel.add(new JLabel("Columns:"));
        colsField = new JTextField(5);
        topPanel.add(colsField);

        // Center panel for matrix input
        JPanel centerPanel = new JPanel(new BorderLayout());
        centerPanel.add(new JLabel("Enter matrix (space-separated, row by row):"),
                       BorderLayout.NORTH);
        matrixArea = new JTextArea(10, 30);
        centerPanel.add(new JScrollPane(matrixArea), BorderLayout.CENTER);

        // Bottom panel for button and result
        JPanel bottomPanel = new JPanel(new GridLayout(2, 1));
        JButton findButton = new JButton("Find Smallest Element");
        findButton.addActionListener(e -> findSmallest());
        bottomPanel.add(findButton);

        resultLabel = new JLabel("Result will appear here", SwingConstants.CENTER);
        resultLabel.setFont(new Font("Arial", Font.BOLD, 14));
        bottomPanel.add(resultLabel);

        add(topPanel, BorderLayout.NORTH);
        add(centerPanel, BorderLayout.CENTER);
        add(bottomPanel, BorderLayout.SOUTH);

        setVisible(true);
    }

    private void findSmallest() {
        try {
            int rows = Integer.parseInt(rowsField.getText());
            int cols = Integer.parseInt(colsField.getText());

            String[] tokens = matrixArea.getText().trim().split("\\s+");

            if (tokens.length != rows * cols) {
                resultLabel.setText("Error: Expected " + (rows * cols) + " values");
                resultLabel.setForeground(Color.RED);
                return;
            }

            double[][] matrix = new double[rows][cols];
            int index = 0;

            for (int i = 0; i < rows; i++) {
                for (int j = 0; j < cols; j++) {
                    matrix[i][j] = Double.parseDouble(tokens[index++]);
                }
            }

            int[] result = locateSmallest(matrix);
            resultLabel.setText(String.format(
                "Smallest element %.2f is at position (%d, %d)",
                matrix[result[0]][result[1]], result[0], result[1]));
            resultLabel.setForeground(Color.BLUE);

        } catch (NumberFormatException ex) {
            resultLabel.setText("Error: Invalid input");
            resultLabel.setForeground(Color.RED);
        }
    }

    private int[] locateSmallest(double[][] matrix) {
        int[] position = {0, 0};

        for (int i = 0; i < matrix.length; i++) {
            for (int j = 0; j < matrix[0].length; j++) {
                if (matrix[i][j] < matrix[position[0]][position[1]]) {
                    position[0] = i;
                    position[1] = j;
                }
            }
        }

        return position;
    }

    public static void main(String[] args) {
        new LocateTheSmallestGUI();
    }
}
```

---

## Key Concepts Covered

- Creating and calling methods
- Method parameters and return values
- String manipulation and validation
- Character class methods
- One-dimensional arrays
- Two-dimensional arrays
- Nested loops
- Array traversal and searching
- Returning arrays from methods
- GUI text input and validation
- JTextArea for multi-line input
- Dynamic result display
