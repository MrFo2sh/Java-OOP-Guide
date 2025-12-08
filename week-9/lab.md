# Week 9 - Lab: Beverage Ordering System with Collections

## Overview

This lab reinforces inheritance concepts while introducing ArrayList operations including sorting. Students will create a beverage ordering system that demonstrates inheritance, polymorphism, collection management, and custom sorting algorithms.

---

## Problem Statement

### Beverage Ordering System

Design a beverage ordering system for a café that manages coffee and tea orders using inheritance and ArrayList operations.

**System Requirements:**

1. **Beverage Class (Parent)**

   - Extends Item class (empty base class)
   - Attributes: `name` (String), `price` (double)
   - Constructor initializing both attributes
   - Getters and setters for name and price
   - Override `toString()` method
   - Override `equals()` method (compare by name and price)

2. **Coffee Class (Child)**

   - Extends Beverage
   - Constructor setting default values for name and price
   - Can also accept custom name and price

3. **Tea Class (Child)**

   - Extends Beverage
   - Constructor setting default values for name and price
   - Can also accept custom name and price

4. **CustomerReceipt Class**

   - Attribute: `ArrayList<Beverage>` - holds order items
   - Methods:
     - `addBeverage(Beverage)` - add item to order
     - `removeBeverage(Beverage)` - remove specific item
     - `cancelOrder()` - clear all items
     - `totalPrice()` - calculate sum of all prices
     - `sort()` - sort beverages by price (ascending)
   - Override `toString()` to show order and total

5. **Test Program**
   - Create CustomerReceipt
   - Add Coffee, Tea, and generic Beverage objects
   - Display order and total
   - Sort order by price
   - Remove items
   - Cancel order

**Deliverables:**

- Implement inheritance hierarchy
- Use ArrayList for dynamic collection
- Implement bubble sort for ordering
- Test all CRUD operations

---

## UML Class Diagrams

### Class Hierarchy

```
┌─────────────────┐
│      Item       │ (Empty base class)
└─────────────────┘
        △
        │
┌───────▼──────────────┐
│     Beverage         │
├──────────────────────┤
│ - name: String       │
│ - price: double      │
├──────────────────────┤
│ + Beverage(name,     │
│   price)             │
│ + getName(): String  │
│ + setName(name)      │
│ + getPrice(): double │
│ + setPrice(price)    │
│ + toString(): String │
│ + equals(obj): bool  │
└──────────────────────┘
        △
        │
    ┌───┴────┐
    │        │
┌───▼───┐  ┌─▼────┐
│ Coffee│  │  Tea │
├───────┤  ├──────┤
│ + Coffee│  │ + Tea│
│   (name,│  │   (name,│
│   price)│  │   price)│
└───────┘  └──────┘
```

### CustomerReceipt Class

```
┌──────────────────────────────┐
│      CustomerReceipt         │
├──────────────────────────────┤
│ - order: ArrayList<Beverage> │
├──────────────────────────────┤
│ + CustomerReceipt()          │
│ ~ addBeverage(b: Beverage)   │
│ ~ removeBeverage(b: Beverage)│
│ ~ cancelOrder()              │
│ ~ totalPrice(): double       │
│ ~ sort()                     │
│ + toString(): String         │
└──────────────────────────────┘
         │
         │ contains
         ▼
┌──────────────────┐
│  Beverage[]      │ ◄── Can hold Coffee, Tea, Beverage
└──────────────────┘
```

### Relationship Overview

```
Item (base)
  └── Beverage (adds name, price)
       ├── Coffee (specific beverage type)
       └── Tea (specific beverage type)

CustomerReceipt manages ArrayList<Beverage>
  - Can hold Coffee objects
  - Can hold Tea objects
  - Can hold generic Beverage objects
  - All treated polymorphically
```

---

## Implementation Guide

### Step 1: Understanding the Design Pattern

**Why empty Item class?**

```java
public class Item {
    // Empty class
}
```

- Serves as common ancestor
- Allows future expansion (could add Item properties later)
- Demonstrates multi-level inheritance
- In real systems, might have common item properties

**Inheritance levels:**

```
Item (level 0 - base)
 └── Beverage (level 1 - adds functionality)
      ├── Coffee (level 2 - specialization)
      └── Tea (level 2 - specialization)
```

### Step 2: Beverage Class - The Core Class

```java
public class Beverage extends Item {
    private String name;
    private double price;

    public Beverage(String name, double price) {
        this.name = name;
        this.price = price;
    }
}
```

