# Week 8 - Lab: Restaurant Management with Static Members

## Overview

This lab extends the restaurant management system by introducing **static members** - class-level variables and methods that belong to the class itself rather than individual objects. Students will learn how static members enable shared state across all instances and understand when to use static vs instance members.

---

## Problem Statement

### Enhanced Restaurant Management System with Static Counter

Enhance the previous restaurant system by adding a static counter to track the total number of Item objects created across the entire application.

**System Requirements:**

The program consists of three components with static enhancements:

1. **Item Class** (Enhanced with Static)

   - Attributes:
     - `name` (String) - instance variable
     - `price` (double) - instance variable
     - `counter` (int) - **static variable** tracking total items created
   - Methods:
     - Constructor increments the static counter
     - `getCounter()` - **static method** returning counter value
     - `setCounter(int)` - **static method** to reset counter
     - Instance getters for name and price
     - Override `toString()` for formatted output

2. **Restaurant Class** (Modified to use Static Counter)

   - Attributes: Same as before plus:
     - `menu` (Item array) - capacity of 50 items
   - Key changes:
     - Uses `Item.getCounter()` instead of tracking `numOfItems`
     - Stores items at index `Item.getCounter() - 1`
     - Loops use `Item.getCounter()` for bounds
   - Methods: Same functionality as section version

3. **RestaurantManagement Class**
   - Same menu-driven interface
   - Slight variation in menu text

**Key Learning Points:**

- Static variables are shared across all instances
- Static methods can be called without creating objects
- Static members accessed via class name (Item.getCounter())
- Static counter auto-increments with each object creation

**Deliverables:**

- Implement all three classes with static features
- Demonstrate how static counter works
- Compare static vs instance variables

---

## UML Class Diagrams

### Item Class with Static Members

```
┌─────────────────────────────────┐
│           Item                  │
├─────────────────────────────────┤
│ - name: String                  │
│ - price: double                 │
│ - counter: int <<static>>       │
├─────────────────────────────────┤
│ ~ Item(name: String,            │
│   price: double)                │
│ + getName(): String             │
│ + getPrice(): double            │
│ + getCounter(): int <<static>>  │
│ + setCounter(counter: int)      │
│   <<static>>                    │
│ + toString(): String            │
└─────────────────────────────────┘

Note: <<static>> indicates class-level members
```

### Restaurant Class

```
┌──────────────────────────────────┐
│         Restaurant               │
├──────────────────────────────────┤
│ - name: String                   │
│ - menu: Item[]                   │
│ - totalSales: double             │
│ - numOfOrders: int               │
│ - itemsSold: int                 │
├──────────────────────────────────┤
│ ~ Restaurant(name: String)       │
│ + printMenu()                    │
│ + createOrder(sc: Scanner)       │
│ + addItemToMenu(sc: Scanner)     │
│ + printSalesInfo()               │
│ - findItemByName(name: String):  │
│   Item                           │
│ - printHeader(title: String)     │
└──────────────────────────────────┘
```

### Static vs Instance Visualization

```
        ┌─────────────────┐
        │   Item Class    │ ◄── Static counter lives here
        │  counter = 3    │     (one copy for entire class)
        └─────────────────┘
              │
      ┌───────┴───────┬────────────┐
      │               │            │
┌─────▼─────┐  ┌──────▼─────┐  ┌──▼──────────┐
│  Item #1  │  │  Item #2   │  │   Item #3   │
│ name="..."│  │ name="..." │  │ name="..."  │
│ price=5.99│  │ price=8.50 │  │ price=4.25  │
└───────────┘  └────────────┘  └─────────────┘
     ▲              ▲               ▲
     └──────────────┴───────────────┘
     Each has its own name and price
     But they all share the same counter
```

---

## Implementation Guide

### Step 1: Understanding Static Members

**What does "static" mean?**

- **Static variable**: One copy shared by all objects of the class
- **Instance variable**: Each object has its own copy
- **Static method**: Can be called without creating an object
- **Instance method**: Requires an object to call

**Real-world analogy:**
Think of a factory making cars:

- **Static**: Total cars produced (one counter for the factory)
- **Instance**: Each car's VIN, color, model (unique to each car)

**Memory visualization:**

