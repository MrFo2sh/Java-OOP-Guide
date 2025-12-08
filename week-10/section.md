# Week 10 - Section: Abstract Classes and Polymorphism

## Overview

This section introduces **abstract classes** - a powerful OOP feature that defines incomplete classes that cannot be instantiated. Students will learn how to create abstract classes, abstract methods, and understand how they enforce implementation contracts through a comprehensive animal greeting system.

---

## Problem Statement

### Animal Greeting System with Abstract Classes

Design an animal classification system using abstract classes that demonstrates polymorphism, method overloading, and dynamic method dispatch.

**System Requirements:**

1. **Animal Class (Abstract Base Class)**

   - Abstract class - cannot be instantiated
   - Attribute: `name` (String, private)
   - Constructor initializing name
   - Abstract method: `greets()` - must be implemented by subclasses
   - Override `toString()` method

2. **Cat Class (Concrete Subclass)**

   - Extends Animal
   - Constructor calling parent constructor
   - Implement `greets()` method - prints "Meow!"

3. **Dog Class (Concrete Subclass)**

   - Extends Animal
   - Constructor calling parent constructor
   - Implement `greets()` method - prints "Woof!"
   - **Overloaded method**: `greets(Dog another)` - prints "Woooof!"

4. **BigDog Class (Concrete Subclass)**

   - Extends Animal
   - Constructor calling parent constructor
   - Implement `greets()` method - prints "Woow!"
   - **Overloaded method**: `greets(Dog another)` - prints "Woooow!"
   - **Overloaded method**: `greets(BigDog another)` - prints "Woooooow!"

5. **Test Program Requirements:**
   - Create ArrayList<Animal> to store all animal types
   - Add instances of Cat, Dog, and BigDog
   - Iterate and invoke greets() polymorphically
   - Group animals by type into separate ArrayLists
   - Count occurrences of each animal type

**Deliverables:**

- Implement abstract Animal class
- Create concrete subclasses implementing abstract method
- Demonstrate method overloading
- Use polymorphic collections
- Group and count objects by type using instanceof

---

## UML Class Diagrams

### Class Hierarchy

```
┌─────────────────────────────┐
│  <<abstract>>               │
│        Animal               │
├─────────────────────────────┤
│ - name: String              │
├─────────────────────────────┤
│ + Animal(name: String)      │
│ + greets() <<abstract>>     │
│ + toString(): String        │
└─────────────────────────────┘
              △
              │
       ┌──────┴──────┬──────────┐
       │             │          │
┌──────▼──────┐ ┌────▼─────┐ ┌─▼────────┐
│    Cat      │ │   Dog    │ │  BigDog  │
├─────────────┤ ├──────────┤ ├──────────┤
│ + Cat(name) │ │ + Dog    │ │ + BigDog │
│ + greets()  │ │   (name) │ │   (name) │
│             │ │ + greets()│ │ + greets()│
│             │ │ + greets │ │ + greets │
│             │ │   (Dog)  │ │   (Dog)  │
│             │ │          │ │ + greets │
│             │ │          │ │   (BigDog)│
└─────────────┘ └──────────┘ └──────────┘
```

### Polymorphic Collection

```
┌──────────────────────┐
│  ArrayList<Animal>   │ ◄── Can hold any Animal subclass
└──────────────────────┘
         │
         │ contains
         ▼
    ┌────────┐
    │  Cat   │
    │  Dog   │
    │ BigDog │
    └────────┘

All accessed through Animal interface
Correct greets() called at runtime
```

### Method Overloading in Dog/BigDog

```
Dog class:
  greets()        - No parameters → "Woof!"
  greets(Dog)     - Dog parameter → "Woooof!"

BigDog class:
  greets()        - No parameters → "Woow!"
  greets(Dog)     - Dog parameter → "Woooow!"
  greets(BigDog)  - BigDog parameter → "Woooooow!"

Same method name, different parameters
```

---

## Implementation Guide

### Step 1: Understanding Abstract Classes

**What is an abstract class?**

- Class declared with `abstract` keyword
- **Cannot be instantiated** - can't create objects directly
- Can have abstract methods (no implementation)
- Can have concrete methods (with implementation)
- Can have fields and constructors

**Why use abstract classes?**

- Define common interface for subclasses
- Force subclasses to implement certain methods
- Provide partial implementation
- Establish is-a relationships

**Real-world analogy:**

- **Abstract**: "Animal" is a concept - you can't have a generic animal
- **Concrete**: "Dog" and "Cat" are real - you can have specific animals

