# Week 5 - Section: Static Variables, Getters, Setters, and toString()

## Overview

This section introduces key OOP concepts including static variables and methods, encapsulation through getters and setters, and the toString() method for object representation. Students will build a Book management system demonstrating these principles.

---

## Exercise: Book Management System

### Problem Statement

Create a `Book` class that manages book information and tracks the total number of books created using static variables.

**Requirements:**

- **Private fields**: `title`, `author`, `price`
- **Static field**: `totalBooks` - tracks count of all Book objects
- **Constructor**: Accepts title, author, and price parameters
- **Getters and Setters**: For all private fields
- **toString() method**: Returns formatted book information
- **Static getter**: `getTotalBooks()` to access the static counter

**Test Program Requirements:**

1. Create an array of 3 Book objects
2. Fill the array with data from user input
3. Print all books in the array
4. Display the total number of books created
5. Print titles of books with price > 400

**Sample Run:**

```
Enter title: Clean Code
Enter author: Robert Martin
Enter price: 450

Enter title: Java Programming
Enter author: Deitel
Enter price: 380

Enter title: Design Patterns
Enter author: Gang of Four
Enter price: 520

Book [title=Clean Code, author=Robert Martin, price=450.0]
Book [title=Java Programming, author=Deitel, price=380.0]
Book [title=Design Patterns, author=Gang of Four, price=520.0]
Total books: 3

Books with price > 400:
Clean Code
Design Patterns
```

---

## UML Diagram

```
┌────────────────────────────────┐
│           Book                 │
├────────────────────────────────┤
│ - title: String                │
│ - author: String               │
│ - price: double                │
│ - totalBooks: static int       │
├────────────────────────────────┤
│ + Book(title: String,          │
│   author: String,              │
│   price: double)               │
│ + getTitle(): String           │
│ + setTitle(title: String): void│
│ + getAuthor(): String          │
│ + setAuthor(author: String): void│
│ + getPrice(): double           │
│ + setPrice(price: double): void│
│ + getTotalBooks(): static int  │
│ + toString(): String           │
└────────────────────────────────┘
```

---

## Implementation Guide

### Step 1: Understanding Static Variables

Before we code, let's understand the key concept:

**Static Variables:**

- Belong to the **class**, not to individual objects
- Shared by **all instances** of the class
- Only **one copy** exists in memory
- Perfect for counting instances or shared configuration

**Example:**

```java
Book book1 = new Book("Title1", "Author1", 100);  // totalBooks = 1
Book book2 = new Book("Title2", "Author2", 200);  // totalBooks = 2
Book book3 = new Book("Title3", "Author3", 300);  // totalBooks = 3
```

All three books share the same `totalBooks` variable!

### Step 2: Understanding Encapsulation

**Why use private fields?**

- **Data Protection**: Prevent direct modification from outside
- **Validation**: Control what values can be set
- **Flexibility**: Change internal implementation without affecting users

**Without encapsulation (Bad):**

```java
Book book = new Book();
book.price = -100;  // Oops! Negative price allowed
```

**With encapsulation (Good):**

```java
Book book = new Book();
book.setPrice(-100);  // Can add validation here
```

### Step 3: Creating the Book Class - Private Fields

Start with the class structure and private fields:

```java
public class Book {
    private String title;
    private String author;
    private double price;
    private static int totalBooks = 0;
}
```

**Key points:**

- `private`: Fields can only be accessed within this class
- `static`: `totalBooks` is shared across all Book objects
- Initialize `totalBooks` to 0

### Step 4: Book Class - Constructor

Add the constructor to initialize the book and increment the counter:

```java
public Book(String title, String author, double price) {
    this.title = title;
    this.author = author;
    this.price = price;
    totalBooks++;  // Increment the shared counter
}
```

**Why `this`?**
When parameter names match field names, `this.title` refers to the instance variable, while `title` refers to the parameter.

**Why `totalBooks++`?**
Every time a Book object is created, we increment the static counter. This tracks how many books exist.

### Step 5: Book Class - Getters (Accessors)

Getters allow read access to private fields:

```java
public String getTitle() {
    return title;
}

public String getAuthor() {
    return author;
}

public double getPrice() {
    return price;
}
```

**Naming convention:** `get` + `FieldName` with capital first letter

**Static getter for static field:**

```java
public static int getTotalBooks() {
    return totalBooks;
}
```

**Why static?**
Since `totalBooks` is static (belongs to the class), the getter should also be static. This allows calling it without creating an object: `Book.getTotalBooks()`.

### Step 6: Book Class - Setters (Mutators)

Setters allow controlled write access to private fields:

```java
public void setTitle(String title) {
    this.title = title;
}

public void setAuthor(String author) {
    this.author = author;
}

public void setPrice(double price) {
    this.price = price;
}
```

**Why void?**
Setters don't return anything - they just modify the object's state.

**Adding validation (optional):**

```java
public void setPrice(double price) {
    if (price >= 0) {
        this.price = price;
    } else {
        System.out.println("Price cannot be negative!");
    }
}
```

### Step 7: Book Class - toString() Method

Override the toString() method to provide a readable string representation:

```java
@Override
public String toString() {
    return "Book [title=" + title + ", author=" + author + ", price=" + price + "]";
}
```

**What is @Override?**
An annotation that tells Java you're overriding a method from a parent class (Object). It helps catch errors if you misspell the method name.

**Why override toString()?**

- Default `toString()` returns something like `Book@15db9742` (not useful)
- Our version returns meaningful information
- Automatically called when you print an object: `System.out.println(book)`

### Step 8: Creating the Test Program - Array of Books

Create a test program that manages multiple books:

```java
import java.util.Scanner;

class Test {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Book[] books = new Book[3];  // Array to hold 3 Book objects

        // Fill the array
        for (int i = 0; i < books.length; i++) {
            System.out.println("Enter title: ");
            String title = sc.nextLine();

            System.out.println("Enter author: ");
            String author = sc.nextLine();

            System.out.println("Enter price: ");
            double price = sc.nextDouble();

            sc.nextLine();  // Consume newline

            books[i] = new Book(title, author, price);
        }

        sc.close();
    }
}
```

**Why `sc.nextLine()` after `nextDouble()`?**
`nextDouble()` reads the number but leaves the newline character in the buffer. `sc.nextLine()` consumes it, preventing issues with the next input.

### Step 9: Test Program - Display and Filter Books

Add code to display all books and filter by price:

```java
// Print all books
for (int i = 0; i < books.length; i++) {
    System.out.println(books[i]);  // Calls toString() automatically
}

// Display total count
System.out.println("Total books: " + Book.getTotalBooks());

// Print books with price > 400
System.out.println("Books with price > 400: ");
for (int i = 0; i < books.length; i++) {
    if (books[i].getPrice() > 400) {
        System.out.println(books[i].getTitle());
    }
}
```

**Note:** We can call `Book.getTotalBooks()` without an object reference because it's static.

### Step 10: Enhanced Version with Validation

Here's an improved version with input validation:

```java
for (int i = 0; i < books.length; i++) {
    System.out.println("\nBook " + (i + 1) + ":");

    System.out.print("Enter title: ");
    String title = sc.nextLine();

    System.out.print("Enter author: ");
    String author = sc.nextLine();

    double price = -1;
    while (price < 0) {
        System.out.print("Enter price: ");
        if (sc.hasNextDouble()) {
            price = sc.nextDouble();
            if (price < 0) {
                System.out.println("Price cannot be negative!");
            }
        } else {
            System.out.println("Invalid input! Please enter a number.");
            sc.next();  // Clear invalid input
        }
    }

    sc.nextLine();  // Consume newline

    books[i] = new Book(title, author, price);
}
```

---

## Complete Code Solutions

### Book.java

