# Week 4 - Lab: Random Class, RGB Colors, and Dice Simulation

## Overview

This lab reinforces understanding of static variables, constants, encapsulation, and the Random class. Students will create a Color class with RGB validation and a PairOfDice class that simulates dice rolling with random values.

---

## Exercise 1: The Color Class

### Problem Statement

Create a `Color` class that represents RGB (Red, Green, Blue) colors with automatic ID assignment and intensity calculation.

**Requirements:**

- Private fields `R`, `G`, `B` for color components (0-255)
- Values cannot be negative or exceed `MAX_VALUE`
- Private constant `MAX_VALUE` = 255 (cannot be changed)
- Private `color_Id` assigned automatically for each color
- Static counter to generate unique IDs
- Getters and setters for all color components
- Method `intensity()` that calculates color intensity
- Override `toString()` method

**Intensity Formula:**

```
Intensity = (R + G + B) / 3
```

**Test Program:**
Create a Color object, call intensity() method, and print the object.

---

## Exercise 2: The PairOfDice Class

### Problem Statement

Design a class that simulates a pair of dice with rolling functionality and automatic counting.

**Requirements:**

- Private fields `die1` and `die2` (values 1-6)
- Static counter tracking total pairs created
- Parameterized constructor `PairOfDice(int die1, int die2)` - creates pair with specific values
- No-arg constructor `PairOfDice()` - creates pair with random values
- Method `roll()` - sets both dice to random values (1-6)
- Method `sum()` - returns the sum of both dice
- Getters and setters for both dice
- Override `toString()` method

**Test Program:**

- Create first pair with die1=3, die2=5
- Create second pair with random values
- Roll both pairs repeatedly until their sums match
- Count and display the number of rolls needed

---

## UML Diagrams

### Color Class Diagram

```
┌────────────────────────────────┐
│           Color                │
├────────────────────────────────┤
│ - R: int                       │
│ - G: int                       │
│ - B: int                       │
│ - id: int                      │
│ - MAX_VALUE: int {final}       │
│ - counter: int {static}        │
├────────────────────────────────┤
│ + Color(r: int, g: int,        │
│   b: int)                      │
│ + getR(): int                  │
│ + setR(r: int): void           │
│ + getG(): int                  │
│ + setG(g: int): void           │
│ + getB(): int                  │
│ + setB(b: int): void           │
│ + getId(): int                 │
│ + intensity(): double          │
│ + toString(): String           │
└────────────────────────────────┘
```

### PairOfDice Class Diagram

```
┌────────────────────────────────┐
│         PairOfDice             │
├────────────────────────────────┤
│ - die1: int                    │
│ - die2: int                    │
│ - counter: int {static}        │
├────────────────────────────────┤
│ + PairOfDice()                 │
│ + PairOfDice(die1: int,        │
│   die2: int)                   │
│ + roll(): void                 │
│ + sum(): int                   │
│ + getDie1(): int               │
│ + setDie1(die1: int): void     │
│ + getDie2(): int               │
│ + setDie2(die2: int): void     │
│ + toString(): String           │
└────────────────────────────────┘
```

---

## Implementation Guide

### Step 1: Understanding RGB Color Model

The RGB color model represents colors using three components:

- **R (Red)**: 0-255
- **G (Green)**: 0-255
- **B (Blue)**: 0-255

**Examples:**

- (255, 0, 0) = Pure Red
- (0, 255, 0) = Pure Green
- (0, 0, 255) = Pure Blue
- (255, 255, 255) = White
- (0, 0, 0) = Black
- (128, 128, 128) = Gray

### Step 2: Color Class - Structure with Constants

```java
public class Color {
    private int R, G, B, id;
    private final int MAX_VALUE = 255;
    private static int counter = 0;
}
```

**Understanding the fields:**

- `R, G, B`: Color components (private for encapsulation)
- `id`: Unique identifier for this color instance
- `MAX_VALUE`: Constant limit for color values (final = unchangeable)
- `counter`: Shared across all Color objects (static)

**Why `final`?**
The maximum RGB value (255) never changes - it's a fundamental constraint of the 8-bit color model.

### Step 3: Color Class - Constructor with Validation

```java
public Color(int r, int g, int b) {
    super();  // Call Object constructor
    R = r;
    G = g;
    B = b;
    id = counter++;  // Assign ID and increment counter
}
```

**Note:** This implementation doesn't validate input. Let's add validation:

```java
public Color(int r, int g, int b) {
    // Validate and clamp values between 0 and MAX_VALUE
    R = Math.max(0, Math.min(r, MAX_VALUE));
    G = Math.max(0, Math.min(g, MAX_VALUE));
    B = Math.max(0, Math.min(b, MAX_VALUE));
    id = counter++;
}
```