**Comparison:**

```java
// Regular class - can instantiate
class RegularAnimal {
    void greets() { }
}
RegularAnimal a = new RegularAnimal(); // ✓ Works

// Abstract class - cannot instantiate
abstract class AbstractAnimal {
    abstract void greets();
}
AbstractAnimal a = new AbstractAnimal(); // ✗ Compile error!
```

### Step 2: Animal Abstract Class

```java
public abstract class Animal {
    private String name;

    public Animal(String name) {
        this.name = name;
    }

    public abstract void greets();

    @Override
    public String toString() {
        return "Name: " + name;
    }
}
```

**Breaking it down:**

**Abstract class declaration:**

```java
public abstract class Animal
```

- `abstract` keyword makes it abstract
- Cannot create `new Animal()`
- Serves as template for subclasses

**Abstract method:**

```java
public abstract void greets();
```

- No method body (no `{}`)
- Ends with semicolon
- **Contract**: Every subclass MUST implement this
- Compiler enforces implementation

**Concrete constructor:**

```java
public Animal(String name) {
    this.name = name;
}
```

- Abstract classes can have constructors
- Called by subclass constructors with `super()`
- Initializes common fields

**Concrete method:**

```java
public String toString() {
    return "Name: " + name;
}
```

- Abstract classes can have regular methods
- Inherited by all subclasses
- Provides shared functionality

**Why make greets() abstract?**

- Each animal has unique greeting
- No "default" greeting makes sense
- Forces each subclass to define its own

### Step 3: Cat Class - Concrete Implementation

```java
public class Cat extends Animal {
    Cat(String name){
        super(name);
    }

    @Override
    public void greets() {
        System.out.println("Meow!");
    }
}
```

**Key points:**

**Extends abstract class:**

```java
class Cat extends Animal
```

- Must implement all abstract methods
- Inherits name field and toString()

**Constructor:**

```java
Cat(String name) {
    super(name);
}
```

- Calls Animal constructor
- Initializes inherited name field

**Implementing abstract method:**

```java
@Override
public void greets() {
    System.out.println("Meow!");
}
```

- **Must** provide implementation
- Without this, Cat would need to be abstract too
- Fulfills the contract from Animal

**What happens if we don't implement greets()?**

```java
public class Cat extends Animal {
    Cat(String name) { super(name); }
    // Missing greets() implementation
}
// Compile error: Cat is not abstract and does not override
// abstract method greets() in Animal
```

### Step 4: Dog Class - Method Overloading

```java
public class Dog extends Animal {
    Dog(String name){
        super(name);
    }

    @Override
    public void greets() {
        System.out.println("Woof!");
    }

    public void greets(Dog another) {
        System.out.println("Woooof!");
    }
}
```

**Two greets() methods:**

**Method 1: Override abstract method**

```java
public void greets()
```

- No parameters
- Required by Animal contract
- Called polymorphically

**Method 2: Overloaded method**

```java
public void greets(Dog another)
```

- Takes Dog parameter
- Different greeting when meeting another dog
- **Not polymorphic** - must be called on Dog reference

**Understanding method overloading:**

- Same method name
- Different parameters (number or type)
- Different return types allowed
- Compile-time decision (static binding)

**Example usage:**

```java
Dog d1 = new Dog("Rex");
Dog d2 = new Dog("Max");

d1.greets();      // Prints: Woof!
d1.greets(d2);    // Prints: Woooof!

Animal a = d1;
a.greets();       // Prints: Woof! (polymorphic)
a.greets(d2);     // Compile error! Animal doesn't have greets(Dog)
```

### Step 5: BigDog Class - Multiple Overloads

```java
public class BigDog extends Animal {
    BigDog(String name){
        super(name);
    }

    @Override
    public void greets() {
        System.out.println("Woow!");
    }

    public void greets(Dog another) {
        System.out.println("Woooow!");
    }

    public void greets(BigDog another) {
        System.out.println("Woooooow!");
    }
}
```

**Three greets() methods:**

1. **No parameter** (override): "Woow!"
2. **Dog parameter** (overload): "Woooow!"
3. **BigDog parameter** (overload): "Woooooow!"

**Method selection at compile time:**

```java
BigDog bd1 = new BigDog("Titan");
BigDog bd2 = new BigDog("Thor");
Dog d = new Dog("Rex");

bd1.greets();      // "Woow!"
bd1.greets(d);     // "Woooow!" - greets(Dog)
bd1.greets(bd2);   // "Woooooow!" - greets(BigDog)
```

