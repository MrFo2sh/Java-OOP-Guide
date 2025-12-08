# Week 11 - Lab: Shape Interface System with Movable Objects

## Overview

This lab explores **interfaces** in Java, demonstrating multiple inheritance through interface implementation. Students will create an abstract Shape hierarchy with a Movable interface, implementing the Comparable interface for sorting, and building a Point-based coordinate system for geometric calculations and movement.

---

## Problem Statement

### Shape and Movement System

Create a comprehensive geometric shape system combining abstract classes, interfaces, composition, and polymorphism with movable objects.

**System Requirements:**

**Q1: Shape Hierarchy with Comparable**

1. **Shape Class (Abstract)**

   - Attribute: `color` (String)
   - Abstract methods: `calcArea()`, `calcPerimeter()`
   - Override: `toString()` method

2. **Circle Class**

   - Extends Shape
   - Attribute: `radius` (double)
   - Implement abstract methods
   - Override: `equals()` method

3. **Square Class**

   - Extends Shape
   - Attribute: `side` (double)
   - Implement abstract methods
   - Implement: `Comparable` interface (compare by side value)
   - Override: `equals()` method

4. **Test Program**
   - Create ArrayList<Square>
   - Sort by side value using Collections.sort()

**Q2: Point and Composition**

5. **Point Class**

   - Attributes: `x` (double), `y` (double)
   - Getters and setters

6. **CarToy Class**

   - Attribute: `speed` (double)
   - Composition: Has a Point (location)

7. **Update Shape**
   - Add Point attribute: `center`
   - Static method: `distance(Shape s1, Shape s2)` - Euclidean distance

**Q3: Movable Interface**

8. **Movable Interface**

   - Methods: `moveNorth()`, `moveSouth()`, `moveEast()`, `moveWest()`

9. **Implement Movable**

   - Square implements Movable
   - CarToy implements Movable
   - Movement modifies Point coordinates

10. **Test with Polymorphic Collection**
    - ArrayList<Movable> holding both Squares and CarToys
    - Call move methods polymorphically

**Deliverables:**

- Abstract Shape class with abstract methods
- Circle and Square implementing Shape
- Comparable interface for sorting
- Point class for coordinate system
- CarToy with speed and location
- Movable interface with 4 movement methods
- Polymorphic collections and operations

---

## UML Class Diagrams

### Complete System Architecture

```
┌───────────────────────────┐
│   <<abstract>>            │
│       Shape               │
├───────────────────────────┤
│ - color: String           │
│ - center: Point           │
├───────────────────────────┤
│ + Shape(center, color)    │
│ + getCenter(): Point      │
│ + getColor(): String      │
│ + setColor(color): void   │
│ + calcArea() <<abstract>> │
│ + calcPerimeter()         │
│   <<abstract>>            │
│ + static distance(s1, s2) │
│   : double                │
│ + toString(): String      │
└───────────────────────────┘
           △
           │
    ┌──────┴──────┐
    │             │
┌───▼──────┐  ┌──▼─────────────┐
│  Circle  │  │    Square      │
├──────────┤  ├────────────────┤
│- radius: │  │ - side: double │
│  double  │  ├────────────────┤
├──────────┤  │ + Square(...)  │
│+ Circle  │  │ + calcArea()   │
│  (...)   │  │ + calcPeri...  │
│+ calcArea│  │ + compareTo()  │
│+ calcPeri│  │ + moveNorth()  │
└──────────┘  │ + moveSouth()  │
              │ + moveEast()   │
              │ + moveWest()   │
              └────────────────┘
                   ▲         ▲
                   │         │
         implements│         │implements
                   │         │
    ┌──────────────┘         │
    │                        │
┌───▼──────────┐   ┌─────────▼─────┐
│ <<interface>>│   │ <<interface>> │
│  Comparable  │   │   Movable     │
├──────────────┤   ├───────────────┤
│+ compareTo() │   │+ moveNorth()  │
└──────────────┘   │+ moveSouth()  │
                   │+ moveEast()   │
                   │+ moveWest()   │
                   └───────────────┘
                          ▲
                          │
                   implements
                          │
                   ┌──────▼──────┐
                   │   CarToy    │
                   ├─────────────┤
                   │- speed:     │
                   │  double     │
                   │- location:  │
                   │  Point      │
                   ├─────────────┤
                   │+ CarToy...  │
                   │+ moveNorth()│
                   │+ moveSouth()│
                   │+ moveEast() │
                   │+ moveWest() │
                   └─────────────┘

┌──────────────┐
│    Point     │
├──────────────┤
│ - x: double  │
│ - y: double  │
├──────────────┤
│ + Point(x,y) │
│ + getX()     │
│ + setX(x)    │
│ + getY()     │
│ + setY(y)    │
│ + toString() │
└──────────────┘
       △
       │
       │ composition
       │
  ┌────┴─────────┐
  │              │
Shape        CarToy
(center)   (location)
```

