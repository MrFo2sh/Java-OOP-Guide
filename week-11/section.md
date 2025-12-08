# Week 11 - Section: Supermarket Order Management System

## Overview

This section presents a comprehensive **composition and inheritance** exercise combining multiple OOP concepts: class relationships, ArrayList management, polymorphism, static collections, and menu-driven interfaces. Students will build a fully functional supermarket ordering system demonstrating real-world application design.

---

## Problem Statement

### Supermarket Order Management System

Design a complete order management system for a supermarket with multiple item types, customer management, and order processing with invoice generation.

**System Requirements:**

1. **Item Class (Base Class)**

   - Attributes: `name` (String), `price` (double)
   - Static ArrayList: `menu` - stores all available items
   - Constructor: Initialize name and price, add to menu
   - Static method: `findItemByName(String name)` - search menu
   - Getters and setters for all attributes
   - Override `toString()` method

2. **FruitsAndVeggies Class (Subclass)**

   - Extends Item
   - Attribute: `weight` (double, in KG)
   - Override `getPrice()` - calculate: base price × weight
   - Override `toString()` - include weight and calculated price

3. **Dairy Class (Subclass)**

   - Extends Item
   - Attributes: `expDate` (Date), `brandName` (String)
   - Constructor accepts all attributes
   - Override `toString()` - include expiration date and brand

4. **Customer Class**

   - Attributes: `name` (String), `addrs` (String - address)
   - Relationship: Has many orders (ArrayList<Order>)
   - Static ArrayList: `customers` - stores all customers
   - Static method: `findCustomerByName(String name)`
   - Static method: `printAllCustomers()`
   - Method: `addOrder(Order order)` - bidirectional relationship

5. **Order Class**

   - Attributes: `id` (int, auto-generated), `createdAt` (Date), `customer` (Customer)
   - Static counter for ID generation
   - Relationship: Has many items (ArrayList<Item>)
   - Bidirectional relationship with Customer
   - Method: `addItem(Item item)`
   - Method: `getTotalPrice()` - calculate sum with delivery fee logic
   - Override `toString()` - format as detailed invoice
   - **Business rule**: Orders over 500 EGP have free delivery

6. **Supermarket Main Program**
   - Interactive menu system:
     - View menu (all items)
     - Create order (new or existing customer)
     - Add item to menu
     - Print customers list
     - Exit
   - Handle existing vs new customers
   - Checkout process with invoice display

**Deliverables:**

- Implement inheritance hierarchy (Item → FruitsAndVeggies, Dairy)
- Create bidirectional composition (Customer ↔ Order)
- Implement static collections for system-wide data
- Build interactive console menu
- Format professional invoice output
- Handle date input with SimpleDateFormat

---

## UML Class Diagrams

### Complete Class Diagram

```
┌─────────────────────────────────┐
│           Item                  │
├─────────────────────────────────┤
│ - name: String                  │
│ - price: double                 │
│ - static menu: ArrayList<Item>  │
├─────────────────────────────────┤
│ + Item(name, price)             │
│ + getName(): String             │
│ + setName(name): void           │
│ + getPrice(): double            │
│ + setPrice(price): void         │
│ + toString(): String            │
│ + static getMenu(): ArrayList   │
│ + static findItemByName(name)   │
│   : Item                        │
└─────────────────────────────────┘
           △
           │
    ┌──────┴──────────┐
    │                 │
┌───▼──────────────┐  ┌───────────────────┐
│FruitsAndVeggies  │  │     Dairy         │
├──────────────────┤  ├───────────────────┤
│ - weight: double │  │ - expDate: Date   │
│                  │  │ - brandName: Str  │
├──────────────────┤  ├───────────────────┤
│ + FruitsAndVeg.. │  │ + Dairy(name,     │
│   (name, price,  │  │   price, date,    │
│    weight)       │  │   brand)          │
│ + getPrice():    │  │ + getExpDate():   │
│   double         │  │   Date            │
│ + getWeight():   │  │ + setExpDate():   │
│   double         │  │   void            │
│ + toString():    │  │ + getBrandName(): │
│   String         │  │   String          │
└──────────────────┘  │ + toString():     │
                      │   String          │
                      └───────────────────┘

┌─────────────────────────────────────┐
│          Customer                   │
├─────────────────────────────────────┤
│ - name: String                      │
│ - addrs: String                     │
│ - orders: ArrayList<Order>          │
│ - static customers:                 │
│   ArrayList<Customer>               │
├─────────────────────────────────────┤
│ + Customer(name, addrs)             │
│ + addOrder(order): void             │
│ + getName(): String                 │
│ + getAddrs(): String                │
│ + static printAllCustomers(): void  │
│ + static findCustomerByName(name):  │
│   Customer                          │
└─────────────────────────────────────┘
           1
           │
           │ has
           │
           ▼ *
┌─────────────────────────────────────┐
│            Order                    │
├─────────────────────────────────────┤
│ - customer: Customer                │
│ - id: int                           │
│ - static counter: int               │
│ - createdAt: Date                   │
│ - products: ArrayList<Item>         │
├─────────────────────────────────────┤
│ + Order(customer)                   │
│ + addItem(item): void               │
│ + getId(): int                      │
│ + getTotalPrice(): double           │
│ + getCreatedAt(): Date              │
│ + toString(): String                │
└─────────────────────────────────────┘
           1
           │
           │ contains
           │
           ▼ *
┌─────────────────────────┐
│         Item            │ ◄── Polymorphic collection
└─────────────────────────┘     holds any Item subtype
```