**Design notes:**

- Extends Item (even though Item is empty)
- Two attributes: name and price
- Simple constructor
- Will serve as parent for Coffee and Tea

**Why not make Coffee and Tea extend Item directly?**

- Beverage provides common beverage-specific functionality
- Reduces code duplication
- Coffee and Tea are specialized beverages, not just items

### Step 3: Beverage Getters and Setters

```java
public String getName() {
    return name;
}

public void setName(String name) {
    this.name = name;
}

public double getPrice() {
    return price;
}

public void setPrice(double price) {
    this.price = price;
}
```

**Standard accessor pattern:**

- Public access to private data
- Encapsulation maintained
- Can add validation in setters if needed

### Step 4: Beverage toString() Override

```java
@Override
public String toString() {
    return "Beverage [name=" + name + ", price=" + price + "]";
}
```

**Purpose:**

- Provides readable representation
- Used when printing order
- Automatically called in ArrayList toString()

### Step 5: Beverage equals() Override

```java
@Override
public boolean equals(Object obj) {
    if (obj == null)
        return false;

    if (this == obj)
        return true;

    if (!(obj instanceof Beverage))
        return false;

    Beverage b2 = (Beverage) obj;

    return this.name.equals(b2.name) && this.price == b2.price;
}
```

**Equality logic:**

- Two beverages are equal if name AND price match
- Used by ArrayList.remove() and ArrayList.contains()
- Essential for proper collection operations

**Why compare doubles with ==?**

```java
this.price == b2.price
```

In this context, prices are set explicitly, so == is acceptable. For general floating-point comparison, you'd use:

```java
Math.abs(this.price - b2.price) < 0.001
```

### Step 6: Coffee Class - Simple Subclass

```java
public class Coffee extends Beverage {
    public Coffee(String name, double price) {
        super(name, price);
    }
}
```

**Minimal implementation:**

- Extends Beverage
- Constructor accepts name and price
- Passes parameters to parent with `super()`
- No additional fields or methods needed

**Why create separate class if it's identical?**

- Type distinction: Coffee is semantically different from Tea
- Future expansion: Can add coffee-specific features later (size, roast, etc.)
- Polymorphism: Can treat differently if needed
- Business logic: Menus might separate coffee and tea

### Step 7: Tea Class - Parallel Structure

```java
public class Tea extends Beverage {
    public Tea(String name, double price) {
        super(name, price);
    }
}
```

**Same pattern as Coffee:**

- Extends Beverage
- Simple pass-through constructor
- Ready for future enhancements
- Provides type safety

**Real-world example of future expansion:**

```java
public class Tea extends Beverage {
    private boolean isHerbal;

    public Tea(String name, double price, boolean isHerbal) {
        super(name, price);
        this.isHerbal = isHerbal;
    }
}
```

### Step 8: CustomerReceipt - Collection Management

```java
public class CustomerReceipt {
    private ArrayList<Beverage> order;

    public CustomerReceipt() {
        order = new ArrayList<Beverage>();
    }
}
```

**ArrayList declaration:**

```java
ArrayList<Beverage> order
```

- Generic collection: holds Beverage objects
- Can hold Coffee (is-a Beverage)
- Can hold Tea (is-a Beverage)
- Can hold plain Beverage objects
- Dynamic size (grows as needed)

**Why ArrayList instead of array?**

- No fixed size
- Built-in methods (add, remove, clear)
- Easy to manage
- Type-safe with generics

### Step 9: Adding Beverages

```java
void addBeverage(Beverage b) {
    order.add(b);
}
```

**Simplicity through ArrayList:**

- One line of code
- No size checking needed
- ArrayList handles resizing
- Returns true (we ignore return value)

**Polymorphic parameter:**

```java
addBeverage(new Coffee(...));  // Works
addBeverage(new Tea(...));     // Works
addBeverage(new Beverage(...)); // Works
```

### Step 10: Removing Beverages

```java
void removeBeverage(Beverage b) {
    order.remove(b);
}
```

**How remove() works:**

1. Iterates through ArrayList
2. Calls equals() on each element
3. Removes first match
4. Shifts remaining elements left
5. Returns true if found, false otherwise

**Why equals() matters:**
Without proper equals() override, this would only remove if exact same object reference!

### Step 11: Canceling Order

```java
void cancelOrder() {
    order.clear();
}
```

**clear() method:**

- Removes all elements
- Size becomes 0
- More efficient than removing one by one
- Commonly used for "reset" functionality