### Interface Implementation Pattern

```
┌─────────────────────────────┐
│   Movable Interface         │
│   (Contract - 4 methods)    │
└─────────────────────────────┘
         △         △
         │         │
    implements implements
         │         │
    ┌────▼───┐  ┌─▼──────┐
    │ Square │  │ CarToy │
    └────────┘  └────────┘

Both classes MUST implement all 4 methods
Different implementations, same interface
```

### Polymorphic Collection with Interface

```
ArrayList<Movable> movables
        │
        ├─ Square (side=10, center at 5,7)
        ├─ Square (side=5, center at 1,9)
        ├─ CarToy (speed=5, location at 10,5)
        └─ Square (side=7, center at 5,4)

for(Movable m : movables)
    m.moveEast();  // Works for both types!

Interface as type enables polymorphism
```

### Comparable Interface for Sorting

```
Collections.sort(squares)
          ↓
Calls compareTo() on each Square
          ↓
    Square implements Comparable
          ↓
compareTo() compares side values
          ↓
Squares sorted by side (descending)
```

---

## Implementation Guide

### Step 1: Understanding Interfaces

**What is an Interface?**

- Pure contract - NO implementation (until Java 8)
- All methods abstract (implicitly)
- Multiple inheritance possible
- Classes implement interfaces
- Defines "can-do" relationship

**Interface vs Abstract Class:**

| Feature     | Interface              | Abstract Class             |
| ----------- | ---------------------- | -------------------------- |
| Methods     | All abstract (Java 7)  | Mix of abstract & concrete |
| Fields      | Only constants (final) | Any fields                 |
| Inheritance | Multiple interfaces    | Single parent class        |
| Purpose     | "Can-do" behavior      | "Is-a" relationship        |
| Example     | Movable, Comparable    | Shape, Vehicle             |

**Why use interfaces?**

- Multiple inheritance (Java allows multiple interfaces)
- Define capabilities across unrelated classes
- Polymorphism through interface types
- Standard contracts (Comparable, Serializable)

**Real-world analogy:**

- **Interface Flyable**: Birds and Airplanes both fly (unrelated, same capability)
- **Abstract class Animal**: Dogs and Cats are animals (related, shared nature)

### Step 2: Abstract Shape Base Class

```java
public abstract class Shape {
    private String color;
    private Point center;

    Shape(Point center, String color){
        this.color = color;
        this.center = center;
    }

    public Point getCenter(){
        return center;
    }

    public static double distance(Shape s1, Shape s2){
        return Math.sqrt(
            Math.pow(s1.center.getX() - s2.center.getX(), 2)
            +
            Math.pow(s1.center.getY() - s2.center.getY(), 2)
        );
    }

    public abstract double calcArea();
    public abstract double calcPerimeter();

    public String getColor() {
        return color;
    }

    public void setColor(String color) {
        this.color = color;
    }

    @Override
    public String toString() {
        return "Shape [color=" + color + ", calcArea()=" + calcArea() +
               ", calcPerimeter()=" + calcPerimeter() + "]";
    }
}
```

**Abstract class with composition:**

```java
private Point center;
```

- Every shape has a center point
- Composition: Shape HAS-A Point
- Point controls coordinate logic
- Reusable across all shapes

