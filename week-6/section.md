# Week 6 - Section: Object Relationships and Composition

## Overview

This section explores relationships between classes, focusing on composition and object collaboration. Students will build a complete football game simulation system that demonstrates how multiple classes work together to model real-world scenarios.

---

## Problem Statement

### Football Game Simulation

Design a program that simulates a football (soccer) game with teams, players, and game mechanics.

**System Requirements:**

The program consists of four classes that work together:

1. **GoalKeeper Class**

   - Attributes: `name`, `number`, `numOfBlocks`
   - Constructor initializes name and number
   - Setters and getters for all attributes
   - Method to increment blocks
   - Override `toString()` method

2. **OutfieldPlayer Class**

   - Attributes: `name`, `number`, `numOfGoals`
   - Constructor initializes name and number
   - Setters and getters for all attributes
   - Method to increment goals
   - Override `toString()` method

3. **Team Class**

   - Attributes: `name`, one `GoalKeeper`, array of 10 `OutfieldPlayer` objects, `numWins`, `numLosses`
   - Constructor initializes team name
   - Setters and getters for all attributes
   - Increment methods for wins and losses
   - Override `toString()` method

4. **Game Class**
   - Attributes: two `Team` objects, `name` (final/constant), `team1Goals`, `team2Goals`
   - Constructor initializes both teams
   - Game name is automatically set to "FirstTeamName vs SecondTeamName"
   - Methods:
     - `team1Goal(OutfieldPlayer)` - records goal for team 1
     - `team2Goal(OutfieldPlayer)` - records goal for team 2
     - `team1Block()` - records block for team 1 goalkeeper
     - `team2Block()` - records block for team 2 goalkeeper
     - `getWinner()` - returns winning team name

**Deliverables:**

- Implement all four classes
- Draw UML class diagram showing relationships
- Write test program demonstrating all functionalities

---

## UML Class Diagrams

### GoalKeeper Class

```
┌─────────────────────────────┐
│       GoalKeeper            │
├─────────────────────────────┤
│ - name: String              │
│ - number: int               │
│ - numOfBlocks: int          │
├─────────────────────────────┤
│ + GoalKeeper(name: String,  │
│   number: int)              │
│ + getName(): String         │
│ + setName(name: String)     │
│ + getNumber(): int          │
│ + setNumber(number: int)    │
│ + getNumberOfBlocks(): int  │
│ + incrementNumOfBlocks()    │
│ + toString(): String        │
└─────────────────────────────┘
```

### OutfieldPlayer Class

```
┌─────────────────────────────┐
│     OutfieldPlayer          │
├─────────────────────────────┤
│ - name: String              │
│ - number: int               │
│ - numOfGoals: int           │
├─────────────────────────────┤
│ + OutfieldPlayer(name: String,│
│   number: int)              │
│ + getName(): String         │
│ + setName(name: String)     │
│ + getNumber(): int          │
│ + setNumber(number: int)    │
│ + getNumberOfGoals(): int   │
│ + incrementNumOfGoals()     │
│ + toString(): String        │
└─────────────────────────────┘
```

### Team Class

```
┌─────────────────────────────┐
│           Team              │
├─────────────────────────────┤
│ - name: String              │
│ - gk: GoalKeeper            │
│ - players: OutfieldPlayer[] │
│ - numWins: int              │
│ - numLosses: int            │
├─────────────────────────────┤
│ + Team(name: String)        │
│ + getName(): String         │
│ + setName(name: String)     │
│ + getGk(): GoalKeeper       │
│ + setGk(gk: GoalKeeper)     │
│ + getPlayers(): OutfieldPlayer[]│
│ + setPlayers(players: OutfieldPlayer[])│
│ + getNumWins(): int         │
│ + getNumLosses(): int       │
│ + incrementNumWins()        │
│ + incrementNumLosses()      │
│ + toString(): String        │
└─────────────────────────────┘
```

### Game Class

