# Documentation Instructions for OOP Labs Guide

## Project Overview

This repository contains comprehensive educational materials for an Object-Oriented Programming (OOP) course taught in Java. The materials are organized by week and include both **sections** (lecture materials) and **labs** (practical exercises).

---

## Directory Structure

```
oop-labs-guide/
├── instructions.md (this file)
├── week-1/
│   ├── section.md
│   └── lab.md
├── week-2/
│   ├── section.md
│   └── lab.md
├── week-3/
│   ├── section.md
│   └── lab.md
... (continues for all weeks)
```

### Naming Convention

- **Sections**: Content from folders named `week-X-4th` or `week-X-Fourth`
- **Labs**: Content from folders named `week-X-9th` or `week-X-ninth`

---

## Source Material Mapping

The original materials are located in the parent directory with the following structure:

| Original Folder | Maps To            | Type    |
| --------------- | ------------------ | ------- |
| week-1-Fourth   | week-1/section.md  | Section |
| week-1-9th      | week-1/lab.md      | Lab     |
| week-2-4th      | week-2/section.md  | Section |
| week-2-9th      | week-2/lab.md      | Lab     |
| week-3-4th      | week-3/section.md  | Section |
| week-3-5th-6th  | week-3/lab.md      | Lab     |
| week-4-4th      | week-4/section.md  | Section |
| week-4-9th      | week-4/lab.md      | Lab     |
| week-5-4th      | week-5/section.md  | Section |
| week-5-9th      | week-5/lab.md      | Lab     |
| week-6-4th      | week-6/section.md  | Section |
| week-8-4th      | week-8/section.md  | Section |
| week-8-9th      | week-8/lab.md      | Lab     |
| week-9-4th      | week-9/section.md  | Section |
| week-9-9th      | week-9/lab.md      | Lab     |
| week-10-4th     | week-10/section.md | Section |
| week-10-9th     | week-10/lab.md     | Lab     |
| week-11-4th     | week-11/section.md | Section |
| week-11-9th     | week-11/lab.md     | Lab     |

---

## Standard Documentation Structure

**Use `week-3/lab.md` as the reference template for all documentation.**

### Required Sections (In Order)

#### 1. Title and Overview

```markdown
# Week X - [Section/Lab]: [Topic Name]

## Overview

[Brief description of what this week covers - 2-3 sentences]
```

#### 2. Problem Statement(s)

For each exercise in the week:

```markdown
## Exercise [Number]: [Exercise Title]

### Problem Statement

[Clear description of what needs to be built]

**Requirements:**

- Bullet point list of specific requirements
- Include formulas if applicable
- Mention any special conditions

**Sample Run:** (if applicable)
```

[Show expected input/output]

```

```

#### 3. UML Diagrams

```markdown
## UML Diagram[s]

### [ClassName] Class Diagram
```

[ASCII or structured UML diagram showing:

- Class name
- Data fields with types
- Methods with parameters and return types]

```

```

**Format:**

```
┌─────────────────────────┐
│      ClassName          │
├─────────────────────────┤
│ - field1: type          │
│ - field2: type          │
├─────────────────────────┤
│ + Constructor(params)   │
│ + method1(): returnType │
└─────────────────────────┘
```

#### 4. Implementation Guide

````markdown
## Implementation Guide

### Step 1: [Concept/Setup Title]

[Explain the concept or what this step does]

```java
// Code snippet for this step
```
````

[Detailed explanation of the code, why it works this way, any gotchas]

````