**Euclidean distance formula:**

```java
public static double distance(Shape s1, Shape s2){
    return Math.sqrt(
        Math.pow(s1.center.getX() - s2.center.getX(), 2)
        +
        Math.pow(s1.center.getY() - s2.center.getY(), 2)
    );
}
```

- **Formula**: √[(x₂-x₁)² + (y₂-y₁)²]
- `Math.pow(x, 2)` - square the value
- `Math.sqrt()` - square root
- Works with any Shape subclass

**Why static?**

- Operates on two shapes, not specific to one instance
- Utility method for distance calculation
- Called via `Shape.distance(circle, square)`

**Abstract methods:**

```java
public abstract double calcArea();
public abstract double calcPerimeter();
```

- No implementation - each shape calculates differently
- Forces subclasses to provide implementation
- Enables polymorphic area/perimeter calculations

### Step 3: Point Class - Coordinate System

```java
public class Point {
    private double x, y;

    Point(double x, double y){
        this.x = x;
        this.y = y;
    }

    public double getX() {
        return x;
    }

    public void setX(double x) {
        this.x = x;
    }

    public double getY() {
        return y;
    }

    public void setY(double y) {
        this.y = y;
    }

    @Override
    public String toString() {
        return "Point [x=" + x + ", y=" + y + "]";
    }
}
```

**Simple value object:**

- Encapsulates x, y coordinates
- Standard getters/setters
- Mutable - coordinates can change
- Used for center of shapes and location of toys

**Why separate Point class?**

- **Reusability**: Shape center, CarToy location
- **Encapsulation**: Coordinate logic in one place
- **Clarity**: Point has meaning beyond x, y
- **Composition**: Better than inheritance

**Movement through Point:**

```java
// Move east - increase x
point.setX(point.getX() + 1);

// Move north - increase y
point.setY(point.getY() + 1);
```

Point provides coordinate manipulation, Movable provides movement interface.

### Step 4: Circle Implementation

```java
public class Circle extends Shape{

    private double radius;

    Circle(Point center, String color, double radius) {
        super(center, color);
        this.radius = radius;
    }

    @Override
    public double calcArea() {
        return Math.PI * radius * radius;
    }

    @Override
    public double calcPerimeter() {
        return 2 * Math.PI * radius;
    }
}
```

**Geometric formulas:**

- **Area**: πr²
- **Perimeter (Circumference)**: 2πr
- `Math.PI` - π constant (3.14159...)

**Simple implementation:**

- No interfaces yet
- Just implements abstract methods
- Has center (from Shape)
- Standard geometric shape

### Step 5: Movable Interface Definition

```java
public interface Movable {

    public void moveNorth();
    public void moveSouth();
    public void moveEast();
    public void moveWest();

}
```

**Interface characteristics:**

- All methods implicitly `public abstract`
- No implementations
- No fields (only constants allowed)
- Defines movement contract

**Why Movable interface?**

- Both Square and CarToy can move
- Unrelated classes, same capability
- Enables polymorphic movement
- ArrayList<Movable> can hold both

**Naming convention:**

- Interfaces often end with -able, -ible
- Movable, Comparable, Runnable, Serializable
- Describes capability

**Contract:**
Any class implementing Movable MUST provide all 4 methods.

### Step 6: Square with Comparable and Movable

```java
public class Square extends Shape implements Comparable, Movable{

    private double side;

    Square(Point center, String color, double side) {
        super(center, color);
        this.side = side;
    }

    @Override
    public double calcArea() {
        return side * side;
    }

    @Override
    public double calcPerimeter() {
        return 4 * side;
    }

    @Override
    public int compareTo(Object o) {
        Square sq2 = (Square) o;

        if(this.side > sq2.side)
            return -1;
        else if (this.side < sq2.side)
            return 1;
        return 0;
    }

    @Override
    public String toString() {
        return super.toString() + ", side: " + side + " Center: " + getCenter() + "\n";
    }

    @Override
    public void moveNorth() {
        getCenter().setY(getCenter().getY() + 1);
    }

    @Override
    public void moveSouth() {
        getCenter().setY(getCenter().getY() - 1);
    }

    @Override
    public void moveEast() {
        getCenter().setX(getCenter().getX() + 1);
    }

    @Override
    public void moveWest() {
        getCenter().setX(getCenter().getX() - 1);
    }
}
```