```
Without static:
Restaurant r1 = new Restaurant("A");  // has itemCount = 0
Restaurant r2 = new Restaurant("B");  // has itemCount = 0
// Each restaurant tracks its own items independently

With static:
Item item1 = new Item("Burger", 5.99);  // counter becomes 1
Item item2 = new Item("Pizza", 8.50);   // counter becomes 2
// All items share one counter
```

### Step 2: Item Class with Static Counter

```java
public class Item {
    private String name;
    private double price;

    private static int counter = 0;

    Item(String name, double price) {
        this.name = name;
        this.price = price;
        counter++;  // Increment class-level counter
    }
}
```

**Critical concepts:**

**Static variable declaration:**

```java
private static int counter = 0;
```

- `static`: Belongs to class, not instances
- `private`: Still encapsulated (accessed via methods)
- Initialized once when class is loaded
- Persists across all object creations

**Constructor increments counter:**

```java
counter++;  // This affects THE SAME variable for all instances
```

**Why increment in constructor?**

- Every Item creation is tracked automatically
- No manual counting needed
- Impossible to forget to increment
- Self-documenting code

### Step 3: Static Getter Method

```java
public static int getCounter() {
    return counter;
}
```

**Why static method?**

- Can call without creating Item object: `Item.getCounter()`
- Makes sense: asking "how many items total?" doesn't require a specific item
- Static methods can only access static variables (can't access `this.name`)

**Usage examples:**

```java
System.out.println(Item.getCounter());  // Works! No object needed
Item burger = new Item("Burger", 5.99);
System.out.println(burger.getCounter()); // Works but misleading
System.out.println(Item.getCounter());   // Better style!
```

### Step 4: Static Setter and Why It's Dangerous

```java
public static void setCounter(int counter) {
    Item.counter = counter;
}
```

**When would you use this?**

- Resetting system for testing
- Loading saved state
- **Caution**: Can break assumptions if used carelessly

**Why `Item.counter` instead of just `counter`?**

- Parameter shadows the static variable
- Must disambiguate with class name
- Alternative: use different parameter name

### Step 5: Instance Methods (Non-Static)

```java
public String getName() {
    return name;
}

public double getPrice() {
    return price;
}
```

**Why are these NOT static?**

- Each item has different name/price
- Need specific object to get its data
- Must be called on an instance: `burger.getName()`

**Rule of thumb:**

- **Static**: Information about the class or shared by all instances
- **Instance**: Information specific to one object

### Step 6: Overriding toString()

```java
@Override
public String toString() {
    return "[" + name + ": " + price + "]";
}
```

**Benefits of toString():**

```java
Item burger = new Item("Burger", 5.99);
System.out.println(burger);  // Automatically calls toString()
// Output: [Burger: 5.99]

// Without toString():
// Output: Item@1a2b3c4d (memory address - not useful!)
```

**The @Override annotation:**

- Compiler checks we're actually overriding something
- Catches typos (e.g., `tostring()` wouldn't work)
- Self-documenting code

### Step 7: Restaurant Class - Using Static Counter

**Key difference from section version:**

```java
// Section version (instance variable):
private int numOfItems = 0;
menu[numOfItems] = item;
numOfItems++;

// Lab version (static counter):
menu[Item.getCounter() - 1] = item;
// No manual increment needed!
```

**Why `getCounter() - 1`?**

- Counter increments in Item constructor
- After creating item, counter is already incremented
- Example: First item → counter becomes 1 → store at index 0

**Initialization:**

```java
Restaurant(String name) {
    this.name = name;
    menu = new Item[50];  // Larger capacity than section version
}
```

### Step 8: Adding Items with Static Counter

```java
public void addItemToMenu(Scanner sc) {
    printHeader("add item");

    System.out.println("Enter item name: ");
    String itemName = sc.nextLine();

    System.out.println("Enter item price: ");
    double price = sc.nextDouble();

    Item item = new Item(itemName, price);

    menu[Item.getCounter() - 1] = item;
}
```

**Step-by-step execution:**

```
1. User enters: "Burger", 5.99
2. new Item("Burger", 5.99) created
3. Inside Item constructor: counter++ → counter is now 1
4. Item.getCounter() returns 1
5. Store at menu[1 - 1] = menu[0]
```

**Advantage over manual counting:**

- Can't forget to increment
- Consistent with other parts of program
- Counter tracks ALL items, not just menu items

### Step 9: Displaying Menu with Static Counter

```java
public void printMenu() {
    printHeader("menu");

    for (int i = 0; i < Item.getCounter(); i++) {
        System.out.println(menu[i]);  // Uses toString()
    }
}
```

**Loop bound:**

- `Item.getCounter()` returns total items created
- Assumes all items are in menu (true in this program)
- Cleaner than tracking separate variable

**Automatic toString() usage:**

```java
System.out.println(menu[i]);
// Equivalent to:
System.out.println(menu[i].toString());
```

### Step 10: Order Creation with Static Counter

```java
public void createOrder(Scanner sc) {
    printHeader("order");

    numOfOrders++;
    double orderPrice = 0;

    System.out.println("Enter customer name: ");
    String customerName = sc.nextLine();

    String orderInfo = "Order#" + numOfOrders + " [" + customerName + "]";

    while (true) {
        System.out.println("Enter item name or 'checkout' to exit: ");
        String itemName = sc.nextLine();

        if (itemName.equalsIgnoreCase("checkout")) {
            orderInfo += " Total price: " + orderPrice;
            System.out.println(orderInfo);
            break;
        } else {
            Item item = findItemByName(itemName);

            if (item == null) {
                System.out.println("Invalid item name.");
            } else {
                itemsSold++;
                totalSales += item.getPrice();
                orderPrice += item.getPrice();
                orderInfo += ", " + item;  // Uses toString()
            }
        }
    }
}
```

**String concatenation with objects:**

```java
orderInfo += ", " + item;
// Java automatically calls item.toString()
// Result: ", [Burger: 5.99]"
```

### Step 11: Finding Items with Static Counter

```java
private Item findItemByName(String name) {
    for (int i = 0; i < Item.getCounter(); i++) {
        if (menu[i].getName().equalsIgnoreCase(name)) {
            return menu[i];
        }
    }

    return null;
}
```

**Using static counter for search:**

- Loop bound is `Item.getCounter()`
- No need to pass or track separate size variable
- Centralized source of truth

### Step 12: Main Program

```java
public class RestaurantManagement {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Restaurant res = new Restaurant("AAST-HUB");
        int choice;

        while (true) {
            System.out.println("1) Display menu.");
            System.out.println("2) Create order.");
            System.out.println("3) Add item.");
            System.out.println("4) Exit (Display Sales Info).");

            choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1: {
                    res.printMenu();
                    break;
                }
                case 2: {
                    res.createOrder(sc);
                    break;
                }
                case 3: {
                    res.addItemToMenu(sc);
                    break;
                }
                case 4: {
                    res.printSalesInfo();
                    return;  // Exit instead of System.exit(0)
                }
                default:
                    System.out.println("Invalid input.");
            }
        }
    }
}
```

**Differences from section version:**

- `return` instead of `System.exit(0)` (cleaner)
- `default` case for invalid input (better UX)
- Slightly different menu text

---

## Complete Code Solutions

### Item.java

```java
public class Item {
    private String name;
    private double price;

    private static int counter = 0;

    public static int getCounter() {
        return counter;
    }

    Item(String name, double price) {
        this.name = name;
        this.price = price;
        counter++;
    }

    public String getName() {
        return name;
    }

    public double getPrice() {
        return price;
    }

    public static void setCounter(int counter) {
        Item.counter = counter;
    }

    @Override
    public String toString() {
        return "[" + name + ": " + price + "]";
    }
}
```

### Restaurant.java

```java
import java.util.Scanner;

public class Restaurant {
    private String name;

    private Item[] menu;

    private double totalSales = 0;
    private int numOfOrders = 0;
    private int itemsSold = 0;

    Restaurant(String name) {
        this.name = name;
        menu = new Item[50];
    }

    public void printMenu() {
        printHeader("menu");

        for (int i = 0; i < Item.getCounter(); i++) {
            System.out.println(menu[i]);
        }
    }

    public void createOrder(Scanner sc) {
        printHeader("order");

        numOfOrders++;
        double orderPrice = 0;

        System.out.println("Enter customer name: ");
        String customerName = sc.nextLine();

        String orderInfo = "Order#" + numOfOrders + " [" + customerName + "]";

        while (true) {
            System.out.println("Enter item name or 'checkout' to exit: ");
            String itemName = sc.nextLine();

            if (itemName.equalsIgnoreCase("checkout")) {
                // order is done
                orderInfo += " Total price: " + orderPrice;
                System.out.println(orderInfo);
                break;
            } else {
                // item name
                Item item = findItemByName(itemName);

                if (item == null) {
                    System.out.println("Invalid item name.");
                } else {
                    // item found
                    itemsSold++;
                    totalSales += item.getPrice();
                    orderPrice += item.getPrice();
                    orderInfo += ", " + item;
                }
            }
        }
    }

    public void addItemToMenu(Scanner sc) {
        printHeader("add item");

        System.out.println("Enter item name: ");
        String itemName = sc.nextLine();

        System.out.println("Enter item price: ");
        double price = sc.nextDouble();

        Item item = new Item(itemName, price);

        menu[Item.getCounter() - 1] = item;
    }

    private void printHeader(String title) {
        System.out.println("----------------------");
        System.out.println("###" + title.toUpperCase() + "###\n");
    }

    public void printSalesInfo() {
        printHeader("sales info");

        System.out.println("Total Sales: " + totalSales);
        System.out.println("Num of Orders: " + numOfOrders);
        System.out.println("Items sold: " + itemsSold);
    }

    private Item findItemByName(String name) {
        for (int i = 0; i < Item.getCounter(); i++) {
            if (menu[i].getName().equalsIgnoreCase(name)) {
                return menu[i];
            }
        }

        return null;
    }
}
```

### RestaurantManagement.java

```java
import java.util.Scanner;

public class RestaurantManagement {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Restaurant res = new Restaurant("AAST-HUB");
        int choice;

        while (true) {
            System.out.println("1) Display menu.");
            System.out.println("2) Create order.");
            System.out.println("3) Add item.");
            System.out.println("4) Exit (Display Sales Info).");

            choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1: {
                    res.printMenu();
                    break;
                }
                case 2: {
                    res.createOrder(sc);
                    break;
                }
                case 3: {
                    res.addItemToMenu(sc);
                    break;
                }
                case 4: {
                    res.printSalesInfo();
                    return;
                }
                default:
                    System.out.println("Invalid input.");
            }
        }
    }
}
```

---

## Comparison: Section vs Lab

### Key Differences Table

| Aspect               | Section (Without Static) | Lab (With Static)               |
| -------------------- | ------------------------ | ------------------------------- |
| **Counter location** | Restaurant.numOfItems    | Item.counter                    |
| **Counter type**     | Instance variable        | Static variable                 |
| **Counter scope**    | Per restaurant           | Global (all Items)              |
| **Increment**        | Manual: `numOfItems++`   | Automatic: in constructor       |
| **Access**           | Direct: `numOfItems`     | Via method: `Item.getCounter()` |
| **Menu capacity**    | 10 items                 | 50 items                        |
| **toString()**       | Not implemented          | Implemented                     |
| **Item class**       | Simple data holder       | Enhanced with static            |

### Code Comparison: Adding Items

**Section version:**

```java
// Restaurant class
private int numOfItems = 0;

public void addItemToMenu(Scanner sc) {
    // ... get name and price ...
    Item item = new Item(name, price);
    menu[numOfItems] = item;
    numOfItems++;  // Manual increment
}
```

**Lab version:**

```java
// Item class
private static int counter = 0;
Item(String name, double price) {
    this.name = name;
    this.price = price;
    counter++;  // Automatic increment
}

// Restaurant class
public void addItemToMenu(Scanner sc) {
    // ... get name and price ...
    Item item = new Item(itemName, price);
    menu[Item.getCounter() - 1] = item;  // No manual tracking
}
```

### When to Use Static vs Instance

**Use STATIC when:**

- Data shared by all instances (e.g., total count)
- Utility methods that don't need object state (e.g., Math.sqrt())
- Constants (e.g., `static final double PI = 3.14159`)
- Factory methods that create objects

**Use INSTANCE when:**

- Data unique to each object (e.g., name, price)
- Behavior that varies per object (e.g., calculateDiscount())
- Need access to `this`
- Default choice (when in doubt, use instance)

---

## Bonus: GUI with Static Counter Display

### Enhanced RestaurantGUI with Counter

```java
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.util.ArrayList;

public class RestaurantStaticGUI extends JFrame {
    private Item[] menu;
    private ArrayList<Item> currentOrder;
    private double orderTotal;
    private int orderCount = 0;
    private int totalItemsSold = 0;
    private double totalSales = 0;

    private JTable menuTable;
    private DefaultTableModel menuModel;
    private JTable orderTable;
    private DefaultTableModel orderModel;
    private JLabel totalLabel;
    private JLabel counterLabel;
    private JTextArea salesArea;

    public RestaurantStaticGUI() {
        menu = new Item[50];
        currentOrder = new ArrayList<>();

        setTitle("Restaurant POS with Static Counter");
        setSize(900, 650);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        createComponents();

        setVisible(true);
    }

    private void createComponents() {
        // Top panel - Static counter display
        JPanel counterPanel = new JPanel(new FlowLayout());
        counterPanel.setBackground(new Color(100, 150, 255));

        counterLabel = new JLabel("Total Items Created: 0");
        counterLabel.setFont(new Font("Arial", Font.BOLD, 16));
        counterLabel.setForeground(Color.WHITE);

        JButton resetCounterBtn = new JButton("Reset Counter");
        resetCounterBtn.addActionListener(e -> resetStaticCounter());

        counterPanel.add(counterLabel);
        counterPanel.add(resetCounterBtn);

        // Menu panel
        JPanel menuPanel = new JPanel(new BorderLayout());
        menuPanel.setBorder(BorderFactory.createTitledBorder("Menu Management"));

        String[] menuColumns = {"#", "Item Name", "Price"};
        menuModel = new DefaultTableModel(menuColumns, 0);
        menuTable = new JTable(menuModel);
        JScrollPane menuScroll = new JScrollPane(menuTable);

        JPanel menuButtons = new JPanel(new FlowLayout());
        JButton addItemBtn = new JButton("Add Item to Menu");
        addItemBtn.addActionListener(e -> addItemToMenu());
        menuButtons.add(addItemBtn);

        menuPanel.add(menuScroll, BorderLayout.CENTER);
        menuPanel.add(menuButtons, BorderLayout.SOUTH);

        // Order panel
        JPanel orderPanel = new JPanel(new BorderLayout());
        orderPanel.setBorder(BorderFactory.createTitledBorder("Current Order"));

        String[] orderColumns = {"Item Name", "Price"};
        orderModel = new DefaultTableModel(orderColumns, 0);
        orderTable = new JTable(orderModel);
        JScrollPane orderScroll = new JScrollPane(orderTable);

        totalLabel = new JLabel("Order Total: $0.00");
        totalLabel.setFont(new Font("Arial", Font.BOLD, 18));
        totalLabel.setHorizontalAlignment(SwingConstants.CENTER);

        JPanel orderButtons = new JPanel(new FlowLayout());

        JButton addToOrderBtn = new JButton("Add Item to Order");
        addToOrderBtn.addActionListener(e -> addItemToOrder());

        JButton removeFromOrderBtn = new JButton("Remove Selected");
        removeFromOrderBtn.addActionListener(e -> removeFromOrder());

        JButton checkoutBtn = new JButton("Checkout");
        checkoutBtn.addActionListener(e -> checkout());

        JButton clearOrderBtn = new JButton("Clear Order");
        clearOrderBtn.addActionListener(e -> clearOrder());

        orderButtons.add(addToOrderBtn);
        orderButtons.add(removeFromOrderBtn);
        orderButtons.add(checkoutBtn);
        orderButtons.add(clearOrderBtn);

        orderPanel.add(orderScroll, BorderLayout.CENTER);
        orderPanel.add(totalLabel, BorderLayout.NORTH);
        orderPanel.add(orderButtons, BorderLayout.SOUTH);

        // Sales panel
        JPanel salesPanel = new JPanel(new BorderLayout());
        salesPanel.setBorder(BorderFactory.createTitledBorder("Sales & Statistics"));
        salesPanel.setPreferredSize(new Dimension(250, 0));

        salesArea = new JTextArea();
        salesArea.setEditable(false);
        salesArea.setFont(new Font("Monospaced", Font.PLAIN, 12));
        updateSalesInfo();

        JScrollPane salesScroll = new JScrollPane(salesArea);
        salesPanel.add(salesScroll, BorderLayout.CENTER);

        // Layout
        JSplitPane mainSplit = new JSplitPane(JSplitPane.VERTICAL_SPLIT,
                                              menuPanel, orderPanel);
        mainSplit.setDividerLocation(200);

        JPanel centerPanel = new JPanel(new BorderLayout());
        centerPanel.add(counterPanel, BorderLayout.NORTH);
        centerPanel.add(mainSplit, BorderLayout.CENTER);

        add(centerPanel, BorderLayout.CENTER);
        add(salesPanel, BorderLayout.EAST);
    }

    private void addItemToMenu() {
        if (Item.getCounter() >= 50) {
            JOptionPane.showMessageDialog(this,
                "Menu is full! Maximum 50 items.",
                "Error", JOptionPane.ERROR_MESSAGE);
            return;
        }

        JTextField nameField = new JTextField();
        JTextField priceField = new JTextField();

        Object[] message = {
            "Item Name:", nameField,
            "Price:", priceField
        };

        int option = JOptionPane.showConfirmDialog(this, message,
                     "Add Item to Menu", JOptionPane.OK_CANCEL_OPTION);

        if (option == JOptionPane.OK_OPTION) {
            try {
                String name = nameField.getText();
                double price = Double.parseDouble(priceField.getText());

                if (name.isEmpty() || price <= 0) {
                    JOptionPane.showMessageDialog(this,
                        "Invalid input!",
                        "Error", JOptionPane.ERROR_MESSAGE);
                    return;
                }

                Item item = new Item(name, price);
                menu[Item.getCounter() - 1] = item;

                menuModel.addRow(new Object[]{
                    Item.getCounter(),
                    name,
                    String.format("$%.2f", price)
                });

                updateCounterDisplay();
                updateSalesInfo();

            } catch (NumberFormatException ex) {
                JOptionPane.showMessageDialog(this, "Invalid price!",
                    "Error", JOptionPane.ERROR_MESSAGE);
            }
        }
    }

    private void addItemToOrder() {
        if (Item.getCounter() == 0) {
            JOptionPane.showMessageDialog(this, "Menu is empty!",
                "Error", JOptionPane.ERROR_MESSAGE);
            return;
        }

        String[] itemNames = new String[Item.getCounter()];
        for (int i = 0; i < Item.getCounter(); i++) {
            itemNames[i] = menu[i].getName();
        }

        String selected = (String) JOptionPane.showInputDialog(this,
            "Select item:", "Add to Order",
            JOptionPane.PLAIN_MESSAGE, null, itemNames, itemNames[0]);

        if (selected != null) {
            for (int i = 0; i < Item.getCounter(); i++) {
                if (menu[i].getName().equals(selected)) {
                    currentOrder.add(menu[i]);
                    orderModel.addRow(new Object[]{
                        menu[i].getName(),
                        String.format("$%.2f", menu[i].getPrice())
                    });
                    orderTotal += menu[i].getPrice();
                    updateOrderTotal();
                    break;
                }
            }
        }
    }

    private void removeFromOrder() {
        int selectedRow = orderTable.getSelectedRow();
        if (selectedRow >= 0) {
            Item item = currentOrder.get(selectedRow);
            orderTotal -= item.getPrice();
            currentOrder.remove(selectedRow);
            orderModel.removeRow(selectedRow);
            updateOrderTotal();
        }
    }

    private void clearOrder() {
        currentOrder.clear();
        orderModel.setRowCount(0);
        orderTotal = 0;
        updateOrderTotal();
    }

    private void checkout() {
        if (currentOrder.isEmpty()) {
            JOptionPane.showMessageDialog(this, "Order is empty!",
                "Error", JOptionPane.ERROR_MESSAGE);
            return;
        }

        String customerName = JOptionPane.showInputDialog(this,
            "Enter customer name:", "Checkout", JOptionPane.PLAIN_MESSAGE);

        if (customerName != null && !customerName.trim().isEmpty()) {
            orderCount++;
            totalItemsSold += currentOrder.size();
            totalSales += orderTotal;

            StringBuilder receipt = new StringBuilder();
            receipt.append("Order #").append(orderCount)
                   .append(" - ").append(customerName).append("\n");
            receipt.append("─────────────────────────\n");

            for (Item item : currentOrder) {
                receipt.append(item.toString()).append("\n");
            }

            receipt.append("─────────────────────────\n");
            receipt.append(String.format("Total: $%.2f\n", orderTotal));
            receipt.append(String.format("\nStatic Counter: %d items created",
                          Item.getCounter()));

            JOptionPane.showMessageDialog(this, receipt.toString(),
                "Receipt", JOptionPane.INFORMATION_MESSAGE);

            clearOrder();
            updateSalesInfo();
        }
    }

    private void resetStaticCounter() {
        int confirm = JOptionPane.showConfirmDialog(this,
            "Reset the static counter? This will clear the menu!",
            "Confirm Reset", JOptionPane.YES_NO_OPTION);

        if (confirm == JOptionPane.YES_OPTION) {
            Item.setCounter(0);
            menu = new Item[50];
            menuModel.setRowCount(0);
            updateCounterDisplay();
            updateSalesInfo();

            JOptionPane.showMessageDialog(this,
                "Counter reset and menu cleared!",
                "Success", JOptionPane.INFORMATION_MESSAGE);
        }
    }

    private void updateCounterDisplay() {
        counterLabel.setText("Total Items Created: " + Item.getCounter());
    }

    private void updateOrderTotal() {
        totalLabel.setText(String.format("Order Total: $%.2f", orderTotal));
    }

    private void updateSalesInfo() {
        StringBuilder info = new StringBuilder();
        info.append("═══ STATIC INFO ═══\n");
        info.append(String.format("Item.counter: %d\n\n", Item.getCounter()));

        info.append("═══ SALES SUMMARY ═══\n");
        info.append(String.format("Orders: %d\n", orderCount));
        info.append(String.format("Items Sold: %d\n", totalItemsSold));
        info.append(String.format("Revenue: $%.2f\n\n", totalSales));

        if (orderCount > 0) {
            info.append(String.format("Avg Items/Order: %.2f\n",
                       (double) totalItemsSold / orderCount));
            info.append(String.format("Avg Order Value: $%.2f\n",
                       totalSales / orderCount));
        }

        info.append("\n═══ MENU ═══\n");
        info.append(String.format("Items: %d / 50\n", Item.getCounter()));

        salesArea.setText(info.toString());
    }

    // Inner Item class with static
    private static class Item {
        private String name;
        private double price;
        private static int counter = 0;

        public Item(String name, double price) {
            this.name = name;
            this.price = price;
            counter++;
        }

        public String getName() { return name; }
        public double getPrice() { return price; }
        public static int getCounter() { return counter; }
        public static void setCounter(int c) { counter = c; }

        @Override
        public String toString() {
            return "[" + name + ": $" + String.format("%.2f", price) + "]";
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new RestaurantStaticGUI());
    }
}
```

---

## Key Concepts Covered

### Static Members

- **Static variables**: Class-level data shared by all instances
- **Static methods**: Called on class, not objects
- **Static vs instance**: When to use each type
- **Accessing static members**: Via class name (Item.getCounter())
- **Static initialization**: Happens once when class loads

### Advanced OOP Concepts

- **Automatic counting**: Constructor-based increment
- **Encapsulation with static**: Private static variables
- **toString() override**: Custom string representation
- **@Override annotation**: Compile-time checking
- **Object array indexing**: Using static counter for indices

### Design Patterns

- **Centralized state**: One counter for entire system
- **Self-documenting code**: Counter updates automatically
- **Consistency**: All parts use same counter
- **Simplification**: Eliminates manual tracking

### Java Programming

- **Static keyword**: Understanding class-level members
- **Method overriding**: toString() from Object class
- **String representation**: Automatic conversion with +
- **Array capacity planning**: 50 vs 10 items
- **Default values**: Static variables initialize to 0

### Software Engineering

- **Trade-offs**: Static simplifies but reduces flexibility
- **Code evolution**: Section → Lab enhancement
- **Dangerous operations**: setCounter() can break invariants
- **Testing considerations**: Resetting static state
- **Global state management**: Benefits and pitfalls

### GUI Programming (Bonus)

- **Displaying static state**: Counter label at top
- **Reset functionality**: Clearing static counter
- **Real-time updates**: Reflecting counter changes
- **Visual feedback**: Color-coded counter display
- **Inner static class**: Item as nested class in GUI

### Common Pitfalls

- **Off-by-one errors**: `getCounter() - 1` for indexing
- **Static method limitations**: Can't access instance variables
- **Global state**: Static counter shared across all contexts
- **Testing difficulties**: Static state persists between tests
- **Concurrency**: Static variables shared across threads (advanced topic)