**Key Points for Implementation Steps:**
- Start with foundational concepts (e.g., "Understanding Classes and Objects")
- Progress logically through the implementation
- Include code snippets for each step
- Explain WHY, not just WHAT
- Use analogies and real-world examples
- Highlight common mistakes or important notes
- Show progressive building (don't jump to complete solution)
- Number steps sequentially (Step 1, Step 2, etc.)
- Each step should build on previous steps

**Example Step Format:**
```markdown
### Step 4: [ClassName] - [Specific Feature]

[Brief introduction to what we're adding]

```java
// Code showing just this feature
````

**Explanation:**

- [Point 1 about the code]
- [Point 2 about the code]

**Why [specific choice]?**
[Deeper explanation of design decision or Java concept]

````

#### 5. Complete Code Solutions
```markdown
## Complete Code Solutions

### ClassName.java
```java
[Full, working code with comments]
````

### TestProgram.java

```java
[Full test program]
```

**Expected Output:**

```
[Show what the program outputs]
```

````

Include ALL files needed to run the program.

#### 6. Bonus: Simple GUI Version
```markdown
## Bonus: Simple GUI Version

### [FeatureName] GUI

```java
import javax.swing.*;
import java.awt.*;

[Complete GUI implementation]
````

````

**GUI Requirements:**
- Must be simple and beginner-friendly
- Use Swing components (JFrame, JTextField, JLabel, JButton, etc.)
- Include event handling
- Show practical application of the console code
- Optionally include enhanced versions (multiple features, validation, etc.)

**GUI Components to Include:**
- Basic version showing core functionality
- Optional: Enhanced version with additional features (lists, statistics, etc.)
- Comment explaining key GUI concepts

#### 7. Discussion Section (When Applicable)
```markdown
## Discussion: [Topic]

[Compare different approaches, explain design decisions, or discuss alternative implementations]

### Approach 1: [Name]
**Advantages:**
- ✓ [Pro 1]
- ✓ [Pro 2]

**Disadvantages:**
- ✗ [Con 1]
- ✗ [Con 2]

### Best Practice
[When to use which approach]
````

#### 8. Key Concepts Covered

```markdown
## Key Concepts Covered

### [Category 1]

- Concept 1
- Concept 2

### [Category 2]

- Concept 1
- Concept 2

[Continue for all major categories: OOP, Java Fundamentals, GUI, Best Practices, etc.]
```

---

## Content Guidelines

### Tone and Style

- **Audience**: Students learning programming, assume beginner level
- **Style**: Clear, educational, encouraging
- **Voice**: Professional but approachable
- **Explain concepts** rather than just showing code
- Use **real-world analogies** to explain abstract concepts
- **Don't mention** "beginner" or "simple" explicitly - maintain professionalism

### Code Standards

- All code must be **complete and runnable**
- Include necessary **import statements**
- Use **clear variable names**
- Add **comments** for complex logic
- Follow **Java naming conventions**
- Include **`sc.close()`** for Scanner objects
- Handle **basic error cases** in GUI versions

### Educational Elements

1. **Progressive Learning**: Build concepts step by step
2. **Explanations**: Don't just show code, explain WHY
3. **Common Pitfalls**: Highlight typical mistakes (e.g., integer division)
4. **Best Practices**: Show proper Java conventions
5. **Practical Application**: GUI bonus shows real-world usage

### Required Explanations

When introducing concepts, explain:

- **What** it is (definition)
- **Why** we use it (purpose)
- **How** it works (mechanism)
- **When** to use it (context)

Example:

```markdown
**The `this` keyword**: Refers to the current object. We use `this.symbol` to distinguish
the instance variable from the parameter `symbol`. Without `this`, Java wouldn't know
which variable you're referring to.
```

---

## Content Extraction Rules

### From Original Files

1. **Read `.txt` files** in source folders for requirements
2. **Read `.java` files** in `src/` folders for implementations
3. **Ignore** college headers, course codes, etc.
4. **Extract** only the problem statements and requirements
5. **Clean up** formatting and make consistent

### Creating UML Diagrams

- **If UML exists**: Extract and format it
- **If UML is missing**: Create it by analyzing the code:
  - List all data fields with types
  - List all constructors with parameters
  - List all methods with return types
  - Use proper UML notation (- for private, + for public)

### Creating Implementation Steps

- **Analyze the code**: Break it into logical steps
- **Order matters**: Start with basics, build to complete
- **One concept per step**: Don't overwhelm
- **Explain the journey**: Show how to think through the problem

---

## Special Cases

### Multiple Exercises in One Week

If a week has multiple exercises:

```markdown
## Exercise 1: [Title]

[Full exercise with problem, implementation, code]

---

## Exercise 2: [Title]

[Full exercise with problem, implementation, code]
```

### Missing Files

- If no lab exists for a week, only create `section.md`
- If code is incomplete, note it and provide a complete version
- If requirements are unclear, infer from the code

### Week 7

Note: Week 7 does not exist in the source materials (skip it)

---

## Quality Checklist

Before considering a documentation file complete, verify:

- [ ] Title follows format: "Week X - [Section/Lab]: [Topic]"
- [ ] Overview is clear and concise (2-3 sentences)
- [ ] All exercises have clear problem statements
- [ ] Requirements are in bullet point format
- [ ] UML diagrams are present and properly formatted
- [ ] Implementation guide has 5+ steps
- [ ] Each step has code + explanation
- [ ] Complete code solutions are provided
- [ ] Expected output is shown
- [ ] GUI bonus section is included
- [ ] GUI code is complete and runnable
- [ ] Key concepts section lists all major topics
- [ ] No college headers or course codes included
- [ ] Code follows Java conventions
- [ ] All Scanner objects are closed
- [ ] Explanations use analogies where helpful
- [ ] Common mistakes are highlighted

---

## Example Flow

### For Week 3 Lab (Reference Implementation)

1. **Title**: "Week 3 - Lab: Building a Student Class"
2. **Overview**: Brief introduction to the exercise
3. **Problem Statement**: Student GPA calculator requirements
4. **UML Diagram**: Student class structure
5. **Implementation Steps**:
   - Step 1: Understanding the Problem
   - Step 2: Creating data fields
   - Step 3: Constructor
   - Step 4: calculateGPA method
   - Step 5: Test program
   - Step 6: Alternative approaches
   - Step 7: Enhanced version
6. **Complete Code**: Student.java, Example1.java, enhanced version
7. **GUI Bonus**: Basic GUI, Manager GUI with multiple students
8. **Discussion**: Return vs. Set methods
9. **Key Concepts**: OOP, Java fundamentals, GUI, design patterns

---

## Automation Notes

When generating documentation programmatically:

1. **Read requirements** from `[folder]/section.txt` or `[folder]/lab.txt`
2. **Read code** from `[folder]/src/*.java`
3. **Map folder name** to week number and type
4. **Follow structure** exactly as shown in `week-3/lab.md`
5. **Generate UML** from code if not present in requirements
6. **Create implementation steps** by analyzing code progression
7. **Write GUI version** that demonstrates the console application
8. **List concepts** based on what's actually taught in the code

---

## Success Criteria

A documentation file is successful when:

- A student can follow it from start to finish
- Each step makes sense in isolation
- The final code runs without errors
- The GUI provides a visual understanding
- The student understands WHY, not just WHAT
- Common mistakes are preemptively addressed
- The progression feels natural and not rushed

---

## Maintenance

When updating documentation:

- Keep the structure consistent across all weeks
- Update this instructions.md if structure changes
- Reference week-3/lab.md as the gold standard
- Ensure all code examples remain tested and working
- Update outdated Java syntax or best practices
- Keep explanations relevant to current Java versions