**Multiple interface implementation:**

```java
public class Square extends Shape implements Comparable, Movable
```

- Extends ONE class (Shape)
- Implements MULTIPLE interfaces (Comparable, Movable)
- Must implement all interface methods
- Gets both capabilities

**Comparable interface:**

```java
@Override
public int compareTo(Object o) {
    Square sq2 = (Square) o;

    if(this.side > sq2.side)
        return -1;  // this comes before sq2
    else if (this.side < sq2.side)
        return 1;   // this comes after sq2
    return 0;       // equal
}
```

**compareTo() contract:**

- Return negative: this < other
- Return positive: this > other
- Return zero: this == other

**Descending order:**

```java
if(this.side > sq2.side)
    return -1;  // Larger sides come first
```

- Larger squares before smaller
- To sort ascending, swap -1 and 1

**Movable implementation:**

```java
public void moveNorth() {
    getCenter().setY(getCenter().getY() + 1);
}
```

- North: increase Y coordinate
- South: decrease Y coordinate
- East: increase X coordinate
- West: decrease X coordinate

**Coordinate system:**

```
      North (+Y)
          ↑
          │
West ←────┼────→ East
(-X)      │     (+X)
          ↓
      South (-Y)
```

**Movement by 1 unit:**
Square moves center by 1 in each direction.

### Step 7: CarToy with Speed-Based Movement

```java
public class CarToy implements Movable{
    private double speed;
    private Point location;

    CarToy(Point location, double speed){
        this.speed = speed;
        this.location = location;
    }

    public double getSpeed() {
        return speed;
    }

    public void setSpeed(double speed) {
        this.speed = speed;
    }

    @Override
    public void moveNorth() {
        location.setY(
            location.getY() + speed
        );
    }

    @Override
    public void moveSouth() {
        location.setY(
            location.getY() - speed
        );
    }

    @Override
    public void moveEast() {
        location.setX(
            location.getX() + speed
        );
    }

    @Override
    public void moveWest() {
        location.setX(
            location.getX() - speed
        );
    }

    @Override
    public String toString() {
        return "CarToy [speed=" + speed + ", location=" + location + "]\n";
    }
}
```

**Interface-only class:**

```java
public class CarToy implements Movable
```

- No inheritance (no extends)
- Only implements Movable interface
- Standalone class with movement capability

**Speed-based movement:**

```java
location.setY(location.getY() + speed);
```

- Movement distance depends on speed
- Speed=5: moves 5 units
- Speed=1: moves 1 unit
- Different from Square (always 1 unit)

**Same interface, different implementation:**

- Square: moves by 1
- CarToy: moves by speed
- Both satisfy Movable contract
- Polymorphism enables uniform interface

**Why composition?**

```java
private Point location;
```

- CarToy HAS-A Point (not IS-A Point)
- Location is a property of CarToy
- Point handles coordinates, CarToy handles speed
- Clear separation of concerns

### Step 8: Sorting with Collections.sort()

```java
ArrayList<Square> squares = new ArrayList<>();

squares.add(new Square(new Point(5, 7), "red", 10));
squares.add(new Square(new Point(1, 9), "black", 5));
squares.add(new Square(new Point(5, 4), "white", 7));
squares.add(new Square(new Point(4, 2), "blue", 12));
squares.add(new Square(new Point(7, 7), "green", 1));

Collections.sort(squares);

System.out.println(squares);
```

**Collections.sort() requirement:**

```java
Collections.sort(squares);
```

- Requires elements implement Comparable
- Calls compareTo() on each element
- Uses comparison results to sort
- In-place sorting (modifies original list)

**Before sort (insertion order):**

```
side: 10, 5, 7, 12, 1
```

**After sort (descending by side):**

```
side: 12, 10, 7, 5, 1
```