**How validation works:**

- `Math.min(r, MAX_VALUE)`: If r > 255, use 255
- `Math.max(0, ...)`: If result < 0, use 0
- Result: Value is always between 0 and 255

### Step 4: Color Class - Getters and Setters

```java
public int getR() {
    return R;
}

public void setR(int r) {
    R = r;  // Should add validation here too
}

public int getG() {
    return G;
}

public void setG(int g) {
    G = g;
}

public int getB() {
    return B;
}

public void setB(int b) {
    B = b;
}

public int getId() {
    return id;  // Usually no setter for ID - it's assigned once
}
```

### Step 5: Color Class - Intensity Calculation

```java
double intensity() {
    return (R + G + B) / 3.0;
}
```

**Important:** Use `3.0` (not `3`) to ensure floating-point division.

**What is intensity?**

- Average of all three color components
- Represents how "bright" the color is
- Ranges from 0 (black) to 255 (white)

**Examples:**

- (0, 0, 0): intensity = 0
- (255, 255, 255): intensity = 255
- (100, 150, 200): intensity = 150

### Step 6: Color Class - toString() Method

```java
@Override
public String toString() {
    return "Color [R=" + R + ", G=" + G + ", B=" + B +
           ", id=" + id + ", intensity()=" + intensity() + "]";
}
```

This provides a readable representation of the Color object.

### Step 7: Understanding the Random Class

The `Random` class generates pseudo-random numbers:

```java
import java.util.Random;

Random rand = new Random();
int dieValue = rand.nextInt(6) + 1;  // Random number 1-6
```

**Breaking down `nextInt(6) + 1`:**

- `nextInt(6)`: Returns 0, 1, 2, 3, 4, or 5
- `+ 1`: Shifts range to 1, 2, 3, 4, 5, or 6 (dice values)

**Why not `nextInt(6+1)`?**
That would give 0-6 (7 possible values), not what we want!

### Step 8: PairOfDice Class - Constructors

```java
public class PairOfDice {
    private int die1, die2;
    private static int counter = 0;

    // Constructor with specific values
    PairOfDice(int die1, int die2) {
        this.die1 = die1;
        this.die2 = die2;
        counter++;
    }

    // Constructor with random values
    PairOfDice() {
        roll();  // Use the roll method to set random values
        counter++;
    }
}
```

**Design pattern:** The no-arg constructor calls `roll()` to avoid code duplication.

### Step 9: PairOfDice Class - roll() Method

```java
void roll() {
    Random rand = new Random();

    die1 = rand.nextInt(6) + 1;
    die2 = rand.nextInt(6) + 1;
}
```

**Better approach:** Create Random once as a field:

```java
private Random rand = new Random();

void roll() {
    die1 = rand.nextInt(6) + 1;
    die2 = rand.nextInt(6) + 1;
}
```

This is more efficient - creating Random objects is relatively expensive.

### Step 10: PairOfDice Class - Helper Methods

```java
int sum() {
    return die1 + die2;
}

int getDie1() {
    return die1;
}

void setDie1(int die1) {
    this.die1 = die1;
}

int getDie2() {
    return die2;
}

void setDie2(int die2) {
    this.die2 = die2;
}

@Override
public String toString() {
    return "PairOfDice [die1=" + die1 + ", die2=" + die2 +
           ", sum()=" + sum() + "]";
}
```

### Step 11: Testing PairOfDice - The Matching Game

```java
public static void main(String[] args) {
    PairOfDice p1 = new PairOfDice(3, 5);  // Start with 3 and 5
    PairOfDice p2 = new PairOfDice();      // Start with random values

    int rollCount = 0;

    while (true) {
        rollCount++;

        p1.roll();
        p2.roll();

        System.out.println(p1 + "\t" + p2);

        if (p1.sum() == p2.sum())
            break;  // Exit when sums match
    }

    System.out.println("Rolls needed: " + rollCount);
}
```

**How this works:**

1. Create two pairs of dice
2. Roll both pairs
3. Display the results
4. Check if sums match
5. If not, repeat
6. Count the number of rolls

---

## Complete Code Solutions

### Color.java