**Inheritance note:**
BigDog extends Animal (not Dog), so it doesn't inherit Dog's greets(Dog). It has its own version.

### Step 6: Creating Polymorphic Collection

```java
ArrayList<Animal> animalList = new ArrayList<Animal>();

Cat c1 = new Cat("samira");
Dog d1 = new Dog("Rex");
BigDog bd1 = new BigDog("toti");

animalList.add(c1);
animalList.add(d1);
animalList.add(bd1);
```

**Polymorphism in action:**

- ArrayList declared as `ArrayList<Animal>`
- Can hold any Animal subclass
- Cat is-a Animal ✓
- Dog is-a Animal ✓
- BigDog is-a Animal ✓

**Why this works:**
All three classes implement the Animal contract (greets() method).

### Step 7: Polymorphic Method Invocation

```java
for(Animal animal : animalList)
    animal.greets();
```

**Output:**

```
Meow!
Woof!
Woow!
```

**What's happening:**

1. Loop iterates through list
2. Each element is Animal type (reference)
3. `animal.greets()` is called
4. **Runtime** determines actual type (Cat, Dog, or BigDog)
5. Correct overridden method is executed

**This is dynamic method dispatch:**

- Decision made at runtime
- Based on actual object type, not reference type
- Core principle of polymorphism

**Without polymorphism:**

```java
// Without polymorphism, you'd need:
if (animal is Cat)
    ((Cat) animal).catGreets();
else if (animal is Dog)
    ((Dog) animal).dogGreets();
else if (animal is BigDog)
    ((BigDog) animal).bigDogGreets();

// With polymorphism: just call animal.greets()
```

### Step 8: Grouping by Type - instanceof

```java
ArrayList<Cat> cats = new ArrayList<Cat>();
ArrayList<Dog> dogs = new ArrayList<Dog>();
ArrayList<BigDog> bigDogs = new ArrayList<BigDog>();

for(Animal animal : animalList) {
    if(animal instanceof Cat)
        cats.add((Cat) animal);
    else if(animal instanceof Dog)
        dogs.add((Dog) animal);
    else
        bigDogs.add((BigDog) animal);
}
```

**Type checking with instanceof:**

**Syntax:**

```java
if(animal instanceof Cat)
```

- Returns true if animal is Cat (or Cat subclass)
- Safe way to check type before casting

**Casting:**

```java
cats.add((Cat) animal);
```

- Convert Animal reference to Cat reference
- Required because cats is ArrayList<Cat>

**Logic flaw in original code:**
The else branches assume BigDog if not Cat or Dog, but BigDog extends Animal, not Dog. Better approach:

```java
for(Animal animal : animalList) {
    if(animal instanceof BigDog)        // Check most specific first
        bigDogs.add((BigDog) animal);
    else if(animal instanceof Dog)      // Then less specific
        dogs.add((Dog) animal);
    else if(animal instanceof Cat)
        cats.add((Cat) animal);
}
```