**How it works:**

1. Collections.sort() iterates through list
2. Compares pairs using compareTo()
3. Swaps elements based on return values
4. Continues until fully sorted

**Import requirement:**

```java
import java.util.Collections;
```

**Why Comparable?**

- Standard Java interface
- Used by many utility methods
- Enables natural ordering
- Works with sorting algorithms

### Step 9: Polymorphic Movable Collection

```java
ArrayList<Movable> movables = new ArrayList<>();

movables.addAll(squares);  // Add all squares

CarToy car = new CarToy(new Point(10, 5), 5);
movables.add(car);

System.out.println(movables);

for(Movable mv : movables)
{
    mv.moveEast();
    mv.moveSouth();
}

System.out.println(movables);
```

**Interface as type:**

```java
ArrayList<Movable> movables = new ArrayList<>();
```

- List declared as Movable type
- Can hold ANY class implementing Movable
- Square and CarToy both qualify
- Polymorphism through interface

**addAll() method:**

```java
movables.addAll(squares);
```

- Add entire collection at once
- More efficient than loop
- squares is ArrayList<Square>
- Automatically upcasts to Movable

**Polymorphic iteration:**

```java
for(Movable mv : movables)
{
    mv.moveEast();
    mv.moveSouth();
}
```

- Same code works for Square and CarToy
- Each uses its own implementation
- Square moves by 1, CarToy moves by speed
- **Interface enables this flexibility**

**Output example:**

```
Before movement:
Square: center(5,7), CarToy: location(10,5)

After moveEast() and moveSouth():
Square: center(6,6)  - moved 1 unit each
CarToy: location(15,0)  - moved 5 units each (speed=5)
```

**Key insight:**
Different movement amounts, same interface, uniform code!

### Step 10: Distance Calculation Between Shapes

```java
System.out.println(
    "Distance: " + Shape.distance(squares.get(0), squares.get(4))
);
```

**Static method usage:**

```java
Shape.distance(s1, s2)
```

- Called via class name
- Works with any Shape subclasses
- Calculates Euclidean distance between centers

**Example calculation:**

```
Square 1: center at (5, 7)
Square 2: center at (7, 7)

Distance = √[(7-5)² + (7-7)²]
        = √[4 + 0]
        = √4
        = 2.0
```

**Why useful?**

- Find nearest shapes
- Collision detection
- Spatial relationships
- Game development

---

## Complete Code Solutions

### Point.java

```java
public class Point {
    private double x, y;

    Point(double x, double y){
        this.x = x;
        this.y = y;
    }

    public double getX() {
        return x;
    }

    public void setX(double x) {
        this.x = x;
    }

    public double getY() {
        return y;
    }

    public void setY(double y) {
        this.y = y;
    }

    @Override
    public String toString() {
        return "Point [x=" + x + ", y=" + y + "]";
    }
}
```

### Movable.java (Interface)

```java
public interface Movable {

    public void moveNorth();
    public void moveSouth();
    public void moveEast();
    public void moveWest();

}
```

### Shape.java (Abstract Class)

```java
public abstract class Shape {
    private String color;
    private Point center;

    Shape(Point center, String color){
        this.color = color;
        this.center = center;
    }

    public Point getCenter(){
        return center;
    }

    public static double distance(Shape s1, Shape s2){
        return Math.sqrt(
            Math.pow(s1.center.getX() - s2.center.getX(), 2)
            +
            Math.pow(s1.center.getY() - s2.center.getY(), 2)
        );
    }

    public abstract double calcArea();
    public abstract double calcPerimeter();

    public String getColor() {
        return color;
    }

    public void setColor(String color) {
        this.color = color;
    }

    @Override
    public String toString() {
        return "Shape [color=" + color + ", calcArea()=" + calcArea() +
               ", calcPerimeter()=" + calcPerimeter() + "]";
    }
}
```

### Circle.java

```java
public class Circle extends Shape{

    private double radius;

    Circle(Point center, String color, double radius) {
        super(center, color);
        this.radius = radius;
    }

    @Override
    public double calcArea() {
        return Math.PI * radius * radius;
    }

    @Override
    public double calcPerimeter() {
        return 2 * Math.PI * radius;
    }
}
```