```
┌─────────────────────────────┐
│           Game              │
├─────────────────────────────┤
│ - team1: Team               │
│ - team2: Team               │
│ - name: String (final)      │
│ - team1Goals: int           │
│ - team2Goals: int           │
├─────────────────────────────┤
│ + Game(team1: Team,         │
│   team2: Team)              │
│ + team1Goal(player:         │
│   OutfieldPlayer)           │
│ + team2Goal(player:         │
│   OutfieldPlayer)           │
│ + team1Block()              │
│ + team2Block()              │
│ + getWinner(): String       │
│ + getTeam1Goals(): int      │
│ + setTeam1Goals(goals: int) │
│ + getTeam2Goals(): int      │
│ + setTeam2Goals(goals: int) │
└─────────────────────────────┘
```

### Class Relationships Diagram

```
        ┌──────────────┐
        │     Game     │
        └──────────────┘
         │          │
    contains   contains
         │          │
    ┌────▼────┐ ┌──▼─────┐
    │  Team1  │ │  Team2 │
    └─────────┘ └────────┘
         │
    contains
    ┌────┴────────────────┐
    │                     │
┌───▼────────┐    ┌──────▼─────────────┐
│ GoalKeeper │    │ OutfieldPlayer[10] │
└────────────┘    └────────────────────┘
```

---

## Implementation Guide

### Step 1: Understanding Composition

**What is Composition?**
Composition is a "has-a" relationship where one class contains objects of other classes.

Examples in our system:

- A `Team` **has-a** `GoalKeeper`
- A `Team` **has-a** array of `OutfieldPlayer` objects
- A `Game` **has-a** two `Team` objects

**Real-world analogy:**
Think of a car:

- A car **has-a** engine
- A car **has-a** set of wheels
- The car doesn't work without these parts

Similarly, a football team needs players to exist, and a game needs teams to be played.

### Step 2: GoalKeeper Class - Basic Structure

Start with the simplest player type:

```java
public class GoalKeeper {
    private String name;
    private int number;
    private int numOfBlocks;

    public GoalKeeper(String name, int number) {
        this.name = name;
        this.number = number;
        // numOfBlocks starts at 0 by default
    }
}
```

**Why private fields?**

- Encapsulation: Hide internal data
- Control: Only allow access through methods
- Flexibility: Can change internal implementation later

### Step 3: GoalKeeper Class - Getters and Setters

Add methods to access and modify the data:

```java
public String getName() {
    return name;
}

public void setName(String name) {
    this.name = name;
}

public int getNumber() {
    return number;
}

public void setNumber(int number) {
    this.number = number;
}

public int getNumberOfBlocks() {
    return numOfBlocks;
}
```

**Note:** We don't have a `setNumberOfBlocks()` setter. Why?

- Blocks should only be incremented during gameplay
- Direct setting could lead to cheating/errors
- We'll use an increment method instead

### Step 4: GoalKeeper Class - Increment and toString

```java
void incrementNumOfBlocks() {
    numOfBlocks++;
}

public String toString() {
    return "Name: " + name + ", Number: " + number +
           ", numOfBlocks: " + numOfBlocks;
}
```

**Why package-private for increment?**
`void incrementNumOfBlocks()` has no access modifier, making it package-private. This means only classes in the same package (like `Game`) can call it.

**The toString() method:**

- Automatically called when you print an object
- Returns a human-readable string representation
- Very useful for debugging and display

### Step 5: OutfieldPlayer Class - Similar Structure

The OutfieldPlayer is almost identical to GoalKeeper, but tracks goals instead of blocks:

```java
public class OutfieldPlayer {
    private String name;
    private int number;
    private int numOfGoals;

    public OutfieldPlayer(String name, int number) {
        this.name = name;
        this.number = number;
    }

    // Getters and setters (same pattern as GoalKeeper)

    void incrementNumOfGoals() {
        numOfGoals++;
    }

    public String toString() {
        return "Name: " + name + ", Number: " + number +
               ", numOfGoals: " + numOfGoals;
    }
}
```

**Design observation:**
GoalKeeper and OutfieldPlayer are very similar. In a more advanced design, we might create a parent `Player` class that both extend. But for learning purposes, we keep them separate.

### Step 6: Team Class - Composition in Action

Now we create a class that **contains** other objects:

```java
public class Team {
    private String name;
    private GoalKeeper gk;
    private OutfieldPlayer[] players;
    private int numWins;
    private int numLosses;

    public Team(String name) {
        this.name = name;
    }
}
```

**Important points:**