### Relationships

```
Customer ←──→ Order  (Bidirectional Composition)
   1           *

   Customer has many Orders
   Order belongs to one Customer

Order ────→ Item  (Unidirectional Association)
  1        *

  Order contains many Items

Item ◄──── FruitsAndVeggies  (Inheritance)
     ◄──── Dairy
```

### Static Collections Architecture

```
┌──────────────────────────┐
│  Item.menu (static)      │ ← System-wide item catalog
├──────────────────────────┤
│ - FruitsAndVeggies       │
│ - Dairy                  │
│ - FruitsAndVeggies       │
└──────────────────────────┘

┌──────────────────────────┐
│ Customer.customers       │ ← System-wide customer database
│ (static)                 │
├──────────────────────────┤
│ - Customer A (3 orders)  │
│ - Customer B (1 order)   │
└──────────────────────────┘

Every new Item/Customer automatically registers itself
```

---

## Implementation Guide

### Step 1: Understanding the System Architecture

**System Design Principles:**

1. **Static Collections** - System-wide data storage
2. **Inheritance** - Specialized item types
3. **Composition** - Customer has Orders, Order has Items
4. **Bidirectional Relationships** - Customer ↔ Order
5. **Polymorphism** - ArrayList<Item> holds any item type

**Key architectural decisions:**

**Why static collections?**

```java
private static ArrayList<Item> menu = new ArrayList<Item>();
```

- Shared across all instances
- Acts as in-memory database
- Single source of truth for items
- Accessible via class name: `Item.getMenu()`

**Why bidirectional Customer-Order?**

- Customer can see all their orders
- Order knows which customer it belongs to
- Enables customer order history
- Natural real-world relationship

**Why polymorphic Item collection?**

- Order can contain any item type
- FruitsAndVeggies and Dairy treated uniformly
- Easy to extend with new item types
- Simplifies order processing

### Step 2: Item Base Class with Static Menu

```java
import java.util.ArrayList;

public class Item {
    private String name;
    private double price;

    private static ArrayList<Item> menu = new ArrayList<Item>();

    public Item(String name, double price) {
        this.name = name;
        this.price = price;
        menu.add(this);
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
    public String toString() {
        return "Item [name=" + name + ", price=" + price + "]";
    }

    public static ArrayList<Item> getMenu() {
        return menu;
    }

    public static Item findItemByName(String name){
        for(Item i : menu)
            if(i.name.equalsIgnoreCase(name))
                return i;
        return null;
    }
}
```

**Static collection pattern:**

```java
private static ArrayList<Item> menu = new ArrayList<Item>();
```

- One list shared by all Item instances
- Acts as catalog of available items
- Persists throughout program execution

**Auto-registration in constructor:**

```java
public Item(String name, double price) {
    this.name = name;
    this.price = price;
    menu.add(this);  // ← Self-registration
}
```

- Every new Item automatically adds itself to menu
- No need to manually manage the list
- Ensures no items are forgotten

**Static finder method:**

```java
public static Item findItemByName(String name){
    for(Item i : menu)
        if(i.name.equalsIgnoreCase(name))  // ← Case-insensitive
            return i;
    return null;  // ← Not found
}
```

- Search menu by name
- Case-insensitive comparison
- Returns null if not found (caller must check)

**Why equalsIgnoreCase()?**