### Step 12: Calculating Total Price

```java
double totalPrice() {
    double sum = 0;

    for (int i = 0; i < order.size(); i++)
        sum += order.get(i).getPrice();

    return sum;
}
```

**Accumulation pattern:**

1. Initialize sum to 0
2. Loop through all items
3. Add each item's price to sum
4. Return final sum

**Alternative using enhanced for loop:**

```java
double totalPrice() {
    double sum = 0;
    for (Beverage b : order)
        sum += b.getPrice();
    return sum;
}
```

### Step 13: Sorting by Price - Bubble Sort

```java
void sort() {
    for (int i = 0; i < order.size(); i++) {

        for (int j = 0; j < order.size() - 1; j++) {
            if (order.get(j).getPrice() > order.get(j + 1).getPrice()) {
                // swap
                Beverage temp = order.get(j);

                order.set(j, order.get(j + 1));
                order.set(j + 1, temp);
            }
        }
    }
}
```

**Bubble sort algorithm:**

**Outer loop:**

```java
for (int i = 0; i < order.size(); i++)
```

- Makes multiple passes through the list
- Ensures all elements are sorted

**Inner loop:**

```java
for (int j = 0; j < order.size() - 1; j++)
```

- Compares adjacent elements
- `size() - 1` prevents going past end

**Comparison:**

```java
if (order.get(j).getPrice() > order.get(j + 1).getPrice())
```

- If current price > next price, swap them
- Results in ascending order (lowest to highest)

**Swapping in ArrayList:**

```java
Beverage temp = order.get(j);        // Save current
order.set(j, order.get(j + 1));      // Move next to current position
order.set(j + 1, temp);              // Move saved to next position
```

**Visual example:**

```
Before: [110, 90, 120]
Pass 1: [90, 110, 120]  (swapped 110 and 90)
Pass 2: [90, 110, 120]  (no swaps needed)
Result: [90, 110, 120]  (sorted!)
```

### Step 14: CustomerReceipt toString()

```java
@Override
public String toString() {
    return "CustomerReceipt [order=" + order + "], totalPrice: " +
           totalPrice();
}
```

**How this works:**

- `order` is ArrayList - its toString() calls toString() on each element
- `totalPrice()` calculates sum
- Result: Full receipt with all items and total

**Example output:**

```
CustomerReceipt [order=[Beverage [name=Espresso, price=110.0],
Beverage [name=Kark, price=120.0]]], totalPrice: 230.0
```

### Step 15: Test Program - Complete Workflow

```java
public static void main(String[] args) {
    CustomerReceipt cr = new CustomerReceipt();

    Coffee c1 = new Coffee("Espresso", 110);
    Tea t1 = new Tea("Kark", 120);
    Beverage b1 = new Beverage("Custom-drink", 90);

    cr.addBeverage(c1);
    cr.addBeverage(t1);
    cr.addBeverage(b1);

    System.out.println(cr);
}
```

**Polymorphism in action:**

- `c1` is Coffee, but stored as Beverage
- `t1` is Tea, but stored as Beverage
- `b1` is generic Beverage
- All treated uniformly in ArrayList

**Output before sorting:**

```
CustomerReceipt [order=[Beverage [name=Espresso, price=110.0],
Beverage [name=Kark, price=120.0],
Beverage [name=Custom-drink, price=90.0]]], totalPrice: 320.0
```

### Step 16: Testing Sort Functionality

```java
cr.sort();
System.out.println(cr);
```

**After sorting:**

```
CustomerReceipt [order=[Beverage [name=Custom-drink, price=90.0],
Beverage [name=Espresso, price=110.0],
Beverage [name=Kark, price=120.0]]], totalPrice: 320.0
```

Notice: Now ordered by price (90, 110, 120)

### Step 17: Testing Remove and Cancel

```java
cr.removeBeverage(t1);
System.out.println(cr);

cr.cancelOrder();
System.out.println(cr);
```

**After removing tea:**

```
CustomerReceipt [order=[Beverage [name=Custom-drink, price=90.0],
Beverage [name=Espresso, price=110.0]]], totalPrice: 200.0
```

**After canceling:**

```
CustomerReceipt [order=[], totalPrice: 0.0
```

---

## Complete Code Solutions

### Item.java

```java
public class Item {
    // Empty base class
}
```

### Beverage.java

