## 1. User workflow:
  1. Open the game
  2. Configure options
  3. Start game
  4. Playing
  5. Finishing

## 2. Workflow description	
### 2.1 Configuring options
  * Players count: 1 - 2
  * Difficulty level: 1 - 3 
  * Snakes colors

### 2.2 Game-mechanics
  1. Game objects: 
     * Snake/Snakes
     * Food:
        1. Neutral (White)
        2. Aggressive (Red)
        3. Valuable (Color similar to snake's color)
  2. Interactions:
     * Snake with food:
        1. With neutral: +5 score points
        2. With aggressive: -30 score points
        3. With valuable: +30 score points
        4. With enemy's food (for two players): -5 score points
    * Snake with enemy snake:
        No interaction
    * With game field borders:
        1. On difficulty level 1: passage through the wall (and appear on the opposite side)
        2. On difficulty level 2: clockwise 90 degrees turn
        3. On difficulty level 3: clockwise or counterclockwise (random choice) 90 degrees turn
  3. Game-play
      1. One player (Green color for snake)
          1. Difficulty level 1
              * Start with 300 score points
              * Food appears in the amount of 10 pieces at a time (2 aggressive, 1 valuable, 7 neutral )
              * After eating valuable food, random food becomes valuable
              * After eating 5 food objects (type doesn't matter) appear 5 additional food objects (two of it is aggressive)
             * Lose if score becomes 0 points
             * Win if score becomes 1000 points
          2. Difficulty level 2
             * Start with 200 score points
             * Food appears in the amount of 15 pieces at a time (5 aggressive, 1 valuable, 9 neutral )
             * After eating valuable food, random food becomes valuable
             * After eating 7 food objects (type doesn't matter) appear 7 additional food objects (three of it is aggressive)
             * Lose if score becomes 0 points
             * Win if score becomes 1000 points
          3. Difficulty level 3
             * Start with 100 score points
             * Food appears in the amount of 20 pieces at a time (8 aggressive, 1 valuable, 11 neutral )
             * After eating valuable food, random food becomes valuable
             * After eating 10 food objects (type doesn't matter) appear 10 additional food objects (five of it is aggressive)
             * Lose if score becomes 0 points
             * Win if score becomes 1000 points
      2. Two players
          1. Difficulty level 1
             * Start with 100 score points for both players
             * Food appears in the amount of 15 pieces at a time (3 aggressive, 1 valuable for every player, 10 neutral )
             * After player eats his valuable food, random food becomes valuable
             * After eating 6 food objects (type doesn't matter) appear 6 additional food objects (three of it is aggressive)
             * Lose if score becomes 0 points
             * Win if score becomes 1000 points
          2. Difficulty level 2
             * Start with 200 score points for both players
             * Food appears in the amount of 20 pieces at a time (5 aggressive, 1 valuable for every player, 13 neutral )
             * After player eats his valuable food, random food becomes valuable
             * After eating 8 food objects (type doesn't matter) appear 8 additional food objects (four of it is aggressive)
             * Lose if score becomes 0 points
             * Win if score becomes 1000 points
          3. Difficulty level 3 
             * Start with 300 score points for both players
             * Food appears in the amount of 30 pieces at a time (10 aggressive, 1 valuable for every player, 10 neutral )
             * After player eats his valuable food, random food becomes valuable
             * After eating 10 food objects (type doesn't matter) appear 6 additional food objects (four of it is aggressive)
             * Lose if score becomes 0 points
             * Win if score becomes 1000 points
  4. Exit or exit to main menu