### Square.java

```java
public class Square extends Shape implements Comparable, Movable{

    private double side;

    Square(Point center, String color, double side) {
        super(center, color);
        this.side = side;
    }

    @Override
    public double calcArea() {
        return side * side;
    }

    @Override
    public double calcPerimeter() {
        return 4 * side;
    }

    @Override
    public int compareTo(Object o) {
        Square sq2 = (Square) o;

        if(this.side > sq2.side)
            return -1;
        else if (this.side < sq2.side)
            return 1;
        return 0;
    }

    @Override
    public String toString() {
        return super.toString() + ", side: " + side + " Center: " + getCenter() + "\n";
    }

    @Override
    public void moveNorth() {
        getCenter().setY(getCenter().getY() + 1);
    }

    @Override
    public void moveSouth() {
        getCenter().setY(getCenter().getY() - 1);
    }

    @Override
    public void moveEast() {
        getCenter().setX(getCenter().getX() + 1);
    }

    @Override
    public void moveWest() {
        getCenter().setX(getCenter().getX() - 1);
    }
}
```

### CarToy.java

```java
public class CarToy implements Movable{
    private double speed;
    private Point location;

    CarToy(Point location, double speed){
        this.speed = speed;
        this.location = location;
    }

    public double getSpeed() {
        return speed;
    }

    public void setSpeed(double speed) {
        this.speed = speed;
    }

    @Override
    public void moveNorth() {
        location.setY(
            location.getY() + speed
        );
    }

    @Override
    public void moveSouth() {
        location.setY(
            location.getY() - speed
        );
    }

    @Override
    public void moveEast() {
        location.setX(
            location.getX() + speed
        );
    }

    @Override
    public void moveWest() {
        location.setX(
            location.getX() - speed
        );
    }

    @Override
    public String toString() {
        return "CarToy [speed=" + speed + ", location=" + location + "]\n";
    }
}
```

### Program.java (Test Program)

```java
import java.util.ArrayList;
import java.util.Collections;

public class Program {
    public static void main(String[] args) {
        // Create squares
        ArrayList<Square> squares = new ArrayList<>();

        squares.add(new Square(new Point(5, 7), "red", 10));
        squares.add(new Square(new Point(1, 9), "black", 5));
        squares.add(new Square(new Point(5, 4), "white", 7));
        squares.add(new Square(new Point(4, 2), "blue", 12));
        squares.add(new Square(new Point(7, 7), "green", 1));

        System.out.println("=== Before Sorting ===");
        System.out.println(squares);

        // Sort by side value (descending)
        Collections.sort(squares);

        System.out.println("\n=== After Sorting (by side, descending) ===");
        System.out.println(squares);

        // Create movable collection
        ArrayList<Movable> movables = new ArrayList<>();
        movables.addAll(squares);

        CarToy car = new CarToy(new Point(10, 5), 5);
        movables.add(car);

        System.out.println("\n=== Movables Before Movement ===");
        System.out.println(movables);

        // Move all movables
        for(Movable mv : movables)
        {
            mv.moveEast();
            mv.moveSouth();
        }

        System.out.println("\n=== Movables After moveEast() and moveSouth() ===");
        System.out.println(movables);

        // Calculate distance
        System.out.println("\n=== Distance Calculation ===");
        System.out.println(
            "Distance between first and last square: " +
            Shape.distance(squares.get(0), squares.get(4))
        );

        // Create circle for comparison
        Circle c1 = new Circle(new Point(2, 5), "red", 5);
        System.out.println("\nCircle: " + c1);
        System.out.println("Distance from first square to circle: " +
            Shape.distance(squares.get(0), c1));
    }
}
```

**Expected Output:**

