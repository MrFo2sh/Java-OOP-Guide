# Week 1 - Section: Input/Output Basics

## Overview

This section introduces fundamental Java programming concepts including input/output operations, string manipulation, and basic calculations.

---

## Exercise 1: Currency Exchange

### Problem Statement

Write a program that converts between U.S. dollars and Egyptian Pounds (EGP).

**Requirements:**

- Prompt the user to enter the exchange rate from dollars to EGP
- Ask the user to choose conversion direction (0 for USD→EGP, 1 for EGP→USD)
- Prompt for the amount to convert
- Display the converted amount

**Sample Runs:**

```
Enter the exchange rate from dollars to EGP: 15.73
Enter 0 to convert dollars to EGP and 1 vice versa: 0
Enter the dollar amount: 100
$100.0 is 1573.0 egp
```

```
Enter the exchange rate from dollars to EGP: 15.73
Enter 0 to convert dollars to EGP and 1 vice versa: 1
Enter the EGP amount: 1000
1000.0 egp is $63.65
```

---

## Exercise 2: ISBN-13 Checksum Calculator

### Problem Statement

ISBN-13 is a standard for identifying books using 13 digits. The last digit is a checksum calculated from the first 12 digits.

**Requirements:**

- Read the first 12 digits of an ISBN-13 as a string
- Validate that the input is exactly 12 digits
- Calculate the checksum using the formula:
  ```
  checksum = 10 - (d1 + 3×d2 + d3 + 3×d4 + d5 + 3×d6 + d7 + 3×d8 + d9 + 3×d10 + d11 + 3×d12) % 10
  ```
- If checksum equals 10, replace it with 0
- Display the complete 13-digit ISBN

**Sample Runs:**

```
Enter the first 12 digits of an ISBN-13 as a string: 978013213080
The ISBN-13 number is 9780132130806
```

```
Enter the first 12 digits of an ISBN-13 as a string: 97801320
97801320 is an invalid input
```

---

## Implementation Guide

### Step 1: Currency Exchange - Setting Up Input

First, we need to import the Scanner class and create a Scanner object to read user input:

```java
import java.util.Scanner;

public class CurrencyExchange {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Prompt for exchange rate
        System.out.print("Enter the exchange rate from dollars to EGP: ");
        double exchangeRate = sc.nextDouble();
    }
}
```

### Step 2: Currency Exchange - Getting Conversion Direction

Add code to determine which direction to convert:

```java
System.out.print("Enter 0 to convert dollars to EGP and 1 vice versa: ");
int currency = sc.nextInt();
```

### Step 3: Currency Exchange - Performing Conversion

Use an if-else statement to perform the appropriate conversion:

```java
if (currency == 0) {
    System.out.print("Enter the dollar amount: ");
    double amount = sc.nextDouble();
    System.out.println("$" + amount + " is " + (amount * exchangeRate) + " egp");
} else {
    System.out.print("Enter the EGP amount: ");
    double amount = sc.nextDouble();
    System.out.println(amount + " egp is $" + (amount / exchangeRate));
}
```

### Step 4: ISBN Calculator - Reading and Validating Input

For the ISBN calculator, we need to validate the input string:

```java
import java.util.Scanner;

public class ISBN {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the first 12 digits of an ISBN-13 as a string: ");
        String input = sc.next();

        // Check if input length is exactly 12
        if (input.length() != 12) {
            System.out.println(input + " is an invalid input");
            System.exit(0);
        }

        // Verify all characters are digits
        for (int i = 0; i < input.length(); i++) {
            char in = input.charAt(i);
            if (!Character.isDigit(in)) {
                System.out.println(input + " is an invalid input (only digits accepted!)");
                System.exit(0);
            }
        }
    }
}
```

### Step 5: ISBN Calculator - Computing the Checksum

Calculate the checksum using the weighted sum formula:

```java
int sum = 0;

// Calculate weighted sum
for (int i = 0; i < input.length(); i++) {
    int digit = (int) input.charAt(i) - 48; // Convert char to int
    if (i % 2 == 0) {
        sum += digit;  // Even positions: multiply by 1
    } else {
        sum += digit * 3;  // Odd positions: multiply by 3
    }
}

// Calculate checksum
int d13 = 10 - sum % 10;
if (d13 == 10)
    d13 = 0;

System.out.println("The ISBN-13 number is " + input + d13);
```

---

## Complete Code Solutions

### CurrencyExchange.java

```java
import java.util.Scanner;

public class CurrencyExchange {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the exchange rate from dollars to EGP: ");
        double exchangeRate = sc.nextDouble();

        System.out.print("Enter 0 to convert dollars to EGP and 1 vice versa: ");
        int currency = sc.nextInt();

        if (currency == 0) {
            System.out.print("Enter the dollar amount: ");
            double amount = sc.nextDouble();
            System.out.println("$" + amount + " is " + (amount * exchangeRate) + " egp");
        } else {
            System.out.print("Enter the EGP amount: ");
            double amount = sc.nextDouble();
            System.out.println(amount + " egp is $" + (amount / exchangeRate));
        }

        sc.close();
    }
}
```