```java
public class Color {
    private int R, G, B, id;
    private final int MAX_VALUE = 255;
    private static int counter = 0;

    public Color(int r, int g, int b) {
        super();
        R = r;
        G = g;
        B = b;
        id = counter++;
    }

    double intensity() {
        return (R + G + B) / 3.0;
    }

    public int getR() {
        return R;
    }

    public void setR(int r) {
        R = r;
    }

    public int getG() {
        return G;
    }

    public void setG(int g) {
        G = g;
    }

    public int getB() {
        return B;
    }

    public void setB(int b) {
        B = b;
    }

    public int getId() {
        return id;
    }

    @Override
    public String toString() {
        return "Color [R=" + R + ", G=" + G + ", B=" + B +
               ", id=" + id + ", intensity()=" + intensity() + "]";
    }
}
```

### ColorTest.java

```java
public class ColorTest {

    public static void main(String[] args) {
        Color color1 = new Color(255, 100, 50);

        System.out.println("Intensity: " + color1.intensity());
        System.out.println(color1);

        // Create more colors to test ID assignment
        Color color2 = new Color(0, 255, 0);
        Color color3 = new Color(0, 0, 255);

        System.out.println("\nAll colors:");
        System.out.println(color1);
        System.out.println(color2);
        System.out.println(color3);
    }
}
```

**Expected Output:**

```
Intensity: 135.0
Color [R=255, G=100, B=50, id=0, intensity()=135.0]

All colors:
Color [R=255, G=100, B=50, id=0, intensity()=135.0]
Color [R=0, G=255, B=0, id=1, intensity()=85.0]
Color [R=0, G=0, B=255, id=2, intensity()=85.0]
```

### PairOfDice.java

```java
import java.util.Random;

public class PairOfDice {
    private int die1, die2;
    private static int counter = 0;

    PairOfDice(int die1, int die2) {
        this.die1 = die1;
        this.die2 = die2;
        counter++;
    }

    PairOfDice() {
        roll();
        counter++;
    }

    int sum() {
        return die1 + die2;
    }

    void roll() {
        Random rand = new Random();

        die1 = rand.nextInt(6) + 1;
        die2 = rand.nextInt(6) + 1;
    }

    void setDie1(int die1) {
        this.die1 = die1;
    }

    void setDie2(int die2) {
        this.die2 = die2;
    }

    int getDie1() {
        return die1;
    }

    int getDie2() {
        return die2;
    }

    @Override
    public String toString() {
        return "PairOfDice [die1=" + die1 + ", die2=" + die2 +
               ", sum()=" + sum() + "]";
    }
}
```

### Example2.java (Dice Test)

```java
public class Example2 {

    public static void main(String[] args) {
        PairOfDice p1 = new PairOfDice(3, 5);
        PairOfDice p2 = new PairOfDice();

        int rollCount = 0;

        while (true) {
            rollCount++;

            p1.roll();
            p2.roll();

            System.out.println(p1 + "\t" + p2);

            if (p1.sum() == p2.sum())
                break;
        }

        System.out.println("Rolls needed: " + rollCount);
        System.out.println("Total pairs created: " + PairOfDice.counter);
    }
}
```

**Expected Output (will vary due to randomness):**

```
PairOfDice [die1=2, die2=4, sum()=6]    PairOfDice [die1=1, die2=3, sum()=4]
PairOfDice [die1=5, die2=1, sum()=6]    PairOfDice [die1=3, die2=2, sum()=5]
PairOfDice [die1=4, die2=3, sum()=7]    PairOfDice [die1=6, die2=1, sum()=7]
Rolls needed: 3
Total pairs created: 2
```

---

## Bonus: Simple GUI Versions

### Color Picker and Intensity Calculator GUI