```java
public class Book {

    private String title, author;
    private double price;
    private static int totalBooks = 0;

    public Book(String title, String author, double price) {
        this.title = title;
        this.author = author;
        this.price = price;
        totalBooks++;
    }

    @Override
    public String toString() {
        return "Book [title=" + title + ", author=" + author + ", price=" + price + "]";
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getAuthor() {
        return author;
    }

    public void setAuthor(String author) {
        this.author = author;
    }

    public double getPrice() {
        return price;
    }

    public void setPrice(double price) {
        this.price = price;
    }

    public static int getTotalBooks() {
        return totalBooks;
    }
}
```

### Test.java

```java
import java.util.Scanner;

class Test {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Book[] books = new Book[3];

        for (int i = 0; i < books.length; i++) {
            System.out.println("Enter title: ");
            String title = sc.nextLine();

            System.out.println("Enter author: ");
            String author = sc.nextLine();

            System.out.println("Enter price: ");
            double price = sc.nextDouble();

            sc.nextLine();

            books[i] = new Book(title, author, price);
        }

        for (int i = 0; i < books.length; i++) {
            System.out.println(books[i]);
        }

        System.out.println("Total books: " + Book.getTotalBooks());

        System.out.println("Books with price > 400: ");
        for (int i = 0; i < books.length; i++) {
            if (books[i].getPrice() > 400)
                System.out.println(books[i].getTitle());
        }

        sc.close();
    }
}
```

**Expected Output:**

```
Enter title:
Clean Code
Enter author:
Robert Martin
Enter price:
450
Enter title:
Java Programming
Enter author:
Deitel
Enter price:
380
Enter title:
Design Patterns
Enter author:
Gang of Four
Enter price:
520
Book [title=Clean Code, author=Robert Martin, price=450.0]
Book [title=Java Programming, author=Deitel, price=380.0]
Book [title=Design Patterns, author=Gang of Four, price=520.0]
Total books: 3
Books with price > 400:
Clean Code
Design Patterns
```

---

## Bonus: Simple GUI Version

### Book Management GUI

```java
import javax.swing.*;
import java.awt.*;
import java.util.ArrayList;

public class BookGUI extends JFrame {
    private ArrayList<Book> books;
    private DefaultListModel<String> listModel;
    private JList<String> bookList;
    private JTextField titleField, authorField, priceField;
    private JLabel countLabel, expensiveLabel;

    public BookGUI() {
        books = new ArrayList<>();
        listModel = new DefaultListModel<>();

        setTitle("Book Management System");
        setSize(700, 500);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Input panel
        JPanel inputPanel = new JPanel(new GridLayout(5, 2, 5, 5));
        inputPanel.setBorder(BorderFactory.createTitledBorder("Add Book"));

        inputPanel.add(new JLabel("Title:"));
        titleField = new JTextField();
        inputPanel.add(titleField);

        inputPanel.add(new JLabel("Author:"));
        authorField = new JTextField();
        inputPanel.add(authorField);

        inputPanel.add(new JLabel("Price:"));
        priceField = new JTextField();
        inputPanel.add(priceField);

        JButton addButton = new JButton("Add Book");
        addButton.addActionListener(e -> addBook());
        inputPanel.add(addButton);

        JButton clearButton = new JButton("Clear All");
        clearButton.addActionListener(e -> clearBooks());
        inputPanel.add(clearButton);

        // List panel
        bookList = new JList<>(listModel);
        JScrollPane scrollPane = new JScrollPane(bookList);
        scrollPane.setBorder(BorderFactory.createTitledBorder("Book Collection"));

        // Statistics panel
        JPanel statsPanel = new JPanel(new GridLayout(2, 1));
        statsPanel.setBorder(BorderFactory.createTitledBorder("Statistics"));

        countLabel = new JLabel("Total Books: 0");
        countLabel.setFont(new Font("Arial", Font.BOLD, 14));
        statsPanel.add(countLabel);

        expensiveLabel = new JLabel("Expensive Books (>400): None");
        expensiveLabel.setFont(new Font("Arial", Font.PLAIN, 12));
        statsPanel.add(expensiveLabel);

        add(inputPanel, BorderLayout.NORTH);
        add(scrollPane, BorderLayout.CENTER);
        add(statsPanel, BorderLayout.SOUTH);

        setVisible(true);
    }

    private void addBook() {
        try {
            String title = titleField.getText().trim();
            String author = authorField.getText().trim();
            double price = Double.parseDouble(priceField.getText());

            if (title.isEmpty() || author.isEmpty()) {
                JOptionPane.showMessageDialog(this, "Title and Author cannot be empty!");
                return;
            }

            if (price < 0) {
                JOptionPane.showMessageDialog(this, "Price cannot be negative!");
                return;
            }

            Book book = new Book(title, author, price);
            books.add(book);
            listModel.addElement(book.toString());

            updateStatistics();

            // Clear input fields
            titleField.setText("");
            authorField.setText("");
            priceField.setText("");

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter a valid price!");
        }
    }

    private void clearBooks() {
        books.clear();
        listModel.clear();
        updateStatistics();
    }

    private void updateStatistics() {
        countLabel.setText("Total Books: " + Book.getTotalBooks());

        StringBuilder expensive = new StringBuilder("Expensive Books (>400): ");
        boolean found = false;
        for (Book book : books) {
            if (book.getPrice() > 400) {
                if (found) expensive.append(", ");
                expensive.append(book.getTitle());
                found = true;
            }
        }
        if (!found) expensive.append("None");

        expensiveLabel.setText(expensive.toString());
    }

    public static void main(String[] args) {
        new BookGUI();
    }
}
```

