# Week 8 - Section: Restaurant Management System (Without Static)

## Overview

This section introduces building a complete management system using object-oriented principles. Students will create a restaurant ordering system that demonstrates arrays of objects, object searching, and interactive menu-driven programs.

---

## Problem Statement

### Restaurant Management System

Design a restaurant management system that handles menu items, customer orders, and sales tracking.

**System Requirements:**

The program consists of three components:

1. **Item Class**

   - Attributes: `name` (String), `price` (double)
   - Package-private constructor
   - Package-private getters for name and price
   - No setters (immutable once created)

2. **Restaurant Class**

   - Attributes:
     - `name` (String) - restaurant name
     - `menu` (Item array) - max 10 items
     - `numOfItems` (int) - current menu size
     - `orderSold` (int) - total orders processed
     - `itemSold` (int) - total items sold
     - `totalSales` (double) - revenue generated
   - Methods:
     - `viewMenu()` - displays all menu items
     - `createOrder(Scanner)` - processes customer order
     - `addItemToMenu(Scanner)` - adds new item to menu
     - `displaySalesInfo()` - shows sales statistics
     - `findItemByName(String)` - searches menu
     - Helper methods for formatting output

3. **RestaurantManagement Class**
   - Main program with menu-driven interface
   - Options:
     1. View Menu
     2. Create Order
     3. Add Item to Menu
     4. Exit (Display Sales Info)

**Ordering Process:**

- Customer enters their name
- System prompts for item names repeatedly
- Customer types item names or "checkout" to finish
- System validates each item against menu
- Order total is calculated and displayed
- Sales statistics are updated

**Deliverables:**

- Implement all three classes
- Create interactive console interface
- Handle invalid input gracefully
- Track sales metrics accurately

---

## UML Class Diagrams

### Item Class

```
┌─────────────────────────┐
│         Item            │
├─────────────────────────┤
│ - name: String          │
│ - price: double         │
├─────────────────────────┤
│ ~ Item(name: String,    │
│   price: double)        │
│ ~ getName(): String     │
│ ~ getPrice(): double    │
└─────────────────────────┘

Note: ~ indicates package-private access
```

### Restaurant Class

```
┌──────────────────────────────────┐
│         Restaurant               │
├──────────────────────────────────┤
│ - name: String                   │
│ - orderSold: int                 │
│ - itemSold: int                  │
│ - totalSales: double             │
│ - numOfItems: int                │
│ - menu: Item[]                   │
├──────────────────────────────────┤
│ + Restaurant(name: String)       │
│ + viewMenu()                     │
│ + createOrder(sc: Scanner)       │
│ + addItemToMenu(sc: Scanner)     │
│ + displaySalesInfo()             │
│ ~ findItemByName(name: String):  │
│   Item                           │
│ ~ printHeader(title: String)     │
│ ~ printFooter()                  │
└──────────────────────────────────┘
```

### RestaurantManagement Class

```
┌─────────────────────────────┐
│  RestaurantManagement       │
├─────────────────────────────┤
│ + main(args: String[])      │
└─────────────────────────────┘
```

### System Relationships

```
┌──────────────────────┐
│ RestaurantManagement │
│      (main)          │
└──────────────────────┘
         │
         │ creates
         ▼
┌──────────────────────┐
│    Restaurant        │
└──────────────────────┘
         │
         │ contains array of
         ▼
┌──────────────────────┐
│       Item[]         │
└──────────────────────┘
```

---

## Implementation Guide

### Step 1: Understanding the System Architecture

**What are we building?**
A point-of-sale (POS) system similar to what you see at restaurants:

- Menu of available items
- Order taking with price calculation
- Sales tracking and reporting

**Key design decisions:**