```java
import javax.swing.*;
import java.awt.*;

public class ColorGUI extends JFrame {
    private JSlider rSlider, gSlider, bSlider;
    private JLabel rLabel, gLabel, bLabel, intensityLabel;
    private JPanel colorPanel;

    public ColorGUI() {
        setTitle("RGB Color Mixer");
        setSize(500, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Control panel
        JPanel controlPanel = new JPanel(new GridLayout(3, 2, 10, 10));
        controlPanel.setBorder(BorderFactory.createTitledBorder("RGB Values"));

        // Red slider
        JPanel redPanel = new JPanel(new BorderLayout());
        rLabel = new JLabel("Red: 128", SwingConstants.CENTER);
        rSlider = new JSlider(0, 255, 128);
        rSlider.addChangeListener(e -> updateColor());
        redPanel.add(rLabel, BorderLayout.NORTH);
        redPanel.add(rSlider, BorderLayout.CENTER);
        controlPanel.add(redPanel);

        // Green slider
        JPanel greenPanel = new JPanel(new BorderLayout());
        gLabel = new JLabel("Green: 128", SwingConstants.CENTER);
        gSlider = new JSlider(0, 255, 128);
        gSlider.addChangeListener(e -> updateColor());
        greenPanel.add(gLabel, BorderLayout.NORTH);
        greenPanel.add(gSlider, BorderLayout.CENTER);
        controlPanel.add(greenPanel);

        // Blue slider
        JPanel bluePanel = new JPanel(new BorderLayout());
        bLabel = new JLabel("Blue: 128", SwingConstants.CENTER);
        bSlider = new JSlider(0, 255, 128);
        bSlider.addChangeListener(e -> updateColor());
        bluePanel.add(bLabel, BorderLayout.NORTH);
        bluePanel.add(bSlider, BorderLayout.CENTER);
        controlPanel.add(bluePanel);

        // Color display panel
        colorPanel = new JPanel();
        colorPanel.setBorder(BorderFactory.createTitledBorder("Color Preview"));
        colorPanel.setPreferredSize(new Dimension(200, 200));

        // Info panel
        JPanel infoPanel = new JPanel(new GridLayout(2, 1));
        intensityLabel = new JLabel("Intensity: 128.00", SwingConstants.CENTER);
        intensityLabel.setFont(new Font("Arial", Font.BOLD, 16));
        infoPanel.add(intensityLabel);

        add(controlPanel, BorderLayout.NORTH);
        add(colorPanel, BorderLayout.CENTER);
        add(infoPanel, BorderLayout.SOUTH);

        updateColor();
        setVisible(true);
    }

    private void updateColor() {
        int r = rSlider.getValue();
        int g = gSlider.getValue();
        int b = bSlider.getValue();

        rLabel.setText("Red: " + r);
        gLabel.setText("Green: " + g);
        bLabel.setText("Blue: " + b);

        Color color = new Color(r, g, b);
        colorPanel.setBackground(new java.awt.Color(r, g, b));

        intensityLabel.setText(String.format("Intensity: %.2f", color.intensity()));
    }

    public static void main(String[] args) {
        new ColorGUI();
    }
}
```

### Dice Rolling Simulator GUI

