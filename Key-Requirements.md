# Key Requirements

Created by: Rafik deboub
Created time: February 2, 2024 12:56 PM

**Equipment**

- Game board (map)
- 5 dice (2 white, one red)
- Deck of cards (56 RISK cards)
- 6 Sets of armies (Each different colours)

| Army | Worth in ‘Army’ |
| --- | --- |
| Infantry | 1 |
| Cavalry | 5 |
| Artillery | 10 |

**Game set up:**

- Minimum 2 players, maximum 6 players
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

**Game Mechanics:**

**Each turn has 3 main steps:** 

- **Getting and placing new armies:**
    - A minimum of 3 infantry will be allocated to each player on each turn, however, it is worked out by dividing the number of territories by 3. The modulus operator will be used to work this out (rounding down).
    - In addition to this, at the beginning of your turn you will receive armies for each continent you control. The number you will receive will be displayed on the map.
- **Attacking:**
    - You may only attack a territory that’s adjacent or connected by a line as demonstrated below
    
    ![Untitled](Key%20Requirements%207c39202c9e214bceb8a6a0c6063663e6/Untitled.png)
    
    - You must always have atleast two armies in the territory you’re attacking from
    - You can attack as many times as you would like, or shift your attack from one territory to another
    - To attack, declare the territory you’re attacking and where the attack is from
    - The attacker will role a **RED** dice (1-3), the attacker must have at least 1 more armies in the territory than the amount of dice intended to role. e.g if the attacker intends to role 2 dice, they must have 3 armies in the territory
    - The defender will either role 1 or 2 **WHITE** dice. To roll 2 dice, the defender must have at least 2 armies on the territory under attack
    - To decide a battle, compare highest die each of you rolled. If the attackers is higher, the defender loses one army from the territory under attack, if the defenders is higher, the attacker loses one from the territory attacking. In the case of a tie, defender wins.  Take the example below.
    
    ![Untitled](Key%20Requirements%207c39202c9e214bceb8a6a0c6063663e6/Untitled%201.png)
    

- **Fortifying:**
    - No matter what you’ve done on your turn, you may, if you wish, end your turn by fortifying your position
    - To fortify your position, move as many armies as you’d like from one (and only one) of your territories into one (and only one) of your adjacent territories
    - When moving armies, you must leave at least one army behind.

**Winning:**

To win, you must eliminate every opponent by capturing all 42 territories on the board.

**Risk cards:**

- At the end of your turn where you have captured at least one territory , you will earn one and only one RISK card. The goal of risk cards is to is to collect sets of 3 cards in any of the following combinations:

![Untitled](Key%20Requirements%207c39202c9e214bceb8a6a0c6063663e6/Untitled%202.png)

- If you have collected a set of 3 RISK cards, you may turn them in at the beginning of your next turn, or you may wait. But if you have 5 or 6 cards at the beginning of your turn, you must trade in at least one set
- At the beginning of subsequent turns, you may trade in matched sets of cards and take additional armies based on the total number of sets anyone has traded in so far.

| Amount of sets | Worth in ‘Armies’ |
| --- | --- |
| First Set | 4 armies  |
| Second Set | 6 armies |
| Third Set | 8 armies |
| Fourth Set | 10 armies |
| Fifth Set | 12 armies |
| Sixth Set | 15 armies  |
| Seventh Set+ | +5 each time  |
- If any of the 3 cards you trade in shows a picture of a territory you occupy, you receive two extra armies. You must place these extra 2 on that particular territory