```java
public class Beverage extends Item {
    private String name;
    private double price;

    public Beverage(String name, double price) {
        this.name = name;
        this.price = price;
    }

    @Override
    public String toString() {
        return "Beverage [name=" + name + ", price=" + price + "]";
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public double getPrice() {
        return price;
    }

    public void setPrice(double price) {
        this.price = price;
    }

    @Override
    public boolean equals(Object obj) {
        if (obj == null)
            return false;

        if (this == obj)
            return true;

        if (!(obj instanceof Beverage))
            return false;

        Beverage b2 = (Beverage) obj;

        return this.name.equals(b2.name) && this.price == b2.price;
    }
}
```

### Coffee.java

```java
public class Coffee extends Beverage {
    public Coffee(String name, double price) {
        super(name, price);
    }
}
```

### Tea.java

```java
public class Tea extends Beverage {
    public Tea(String name, double price) {
        super(name, price);
    }
}
```

### CustomerReceipt.java

```java
import java.util.ArrayList;

public class CustomerReceipt {
    private ArrayList<Beverage> order;

    public CustomerReceipt() {
        order = new ArrayList<Beverage>();
    }

    void addBeverage(Beverage b) {
        order.add(b);
    }

    void removeBeverage(Beverage b) {
        order.remove(b);
    }

    void cancelOrder() {
        order.clear();
    }

    double totalPrice() {
        double sum = 0;
        for (int i = 0; i < order.size(); i++)
            sum += order.get(i).getPrice();

        return sum;
    }

    void sort() {
        for (int i = 0; i < order.size(); i++) {

            for (int j = 0; j < order.size() - 1; j++) {
                if (order.get(j).getPrice() > order.get(j + 1).getPrice()) {
                    // swap
                    Beverage temp = order.get(j);

                    order.set(j, order.get(j + 1));
                    order.set(j + 1, temp);
                }
            }
        }
    }

    @Override
    public String toString() {
        return "CustomerReceipt [order=" + order + "], totalPrice: " +
               totalPrice();
    }
}
```

### Program.java

```java
public class Program {
    public static void main(String[] args) {
        CustomerReceipt cr = new CustomerReceipt();

        Coffee c1 = new Coffee("Espresso", 110);
        Tea t1 = new Tea("Kark", 120);
        Beverage b1 = new Beverage("Custom-drink", 90);

        cr.addBeverage(c1);
        cr.addBeverage(t1);
        cr.addBeverage(b1);

        System.out.println(cr);

        cr.sort();

        System.out.println(cr);

        cr.removeBeverage(t1);

        System.out.println(cr);

        cr.cancelOrder();

        System.out.println(cr);
    }
}
```

**Complete Output:**

```
CustomerReceipt [order=[Beverage [name=Espresso, price=110.0], Beverage [name=Kark, price=120.0], Beverage [name=Custom-drink, price=90.0]]], totalPrice: 320.0
CustomerReceipt [order=[Beverage [name=Custom-drink, price=90.0], Beverage [name=Espresso, price=110.0], Beverage [name=Kark, price=120.0]]], totalPrice: 320.0
CustomerReceipt [order=[Beverage [name=Custom-drink, price=90.0], Beverage [name=Espresso, price=110.0]]], totalPrice: 200.0
CustomerReceipt [order=[]], totalPrice: 0.0
```

---

## Bonus: GUI Café Ordering System