```java
import javax.swing.*;
import java.awt.*;

public class PairOfDiceGUI extends JFrame {
    private PairOfDice dice1, dice2;
    private JLabel die1Label1, die2Label1, sum1Label;
    private JLabel die1Label2, die2Label2, sum2Label;
    private JLabel statusLabel, rollCountLabel;
    private int rollCount = 0;

    public PairOfDiceGUI() {
        dice1 = new PairOfDice(3, 5);
        dice2 = new PairOfDice();

        setTitle("Dice Rolling Simulator");
        setSize(600, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Dice display panel
        JPanel dicePanel = new JPanel(new GridLayout(1, 2, 20, 10));

        // First pair
        JPanel pair1Panel = new JPanel(new GridLayout(4, 1, 5, 5));
        pair1Panel.setBorder(BorderFactory.createTitledBorder("Pair 1"));
        die1Label1 = new JLabel("Die 1: 3", SwingConstants.CENTER);
        die1Label1.setFont(new Font("Arial", Font.BOLD, 24));
        die2Label1 = new JLabel("Die 2: 5", SwingConstants.CENTER);
        die2Label1.setFont(new Font("Arial", Font.BOLD, 24));
        sum1Label = new JLabel("Sum: 8", SwingConstants.CENTER);
        sum1Label.setFont(new Font("Arial", Font.BOLD, 20));
        sum1Label.setForeground(Color.BLUE);
        pair1Panel.add(die1Label1);
        pair1Panel.add(die2Label1);
        pair1Panel.add(new JLabel(""));
        pair1Panel.add(sum1Label);

        // Second pair
        JPanel pair2Panel = new JPanel(new GridLayout(4, 1, 5, 5));
        pair2Panel.setBorder(BorderFactory.createTitledBorder("Pair 2"));
        die1Label2 = new JLabel("Die 1: ?", SwingConstants.CENTER);
        die1Label2.setFont(new Font("Arial", Font.BOLD, 24));
        die2Label2 = new JLabel("Die 2: ?", SwingConstants.CENTER);
        die2Label2.setFont(new Font("Arial", Font.BOLD, 24));
        sum2Label = new JLabel("Sum: ?", SwingConstants.CENTER);
        sum2Label.setFont(new Font("Arial", Font.BOLD, 20));
        sum2Label.setForeground(Color.BLUE);
        pair2Panel.add(die1Label2);
        pair2Panel.add(die2Label2);
        pair2Panel.add(new JLabel(""));
        pair2Panel.add(sum2Label);

        dicePanel.add(pair1Panel);
        dicePanel.add(pair2Panel);

        // Control panel
        JPanel controlPanel = new JPanel(new FlowLayout());
        JButton rollButton = new JButton("🎲 Roll Dice");
        rollButton.setFont(new Font("Arial", Font.BOLD, 16));
        rollButton.addActionListener(e -> rollDice());

        JButton autoButton = new JButton("⚡ Auto Roll Until Match");
        autoButton.addActionListener(e -> autoRoll());

        JButton resetButton = new JButton("⟲ Reset");
        resetButton.addActionListener(e -> reset());

        controlPanel.add(rollButton);
        controlPanel.add(autoButton);
        controlPanel.add(resetButton);

        // Status panel
        JPanel statusPanel = new JPanel(new GridLayout(2, 1));
        rollCountLabel = new JLabel("Rolls: 0", SwingConstants.CENTER);
        rollCountLabel.setFont(new Font("Arial", Font.PLAIN, 14));
        statusLabel = new JLabel("Click 'Roll Dice' to begin", SwingConstants.CENTER);
        statusLabel.setFont(new Font("Arial", Font.BOLD, 14));
        statusPanel.add(rollCountLabel);
        statusPanel.add(statusLabel);

        add(dicePanel, BorderLayout.CENTER);
        add(controlPanel, BorderLayout.NORTH);
        add(statusPanel, BorderLayout.SOUTH);

        updateDisplay();
        setVisible(true);
    }

    private void rollDice() {
        dice1.roll();
        dice2.roll();
        rollCount++;

        updateDisplay();

        if (dice1.sum() == dice2.sum()) {
            statusLabel.setText("🎉 MATCH! Sums are equal!");
            statusLabel.setForeground(new Color(0, 128, 0));
        } else {
            statusLabel.setText("No match yet - keep rolling!");
            statusLabel.setForeground(Color.BLACK);
        }
    }

    private void autoRoll() {
        rollCount = 0;

        while (dice1.sum() != dice2.sum()) {
            dice1.roll();
            dice2.roll();
            rollCount++;
        }

        updateDisplay();
        statusLabel.setText("🎉 Match found in " + rollCount + " rolls!");
        statusLabel.setForeground(new Color(0, 128, 0));
    }

    private void reset() {
        dice1 = new PairOfDice(3, 5);
        dice2 = new PairOfDice();
        rollCount = 0;
        updateDisplay();
        statusLabel.setText("Reset - Click 'Roll Dice' to begin");
        statusLabel.setForeground(Color.BLACK);
    }

    private void updateDisplay() {
        die1Label1.setText("Die 1: " + dice1.getDie1());
        die2Label1.setText("Die 2: " + dice1.getDie2());
        sum1Label.setText("Sum: " + dice1.sum());

        die1Label2.setText("Die 1: " + dice2.getDie1());
        die2Label2.setText("Die 2: " + dice2.getDie2());
        sum2Label.setText("Sum: " + dice2.sum());

        rollCountLabel.setText("Rolls: " + rollCount);

        // Highlight matching sums
        if (dice1.sum() == dice2.sum()) {
            sum1Label.setForeground(new Color(0, 128, 0));
            sum2Label.setForeground(new Color(0, 128, 0));
        } else {
            sum1Label.setForeground(Color.BLUE);
            sum2Label.setForeground(Color.BLUE);
        }
    }

    public static void main(String[] args) {
        new PairOfDiceGUI();
    }
}
```

---

## Key Concepts Covered

### Object-Oriented Programming

- Encapsulation with private fields
- Static variables for object counting
- Static vs instance members
- Final constants
- Automatic ID assignment
- Constructor overloading
- Method delegation (calling methods from constructors)

### Java Fundamentals

- The Random class
- Generating random numbers in ranges
- Integer vs floating-point division
- The `super()` call
- Post-increment operator (counter++)
- Breaking out of loops
- Validation and boundary checking

### Design Patterns

- Unique ID generation with static counters
- Using methods within constructors to avoid duplication
- Separating calculation logic into methods
- Providing multiple constructors for flexibility

### GUI Programming

- JSlider for range input
- Real-time color preview
- Dynamic label updates
- GridLayout for organized displays
- Auto-rolling simulation
- Visual feedback for matching conditions
- Color-coded status messages

### Random Number Generation

- Creating Random objects
- Understanding `nextInt(bound)`
- Shifting ranges with addition
- When to reuse vs recreate Random instances

### Best Practices

- Use final for constants
- Validate input values
- Avoid code duplication
- Use meaningful variable names
- Provide visual feedback in GUI applications
- Separate concerns (data vs presentation)