### ISBN.java

```java
import java.util.Scanner;

public class ISBN {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the first 12 digits of an ISBN-13 as a string: ");
        String input = sc.next();

        if (input.length() != 12) {
            System.out.println(input + " is an invalid input");
            System.exit(0);
        }

        for (int i = 0; i < input.length(); i++) {
            char in = input.charAt(i);
            if (!Character.isDigit(in)) {
                System.out.println(input + " is an invalid input (only digits accepted!)");
                System.exit(0);
            }
        }

        int sum = 0;

        for (int i = 0; i < input.length(); i++) {
            int digit = (int) input.charAt(i) - 48;
            if (i % 2 == 0) {
                sum += digit;
            } else {
                sum += digit * 3;
            }
        }

        int d13 = 10 - sum % 10;

        if (d13 == 10)
            d13 = 0;

        System.out.println("The ISBN-13 number is " + input + d13);

        sc.close();
    }
}
```

---

## Bonus: Simple GUI Version

### Currency Exchange GUI

Here's how to create a simple graphical interface for the currency exchange program:

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class CurrencyExchangeGUI extends JFrame {
    private JTextField rateField, amountField;
    private JRadioButton dollarToEGP, egpToDollar;
    private JLabel resultLabel;

    public CurrencyExchangeGUI() {
        setTitle("Currency Exchange");
        setSize(400, 250);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new FlowLayout());

        // Exchange rate input
        add(new JLabel("Exchange Rate (USD to EGP):"));
        rateField = new JTextField(10);
        add(rateField);

        // Radio buttons for conversion direction
        ButtonGroup group = new ButtonGroup();
        dollarToEGP = new JRadioButton("USD to EGP", true);
        egpToDollar = new JRadioButton("EGP to USD");
        group.add(dollarToEGP);
        group.add(egpToDollar);
        add(dollarToEGP);
        add(egpToDollar);

        // Amount input
        add(new JLabel("Amount:"));
        amountField = new JTextField(10);
        add(amountField);

        // Convert button
        JButton convertButton = new JButton("Convert");
        convertButton.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                convert();
            }
        });
        add(convertButton);

        // Result label
        resultLabel = new JLabel("Result: ");
        add(resultLabel);

        setVisible(true);
    }

    private void convert() {
        try {
            double rate = Double.parseDouble(rateField.getText());
            double amount = Double.parseDouble(amountField.getText());

            if (dollarToEGP.isSelected()) {
                double result = amount * rate;
                resultLabel.setText(String.format("$%.2f is %.2f EGP", amount, result));
            } else {
                double result = amount / rate;
                resultLabel.setText(String.format("%.2f EGP is $%.2f", amount, result));
            }
        } catch (NumberFormatException ex) {
            resultLabel.setText("Error: Invalid input!");
        }
    }

    public static void main(String[] args) {
        new CurrencyExchangeGUI();
    }
}
```

### ISBN Calculator GUI

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class ISBNGUI extends JFrame {
    private JTextField isbnField;
    private JLabel resultLabel;

    public ISBNGUI() {
        setTitle("ISBN-13 Calculator");
        setSize(400, 150);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new FlowLayout());

        add(new JLabel("Enter first 12 digits:"));
        isbnField = new JTextField(15);
        add(isbnField);

        JButton calculateButton = new JButton("Calculate ISBN");
        calculateButton.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                calculateISBN();
            }
        });
        add(calculateButton);

        resultLabel = new JLabel("Result: ");
        add(resultLabel);

        setVisible(true);
    }

    private void calculateISBN() {
        String input = isbnField.getText();

        if (input.length() != 12) {
            resultLabel.setText(input + " is an invalid input");
            return;
        }

        for (int i = 0; i < input.length(); i++) {
            if (!Character.isDigit(input.charAt(i))) {
                resultLabel.setText(input + " is invalid (only digits)");
                return;
            }
        }

        int sum = 0;
        for (int i = 0; i < input.length(); i++) {
            int digit = input.charAt(i) - '0';
            sum += (i % 2 == 0) ? digit : digit * 3;
        }

        int d13 = 10 - sum % 10;
        if (d13 == 10) d13 = 0;

        resultLabel.setText("ISBN-13: " + input + d13);
    }

    public static void main(String[] args) {
        new ISBNGUI();
    }
}
```

---

## Key Concepts Covered

- User input with Scanner class
- Data type conversions
- String manipulation and validation
- Basic arithmetic operations
- Conditional statements (if-else)
- Loop structures
- Character manipulation
- GUI basics with Swing (bonus)