- User-friendly: "apple" matches "Apple"
- Prevents duplicate entries with different cases
- More forgiving input handling

### Step 3: FruitsAndVeggies Subclass - Price Calculation

```java
public class FruitsAndVeggies extends Item {
    private double weight;

    public FruitsAndVeggies(String name, double price, double weight) {
        super(name, price);
        this.weight = weight;
    }

    @Override
    public double getPrice() {
        return super.getPrice() * weight;
    }

    public double getWeight() {
        return weight;
    }

    public void setWeight(double weight) {
        this.weight = weight;
    }

    @Override
    public String toString() {
        return super.toString() + " [weight=" + weight + "] + pack price: " + this.getPrice();
    }
}
```

**Overriding getPrice() for custom calculation:**

```java
@Override
public double getPrice() {
    return super.getPrice() * weight;
}
```

- `super.getPrice()` returns price per KG
- Multiply by weight for total price
- **Polymorphic behavior**: Same method, different logic
- Order.getTotalPrice() automatically uses this version

**Why override?**

- Base price is per-unit
- Actual price depends on weight
- Transparent to Order class
- Order just calls `item.getPrice()` - works for all types

**Constructor delegation:**

```java
public FruitsAndVeggies(String name, double price, double weight) {
    super(name, price);  // ← Initialize parent fields
    this.weight = weight;
}
```

- Parent constructor handles name, price, menu registration
- This constructor only handles weight
- Avoids code duplication

**Enhanced toString():**

```java
return super.toString() + " [weight=" + weight + "] + pack price: " + this.getPrice();
```

- Reuses parent's toString()
- Adds weight-specific info
- Shows calculated total price
- Example: "Item [name=Apples, price=5.0] [weight=2.5] + pack price: 12.5"

### Step 4: Dairy Subclass - Date Handling

```java
import java.util.Date;

public class Dairy extends Item{

    private Date expDate;
    private String brandName;

    public Dairy(String name, double price, Date expDate, String brandName) {
        super(name, price);
        this.expDate = expDate;
        this.brandName = brandName;
    }

    public Date getExpDate() {
        return expDate;
    }

    public void setExpDate(Date expDate) {
        this.expDate = expDate;
    }

    public String getBrandName() {
        return brandName;
    }

    public void setBrandName(String brandName) {
        this.brandName = brandName;
    }

    @Override
    public String toString() {
        return "Dairy [expDate=" + expDate + ", brandName=" + brandName + "]";
    }
}
```

**Date attribute:**

```java
private Date expDate;
```

