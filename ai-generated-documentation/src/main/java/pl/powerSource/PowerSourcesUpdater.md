![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## PowerSourcesUpdater.java Documentation

**1. Overview:**

The `PowerSourcesUpdater` class is responsible for periodically updating the potential level of power sources in a game board based on the number of citizens residing in each city. It simulates a dynamic system where power sources gain strength as the population grows. The updater runs as a separate thread, ensuring that it doesn't block other game processes.

**2. Package/module name:** `pl.powerSource`

**3. Class/file name:** `PowerSourcesUpdater.java`

**4. Detailed Documentation:**


   - **Class: PowerSourcesUpdater**
     - **Description:** Implements a Runnable thread to update the potential level of power sources in a game board based on the number of citizens in each city. 

   - **Variables:**
      - `TIME_TO_SLEEP`: long - Constant defining the time interval (5000 milliseconds) between updates.
      - `NUMBER_OF_CITIZENS_PER_ONE_POINT_INCREASE`: double - Constant determining how many citizens are needed to increase a power source's potential by one point.
      - `board`: Board - A reference to the game board object containing cities and their power sources.

   - **Constructor:**
     - `PowerSourcesUpdater(Board board)`: 
       - **Description:** Initializes a new PowerSourcesUpdater instance with the provided game board.
       - **Parameters:**
         - `board`: Board - The game board object to be used for updating power sources.

   - **Methods:**
      - `run()`: 
        - **Description:**  The main method executed by the thread. It continuously updates power source potentials until the capital city is destroyed.
        - **Logic:**
          1. Enters a loop that continues as long as the capital city is not destroyed.
          2. Sleeps for `TIME_TO_SLEEP` milliseconds to control update frequency.
          3. Checks if the game is running (`Main.isGameRunning()`).
          4. Iterates through each city on the board.
          5. For each city, iterates through its power sources and increases their potential based on the number of citizens in the city divided by `NUMBER_OF_CITIZENS_PER_ONE_POINT_INCREASE`.

**5. Pseudo Code:**



```
// Class: PowerSourcesUpdater

// Method: run()
  1. While capital city is not destroyed:
    - Sleep for TIME_TO_SLEEP milliseconds.
    - If game is running:
      - For each city on the board:
        - For each power source in the city:
          - Calculate potential increase based on city population divided by NUMBER_OF_CITIZENS_PER_ONE_POINT_INCREASE.
          - Increase the power source's potential by the calculated amount.



```

**6. Edge Cases and Error Handling:**

- The `run()` method includes a check for the game being active (`Main.isGameRunning()`). If the game is not running, it skips updating power sources.
- The code handles potential `InterruptedException` during sleep using a `try-catch` block to log the error but continue execution.



**7. Dependencies and Libraries:**

- **pl.board.City**: Represents a city in the game board.
- **pl.board.Board**: Represents the overall game board containing cities and other game elements.
- **pl.Main.Main**:  Likely contains the main game loop and logic for determining if the game is running (`isGameRunning()`).

**Library Equivalents:**

- The code appears to be Java-based. 
- There are no external libraries explicitly used, but it relies on custom classes within the `pl` package.