### Enhanced Book Manager with Search

```java
import javax.swing.*;
import java.awt.*;
import java.util.ArrayList;

public class BookManagerGUI extends JFrame {
    private ArrayList<Book> books;
    private JTextArea displayArea;
    private JTextField titleField, authorField, priceField, searchField;
    private JComboBox<String> filterCombo;

    public BookManagerGUI() {
        books = new ArrayList<>();

        setTitle("Advanced Book Manager");
        setSize(800, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Top panel - Input
        JPanel topPanel = new JPanel(new BorderLayout());

        JPanel inputPanel = new JPanel(new GridLayout(4, 2, 5, 5));
        inputPanel.setBorder(BorderFactory.createTitledBorder("Add New Book"));

        inputPanel.add(new JLabel("Title:"));
        titleField = new JTextField();
        inputPanel.add(titleField);

        inputPanel.add(new JLabel("Author:"));
        authorField = new JTextField();
        inputPanel.add(authorField);

        inputPanel.add(new JLabel("Price:"));
        priceField = new JTextField();
        inputPanel.add(priceField);

        JButton addButton = new JButton("Add Book");
        addButton.addActionListener(e -> addBook());
        inputPanel.add(addButton);

        JButton refreshButton = new JButton("Refresh Display");
        refreshButton.addActionListener(e -> displayBooks());
        inputPanel.add(refreshButton);

        // Search panel
        JPanel searchPanel = new JPanel(new FlowLayout());
        searchPanel.setBorder(BorderFactory.createTitledBorder("Search & Filter"));

        searchPanel.add(new JLabel("Filter:"));
        filterCombo = new JComboBox<>(new String[]{"All Books", "Price > 400", "Price < 400"});
        filterCombo.addActionListener(e -> displayBooks());
        searchPanel.add(filterCombo);

        searchPanel.add(new JLabel("Search Title:"));
        searchField = new JTextField(15);
        searchPanel.add(searchField);

        JButton searchButton = new JButton("Search");
        searchButton.addActionListener(e -> searchBooks());
        searchPanel.add(searchButton);

        topPanel.add(inputPanel, BorderLayout.NORTH);
        topPanel.add(searchPanel, BorderLayout.SOUTH);

        // Center panel - Display
        displayArea = new JTextArea();
        displayArea.setEditable(false);
        displayArea.setFont(new Font("Monospaced", Font.PLAIN, 12));
        JScrollPane scrollPane = new JScrollPane(displayArea);
        scrollPane.setBorder(BorderFactory.createTitledBorder("Book Collection"));

        add(topPanel, BorderLayout.NORTH);
        add(scrollPane, BorderLayout.CENTER);

        displayBooks();
        setVisible(true);
    }

    private void addBook() {
        try {
            String title = titleField.getText().trim();
            String author = authorField.getText().trim();
            double price = Double.parseDouble(priceField.getText());

            if (title.isEmpty() || author.isEmpty()) {
                JOptionPane.showMessageDialog(this, "Title and Author cannot be empty!");
                return;
            }

            if (price < 0) {
                JOptionPane.showMessageDialog(this, "Price cannot be negative!");
                return;
            }

            Book book = new Book(title, author, price);
            books.add(book);

            titleField.setText("");
            authorField.setText("");
            priceField.setText("");

            displayBooks();
            JOptionPane.showMessageDialog(this, "Book added successfully!");

        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter a valid price!");
        }
    }

    private void displayBooks() {
        StringBuilder sb = new StringBuilder();
        sb.append("═══════════════════════════════════════════════════════════════\n");
        sb.append(String.format("%-30s %-20s %10s\n", "TITLE", "AUTHOR", "PRICE"));
        sb.append("═══════════════════════════════════════════════════════════════\n");

        String filter = (String) filterCombo.getSelectedItem();
        int count = 0;

        for (Book book : books) {
            boolean include = false;

            switch (filter) {
                case "All Books":
                    include = true;
                    break;
                case "Price > 400":
                    include = book.getPrice() > 400;
                    break;
                case "Price < 400":
                    include = book.getPrice() <= 400;
                    break;
            }

            if (include) {
                sb.append(String.format("%-30s %-20s %10.2f\n",
                                       book.getTitle(),
                                       book.getAuthor(),
                                       book.getPrice()));
                count++;
            }
        }

        sb.append("═══════════════════════════════════════════════════════════════\n");
        sb.append(String.format("Showing %d books | Total in collection: %d\n",
                               count, Book.getTotalBooks()));

        displayArea.setText(sb.toString());
    }

    private void searchBooks() {
        String searchTerm = searchField.getText().trim().toLowerCase();

        if (searchTerm.isEmpty()) {
            displayBooks();
            return;
        }

        StringBuilder sb = new StringBuilder();
        sb.append("Search Results for: \"" + searchTerm + "\"\n");
        sb.append("═══════════════════════════════════════════════════════════════\n");
        sb.append(String.format("%-30s %-20s %10s\n", "TITLE", "AUTHOR", "PRICE"));
        sb.append("═══════════════════════════════════════════════════════════════\n");

        int count = 0;
        for (Book book : books) {
            if (book.getTitle().toLowerCase().contains(searchTerm)) {
                sb.append(String.format("%-30s %-20s %10.2f\n",
                                       book.getTitle(),
                                       book.getAuthor(),
                                       book.getPrice()));
                count++;
            }
        }

        sb.append("═══════════════════════════════════════════════════════════════\n");
        sb.append("Found " + count + " matching books\n");

        displayArea.setText(sb.toString());
    }

    public static void main(String[] args) {
        new BookManagerGUI();
    }
}
```

---

## Key Concepts Covered

### Object-Oriented Programming

- **Static variables**: Class-level data shared by all instances
- **Static methods**: Class-level methods that don't require an instance
- **Encapsulation**: Hiding data using private fields
- **Getters and Setters**: Controlled access to private data
- **toString() method**: Object string representation
- **@Override annotation**: Indicating method overriding

### Java Fundamentals

- Private vs public access modifiers
- Instance variables vs static variables
- The `this` keyword for disambiguation
- Constructor initialization
- Method return types (`void` vs specific types)
- Scanner input handling and buffer management

### Data Structures

- Arrays of objects
- ArrayList for dynamic collections
- Iterating through collections

### GUI Programming

- JFrame and layout managers
- JTextField for user input
- JTextArea for multi-line display
- JList with DefaultListModel
- JComboBox for dropdown selection
- JScrollPane for scrollable content
- Input validation and error handling
- Dynamic content updates
- Event-driven programming

### Best Practices

- Input validation
- Defensive programming
- Clear naming conventions (get/set prefix)
- Proper encapsulation
- Static methods for class-level operations
- Resource management (closing Scanner)
- User-friendly error messages
- Formatted output with printf