```java
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;

public class CafeOrderingGUI extends JFrame {
    private CustomerReceipt receipt;
    private JTable orderTable;
    private DefaultTableModel tableModel;
    private JLabel totalLabel;
    private JTextArea historyArea;
    private int orderNumber = 1;

    public CafeOrderingGUI() {
        receipt = new CustomerReceipt();

        setTitle("Café Ordering System");
        setSize(900, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        createComponents();

        setVisible(true);
    }

    private void createComponents() {
        // Top panel - menu buttons
        JPanel menuPanel = new JPanel(new GridLayout(2, 4, 10, 10));
        menuPanel.setBorder(BorderFactory.createTitledBorder("Menu"));

        addMenuItem(menuPanel, "Espresso", 110, "Coffee");
        addMenuItem(menuPanel, "Cappuccino", 120, "Coffee");
        addMenuItem(menuPanel, "Latte", 130, "Coffee");
        addMenuItem(menuPanel, "Americano", 100, "Coffee");

        addMenuItem(menuPanel, "Green Tea", 90, "Tea");
        addMenuItem(menuPanel, "Black Tea", 85, "Tea");
        addMenuItem(menuPanel, "Karak", 95, "Tea");
        addMenuItem(menuPanel, "Herbal Tea", 100, "Tea");

        // Center panel - current order
        JPanel orderPanel = new JPanel(new BorderLayout());
        orderPanel.setBorder(BorderFactory.createTitledBorder("Current Order"));

        String[] columns = {"Item", "Type", "Price"};
        tableModel = new DefaultTableModel(columns, 0);
        orderTable = new JTable(tableModel);
        orderTable.setFont(new Font("Monospaced", Font.PLAIN, 14));
        orderTable.setRowHeight(25);

        JScrollPane scrollPane = new JScrollPane(orderTable);

        totalLabel = new JLabel("Total: $0.00");
        totalLabel.setFont(new Font("Arial", Font.BOLD, 24));
        totalLabel.setHorizontalAlignment(SwingConstants.CENTER);
        totalLabel.setBorder(BorderFactory.createEmptyBorder(10, 0, 10, 0));

        JPanel orderButtons = new JPanel(new FlowLayout());

        JButton removeBtn = new JButton("Remove Selected");
        removeBtn.addActionListener(e -> removeSelected());

        JButton sortBtn = new JButton("Sort by Price");
        sortBtn.addActionListener(e -> sortOrder());

        JButton clearBtn = new JButton("Clear Order");
        clearBtn.addActionListener(e -> clearOrder());

        JButton checkoutBtn = new JButton("Checkout");
        checkoutBtn.setBackground(new Color(76, 175, 80));
        checkoutBtn.setForeground(Color.WHITE);
        checkoutBtn.setFont(new Font("Arial", Font.BOLD, 14));
        checkoutBtn.addActionListener(e -> checkout());

        orderButtons.add(removeBtn);
        orderButtons.add(sortBtn);
        orderButtons.add(clearBtn);
        orderButtons.add(checkoutBtn);

        orderPanel.add(scrollPane, BorderLayout.CENTER);
        orderPanel.add(totalLabel, BorderLayout.NORTH);
        orderPanel.add(orderButtons, BorderLayout.SOUTH);

        // Right panel - order history
        JPanel historyPanel = new JPanel(new BorderLayout());
        historyPanel.setBorder(BorderFactory.createTitledBorder("Order History"));
        historyPanel.setPreferredSize(new Dimension(250, 0));

        historyArea = new JTextArea();
        historyArea.setEditable(false);
        historyArea.setFont(new Font("Monospaced", Font.PLAIN, 11));

        JScrollPane historyScroll = new JScrollPane(historyArea);
        historyPanel.add(historyScroll, BorderLayout.CENTER);

        // Layout
        add(menuPanel, BorderLayout.NORTH);
        add(orderPanel, BorderLayout.CENTER);
        add(historyPanel, BorderLayout.EAST);
    }

    private void addMenuItem(JPanel panel, String name, double price, String type) {
        JButton btn = new JButton("<html><center>" + name + "<br>$" + price + "</center></html>");
        btn.setFont(new Font("Arial", Font.PLAIN, 12));

        if (type.equals("Coffee")) {
            btn.setBackground(new Color(139, 69, 19));
            btn.setForeground(Color.WHITE);
        } else {
            btn.setBackground(new Color(34, 139, 34));
            btn.setForeground(Color.WHITE);
        }

        btn.addActionListener(e -> addBeverage(name, price, type));
        panel.add(btn);
    }

    private void addBeverage(String name, double price, String type) {
        Beverage beverage;

        if (type.equals("Coffee")) {
            beverage = new Coffee(name, price);
        } else if (type.equals("Tea")) {
            beverage = new Tea(name, price);
        } else {
            beverage = new Beverage(name, price);
        }

        receipt.addBeverage(beverage);
        refreshTable();
        updateTotal();
    }

    private void removeSelected() {
        int selectedRow = orderTable.getSelectedRow();
        if (selectedRow >= 0) {
            Beverage toRemove = receipt.order.get(selectedRow);
            receipt.removeBeverage(toRemove);
            refreshTable();
            updateTotal();
        } else {
            JOptionPane.showMessageDialog(this, "Please select an item to remove.",
                "Warning", JOptionPane.WARNING_MESSAGE);
        }
    }

    private void sortOrder() {
        receipt.sort();
        refreshTable();
        JOptionPane.showMessageDialog(this, "Order sorted by price!",
            "Info", JOptionPane.INFORMATION_MESSAGE);
    }

    private void clearOrder() {
        int confirm = JOptionPane.showConfirmDialog(this,
            "Clear entire order?", "Confirm", JOptionPane.YES_NO_OPTION);

        if (confirm == JOptionPane.YES_OPTION) {
            receipt.cancelOrder();
            refreshTable();
            updateTotal();
        }
    }

    private void checkout() {
        if (receipt.order.isEmpty()) {
            JOptionPane.showMessageDialog(this, "Order is empty!",
                "Error", JOptionPane.ERROR_MESSAGE);
            return;
        }

        double total = receipt.totalPrice();

        StringBuilder receiptText = new StringBuilder();
        receiptText.append("Order #").append(orderNumber++).append("\n");
        receiptText.append("═══════════════════\n");

        for (Beverage b : receipt.order) {
            receiptText.append(String.format("%-15s $%.2f\n",
                b.getName(), b.getPrice()));
        }

        receiptText.append("═══════════════════\n");
        receiptText.append(String.format("TOTAL: $%.2f\n\n", total));

        historyArea.append(receiptText.toString());
        historyArea.setCaretPosition(historyArea.getDocument().getLength());

        JOptionPane.showMessageDialog(this,
            receiptText.toString() + "Thank you for your order!",
            "Order Complete", JOptionPane.INFORMATION_MESSAGE);

        receipt.cancelOrder();
        refreshTable();
        updateTotal();
    }

    private void refreshTable() {
        tableModel.setRowCount(0);

        for (Beverage b : receipt.order) {
            String type = "";
            if (b instanceof Coffee) {
                type = "Coffee";
            } else if (b instanceof Tea) {
                type = "Tea";
            } else {
                type = "Beverage";
            }

            tableModel.addRow(new Object[]{
                b.getName(),
                type,
                String.format("$%.2f", b.getPrice())
            });
        }
    }

    private void updateTotal() {
        double total = receipt.totalPrice();
        totalLabel.setText(String.format("Total: $%.2f", total));
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new CafeOrderingGUI());
    }
}
```

