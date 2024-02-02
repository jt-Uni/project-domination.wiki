# Coding for requirements

Created by: JJ Zarifa
Created time: February 2, 2024 3:14 PM

**Language development used in the project:** 

The programming language and libraries used in the project

**Programming Language:**

Python

**Libraries:**

***1- tkinter:*** 

Used for creating the graphical user interface (GUI).
random: Used for generating random choices in the AI strategy.
Key Concepts and Components:

***2- Classes:***

**Player:** Represents a player with attributes such as name, color, armies, territories, and whether it's an AI player.
**Territory**: Represents a game territory with attributes like name, continent, owner, armies, and position (x, y).
**RiskGame:** Manages the game state, player turns, attacks, and initializes the game.
**RiskGUI:** Handles the graphical user interface, drawing the game board, and user interactions.

**Game Logic:**

- Players are initialised with territories and armies.
- Territories are assigned to players randomly.
- Attacks are simulated based on simple rules, including territory captures.
- AI player has a basic strategy of attacking a random neighbouring territory.

**GUI Components:**

- **Canvas** :Used to draw the game board and territories on the GUI.
- **Label:** Displays information about the current player.
- **Button**: Allows the player to perform an attack or end their turn.

**User Interaction:**

- Players can perform attacks by clicking the "Attack" button.
- Players can end their turn by clicking the "End Turn" button.

**Game Initialisation:**

- The game is initialised with a specified number of players and a list of territories.
- Players are assigned territories and armies.
Territories are drawn on the GUI.

**AI (Game) Logic:**

The AI (Game) player selects a random territory to attack during its turn.

***SUMMARY***
This code provides a basic structure for a Risk-like game with a graphical interface, player turns, and a simple AI opponent. It serves as a starting point that can be extended and enhanced for more complex gameplay and AI strategies.

**Game set up**

- Minimum 2 players, maximum 6 players (playersNum)
- Initial Army Placement

| Players | Infantry numbers |
| --- | --- |
| 2 | 40 |
| 3 | 35 |
| 4 | 30 |
| 5 | 25 |
| 6 | 20 |
- To choose starting player, all roll die, highest roller goes first and goes clockwise from there
- Place one infantry per territory (any continent), can’t put >1. Ensure all 42 territories have been claimed.
- Once all have been placed, place the remaining infantry on any territory, there is no limit to the number of armies you may place onto a single territory
- To complete set up, shuffle RISK cards, whoever place the first army goes first

**Map**

- 6 continents, 42 territories
- Node structure, like a network.
- Each territory is a node which is numbered
- Each continent consists of territories (nodes)

Nodes will be objects (territories) have attributes:

troops = []

adjacent_territories(nodes)

continent Enum

Ownedby

EXAMPLE

continent: North America

Nodes = [Alaska, Northwest, Alberta,Ontario ,Western US,  Eastern US]

continent: Europe

Nodes = [Iceland, Great Britain, Scandinavia, Western Europe ,Southern Europe, Ukraine]

**Minimum 2 players, maximum 6 players (playersNum)**

- Each player should be it’s own object (eg. Player1, Player2,…, Player6
- Each player object should have the properties (2 player):

int Totalarmycount = 40 

army = [ ]

risk_card_count = 0

**Army**

- Each troop type should be its own object:

Object infantry has properties:

int value = 1

nodeposition = 0

Object cavalry has properties:

int value = 5

nodeposition = 0

Object artillery has properties:

int value = 10

nodeposition = 0