- `gk` is a single GoalKeeper object (one goalkeeper per team)
- `players` is an array of OutfieldPlayer objects (10 outfield players)
- Constructor only sets the team name; players are set later

**Why not initialize players in constructor?**

- Flexibility: Team can be created before players are recruited
- Real-world modeling: Teams exist before signing players
- Allows setting players one by one or as a group

### Step 7: Team Class - Getters, Setters, and Utility Methods

```java
public String getName() {
    return name;
}

public void setName(String name) {
    this.name = name;
}

public GoalKeeper getGk() {
    return gk;
}

public void setGk(GoalKeeper gk) {
    this.gk = gk;
}

public OutfieldPlayer[] getPlayers() {
    return players;
}

public void setPlayers(OutfieldPlayer[] players) {
    this.players = players;
}

public int getNumWins() {
    return numWins;
}

public int getNumLosses() {
    return numLosses;
}

public void incrementNumWins() {
    numWins++;
}

public void incrementNumLosses() {
    numLosses++;
}

@Override
public String toString() {
    return "Team [name=" + name + ", numWins=" + numWins +
           ", numLosses=" + numLosses + "]";
}
```

**The @Override annotation:**

- Tells Java we're overriding a method from a parent class (Object)
- Helps catch typos (if method doesn't exist in parent, compiler errors)
- Good practice for readability

### Step 8: Game Class - The final Keyword

The Game class coordinates everything:

```java
public class Game {
    private Team team1, team2;
    private final String name;
    private int team1Goals, team2Goals;

    public Game(Team team1, Team team2) {
        this.team1 = team1;
        this.team2 = team2;

        name = team1.getName() + " vs " + team2.getName();
    }
}
```

**Understanding `final`:**

- `final String name` means the name cannot be changed after initialization
- Must be set in constructor or at declaration
- Represents a constant value
- Perfect for game name since it shouldn't change during the game

### Step 9: Game Class - Goal and Block Methods

```java
public void team1Goal(OutfieldPlayer player) {
    player.incrementNumOfGoals();
    team1Goals++;
}

public void team2Goal(OutfieldPlayer player) {
    player.incrementNumOfGoals();
    team2Goals++;
}

public void team1Block() {
    team1.getGk().incrementNumOfBlocks();
}

public void team2Block() {
    team2.getGk().incrementNumOfBlocks();
}
```

**Object collaboration:**

- `team1Goal(player)` does TWO things:
  1. Increments the specific player's goal count
  2. Increments the team's total goals
- `team1Block()` accesses the team's goalkeeper through: `team1.getGk()`
- This is method chaining: `team1.getGk().incrementNumOfBlocks()`

### Step 10: Game Class - Determining the Winner

```java
public String getWinner() {
    if (team1Goals > team2Goals) {
        team1.incrementNumWins();
        team2.incrementNumLosses();
        return team1.getName();
    } else if (team1Goals < team2Goals) {
        team2.incrementNumWins();
        team1.incrementNumLosses();
        return team2.getName();
    } else {
        return "Draw";
    }
}
```

**Logic breakdown:**

- Compare goals for both teams
- Winner gets their win count incremented
- Loser gets their loss count incremented
- Return the winner's name (or "Draw")

**Side effect:**
This method modifies the team statistics. It's called when the game ends to finalize results.

### Step 11: Creating the Test Program - Building Teams

```java
public static void main(String[] args) {
    // Create first team
    Team team1 = new Team("Ahly");

    // Create and assign goalkeeper
    GoalKeeper gk1 = new GoalKeeper("Shennawy", 1);
    team1.setGk(gk1);

    // Create array of 10 outfield players
    OutfieldPlayer[] t1Players = new OutfieldPlayer[10];

    for (int i = 0; i < t1Players.length; i++) {
        int number = i + 2;  // Numbers 2-11
        String name = "T1-Player-" + number;
        OutfieldPlayer player = new OutfieldPlayer(name, number);
        t1Players[i] = player;
    }

    team1.setPlayers(t1Players);
}
```

**Why numbers 2-11?**

- Goalkeeper wears #1
- Outfield players traditionally wear #2-#11
- `i + 2` when i=0 gives us 2, when i=9 gives us 11

### Step 12: Test Program - Simulating the Game

```java
// Create second team (same pattern as team1)
Team team2 = new Team("Zamalek");
// ... create goalkeeper and players ...

// Start the game
Game game = new Game(team1, team2);

// Simulate game events
game.team1Goal(team1.getPlayers()[3]);  // Player #5 scores
game.team2Block();                       // Team 2 GK blocks
game.team2Goal(team2.getPlayers()[5]);  // Player #7 scores
game.team1Goal(team1.getPlayers()[3]);  // Player #5 scores again
game.team1Goal(team1.getPlayers()[3]);  // Player #5 hat-trick!

// Game over!
System.out.println("Winner is: " + game.getWinner());
System.out.println("Team 1: " + team1 + ", Goals: " + game.getTeam1Goals());
System.out.println("Team 2: " + team2 + ", Goals: " + game.getTeam2Goals());
```

**Array indexing:**

- `team1.getPlayers()[3]` gets the player at index 3 (4th player)
- This player wears number 5 (because we did `i + 2`)
- Same player scoring multiple times is realistic (hat-trick!)

---

## Complete Code Solutions

### GoalKeeper.java

```java
public class GoalKeeper {
    private String name;
    private int number, numOfBlocks;

    public GoalKeeper(String name, int number) {
        this.name = name;
        this.number = number;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setNumber(int number) {
        this.number = number;
    }

    public String getName() {
        return name;
    }

    public int getNumber() {
        return number;
    }

    public int getNumberOfBlocks() {
        return numOfBlocks;
    }

    void incrementNumOfBlocks() {
        numOfBlocks++;
    }

    public String toString() {
        return "Name: " + name + ", Number: " + number +
               ", numOfBlocks: " + numOfBlocks;
    }
}
```

### OutfieldPlayer.java

```java
public class OutfieldPlayer {
    private String name;
    private int number, numOfGoals;

    public OutfieldPlayer(String name, int number) {
        this.name = name;
        this.number = number;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setNumber(int number) {
        this.number = number;
    }

    public String getName() {
        return name;
    }

    public int getNumber() {
        return number;
    }

    public int getNumberOfGoals() {
        return numOfGoals;
    }

    void incrementNumOfGoals() {
        numOfGoals++;
    }

    public String toString() {
        return "Name: " + name + ", Number: " + number +
               ", numOfGoals: " + numOfGoals;
    }
}
```

### Team.java

```java
public class Team {
    private String name;
    private GoalKeeper gk;
    private OutfieldPlayer[] players;
    private int numWins, numLosses;

    public Team(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public GoalKeeper getGk() {
        return gk;
    }

    public void setGk(GoalKeeper gk) {
        this.gk = gk;
    }

    public OutfieldPlayer[] getPlayers() {
        return players;
    }

    public void setPlayers(OutfieldPlayer[] players) {
        this.players = players;
    }

    public int getNumWins() {
        return numWins;
    }

    public int getNumLosses() {
        return numLosses;
    }

    @Override
    public String toString() {
        return "Team [name=" + name + ", numWins=" + numWins +
               ", numLosses=" + numLosses + "]";
    }

    public void incrementNumWins() {
        numWins++;
    }

    public void incrementNumLosses() {
        numLosses++;
    }
}
```

### Game.java

```java
public class Game {
    private Team team1, team2;
    private final String name;
    private int team1Goals, team2Goals;

    public Game(Team team1, Team team2) {
        this.team1 = team1;
        this.team2 = team2;
        name = team1.getName() + " vs " + team2.getName();
    }

    public void team1Goal(OutfieldPlayer player) {
        player.incrementNumOfGoals();
        team1Goals++;
    }

    public void team2Goal(OutfieldPlayer player) {
        player.incrementNumOfGoals();
        team2Goals++;
    }

    public void team1Block() {
        team1.getGk().incrementNumOfBlocks();
    }

    public void team2Block() {
        team2.getGk().incrementNumOfBlocks();
    }

    public String getWinner() {
        if (team1Goals > team2Goals) {
            team1.incrementNumWins();
            team2.incrementNumLosses();
            return team1.getName();
        } else if (team1Goals < team2Goals) {
            team2.incrementNumWins();
            team1.incrementNumLosses();
            return team2.getName();
        } else {
            return "Draw";
        }
    }

    public int getTeam1Goals() {
        return team1Goals;
    }

    public void setTeam1Goals(int team1Goals) {
        this.team1Goals = team1Goals;
    }

    public int getTeam2Goals() {
        return team2Goals;
    }

    public void setTeam2Goals(int team2Goals) {
        this.team2Goals = team2Goals;
    }
}
```

### Program.java (Test Program)

```java
public class Program {

    public static void main(String[] args) {
        // Create Team 1
        Team team1 = new Team("Ahly");
        GoalKeeper gk1 = new GoalKeeper("Shennawy", 1);
        team1.setGk(gk1);

        OutfieldPlayer[] t1Players = new OutfieldPlayer[10];
        for (int i = 0; i < t1Players.length; i++) {
            int number = i + 2;
            String name = "T1-Player-" + number;
            OutfieldPlayer player = new OutfieldPlayer(name, number);
            t1Players[i] = player;
        }
        team1.setPlayers(t1Players);

        // Create Team 2
        Team team2 = new Team("Zamalek");
        GoalKeeper gk2 = new GoalKeeper("Sobhy", 1);
        team2.setGk(gk2);

        OutfieldPlayer[] t2Players = new OutfieldPlayer[10];
        for (int i = 0; i < t2Players.length; i++) {
            int number = i + 2;
            String name = "T2-Player-" + number;
            OutfieldPlayer player = new OutfieldPlayer(name, number);
            t2Players[i] = player;
        }
        team2.setPlayers(t2Players);

        // Start the game
        Game game = new Game(team1, team2);

        // Simulate game events
        game.team1Goal(team1.getPlayers()[3]);
        game.team2Block();
        game.team2Goal(team2.getPlayers()[5]);
        game.team1Goal(team1.getPlayers()[3]);
        game.team1Goal(team1.getPlayers()[3]);

        // Game over
        System.out.println("Teeet teet teeet\n------------");
        System.out.println("Winner is: " + game.getWinner());
        System.out.println("Team 1: " + team1 + ", Goals: " + game.getTeam1Goals());
        System.out.println("Team 2: " + team2 + ", Goals: " + game.getTeam2Goals());
        System.out.println("------------------------");
        System.out.println("GK1: " + team1.getGk());
        System.out.println("GK2: " + team2.getGk());
        System.out.println("------------------------");
    }
}
```

**Expected Output:**

```
Teeet teet teeet
------------
Winner is: Ahly
Team 1: Team [name=Ahly, numWins=1, numLosses=0], Goals: 3
Team 2: Team [name=Zamalek, numWins=0, numLosses=1], Goals: 1
------------------------
GK1: Name: Shennawy, Number: 1, numOfBlocks: 0
GK2: Name: Sobhy, Number: 1, numOfBlocks: 1
------------------------
```

---

## Bonus: Simple GUI Version

### Football Game Simulator GUI

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class FootballGameGUI extends JFrame {
    private Team team1, team2;
    private Game game;
    private JLabel scoreLabel, statusLabel;
    private JTextArea eventLog;
    private JComboBox<String> team1PlayerCombo, team2PlayerCombo;

    public FootballGameGUI() {
        setTitle("Football Game Simulator");
        setSize(700, 500);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        initializeTeams();

        // Top panel - scores
        JPanel scorePanel = new JPanel(new GridLayout(2, 1));
        scorePanel.setBorder(BorderFactory.createTitledBorder("Match Score"));

        scoreLabel = new JLabel(game.getTeam1Goals() + " - " + game.getTeam2Goals(),
                               SwingConstants.CENTER);
        scoreLabel.setFont(new Font("Arial", Font.BOLD, 36));

        statusLabel = new JLabel(team1.getName() + " vs " + team2.getName(),
                                SwingConstants.CENTER);
        statusLabel.setFont(new Font("Arial", Font.PLAIN, 16));

        scorePanel.add(scoreLabel);
        scorePanel.add(statusLabel);

        // Center panel - controls
        JPanel controlPanel = new JPanel(new GridLayout(2, 1, 10, 10));
        controlPanel.setBorder(BorderFactory.createTitledBorder("Game Controls"));

        // Team 1 controls
        JPanel team1Panel = new JPanel(new FlowLayout());
        team1Panel.add(new JLabel(team1.getName() + ":"));
        team1PlayerCombo = new JComboBox<>();
        for (int i = 0; i < team1.getPlayers().length; i++) {
            team1PlayerCombo.addItem(team1.getPlayers()[i].getName());
        }
        team1Panel.add(team1PlayerCombo);

        JButton team1GoalBtn = new JButton("Goal!");
        team1GoalBtn.addActionListener(e -> recordGoal(1));
        team1Panel.add(team1GoalBtn);

        JButton team1BlockBtn = new JButton("GK Block");
        team1BlockBtn.addActionListener(e -> recordBlock(1));
        team1Panel.add(team1BlockBtn);

        // Team 2 controls
        JPanel team2Panel = new JPanel(new FlowLayout());
        team2Panel.add(new JLabel(team2.getName() + ":"));
        team2PlayerCombo = new JComboBox<>();
        for (int i = 0; i < team2.getPlayers().length; i++) {
            team2PlayerCombo.addItem(team2.getPlayers()[i].getName());
        }
        team2Panel.add(team2PlayerCombo);

        JButton team2GoalBtn = new JButton("Goal!");
        team2GoalBtn.addActionListener(e -> recordGoal(2));
        team2Panel.add(team2GoalBtn);

        JButton team2BlockBtn = new JButton("GK Block");
        team2BlockBtn.addActionListener(e -> recordBlock(2));
        team2Panel.add(team2BlockBtn);

        controlPanel.add(team1Panel);
        controlPanel.add(team2Panel);

        // Bottom panel - event log
        JPanel logPanel = new JPanel(new BorderLayout());
        logPanel.setBorder(BorderFactory.createTitledBorder("Match Events"));
        eventLog = new JTextArea();
        eventLog.setEditable(false);
        eventLog.setFont(new Font("Monospaced", Font.PLAIN, 12));
        JScrollPane scrollPane = new JScrollPane(eventLog);
        logPanel.add(scrollPane, BorderLayout.CENTER);

        JButton endGameBtn = new JButton("End Game");
        endGameBtn.addActionListener(e -> endGame());
        logPanel.add(endGameBtn, BorderLayout.SOUTH);

        add(scorePanel, BorderLayout.NORTH);
        add(controlPanel, BorderLayout.CENTER);
        add(logPanel, BorderLayout.SOUTH);

        logEvent("Match started: " + team1.getName() + " vs " + team2.getName());

        setVisible(true);
    }

    private void initializeTeams() {
        team1 = new Team("Real Madrid");
        GoalKeeper gk1 = new GoalKeeper("Courtois", 1);
        team1.setGk(gk1);
        OutfieldPlayer[] t1Players = new OutfieldPlayer[10];
        for (int i = 0; i < 10; i++) {
            t1Players[i] = new OutfieldPlayer("Player " + (i + 2), i + 2);
        }
        team1.setPlayers(t1Players);

        team2 = new Team("Barcelona");
        GoalKeeper gk2 = new GoalKeeper("Ter Stegen", 1);
        team2.setGk(gk2);
        OutfieldPlayer[] t2Players = new OutfieldPlayer[10];
        for (int i = 0; i < 10; i++) {
            t2Players[i] = new OutfieldPlayer("Player " + (i + 2), i + 2);
        }
        team2.setPlayers(t2Players);

        game = new Game(team1, team2);
    }

    private void recordGoal(int teamNum) {
        if (teamNum == 1) {
            int playerIndex = team1PlayerCombo.getSelectedIndex();
            OutfieldPlayer scorer = team1.getPlayers()[playerIndex];
            game.team1Goal(scorer);
            logEvent("⚽ GOAL! " + team1.getName() + " - " + scorer.getName() +
                    " scores! (Total: " + scorer.getNumberOfGoals() + ")");
        } else {
            int playerIndex = team2PlayerCombo.getSelectedIndex();
            OutfieldPlayer scorer = team2.getPlayers()[playerIndex];
            game.team2Goal(scorer);
            logEvent("⚽ GOAL! " + team2.getName() + " - " + scorer.getName() +
                    " scores! (Total: " + scorer.getNumberOfGoals() + ")");
        }
        updateScore();
    }

    private void recordBlock(int teamNum) {
        if (teamNum == 1) {
            game.team1Block();
            logEvent("🧤 SAVE! " + team1.getGk().getName() + " blocks the shot! (Total blocks: " +
                    team1.getGk().getNumberOfBlocks() + ")");
        } else {
            game.team2Block();
            logEvent("🧤 SAVE! " + team2.getGk().getName() + " blocks the shot! (Total blocks: " +
                    team2.getGk().getNumberOfBlocks() + ")");
        }
    }

    private void updateScore() {
        scoreLabel.setText(game.getTeam1Goals() + " - " + game.getTeam2Goals());
    }

    private void logEvent(String event) {
        eventLog.append(event + "\n");
        eventLog.setCaretPosition(eventLog.getDocument().getLength());
    }

    private void endGame() {
        String winner = game.getWinner();
        logEvent("\n═══════════════════════════════");
        logEvent("MATCH ENDED!");
        logEvent("Winner: " + winner);
        logEvent("Final Score: " + game.getTeam1Goals() + " - " + game.getTeam2Goals());
        logEvent(team1.toString());
        logEvent(team2.toString());
        logEvent("═══════════════════════════════");

        JOptionPane.showMessageDialog(this,
            "Match Ended!\nWinner: " + winner +
            "\nFinal Score: " + game.getTeam1Goals() + " - " + game.getTeam2Goals(),
            "Game Over",
            JOptionPane.INFORMATION_MESSAGE);
    }

    public static void main(String[] args) {
        new FootballGameGUI();
    }
}
```

### Enhanced Match Statistics GUI

```java
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;

public class MatchStatsGUI extends JFrame {
    private Team team1, team2;
    private Game game;
    private JTable statsTable;
    private DefaultTableModel tableModel;

    public MatchStatsGUI() {
        setTitle("Match Statistics Viewer");
        setSize(800, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        initializeTeams();
        simulateMatch();

        // Top panel - match info
        JPanel infoPanel = new JPanel(new GridLayout(3, 1));
        infoPanel.setBorder(BorderFactory.createTitledBorder("Match Information"));

        JLabel matchLabel = new JLabel(team1.getName() + " vs " + team2.getName(),
                                       SwingConstants.CENTER);
        matchLabel.setFont(new Font("Arial", Font.BOLD, 18));

        JLabel scoreLabel = new JLabel("Score: " + game.getTeam1Goals() + " - " +
                                      game.getTeam2Goals(), SwingConstants.CENTER);
        scoreLabel.setFont(new Font("Arial", Font.PLAIN, 24));

        JLabel winnerLabel = new JLabel("Winner: " + game.getWinner(),
                                       SwingConstants.CENTER);
        winnerLabel.setFont(new Font("Arial", Font.BOLD, 16));
        if (!game.getWinner().equals("Draw")) {
            winnerLabel.setForeground(new Color(0, 128, 0));
        }

        infoPanel.add(matchLabel);
        infoPanel.add(scoreLabel);
        infoPanel.add(winnerLabel);

        // Center panel - player statistics table
        String[] columns = {"Team", "Player", "Number", "Goals"};
        tableModel = new DefaultTableModel(columns, 0);
        statsTable = new JTable(tableModel);
        statsTable.setFont(new Font("Monospaced", Font.PLAIN, 12));

        updateTable();

        JScrollPane scrollPane = new JScrollPane(statsTable);
        scrollPane.setBorder(BorderFactory.createTitledBorder("Player Statistics"));

        // Bottom panel - goalkeeper stats
        JPanel gkPanel = new JPanel(new GridLayout(1, 2, 10, 10));
        gkPanel.setBorder(BorderFactory.createTitledBorder("Goalkeeper Statistics"));

        JTextArea gk1Area = new JTextArea();
        gk1Area.setEditable(false);
        gk1Area.setText(String.format("%s\n%s\nBlocks: %d",
                       team1.getName(), team1.getGk().getName(),
                       team1.getGk().getNumberOfBlocks()));
        gk1Area.setFont(new Font("Monospaced", Font.PLAIN, 14));

        JTextArea gk2Area = new JTextArea();
        gk2Area.setEditable(false);
        gk2Area.setText(String.format("%s\n%s\nBlocks: %d",
                       team2.getName(), team2.getGk().getName(),
                       team2.getGk().getNumberOfBlocks()));
        gk2Area.setFont(new Font("Monospaced", Font.PLAIN, 14));

        gkPanel.add(new JScrollPane(gk1Area));
        gkPanel.add(new JScrollPane(gk2Area));

        add(infoPanel, BorderLayout.NORTH);
        add(scrollPane, BorderLayout.CENTER);
        add(gkPanel, BorderLayout.SOUTH);

        setVisible(true);
    }

    private void initializeTeams() {
        team1 = new Team("Manchester United");
        team1.setGk(new GoalKeeper("De Gea", 1));
        OutfieldPlayer[] t1Players = new OutfieldPlayer[10];
        String[] t1Names = {"Dalot", "Varane", "Martinez", "Shaw", "Casemiro",
                           "Eriksen", "Fernandes", "Antony", "Rashford", "Sancho"};
        for (int i = 0; i < 10; i++) {
            t1Players[i] = new OutfieldPlayer(t1Names[i], i + 2);
        }
        team1.setPlayers(t1Players);

        team2 = new Team("Liverpool");
        team2.setGk(new GoalKeeper("Alisson", 1));
        OutfieldPlayer[] t2Players = new OutfieldPlayer[10];
        String[] t2Names = {"Alexander-Arnold", "Konate", "Van Dijk", "Robertson",
                           "Fabinho", "Henderson", "Thiago", "Salah", "Nunez", "Diaz"};
        for (int i = 0; i < 10; i++) {
            t2Players[i] = new OutfieldPlayer(t2Names[i], i + 2);
        }
        team2.setPlayers(t2Players);

        game = new Game(team1, team2);
    }

    private void simulateMatch() {
        // Simulate some goals
        game.team1Goal(team1.getPlayers()[8]); // Rashford scores
        game.team2Block();
        game.team2Goal(team2.getPlayers()[7]); // Salah scores
        game.team1Goal(team1.getPlayers()[8]); // Rashford scores again
        game.team1Block();
        game.team2Goal(team2.getPlayers()[8]); // Nunez scores
        game.team1Goal(team1.getPlayers()[6]); // Fernandes scores

        game.getWinner(); // Finalize the game
    }

    private void updateTable() {
        tableModel.setRowCount(0);

        // Add team 1 players
        for (OutfieldPlayer p : team1.getPlayers()) {
            tableModel.addRow(new Object[]{
                team1.getName(), p.getName(), p.getNumber(), p.getNumberOfGoals()
            });
        }

        // Add team 2 players
        for (OutfieldPlayer p : team2.getPlayers()) {
            tableModel.addRow(new Object[]{
                team2.getName(), p.getName(), p.getNumber(), p.getNumberOfGoals()
            });
        }
    }

    public static void main(String[] args) {
        new MatchStatsGUI();
    }
}
```

---

## Key Concepts Covered

### Object-Oriented Programming

- **Composition**: "has-a" relationships between classes
- **Encapsulation**: Private fields with public accessors
- **Object collaboration**: Objects working together
- **Method chaining**: Calling methods on returned objects
- **The `final` keyword**: Creating constants

### Class Design

- Constructor design and initialization
- Getters and setters (accessors and mutators)
- Package-private methods for controlled access
- The `@Override` annotation
- toString() method for object representation

### Java Concepts

- Arrays of objects
- Object references and relationships
- Multiple object instantiation
- Access modifiers (public, private, package-private)
- Constants with `final`

### Software Design Patterns

- Separation of concerns (each class has one responsibility)
- Data hiding and encapsulation
- Behavior delegation (Game delegates to Team and Player)
- State management (tracking scores, wins, losses)

### GUI Programming

- Complex layouts with nested panels
- JComboBox for selections
- JTable and DefaultTableModel for tabular data
- Event-driven programming
- Real-time updates and display
- ScrollPane for large content
- Custom event logging
- Modal dialogs with JOptionPane

### Real-World Modeling

- Translating real-world entities to classes
- Modeling relationships and interactions
- Simulating complex systems
- Managing state across multiple objects
- Event tracking and history
