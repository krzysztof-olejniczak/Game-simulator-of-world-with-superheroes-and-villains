![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## VillainCreator.java Documentation

**1. Overview:**

The `VillainCreator` class is responsible for dynamically generating villains within a game environment over time. It simulates the emergence of new villains at irregular intervals based on the game's progress and predefined parameters. The class implements the `Runnable` interface, allowing it to be executed as a separate thread within the main game loop.

**2. Package/module name:** `pl.population.villainCreator`

**3. Class/file name:** `VillainCreator.java`

**4. Detailed Documentation:**


   - **`TIME_BEFORE_FIRST_VILLAIN`**:
     - **Description:** A constant integer representing the delay (in milliseconds) before the first villain is created after the game starts.
     - **Type:** int
     - **Value:** 40000

   - **`TIME_BETWEEN_GENERATIONS_FROM`**:
     - **Description:** The minimum delay (in milliseconds) between subsequent villain creations.
     - **Type:** int
     - **Value:** 10000

   - **`TIME_BETWEEN_GENERATIONS_TO`**:
     - **Description:** The maximum delay (in milliseconds) between subsequent villain creations.
     - **Type:** int
     - **Value:** 40000

   - **`TIME_IN_SECONDS_PER_VILLAIN`**:
     - **Description:** A constant double representing the average time (in seconds) that should elapse before a new villain is created.
     - **Type:** double
     - **Value:** 120

   - **`timeOfStart`**:
     - **Description:** A `Date` object storing the timestamp of when the game started.
     - **Type:** Date

   - **`board`**:
     - **Description:** A reference to the `Board` object representing the game's map and its elements.
     - **Type:** Board

   - **`population`**:
     - **Description:** A reference to the `Population` object managing all entities within the game, including villains.
     - **Type:** Population


   - **`VillainCreator(Date timeOfStart, Board board, Population population)`**:
     - **Description:** Constructor for the `VillainCreator` class. Initializes instance variables with provided values.
     - **Parameters:**
       - `timeOfStart`: A `Date` object representing the game's start time.
       - `board`: A `Board` object representing the game map.
       - `population`: A `Population` object managing all entities in the game.

   - **`run()`**:
     - **Description:** The main method executed by the `VillainCreator` thread. Generates villains at irregular intervals based on game time and predefined parameters.
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. Waits for a specified delay (`TIME_BEFORE_FIRST_VILLAIN`) before starting villain generation.
       2. Enters an infinite loop that continues until the capital city is destroyed (`board.getCapitalCity().isDestroyed()`).
       3. Generates a random delay between `TIME_BETWEEN_GENERATIONS_FROM` and `TIME_BETWEEN_GENERATIONS_TO` milliseconds before creating a new villain.
       4. Checks if the game is running (`Main.isGameRunning()`) and if the number of existing villains is below a threshold calculated based on elapsed time and `TIME_IN_SECONDS_PER_VILLAIN`.
       5. If conditions are met, creates a new `Villain` object using data from `VillainFieldsGenerator`, assigns it to the game's population (`population.getVillains()`), and starts its execution thread.



**5. Pseudo Code:**

```
// Class: VillainCreator

// Method: run()
  1. Wait for TIME_BEFORE_FIRST_VILLAIN milliseconds.
  2. While the capital city is not destroyed:
    - Generate a random delay between TIME_BETWEEN_GENERATIONS_FROM and TIME_BETWEEN_GENERATIONS_TO milliseconds.
    - If the game is running AND the number of existing villains is below the threshold calculated based on elapsed time and TIME_IN_SECONDS_PER_VILLAIN:
      - Create a new Villain object using data from VillainFieldsGenerator.
      - Add the new villain to the population's list of villains.
      - Start a new thread for the newly created villain.



```

**6. Edge Cases and Error Handling:**


   - **InterruptedException:** The `Thread.sleep()` calls within the `run()` method are susceptible to `InterruptedException`. This exception is caught and logged, but it doesn't prevent the loop from continuing.
   - **Game Termination:** If the game ends prematurely (e.g., due to a player quitting), the `board.getCapitalCity().isDestroyed()` check will be true, terminating the `VillainCreator` thread.

**7. Dependencies and Libraries:**


   - **java.util.Date**: Provides the `Date` class for working with timestamps.
   - **java.util.logging**: Used for logging messages (e.g., `Logger.getLogger()`).
   - **java.lang.Thread**: Enables multithreading functionality.

   - **pl.Main.Main**: This suggests a custom class or module named "Main" that likely handles game state and control flow.