**Why order matters:**
If BigDog extended Dog (which it doesn't in this code), you'd need to check BigDog first because `bigDog instanceof Dog` would be true!

### Step 9: Alternative Grouping with Index Loop

```java
for(int i = 0; i < animalList.size(); i++) {
    if(animalList.get(i) instanceof Cat)
        cats.add((Cat) animalList.get(i));
    else if(animalList.get(i) instanceof Dog)
        dogs.add((Dog) animalList.get(i));
    else
        bigDogs.add((BigDog) animalList.get(i));
}
```

**Comparison: Enhanced for vs Index loop**

**Enhanced for:**

```java
for(Animal animal : animalList)
```

- Cleaner syntax
- Less error-prone
- Can't modify collection while iterating

**Index loop:**

```java
for(int i = 0; i < animalList.size(); i++)
```

- More verbose
- Need index access
- Can modify collection

Both work equally well for this task.

### Step 10: Counting and Displaying Results

```java
System.out.println(cats);
System.out.println("Cats count: " + cats.size());

System.out.println(dogs);
System.out.println("Dogs count: " + dogs.size());

System.out.println(bigDogs);
System.out.println("Big dogs count: " + bigDogs.size());
```

**ArrayList toString():**
When you print an ArrayList, it calls toString() on each element.

**Example output:**

```
[Name: samira, Name: samira-2]
Cats count: 2
[Name: Rex, Name: Rex-2]
Dogs count: 2
[Name: toti]
Big dogs count: 1
```

**size() method:**

- Returns number of elements
- Useful for statistics and validation

---

## Complete Code Solutions

### Animal.java

```java
public abstract class Animal {
    private String name;

    public Animal(String name) {
        this.name = name;
    }

    public abstract void greets();

    @Override
    public String toString() {
        return "Name: " + name;
    }
}
```

### Cat.java

```java
public class Cat extends Animal {
    Cat(String name){
        super(name);
    }

    @Override
    public void greets() {
        System.out.println("Meow!");
    }
}
```

### Dog.java

```java
public class Dog extends Animal {
    Dog(String name){
        super(name);
    }

    @Override
    public void greets() {
        System.out.println("Woof!");
    }

    public void greets(Dog another) {
        System.out.println("Woooof!");
    }
}
```

### BigDog.java

```java
public class BigDog extends Animal {
    BigDog(String name){
        super(name);
    }

    @Override
    public void greets() {
        System.out.println("Woow!");
    }

    public void greets(Dog another) {
        System.out.println("Woooow!");
    }

    public void greets(BigDog another) {
        System.out.println("Woooooow!");
    }
}
```

### Program.java

```java
import java.util.ArrayList;

public class Program {
    public static void main(String[] args) {
        ArrayList<Animal> animalList = new ArrayList<Animal>();

        ArrayList<Cat> cats = new ArrayList<Cat>();
        ArrayList<Dog> dogs = new ArrayList<Dog>();
        ArrayList<BigDog> bigDogs = new ArrayList<BigDog>();

        Cat c1 = new Cat("samira");
        Dog d1 = new Dog("Rex");
        BigDog bd1 = new BigDog("toti");

        Cat c2 = new Cat("samira-2");
        Dog d2 = new Dog("Rex-2");

        animalList.add(c1);
        animalList.add(d1);
        animalList.add(bd1);
        animalList.add(c2);
        animalList.add(d2);

        // Polymorphic invocation
        for(Animal animal : animalList)
            animal.greets();

        // Group by type
        for(Animal animal : animalList) {
            if(animal instanceof BigDog)
                bigDogs.add((BigDog) animal);
            else if(animal instanceof Dog)
                dogs.add((Dog) animal);
            else if(animal instanceof Cat)
                cats.add((Cat) animal);
        }

        // Display results
        System.out.println(cats);
        System.out.println("Cats count: " + cats.size());

        System.out.println(dogs);
        System.out.println("Dogs count: " + dogs.size());

        System.out.println(bigDogs);
        System.out.println("Big dogs count: " + bigDogs.size());
    }
}
```

**Expected Output:**

```
Meow!
Woof!
Woow!
Meow!
Woof!
[Name: samira, Name: samira-2]
Cats count: 2
[Name: Rex, Name: Rex-2]
Dogs count: 2
[Name: toti]
Big dogs count: 1
```

---

## Bonus: GUI Animal Shelter

```java
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.util.ArrayList;
import java.io.ByteArrayOutputStream;
import java.io.PrintStream;

public class AnimalShelterGUI extends JFrame {
    private ArrayList<Animal> animalList;
    private JTable animalTable;
    private DefaultTableModel tableModel;
    private JTextArea greetingArea;
    private JLabel statsLabel;

    public AnimalShelterGUI() {
        animalList = new ArrayList<>();

        setTitle("Animal Shelter Management");
        setSize(800, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        createComponents();
        addSampleData();

        setVisible(true);
    }

    private void createComponents() {
        // Top panel - Add animals
        JPanel addPanel = new JPanel(new FlowLayout());
        addPanel.setBorder(BorderFactory.createTitledBorder("Add Animal"));

        JTextField nameField = new JTextField(15);
        JComboBox<String> typeCombo = new JComboBox<>(
            new String[]{"Cat", "Dog", "BigDog"}
        );
        JButton addBtn = new JButton("Add Animal");

        addBtn.addActionListener(e -> {
            String name = nameField.getText().trim();
            if (!name.isEmpty()) {
                String type = (String) typeCombo.getSelectedItem();
                Animal animal = null;

                switch(type) {
                    case "Cat":
                        animal = new Cat(name);
                        break;
                    case "Dog":
                        animal = new Dog(name);
                        break;
                    case "BigDog":
                        animal = new BigDog(name);
                        break;
                }

                if (animal != null) {
                    animalList.add(animal);
                    refreshTable();
                    updateStats();
                    nameField.setText("");
                }
            }
        });

        addPanel.add(new JLabel("Name:"));
        addPanel.add(nameField);
        addPanel.add(new JLabel("Type:"));
        addPanel.add(typeCombo);
        addPanel.add(addBtn);

        // Center panel - Animal table
        JPanel tablePanel = new JPanel(new BorderLayout());
        tablePanel.setBorder(BorderFactory.createTitledBorder("Animals in Shelter"));

        String[] columns = {"Name", "Type"};
        tableModel = new DefaultTableModel(columns, 0);
        animalTable = new JTable(tableModel);
        animalTable.setFont(new Font("Monospaced", Font.PLAIN, 12));
        animalTable.setRowHeight(25);

        JScrollPane tableScroll = new JScrollPane(animalTable);

        JPanel tableButtons = new JPanel(new FlowLayout());

        JButton greetAllBtn = new JButton("Greet All");
        greetAllBtn.addActionListener(e -> greetAll());

        JButton greetSelectedBtn = new JButton("Greet Selected");
        greetSelectedBtn.addActionListener(e -> greetSelected());

        JButton removeBtn = new JButton("Remove Selected");
        removeBtn.addActionListener(e -> removeSelected());

        JButton groupBtn = new JButton("Show Grouped");
        groupBtn.addActionListener(e -> showGrouped());

        tableButtons.add(greetAllBtn);
        tableButtons.add(greetSelectedBtn);
        tableButtons.add(removeBtn);
        tableButtons.add(groupBtn);

        tablePanel.add(tableScroll, BorderLayout.CENTER);
        tablePanel.add(tableButtons, BorderLayout.SOUTH);

        // Right panel - Greeting output
        JPanel outputPanel = new JPanel(new BorderLayout());
        outputPanel.setBorder(BorderFactory.createTitledBorder("Greetings"));
        outputPanel.setPreferredSize(new Dimension(250, 0));

        greetingArea = new JTextArea();
        greetingArea.setEditable(false);
        greetingArea.setFont(new Font("Monospaced", Font.PLAIN, 12));

        JScrollPane outputScroll = new JScrollPane(greetingArea);

        JButton clearOutputBtn = new JButton("Clear");
        clearOutputBtn.addActionListener(e -> greetingArea.setText(""));

        outputPanel.add(outputScroll, BorderLayout.CENTER);
        outputPanel.add(clearOutputBtn, BorderLayout.SOUTH);

        // Bottom panel - Statistics
        statsLabel = new JLabel();
        statsLabel.setFont(new Font("Arial", Font.BOLD, 14));
        statsLabel.setBorder(BorderFactory.createEmptyBorder(5, 10, 5, 10));

        // Layout
        add(addPanel, BorderLayout.NORTH);
        add(tablePanel, BorderLayout.CENTER);
        add(outputPanel, BorderLayout.EAST);
        add(statsLabel, BorderLayout.SOUTH);
    }

    private void addSampleData() {
        animalList.add(new Cat("Whiskers"));
        animalList.add(new Dog("Rex"));
        animalList.add(new BigDog("Titan"));
        animalList.add(new Cat("Mittens"));
        animalList.add(new Dog("Buddy"));

        refreshTable();
        updateStats();
    }

    private void refreshTable() {
        tableModel.setRowCount(0);

        for (Animal animal : animalList) {
            String type = "";
            if (animal instanceof BigDog) {
                type = "BigDog";
            } else if (animal instanceof Dog) {
                type = "Dog";
            } else if (animal instanceof Cat) {
                type = "Cat";
            }

            tableModel.addRow(new Object[]{
                animal.toString().replace("Name: ", ""),
                type
            });
        }
    }

    private void greetAll() {
        greetingArea.append("=== All Animals Greeting ===\n");

        // Capture System.out
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        PrintStream ps = new PrintStream(baos);
        PrintStream old = System.out;
        System.setOut(ps);

        for (Animal animal : animalList) {
            animal.greets();
        }

        System.out.flush();
        System.setOut(old);

        greetingArea.append(baos.toString());
        greetingArea.append("============================\n\n");
    }

    private void greetSelected() {
        int selectedRow = animalTable.getSelectedRow();
        if (selectedRow >= 0) {
            Animal animal = animalList.get(selectedRow);

            // Capture System.out
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            PrintStream ps = new PrintStream(baos);
            PrintStream old = System.out;
            System.setOut(ps);

            animal.greets();

            System.out.flush();
            System.setOut(old);

            greetingArea.append(animal.toString() + ": " + baos.toString());
        }
    }

    private void removeSelected() {
        int selectedRow = animalTable.getSelectedRow();
        if (selectedRow >= 0) {
            animalList.remove(selectedRow);
            refreshTable();
            updateStats();
        }
    }

    private void showGrouped() {
        ArrayList<Cat> cats = new ArrayList<>();
        ArrayList<Dog> dogs = new ArrayList<>();
        ArrayList<BigDog> bigDogs = new ArrayList<>();

        for (Animal animal : animalList) {
            if (animal instanceof BigDog) {
                bigDogs.add((BigDog) animal);
            } else if (animal instanceof Dog) {
                dogs.add((Dog) animal);
            } else if (animal instanceof Cat) {
                cats.add((Cat) animal);
            }
        }

        StringBuilder msg = new StringBuilder();
        msg.append("═══ Grouped Animals ═══\n\n");
        msg.append("Cats (").append(cats.size()).append("):\n");
        for (Cat cat : cats) {
            msg.append("  • ").append(cat.toString()).append("\n");
        }
        msg.append("\nDogs (").append(dogs.size()).append("):\n");
        for (Dog dog : dogs) {
            msg.append("  • ").append(dog.toString()).append("\n");
        }
        msg.append("\nBigDogs (").append(bigDogs.size()).append("):\n");
        for (BigDog bd : bigDogs) {
            msg.append("  • ").append(bd.toString()).append("\n");
        }

        JOptionPane.showMessageDialog(this, msg.toString(),
            "Grouped Animals", JOptionPane.INFORMATION_MESSAGE);
    }

    private void updateStats() {
        int cats = 0, dogs = 0, bigDogs = 0;

        for (Animal animal : animalList) {
            if (animal instanceof BigDog) bigDogs++;
            else if (animal instanceof Dog) dogs++;
            else if (animal instanceof Cat) cats++;
        }

        statsLabel.setText(String.format(
            "Total: %d | Cats: %d | Dogs: %d | BigDogs: %d",
            animalList.size(), cats, dogs, bigDogs
        ));
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new AnimalShelterGUI());
    }
}
```

---

## Key Concepts Covered

### Abstract Classes

- **abstract keyword**: Creating non-instantiable classes
- **Abstract methods**: Methods without implementation
- **Concrete methods**: Methods with implementation in abstract class
- **Constructor in abstract class**: Called by subclasses
- **Cannot instantiate**: `new Animal()` is illegal
- **Must implement abstract methods**: Subclasses must provide implementation

### Polymorphism

- **Dynamic method dispatch**: Runtime method selection
- **Polymorphic collections**: ArrayList<Parent> holding children
- **Polymorphic parameters**: Methods accepting parent type
- **Override at runtime**: Correct method called based on actual type
- **IS-A relationship**: Cat is-a Animal, Dog is-a Animal

### Method Overloading

- **Same name, different parameters**: Multiple methods with same name
- **Compile-time binding**: Method selected at compile time
- **Parameter types matter**: greets() vs greets(Dog)
- **Not polymorphic**: Requires specific type reference
- **Inheritance of overloads**: Each class can have its own overloads

### Type Operations

- **instanceof operator**: Checking object type at runtime
- **Casting**: Converting parent reference to child reference
- **Type safety**: instanceof before casting
- **Type hierarchy**: Checking most specific types first
- **Reference vs object type**: Variable type vs actual object type

### Collection Operations

- **ArrayList<Type>**: Generic typed collections
- **Polymorphic storage**: Holding different subtypes
- **Grouping by type**: Separating objects by class
- **Counting occurrences**: Using instanceof and size()
- **Type-specific lists**: ArrayList<Cat>, ArrayList<Dog>

### Object-Oriented Design Principles

- **Template method pattern**: Abstract class defines structure
- **Enforce implementation**: Subclasses must implement contract
- **Code reuse**: Common code in abstract parent
- **Extensibility**: Easy to add new animal types
- **Single Responsibility**: Each class has clear purpose

### Java Language Features

- **Enhanced for loop**: Iterating collections
- **Index loop**: Alternative iteration with indices
- **toString() auto-call**: Printing collections
- **@Override annotation**: Verifying method overrides
- **Private fields with inheritance**: Encapsulation maintained

### GUI Programming (Bonus)

- **Capturing System.out**: Redirecting console output
- **ByteArrayOutputStream**: Capturing printed output
- **instanceof in UI**: Filtering and displaying by type
- **Dynamic table updates**: Refreshing after changes
- **Statistics calculation**: Counting by type
- **Modal dialogs**: Showing grouped results
- **Event-driven design**: Button actions triggering operations