---

## Key Concepts Covered

### Inheritance

- **Multi-level inheritance**: Item → Beverage → Coffee/Tea
- **extends keyword**: Creating subclass relationships
- **super() constructor call**: Invoking parent constructor
- **Inherited methods**: Using parent's toString() and equals()

### Polymorphism

- **Polymorphic collections**: ArrayList<Beverage> holding Coffee and Tea
- **Uniform treatment**: All beverage types handled identically
- **Dynamic dispatch**: Correct methods called at runtime
- **Type hierarchy**: Parent reference to child object

### ArrayList Operations

- **Generic collections**: ArrayList<Type>
- **Dynamic sizing**: Automatic growth
- **add() method**: Appending elements
- **remove() method**: Removing by object (uses equals())
- **clear() method**: Removing all elements
- **get() method**: Accessing by index
- **set() method**: Modifying element at index
- **size() method**: Getting collection size

### Sorting Algorithms

- **Bubble sort**: Simple comparison-based sorting
- **Nested loops**: Multiple passes through data
- **Swapping**: Exchanging adjacent elements
- **Time complexity**: O(n²) - acceptable for small lists
- **In-place sorting**: Modifies original collection

### Method Overriding

- **toString() override**: Custom string representation
- **equals() override**: Custom equality logic
- **@Override annotation**: Compile-time verification
- **Object class methods**: Understanding inherited methods

### Object-Oriented Design

- **Single Responsibility**: Each class has clear purpose
- **Encapsulation**: Private fields with getters/setters
- **Code reuse**: Common functionality in parent class
- **Extensibility**: Easy to add new beverage types

### Collection Algorithms

- **Accumulation**: Summing values in totalPrice()
- **Iteration patterns**: For loop with index vs enhanced for
- **Comparison logic**: Determining sort order
- **Swapping technique**: Using temporary variable

### Best Practices

- **equals() implementation**: Essential for collections
- **toString() usefulness**: Debugging and display
- **Empty base classes**: Future-proofing design
- **Type safety**: Using specific types (Coffee, Tea) vs generic

### GUI Programming (Bonus)

- **instanceof in GUI**: Identifying beverage types for display
- **Dynamic button creation**: Menu items as buttons
- **Table refresh**: Updating display after changes
- **Color coding**: Coffee vs Tea visual distinction
- **Order history**: Tracking completed transactions
- **Formatted receipts**: Professional output formatting
- **Confirmation dialogs**: Preventing accidental actions