- java.util.Date for expiration date
- Important for perishable products
- Could add validation (don't sell expired items)

**Why not override getPrice()?**

- Dairy has fixed price (not weight-based)
- Uses parent's getPrice() as-is
- Only adds extra attributes (expDate, brandName)
- Not all subclasses need to override

**Additional attributes pattern:**

- Subclass adds domain-specific fields
- Doesn't change core behavior (price calculation)
- Extends, doesn't replace

**Potential enhancement:**

```java
public boolean isExpired() {
    return new Date().after(expDate);
}
```

Could add validation to prevent expired items in orders.

### Step 5: Customer Class - Bidirectional Relationship

```java
import java.util.ArrayList;

public class Customer {
    private String name, addrs;

    private ArrayList<Order> orders = new ArrayList<Order>();

    private static ArrayList<Customer> customers = new ArrayList<Customer>();

    public Customer(String name, String addrs) {
        this.name = name;
        this.addrs = addrs;
        customers.add(this);
    }

    public static void printAllCustomers() {
        if (customers.isEmpty()) {
            System.out.println("No customers found.");
            return;
        }

        System.out.println("Customer List:");
        System.out.println("==============");
        for (int i = 0; i < customers.size(); i++) {
            Customer c = customers.get(i);
            System.out.printf("%d. Name: %s, Address: %s, Orders: %d%n",
                             i + 1, c.name, c.addrs, c.orders.size());
        }
    }

    public static Customer findCustomerByName(String name){
        for(Customer c : customers)
            if(c.name.equalsIgnoreCase(name))
                return c;
        return null;
    }

    public void addOrder(Order order){
        orders.add(order);
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getAddrs() {
        return addrs;
    }

    public void setAddrs(String addrs) {
        this.addrs = addrs;
    }
}
```

**Composition - Customer has Orders:**

```java
private ArrayList<Order> orders = new ArrayList<Order>();
```

- One customer, many orders
- Order history tracking
- Customer can view all their orders

**Bidirectional relationship:**

```java
public void addOrder(Order order){
    orders.add(order);
}
```

- Called by Order constructor
- Maintains both sides of relationship
- Customer knows about Order, Order knows about Customer

**Static customer registry:**

```java
private static ArrayList<Customer> customers = new ArrayList<Customer>();
```

- System-wide customer database
- Find existing customers
- Prevent duplicate registrations

**Formatted output:**

```java
System.out.printf("%d. Name: %s, Address: %s, Orders: %d%n",
                 i + 1, c.name, c.addrs, c.orders.size());
```

- `%d` - integer (index + 1)
- `%s` - string (name, address)
- `%d` - integer (order count)
- `%n` - platform-independent newline

**Example output:**

```
Customer List:
==============
1. Name: John Doe, Address: 123 Main St, Orders: 3
2. Name: Jane Smith, Address: 456 Oak Ave, Orders: 1
```

### Step 6: Order Class - ID Generation & Total Calculation

```java
import java.util.ArrayList;
import java.util.Date;

public class Order {
    private Customer customer;
    private int id;
    private static int counter = 0;
    private Date createdAt;
    private ArrayList<Item> products = new ArrayList<Item>();

    public void addItem(Item item){
        products.add(item);
    }

    public Order(Customer customer) {
        this.customer = customer;
        id = ++counter;
        customer.addOrder(this);
        createdAt = new Date();
    }

    public Customer getCustomer() {
        return customer;
    }

    public void setCustomer(Customer customer) {
        this.customer = customer;
    }

    public int getId() {
        return id;
    }

    public double getTotalPrice(){
        double sum = 0;
        for(Item i : products)
            sum += i.getPrice();
        return sum;
    }

    public Date getCreatedAt() {
        return createdAt;
    }
}
```

**Auto-incrementing ID:**

```java
private static int counter = 0;

public Order(Customer customer) {
    id = ++counter;  // ← Pre-increment
}
```

- Static counter shared across all orders
- `++counter` increments first, then assigns
- First order gets ID 1, second gets 2, etc.
- Unique ID for each order

**Bidirectional relationship setup:**

```java
public Order(Customer customer) {
    this.customer = customer;
    id = ++counter;
    customer.addOrder(this);  // ← Register with customer
    createdAt = new Date();
}
```

- Order stores customer reference
- Customer adds order to their list
- Both sides maintained automatically
- One constructor call establishes both links

**Polymorphic total calculation:**

```java
public double getTotalPrice(){
    double sum = 0;
    for(Item i : products)
        sum += i.getPrice();  // ← Polymorphic call
    return sum;
}
```

- Works with any Item subtype
- FruitsAndVeggies: returns price × weight
- Dairy: returns base price
- No type checking needed
- **This is the power of polymorphism**

**Automatic timestamp:**

```java
createdAt = new Date();
```

- Current date/time when order created
- No manual input needed
- Useful for order history and tracking

### Step 7: Order Invoice - toString() Override

```java
@Override
public String toString() {
    StringBuilder receipt = new StringBuilder();
    receipt.append("=====================================\n");
    receipt.append("           ORDER RECEIPT            \n");
    receipt.append("=====================================\n");
    receipt.append("Order ID: ").append(id).append("\n");
    receipt.append("Date: ").append(createdAt).append("\n");
    receipt.append("Customer: ").append(customer.getName()).append("\n");
    receipt.append("-------------------------------------\n");
    receipt.append("ITEMS:\n");

    for (Item item : products) {
        receipt.append("- ").append(item.getName())
               .append(" @ $").append(String.format("%.2f", item.getPrice()))
               .append(" = $").append(String.format("%.2f", item.getPrice()))
               .append("\n");
    }

    receipt.append("-------------------------------------\n");
    receipt.append("TOTAL: $").append(String.format("%.2f", getTotalPrice())).append("\n");
    receipt.append("=====================================\n");
    receipt.append("    Thank you for your purchase!    \n");
    receipt.append("=====================================");

    return receipt.toString();
}
```

**StringBuilder for efficient string building:**

```java
StringBuilder receipt = new StringBuilder();
```

- More efficient than string concatenation
- Mutable - no new objects created
- Ideal for building long strings

**Professional invoice format:**

```
=====================================
           ORDER RECEIPT
=====================================
Order ID: 1
Date: Sun Dec 08 15:30:45 EET 2025
Customer: John Doe
-------------------------------------
ITEMS:
- Apples @ $5.00 = $5.00
- Milk @ $3.50 = $3.50
-------------------------------------
TOTAL: $8.50
=====================================
    Thank you for your purchase!
=====================================
```

**Number formatting:**

```java
String.format("%.2f", item.getPrice())
```

- `%.2f` - 2 decimal places
- Consistent currency display
- Example: 5.5 → "5.50"

**Why override toString()?**

- Print order directly: `System.out.println(order)`
- Natural representation as invoice
- Clean, readable output
- Professional presentation

### Step 8: Menu System - View Menu

```java
case 1: {
    System.out.println("Menu:");
    System.out.println(Item.getMenu());
    break;
}
```

**Static menu access:**

```java
Item.getMenu()
```

- Returns static ArrayList<Item>
- Contains all registered items
- Automatic toString() for ArrayList calls toString() on each element

**Example output:**

```
Menu:
[Item [name=Apples, price=5.0] [weight=1.0] + pack price: 5.0,
 Item [name=Milk, price=3.5],
 Dairy [expDate=Mon Jan 01 00:00:00 EET 2026, brandName=Almarai]]
```

**Why static getter?**

- Menu is shared resource
- No need to create Item instance
- Class-level operation

### Step 9: Create Order - Customer Selection

```java
case 2: {
    System.out.println("1) Existing customer.");
    System.out.println("2) New customer");

    int subChoice = sc.nextInt();
    sc.nextLine();

    Customer customer = null;

    if(subChoice == 1){
        System.out.println("Enter customer name:");
        String customerName = sc.nextLine();
        customer = Customer.findCustomerByName(customerName);

        if(customer == null){
            System.out.println("Customer not found!");
            break;
        }
    }
    else if(subChoice == 2){
        System.out.println("Enter customer name:");
        String customerName = sc.nextLine();
        System.out.println("Enter customer addrs:");
        String addrs = sc.nextLine();

        customer = new Customer(customerName, addrs);
    }
    else {
        System.out.println("Invalid choice.");
        break;
    }

    Order order = new Order(customer);

    // ... continue with adding items
}
```

**Two-path logic:**

1. **Existing customer**: Search by name
2. **New customer**: Create new instance

**Null checking:**

```java
if(customer == null){
    System.out.println("Customer not found!");
    break;
}
```

- findCustomerByName() returns null if not found
- Must validate before proceeding
- Prevents NullPointerException

**Scanner gotcha:**

```java
int subChoice = sc.nextInt();
sc.nextLine();  // ← Consume newline!
```

- `nextInt()` doesn't consume newline
- Next `nextLine()` would read empty string
- Always consume newline after nextInt()

**Variable declaration:**

```java
Customer customer = null;
```

- Declared before if-else
- Assigned in branches
- Used after branches
- Must be initialized (null) before use

### Step 10: Adding Items to Order

```java
Order order = new Order(customer);

while(true){
    System.out.println("Enter item name or 'checkout' to exit.");
    String itemName = sc.nextLine();

    if(itemName.equalsIgnoreCase("checkout"))
    {
        break;
    }

    Item item = Item.findItemByName(itemName);

    if(item == null){
        System.out.println("Invalid item name");
        continue;
    }

    order.addItem(item);
}

System.out.println("\n"+order);
```

**Shopping cart loop:**

- Repeat until user types "checkout"
- Add items one by one
- Validate each item exists

**Item lookup:**

```java
Item item = Item.findItemByName(itemName);
```

- Search static menu
- Returns actual Item object (could be FruitsAndVeggies or Dairy)
- Polymorphic - don't need to know specific type

**Validation:**

```java
if(item == null){
    System.out.println("Invalid item name");
    continue;  // ← Skip to next iteration
}
```

- Invalid name: show error, continue shopping
- Valid name: add to order

**Polymorphic addition:**

```java
order.addItem(item);
```

- item could be FruitsAndVeggies, Dairy, or base Item
- Order doesn't care about specific type
- Stored in ArrayList<Item>

**Final invoice:**

```java
System.out.println("\n"+order);
```

- Calls Order.toString()
- Displays formatted receipt
- Automatic polymorphic price calculation

### Step 11: Adding Items to Menu - Date Parsing

```java
case 3: {
    System.out.println("Enter item name: ");
    String itemName = sc.nextLine();
    System.out.println("Enter item price: ");
    double price = sc.nextDouble();

    System.out.println("1) Fruits and veggies.");
    System.out.println("2) Dairy product.");

    int subChoice = sc.nextInt();
    sc.nextLine();

    if(subChoice == 1){
        System.out.println("Enter weight (in KGs): ");
        double weight = sc.nextDouble();
        sc.nextLine();

        FruitsAndVeggies fr = new FruitsAndVeggies(itemName, price, weight);
    }
    else if(subChoice == 2){
        System.out.println("Enter Exp Date (yyyy-MM-dd): ");
        String dateStr = sc.nextLine();

        try {
            SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
            sdf.setLenient(false);
            Date expDate = sdf.parse(dateStr);

            System.out.println("Enter brand name: ");
            String brand = sc.nextLine();

            new Dairy(itemName, price, expDate, brand);

        } catch (ParseException e) {
            System.out.println("Invalid date format! Please use yyyy-MM-dd");
        }
    }

    break;
}
```

**Date parsing with SimpleDateFormat:**

```java
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
sdf.setLenient(false);  // ← Strict parsing
Date expDate = sdf.parse(dateStr);
```

- Format pattern: "yyyy-MM-dd" (e.g., "2025-12-31")
- `setLenient(false)`: Reject invalid dates (e.g., "2025-13-40")
- `parse()` throws ParseException if invalid

**Why try-catch?**

```java
try {
    Date expDate = sdf.parse(dateStr);
    // ...
} catch (ParseException e) {
    System.out.println("Invalid date format! Please use yyyy-MM-dd");
}
```

- `parse()` is checked exception
- Must handle invalid input
- User-friendly error message

**Import requirements:**

```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;
```

**Auto-registration:**

```java
new FruitsAndVeggies(itemName, price, weight);
new Dairy(itemName, price, expDate, brand);
```

- Constructor adds to static menu automatically
- No need to store reference if not needed immediately
- Menu updated for next order

---

## Complete Code Solutions

### Item.java

```java
import java.util.ArrayList;

public class Item {
    private String name;
    private double price;

    private static ArrayList<Item> menu = new ArrayList<Item>();

    public Item(String name, double price) {
        this.name = name;
        this.price = price;
        menu.add(this);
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
    public String toString() {
        return "Item [name=" + name + ", price=" + price + "]";
    }

    public static ArrayList<Item> getMenu() {
        return menu;
    }

    public static Item findItemByName(String name){
        for(Item i : menu)
            if(i.name.equalsIgnoreCase(name))
                return i;
        return null;
    }
}
```

### FruitsAndVeggies.java

```java
public class FruitsAndVeggies extends Item {
    private double weight;

    public FruitsAndVeggies(String name, double price, double weight) {
        super(name, price);
        this.weight = weight;
    }

    @Override
    public double getPrice() {
        return super.getPrice() * weight;
    }

    public double getWeight() {
        return weight;
    }

    public void setWeight(double weight) {
        this.weight = weight;
    }

    @Override
    public String toString() {
        return super.toString() + " [weight=" + weight + "] + pack price: " + this.getPrice();
    }
}
```

### Dairy.java

```java
import java.util.Date;

public class Dairy extends Item{

    private Date expDate;
    private String brandName;

    public Dairy(String name, double price, Date expDate, String brandName) {
        super(name, price);
        this.expDate = expDate;
        this.brandName = brandName;
    }

    public Date getExpDate() {
        return expDate;
    }

    public void setExpDate(Date expDate) {
        this.expDate = expDate;
    }

    public String getBrandName() {
        return brandName;
    }

    public void setBrandName(String brandName) {
        this.brandName = brandName;
    }

    @Override
    public String toString() {
        return "Dairy [expDate=" + expDate + ", brandName=" + brandName + "]";
    }
}
```

### Customer.java

```java
import java.util.ArrayList;

public class Customer {
    private String name, addrs;

    private ArrayList<Order> orders = new ArrayList<Order>();

    private static ArrayList<Customer> customers = new ArrayList<Customer>();

    public Customer(String name, String addrs) {
        this.name = name;
        this.addrs = addrs;
        customers.add(this);
    }

    public static void printAllCustomers() {
        if (customers.isEmpty()) {
            System.out.println("No customers found.");
            return;
        }

        System.out.println("Customer List:");
        System.out.println("==============");
        for (int i = 0; i < customers.size(); i++) {
            Customer c = customers.get(i);
            System.out.printf("%d. Name: %s, Address: %s, Orders: %d%n",
                             i + 1, c.name, c.addrs, c.orders.size());
        }
    }

    public static Customer findCustomerByName(String name){
        for(Customer c : customers)
            if(c.name.equalsIgnoreCase(name))
                return c;
        return null;
    }

    public void addOrder(Order order){
        orders.add(order);
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getAddrs() {
        return addrs;
    }

    public void setAddrs(String addrs) {
        this.addrs = addrs;
    }
}
```

### Order.java

```java
import java.util.ArrayList;
import java.util.Date;

public class Order {
    private Customer customer;
    private int id;
    private static int counter = 0;
    private Date createdAt;
    private ArrayList<Item> products = new ArrayList<Item>();

    public void addItem(Item item){
        products.add(item);
    }

    public Order(Customer customer) {
        this.customer = customer;
        id = ++counter;
        customer.addOrder(this);
        createdAt = new Date();
    }

    public Customer getCustomer() {
        return customer;
    }

    public void setCustomer(Customer customer) {
        this.customer = customer;
    }

    public int getId() {
        return id;
    }

    public double getTotalPrice(){
        double sum = 0;
        for(Item i : products)
            sum += i.getPrice();
        return sum;
    }

    public Date getCreatedAt() {
        return createdAt;
    }

    @Override
    public String toString() {
        StringBuilder receipt = new StringBuilder();
        receipt.append("=====================================\n");
        receipt.append("           ORDER RECEIPT            \n");
        receipt.append("=====================================\n");
        receipt.append("Order ID: ").append(id).append("\n");
        receipt.append("Date: ").append(createdAt).append("\n");
        receipt.append("Customer: ").append(customer.getName()).append("\n");
        receipt.append("-------------------------------------\n");
        receipt.append("ITEMS:\n");

        for (Item item : products) {
            receipt.append("- ").append(item.getName())
                   .append(" @ $").append(String.format("%.2f", item.getPrice()))
                   .append(" = $").append(String.format("%.2f", item.getPrice()))
                   .append("\n");
        }

        receipt.append("-------------------------------------\n");
        receipt.append("TOTAL: $").append(String.format("%.2f", getTotalPrice())).append("\n");
        receipt.append("=====================================\n");
        receipt.append("    Thank you for your purchase!    \n");
        receipt.append("=====================================");

        return receipt.toString();
    }
}
```

### Supermarket.java (Main Program)

```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Scanner;

public class Supermarket {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        while(true){
            System.out.println("\n=== SUPERMARKET MANAGEMENT SYSTEM ===");
            System.out.println("1) View menu");
            System.out.println("2) Create order");
            System.out.println("3) Add item to menu");
            System.out.println("4) Print customers list");
            System.out.println("5) Exit");
            System.out.print("Enter choice: ");

            int choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1: {
                    System.out.println("\n=== MENU ===");
                    System.out.println(Item.getMenu());
                    break;
                }

                case 2: {
                    System.out.println("\n=== CREATE ORDER ===");
                    System.out.println("1) Existing customer");
                    System.out.println("2) New customer");
                    System.out.print("Enter choice: ");

                    int subChoice = sc.nextInt();
                    sc.nextLine();

                    Customer customer = null;

                    if(subChoice == 1){
                        System.out.print("Enter customer name: ");
                        String customerName = sc.nextLine();
                        customer = Customer.findCustomerByName(customerName);

                        if(customer == null){
                            System.out.println("Customer not found!");
                            break;
                        }
                    }
                    else if(subChoice == 2){
                        System.out.print("Enter customer name: ");
                        String customerName = sc.nextLine();
                        System.out.print("Enter customer address: ");
                        String addrs = sc.nextLine();

                        customer = new Customer(customerName, addrs);
                    }
                    else {
                        System.out.println("Invalid choice.");
                        break;
                    }

                    Order order = new Order(customer);

                    while(true){
                        System.out.print("Enter item name or 'checkout' to finish: ");
                        String itemName = sc.nextLine();

                        if(itemName.equalsIgnoreCase("checkout"))
                        {
                            break;
                        }

                        Item item = Item.findItemByName(itemName);

                        if(item == null){
                            System.out.println("Invalid item name");
                            continue;
                        }

                        order.addItem(item);
                        System.out.println("Added: " + item.getName());
                    }

                    System.out.println("\n" + order);
                    break;
                }

                case 3: {
                    System.out.println("\n=== ADD ITEM TO MENU ===");
                    System.out.print("Enter item name: ");
                    String itemName = sc.nextLine();
                    System.out.print("Enter item price: ");
                    double price = sc.nextDouble();

                    System.out.println("1) Fruits and veggies");
                    System.out.println("2) Dairy product");
                    System.out.print("Enter choice: ");

                    int subChoice = sc.nextInt();
                    sc.nextLine();

                    if(subChoice == 1){
                        System.out.print("Enter weight (in KGs): ");
                        double weight = sc.nextDouble();
                        sc.nextLine();

                        new FruitsAndVeggies(itemName, price, weight);
                        System.out.println("Added to menu!");
                    }
                    else if(subChoice == 2){
                        System.out.print("Enter Exp Date (yyyy-MM-dd): ");
                        String dateStr = sc.nextLine();

                        try {
                            SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
                            sdf.setLenient(false);
                            Date expDate = sdf.parse(dateStr);

                            System.out.print("Enter brand name: ");
                            String brand = sc.nextLine();

                            new Dairy(itemName, price, expDate, brand);
                            System.out.println("Added to menu!");

                        } catch (ParseException e) {
                            System.out.println("Invalid date format! Please use yyyy-MM-dd");
                        }
                    }

                    break;
                }

                case 4: {
                    System.out.println("\n=== CUSTOMER LIST ===");
                    Customer.printAllCustomers();
                    break;
                }

                case 5: {
                    System.out.println("Thanks for using the system!");
                    sc.close();
                    return;
                }

                default: {
                    System.out.println("Invalid choice.");
                    break;
                }
            }
        }
    }
}
```

---

## Key Concepts Covered

### Static Collections as Database

- **System-wide storage**: Single source of truth
- **Auto-registration**: Objects add themselves
- **Static finders**: Search methods accessible via class name
- **Persistence**: Data lasts throughout program execution
- **Memory efficiency**: Shared across all instances

### Inheritance Hierarchy

- **Base class**: Common attributes (name, price)
- **Subclasses**: Specialized attributes (weight, expDate)
- **Method overriding**: Custom getPrice() in FruitsAndVeggies
- **Constructor delegation**: super() calls parent constructor
- **toString() chaining**: Reuse parent's implementation

### Composition Relationships

- **Has-a relationship**: Customer has Orders, Order has Items
- **Bidirectional**: Customer ↔ Order (both know each other)
- **Unidirectional**: Order → Item (one-way reference)
- **ArrayList for multiplicity**: One-to-many relationships
- **Automatic synchronization**: Constructor maintains both sides

### Polymorphism in Practice

- **Polymorphic collections**: ArrayList<Item> holds any subtype
- **Dynamic dispatch**: Correct getPrice() called at runtime
- **Transparent to caller**: Order doesn't know item types
- **Easy extension**: Add new item types without changing Order
- **Natural design**: Real-world objects behave polymorphically

### Object Identity and Uniqueness

- **Auto-incrementing IDs**: Static counter pattern
- **Pre-increment**: ++counter assigns incremented value
- **Unique identification**: Each order has distinct ID
- **Sequential numbering**: 1, 2, 3, ...
- **Static state**: Counter persists across instances

### String Formatting

- **StringBuilder**: Efficient string building
- **String.format()**: Decimal place control
- **printf()**: Formatted console output
- **Professional output**: Invoice, receipts, reports
- **Platform-independent newlines**: %n instead of \n

### Date and Time Handling

- **java.util.Date**: Timestamp storage
- **SimpleDateFormat**: Parse user input
- **Format patterns**: "yyyy-MM-dd" specification
- **Lenient parsing**: setLenient(false) for strict validation
- **Exception handling**: ParseException for invalid dates

### Input Validation

- **Null checking**: Prevent NullPointerException
- **Finder patterns**: Return null when not found
- **Error messages**: User-friendly feedback
- **Continue vs break**: Loop control for validation
- **Scanner gotchas**: Consume newlines after nextInt()

### Menu-Driven Interface

- **Switch statements**: Multi-option selection
- **Nested menus**: Sub-choices for complex operations
- **Infinite loop**: while(true) with break on exit
- **User experience**: Clear prompts and feedback
- **Error handling**: Invalid choice messages

### Software Architecture

- **Separation of concerns**: Each class has clear responsibility
- **Data encapsulation**: Private fields, public methods
- **Class relationships**: Inheritance, composition, association
- **Static vs instance**: Class-level vs object-level operations
- **Modular design**: Easy to extend and maintain