- Items are immutable (can't change price after creation)
- Restaurant contains an array of Items (composition)
- Scanner is passed to methods (shared resource)
- Package-private access for internal operations

### Step 2: Item Class - Simple Data Container

Start with the simplest building block:

```java
public class Item {
    private String name;
    private double price;

    Item(String name, double price) {
        this.name = name;
        this.price = price;
    }

    String getName() {
        return name;
    }

    String getPrice() {
        return price;
    }
}
```

**Design notes:**

- **No public constructor**: Only Restaurant class (in same package) can create items
- **No setters**: Items are immutable - price won't change during program execution
- **Package-private getters**: Only accessible within the same package
- **Why immutable?**: Prevents accidental price changes, ensures data integrity

**Real-world analogy:**
Once a menu item is printed, you don't want the price changing randomly!

### Step 3: Restaurant Class - Setup and Initialization

```java
public class Resturant {
    private String name;

    private int orderSold = 0;
    private int itemSold = 0;
    private double totalSales = 0;

    private int numOfItems = 0;
    private Item[] menu;

    public Resturant(String name) {
        this.name = name;
        menu = new Item[10];  // Fixed capacity of 10 items
    }
}
```

**Understanding the fields:**

- `name`: Restaurant identifier
- `orderSold`: Count of complete orders (receipts)
- `itemSold`: Count of individual items across all orders
- `totalSales`: Running total of all revenue
- `numOfItems`: Current size of menu (how many slots are filled)
- `menu`: Array holding up to 10 items

**Why track itemSold separately from orderSold?**

- One order can contain multiple items
- Example: Order #1 has 3 burgers → orderSold=1, itemSold=3

### Step 4: Adding Items to Menu

```java
public void addItemToMenu(Scanner sc) {
    printHeader("ADD ITEM TO MENU");

    System.out.println("Enter item name: ");
    String name = sc.nextLine();

    System.out.println("Enter item price: ");
    double price = sc.nextDouble();

    Item item = new Item(name, price);

    menu[numOfItems] = item;
    numOfItems++;

    printFooter();
}
```

**Step-by-step breakdown:**

1. Display formatted header
2. Prompt for item name
3. Prompt for price
4. Create new Item object
5. Store in next available array slot
6. Increment counter

**Why use numOfItems?**

- Tracks how many slots are filled
- Used as index for next insertion
- Used for iteration when displaying menu

**Potential improvement:**
Check if `numOfItems < 10` to prevent array overflow (not in original code)

### Step 5: Viewing the Menu

```java
public void viewMenu() {
    printHeader("MENU");

    for (int i = 0; i < numOfItems; i++) {
        System.out.println("[" + menu[i].getName() + ": " +
                          menu[i].getPrice() + " ]");
    }

    printFooter();
}
```

**Why loop to numOfItems, not menu.length?**

- `menu.length` is 10 (capacity)
- `numOfItems` is actual count (may be 0-10)
- Prevents printing null items

**Example output:**

```
---------------------
####MENU####
---------------------

[Burger: 5.99 ]
[Pizza: 8.5 ]
[Salad: 4.25 ]
---------------------
```

### Step 6: Searching for Items

```java
Item findItemByName(String name) {
    for (int i = 0; i < numOfItems; i++) {
        if (menu[i].getName().equalsIgnoreCase(name))
            return menu[i];
    }

    return null;
}
```

**Key concepts:**

- **Package-private**: Only Restaurant methods can call this
- **Case-insensitive**: "burger", "Burger", "BURGER" all match
- **Returns null**: If item not found (caller must check!)
- **Linear search**: Simple but works for small menus

**Why return null instead of throwing exception?**

- Allows graceful handling (show error message, continue order)
- Not finding an item is expected behavior

### Step 7: Creating Orders - The Complex Part

```java
public void createOrder(Scanner sc) {
    double orderPrice = 0;
    orderSold++;

    printHeader("CREATE order");
    System.out.println("Enter customer name: ");
    String name = sc.nextLine();

    String orderInfo = "Order#" + orderSold + " [" + name + "]";

    while (true) {
        System.out.println("Enter item name or 'checkout' to exit");
        String itemName = sc.nextLine();

        if (itemName.equalsIgnoreCase("checkout")) {
            orderInfo += ", Total Price: " + orderPrice;
            System.out.println(orderInfo);
            break;
        } else {
            Item item = findItemByName(itemName);

            if (item == null) {
                System.out.println("Invalid item name.");
            } else {
                totalSales += item.getPrice();
                orderPrice += item.getPrice();
                itemSold++;

                orderInfo += ", (" + item.getName() + ": " +
                            item.getPrice() + ")";
            }
        }
    }

    printFooter();
}
```

**Complex logic breakdown:**

**Part 1: Initialization**

```java
double orderPrice = 0;       // This order's subtotal
orderSold++;                 // Increment order counter immediately
String orderInfo = ...       // Build receipt string
```

**Part 2: The ordering loop**

- **Infinite loop**: `while (true)` - runs until "checkout"
- **Exit condition**: User types "checkout" (case-insensitive)
- **Per-item processing**:
  1. Search for item by name
  2. If found: update totals, append to receipt
  3. If not found: show error, continue loop

**Part 3: Accumulation**

```java
totalSales += item.getPrice();   // Restaurant lifetime total
orderPrice += item.getPrice();   // Just this order
itemSold++;                      // Count each item
```

**String building technique:**
Concatenating receipt info: `"Order#1 [John], (Burger: 5.99), (Pizza: 8.5), Total Price: 14.49"`

**Why increment orderSold at the start?**

- Order number assigned immediately
- Even if customer abandons order, the number is "used"

### Step 8: Sales Information Display

```java
public void displaySalesInfo() {
    printHeader("SALES info");
    System.out.println("Number of customers: " + orderSold);
    System.out.println("Number of items: " + itemSold);
    System.out.println("Total sales: " + totalSales);
    printFooter();
}
```

**Business metrics:**

- **Customers**: How many orders processed
- **Items**: Average items per customer = itemSold / orderSold
- **Revenue**: Total money collected

### Step 9: Formatting Helpers

```java
void printHeader(String title) {
    System.out.println("\n---------------------");
    System.out.println("####" + title.toUpperCase() + "####");
    System.out.println("---------------------\n");
}

void printFooter() {
    System.out.println("---------------------\n");
}
```

**Design pattern: DRY (Don't Repeat Yourself)**

- Consistent formatting across all operations
- Easy to change all headers by modifying one method
- Improves code maintainability

### Step 10: Main Program - Menu-Driven Interface

```java
public class ResturantManagement {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Resturant res = new Resturant("AAST-HUB");

        int choice;

        while (true) {
            System.out.println("1) View Menu.");
            System.out.println("2) Create Order.");
            System.out.println("3) Add item to menu.");
            System.out.println("4) Exit (Print sales info).");

            choice = sc.nextInt();
            sc.nextLine();  // Consume newline!

            switch (choice) {
                case 1: {
                    res.viewMenu();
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
                    res.displaySalesInfo();
                    System.exit(0);
                }
            }
        }
    }
}
```

**Critical details:**

**Scanner management:**

```java
choice = sc.nextInt();
sc.nextLine();  // This is ESSENTIAL!
```

- `nextInt()` reads number but leaves newline in buffer
- `nextLine()` consumes that newline
- Without this, next `nextLine()` call gets empty string

**Program flow:**

1. Create restaurant object once
2. Infinite loop showing menu
3. User selects operation
4. Operation executes
5. Loop repeats (except option 4 exits)

**Why System.exit(0)?**

- Cleanly terminates program
- Closes all resources
- Returns success code to OS

### Step 11: Typical Usage Scenario

**Example session:**

```
1) View Menu.
2) Create Order.
3) Add item to menu.
4) Exit (Print sales info).
3

---------------------
####ADD ITEM TO MENU####
---------------------

Enter item name:
Burger
Enter item price:
5.99
---------------------

1) View Menu.
2) Create Order.
3) Add item to menu.
4) Exit (Print sales info).
1

---------------------
####MENU####
---------------------

[Burger: 5.99 ]
---------------------

1) View Menu.
2) Create Order.
3) Add item to menu.
4) Exit (Print sales info).
2

---------------------
####CREATE ORDER####
---------------------

Enter customer name:
Alice
Enter item name or 'checkout' to exit
Burger
Enter item name or 'checkout' to exit
Burger
Enter item name or 'checkout' to exit
checkout
Order#1 [Alice], (Burger: 5.99), (Burger: 5.99), Total Price: 11.98
---------------------

1) View Menu.
2) Create Order.
3) Add item to menu.
4) Exit (Print sales info).
4

---------------------
####SALES INFO####
---------------------

Number of customers: 1
Number of items: 2
Total sales: 11.98
---------------------
```

---

## Complete Code Solutions

### Item.java

```java
public class Item {
    private String name;
    private double price;

    Item(String name, double price) {
        this.name = name;
        this.price = price;
    }

    String getName() {
        return name;
    }

    double getPrice() {
        return price;
    }
}
```

### Resturant.java

```java
import java.util.Scanner;

public class Resturant {
    private String name;

    private int orderSold = 0;
    private int itemSold = 0;
    private double totalSales = 0;

    private int numOfItems = 0;
    private Item[] menu;

    public Resturant(String name) {
        this.name = name;
        menu = new Item[10];
    }

    public void viewMenu() {
        printHeader("MENU");

        for (int i = 0; i < numOfItems; i++) {
            System.out.println("[" + menu[i].getName() + ": " +
                              menu[i].getPrice() + " ]");
        }

        printFooter();
    }

    public void createOrder(Scanner sc) {
        double orderPrice = 0;
        orderSold++;

        printHeader("CREATE order");
        System.out.println("Enter customer name: ");
        String name = sc.nextLine();

        String orderInfo = "Order#" + orderSold + " [" + name + "]";

        while (true) {
            System.out.println("Enter item name or 'checkout' to exit");
            String itemName = sc.nextLine();

            if (itemName.equalsIgnoreCase("checkout")) {
                orderInfo += ", Total Price: " + orderPrice;
                System.out.println(orderInfo);
                break;
            } else {
                Item item = findItemByName(itemName);

                if (item == null) {
                    System.out.println("Invalid item name.");
                } else {
                    totalSales += item.getPrice();
                    orderPrice += item.getPrice();
                    itemSold++;

                    orderInfo += ", (" + item.getName() + ": " +
                                item.getPrice() + ")";
                }
            }
        }

        printFooter();
    }

    public void addItemToMenu(Scanner sc) {
        printHeader("ADD ITEM TO MENU");

        System.out.println("Enter item name: ");
        String name = sc.nextLine();

        System.out.println("Enter item price: ");
        double price = sc.nextDouble();

        Item item = new Item(name, price);

        menu[numOfItems] = item;
        numOfItems++;

        printFooter();
    }

    public void displaySalesInfo() {
        printHeader("SALES info");
        System.out.println("Number of customers: " + orderSold);
        System.out.println("Number of items: " + itemSold);
        System.out.println("Total sales: " + totalSales);
        printFooter();
    }

    Item findItemByName(String name) {
        for (int i = 0; i < numOfItems; i++) {
            if (menu[i].getName().equalsIgnoreCase(name))
                return menu[i];
        }

        return null;
    }

    void printHeader(String title) {
        System.out.println("\n---------------------");
        System.out.println("####" + title.toUpperCase() + "####");
        System.out.println("---------------------\n");
    }

    void printFooter() {
        System.out.println("---------------------\n");
    }
}
```

### ResturantManagement.java

```java
import java.util.Scanner;

public class ResturantManagement {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Resturant res = new Resturant("AAST-HUB");

        int choice;

        while (true) {
            System.out.println("1) View Menu.");
            System.out.println("2) Create Order.");
            System.out.println("3) Add item to menu.");
            System.out.println("4) Exit (Print sales info).");

            choice = sc.nextInt();
            sc.nextLine();  // Consume newline

            switch (choice) {
                case 1: {
                    res.viewMenu();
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
                    res.displaySalesInfo();
                    System.exit(0);
                }
            }
        }
    }
}
```

---

## Bonus: GUI Version with Swing

### RestaurantGUI - Complete Point of Sale System

```java
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;

public class RestaurantGUI extends JFrame {
    private ArrayList<Item> menu;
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
    private JTextArea salesArea;

    public RestaurantGUI() {
        menu = new ArrayList<>();
        currentOrder = new ArrayList<>();

        setTitle("Restaurant POS System");
        setSize(900, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        createMenuComponents();

        setVisible(true);
    }

    private void createMenuComponents() {
        // Top panel - Menu management
        JPanel topPanel = new JPanel(new BorderLayout());
        topPanel.setBorder(BorderFactory.createTitledBorder("Menu Management"));

        String[] menuColumns = {"Item Name", "Price"};
        menuModel = new DefaultTableModel(menuColumns, 0);
        menuTable = new JTable(menuModel);
        menuTable.setFont(new Font("Monospaced", Font.PLAIN, 12));
        JScrollPane menuScroll = new JScrollPane(menuTable);

        JPanel menuButtons = new JPanel(new FlowLayout());
        JButton addItemBtn = new JButton("Add Item to Menu");
        addItemBtn.addActionListener(e -> addItemToMenu());
        menuButtons.add(addItemBtn);

        topPanel.add(menuScroll, BorderLayout.CENTER);
        topPanel.add(menuButtons, BorderLayout.SOUTH);

        // Center panel - Current order
        JPanel centerPanel = new JPanel(new BorderLayout());
        centerPanel.setBorder(BorderFactory.createTitledBorder("Current Order"));

        String[] orderColumns = {"Item Name", "Price"};
        orderModel = new DefaultTableModel(orderColumns, 0);
        orderTable = new JTable(orderModel);
        orderTable.setFont(new Font("Monospaced", Font.PLAIN, 12));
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

        centerPanel.add(orderScroll, BorderLayout.CENTER);
        centerPanel.add(totalLabel, BorderLayout.NORTH);
        centerPanel.add(orderButtons, BorderLayout.SOUTH);

        // Right panel - Sales info
        JPanel rightPanel = new JPanel(new BorderLayout());
        rightPanel.setBorder(BorderFactory.createTitledBorder("Sales Information"));
        rightPanel.setPreferredSize(new Dimension(250, 0));

        salesArea = new JTextArea();
        salesArea.setEditable(false);
        salesArea.setFont(new Font("Monospaced", Font.PLAIN, 12));
        updateSalesInfo();
        JScrollPane salesScroll = new JScrollPane(salesArea);

        JButton refreshBtn = new JButton("Refresh Stats");
        refreshBtn.addActionListener(e -> updateSalesInfo());

        rightPanel.add(salesScroll, BorderLayout.CENTER);
        rightPanel.add(refreshBtn, BorderLayout.SOUTH);

        // Add all panels
        JSplitPane mainSplit = new JSplitPane(JSplitPane.VERTICAL_SPLIT,
                                              topPanel, centerPanel);
        mainSplit.setDividerLocation(200);

        add(mainSplit, BorderLayout.CENTER);
        add(rightPanel, BorderLayout.EAST);
    }

    private void addItemToMenu() {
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
                        "Invalid input. Please enter valid name and positive price.",
                        "Error", JOptionPane.ERROR_MESSAGE);
                    return;
                }

                Item item = new Item(name, price);
                menu.add(item);
                menuModel.addRow(new Object[]{name, String.format("$%.2f", price)});

            } catch (NumberFormatException ex) {
                JOptionPane.showMessageDialog(this, "Invalid price format!",
                    "Error", JOptionPane.ERROR_MESSAGE);
            }
        }
    }

    private void addItemToOrder() {
        if (menu.isEmpty()) {
            JOptionPane.showMessageDialog(this, "Menu is empty! Add items first.",
                "Error", JOptionPane.ERROR_MESSAGE);
            return;
        }

        String[] itemNames = menu.stream()
                                 .map(Item::getName)
                                 .toArray(String[]::new);

        String selected = (String) JOptionPane.showInputDialog(this,
            "Select item to add:", "Add to Order",
            JOptionPane.PLAIN_MESSAGE, null, itemNames, itemNames[0]);

        if (selected != null) {
            for (Item item : menu) {
                if (item.getName().equals(selected)) {
                    currentOrder.add(item);
                    orderModel.addRow(new Object[]{
                        item.getName(),
                        String.format("$%.2f", item.getPrice())
                    });
                    orderTotal += item.getPrice();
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
        } else {
            JOptionPane.showMessageDialog(this, "Please select an item to remove.",
                "Warning", JOptionPane.WARNING_MESSAGE);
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
                receipt.append(String.format("%-15s $%.2f\n",
                    item.getName(), item.getPrice()));
            }

            receipt.append("─────────────────────────\n");
            receipt.append(String.format("Total: $%.2f\n", orderTotal));

            JOptionPane.showMessageDialog(this, receipt.toString(),
                "Receipt", JOptionPane.INFORMATION_MESSAGE);

            clearOrder();
            updateSalesInfo();
        }
    }

    private void updateOrderTotal() {
        totalLabel.setText(String.format("Order Total: $%.2f", orderTotal));
    }

    private void updateSalesInfo() {
        StringBuilder info = new StringBuilder();
        info.append("═══ SALES SUMMARY ═══\n\n");
        info.append(String.format("Total Orders: %d\n", orderCount));
        info.append(String.format("Items Sold: %d\n", totalItemsSold));
        info.append(String.format("Total Revenue: $%.2f\n\n", totalSales));

        if (orderCount > 0) {
            double avgItemsPerOrder = (double) totalItemsSold / orderCount;
            double avgOrderValue = totalSales / orderCount;
            info.append(String.format("Avg Items/Order: %.2f\n", avgItemsPerOrder));
            info.append(String.format("Avg Order Value: $%.2f\n", avgOrderValue));
        }

        info.append("\n═══ MENU ITEMS ═══\n");
        info.append(String.format("Total Items: %d\n", menu.size()));

        salesArea.setText(info.toString());
    }

    // Inner Item class for GUI
    private class Item {
        private String name;
        private double price;

        public Item(String name, double price) {
            this.name = name;
            this.price = price;
        }

        public String getName() { return name; }
        public double getPrice() { return price; }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new RestaurantGUI());
    }
}
```

---

## Key Concepts Covered

### Object-Oriented Programming

- **Composition**: Restaurant contains array of Items
- **Encapsulation**: Private fields with controlled access
- **Immutability**: Items can't be modified after creation
- **Package-private access**: Restricting visibility within package
- **Object arrays**: Managing collections of objects

### Program Design Patterns

- **Menu-driven interface**: User selects operations repeatedly
- **Search functionality**: Linear search through array
- **Data accumulation**: Building strings and totals incrementally
- **State management**: Tracking multiple counters and totals
- **Helper methods**: DRY principle with formatting functions

### Java Programming Concepts

- **Scanner management**: Handling nextInt() and nextLine() properly
- **String concatenation**: Building complex strings dynamically
- **Case-insensitive comparison**: Using equalsIgnoreCase()
- **Null checking**: Validating search results
- **Infinite loops with break**: while(true) with exit condition
- **Array capacity vs size**: Distinguishing length from count

### Business Logic

- **Order processing**: Multi-item orders with validation
- **Inventory management**: Adding items to menu
- **Sales tracking**: Multiple metrics (orders, items, revenue)
- **Receipt generation**: Customer-facing output formatting
- **Error handling**: Graceful degradation for invalid input

### GUI Programming (Bonus)

- **ArrayList vs arrays**: Dynamic collections in GUI
- **JSplitPane**: Dividing screen into resizable sections
- **JTable and TableModel**: Displaying tabular data
- **Modal dialogs**: Input dialogs and confirmations
- **Event-driven architecture**: Button listeners
- **Real-time updates**: Refreshing displays after actions
- **String formatting**: printf-style formatting with String.format()
- **Lambdas**: Modern Java event handling with arrow functions

### Software Engineering Practices

- **Single Responsibility**: Each class has one clear purpose
- **Code reusability**: Helper methods reduce duplication
- **User experience**: Clear prompts and formatted output
- **Data integrity**: Immutable items prevent accidental changes
- **Separation of concerns**: UI logic separate from business logic