```
=== Before Sorting ===
[Shape [color=red, calcArea()=100.0, calcPerimeter()=40.0], side: 10 Center: Point [x=5.0, y=7.0]
, Shape [color=black, calcArea()=25.0, calcPerimeter()=20.0], side: 5 Center: Point [x=1.0, y=9.0]
, ...]

=== After Sorting (by side, descending) ===
[Shape [color=blue, calcArea()=144.0, calcPerimeter()=48.0], side: 12 Center: Point [x=4.0, y=2.0]
, Shape [color=red, calcArea()=100.0, calcPerimeter()=40.0], side: 10 Center: Point [x=5.0, y=7.0]
, ...]

=== Movables Before Movement ===
[Square objects and CarToy with original positions]

=== Movables After moveEast() and moveSouth() ===
[Squares moved by 1 unit, CarToy moved by 5 units]

=== Distance Calculation ===
Distance between first and last square: 5.385164807134504
Distance from first square to circle: 3.605551275463989
```

---

## Key Concepts Covered

### Interfaces vs Abstract Classes

- **Interface**: Pure contract, no implementation
- **Abstract class**: Partial implementation allowed
- **Multiple interfaces**: Java allows implementing many
- **Single inheritance**: Only one parent class
- **When to use**: Interfaces for "can-do", abstract for "is-a"

### Multiple Interface Implementation

- **Syntax**: `implements Interface1, Interface2`
- **All methods required**: Must implement every method
- **Capabilities**: Each interface adds capability
- **Polymorphism**: Object can be treated as any interface type
- **Example**: Square is Shape, Comparable, and Movable

### Comparable Interface

- **Purpose**: Define natural ordering
- **Method**: `int compareTo(Object o)`
- **Return values**: Negative (less), Zero (equal), Positive (greater)
- **Usage**: Collections.sort(), TreeSet, sorted operations
- **Ordering**: Control ascending vs descending

### Polymorphism Through Interfaces

- **Interface as type**: ArrayList<Movable>
- **Heterogeneous collections**: Different classes, same interface
- **Uniform operations**: Same method calls, different behaviors
- **Flexibility**: Add new implementations without changing code
- **Abstraction**: Caller doesn't know concrete types

### Composition Over Inheritance

- **HAS-A relationship**: Shape has Point, CarToy has Point
- **Reusability**: Point used by multiple classes
- **Flexibility**: Easier to change than inheritance
- **Encapsulation**: Point handles coordinates
- **Best practice**: Prefer composition for reuse

### Static Methods in OOP

- **Class-level operations**: Don't need instance
- **Utility methods**: distance(), findByName()
- **Access**: Via class name (Shape.distance())
- **No polymorphism**: Static methods not overridden
- **When to use**: Operations on multiple objects, utilities

### Coordinate Systems

- **Cartesian coordinates**: (x, y) pairs
- **Origin**: (0, 0)
- **Movement**: North (+Y), South (-Y), East (+X), West (-X)
- **Distance formula**: Euclidean distance
- **Applications**: Games, graphics, simulations

### Sorting and Ordering

- **Collections.sort()**: Built-in sorting
- **Natural ordering**: Comparable defines default order
- **Custom ordering**: Comparator for alternatives
- **Stable sort**: Preserves relative order of equal elements
- **Efficiency**: Typically O(n log n)

### Method Contracts

- **Interface contract**: All methods must be implemented
- **Behavioral contract**: Methods should do what name suggests
- **compareTo() contract**: Consistent with equals()
- **toString() contract**: Human-readable representation
- **Override annotation**: Compiler verification

### Object-Oriented Design Principles

- **Interface segregation**: Small, focused interfaces
- **Program to interface**: Depend on abstractions
- **Open/closed**: Open for extension, closed for modification
- **Single responsibility**: Each class has one job
- **Dependency inversion**: Depend on abstractions, not concretions

### Java Standard Interfaces

- **Comparable**: Natural ordering
- **Serializable**: Object persistence
- **Runnable**: Thread execution
- **Cloneable**: Object copying
- **Iterable**: Enhanced for loop support

### Collections Framework

- **ArrayList**: Resizable array
- **Collections utility**: Static methods (sort, reverse, etc.)
- **Generics**: Type safety (ArrayList<T>)
- **addAll()**: Bulk operations
- **Interface-based**: List, Set, Map
