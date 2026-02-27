![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Main.java Documentation

**1. Overview:**

The `Main` class is the entry point for a strategy game where players manage resources, defend cities from villain attacks, and ultimately aim to survive as long as possible. It initializes the game world, creates GUI elements, manages threads for generating villains and updating power sources, and handles the main game loop. 

**2. Package/module name:** `pl.Main`

**3. Class/file name:** `Main.java`

**4. Detailed Documentation:**


   - **Constructor (`Main()`)**:
     - **Description:**  The constructor is not explicitly defined in the code. It's assumed that it initializes any necessary static variables or performs setup tasks before the `main()` method is called. 
     - **Parameters:** None
     - **Return Values:** None

   - **`main(String args[])`**:
     - **Description:** The main method starts the game execution. It sets up the game world, creates the main window, initializes threads for villain generation and power source updates, and runs the main game loop.
     - **Parameters:** `args`: An array of strings representing command-line arguments (not used in this code).
     - **Return Values:** None
     - **Important Logic:**
       1. Creates a `DefaultMap` object to represent the game map.
       2. Reads the map definition from an XML file using `map.readXML()`.
       3. Initializes a `Population` object, adding a specified number of random civilians to the board.
       4. Creates a `MainWindow` object, displaying the game world and user interface.
       5. Sets the initial time of start (`timeOfStart`).
       6. Starts two threads:
         - A `VillainCreator` thread that generates villains based on the map and population.
         - A `PowerSourcesUpdater` thread that updates power source levels in the game world.
       7. Enters a loop that continuously repaints the objects panel, checks for game over conditions (capital city destruction), and sleeps for a short interval to control the frame rate.

   - **`getMainWindow()`**:
     - **Description:** Returns the main window object.
     - **Parameters:** None
     - **Return Values:** `MainWindow`: The main window instance.

   - **`isGameRunning()`**:
     - **Description:** Checks if the game is currently running.
     - **Parameters:** None
     - **Return Values:** `boolean`: True if the game is running, false otherwise.

   - **`reverseGameRunning()`**:
     - **Description:** Toggles the game's running state between true and false.
     - **Parameters:** None
     - **Return Values:** None

   - **`increaseNumberOfVillainsKilled()`**:
     - **Description:** Increments the counter for the number of villains killed.
     - **Parameters:** None
     - **Return Values:** None

   - **`getTimeOfStartBreak()`**:
     - **Description:** Returns the last recorded time when the game was paused (a break).
     - **Parameters:** None
     - **Return Values:** `Date`: The date and time of the last break.

   - **`setTimeOfStartBreak(Date timeOfStartBreak)`**:
     - **Description:** Sets the current time as the start time for a new break in the game.
     - **Parameters:** `timeOfStartBreak`: A `Date` object representing the start time of the break.
     - **Return Values:** None

   - **`getTotalTimeOfBreaks()`**:
     - **Description:** Returns the total accumulated time spent on breaks during the game.
     - **Parameters:** None
     - **Return Values:** `int`: The total time in seconds.

   - **`increaseTotalTimeOfBreaks(int value)`**:
     - **Description:** Adds a specified amount of time to the total break time.
     - **Parameters:** `value`: An integer representing the time increase in seconds.
     - **Return Values:** None



**5. Key Variables and Data Structures:**

   - **`REPAINT_INTERVAL`**: A constant integer representing the delay (in milliseconds) between repainting the game window.
   - **`NUMBER_OF_CIVILIANS_GENERATED_IN_THE_BEGINNING`**: A constant integer specifying the initial number of civilian characters added to the game world.
   - **`mainWindow`**: A `MainWindow` object representing the main graphical user interface window.
   - **`gameRunning`**: A boolean flag indicating whether the game is currently running.
   - **`map`**: A `MapDefinition` object defining the layout and features of the game world.
   - **`board`**: A `Board` object representing the game board, containing cities, resources, and other game elements.
   - **`population`**: A `Population` object managing all characters (civilians and villains) in the game.
   - **`numberOfVillainsKilled`**: An integer counter tracking the number of villains defeated by the player.
   - **`timeOfStart`**: A `Date` object recording the initial start time of the game.
   - **`timeOfStartBreak`**: A `Date` object storing the last recorded break start time.
   - **`totalTimeOfBreaks`**: An integer representing the total accumulated time spent on breaks during gameplay.



**6. Dependencies and Libraries:**

   - **java.util**: Provides classes for date/time manipulation (`Date`), logging (`Logger`), and thread management (`Thread`).
   - **javax.swing**: Offers GUI elements like windows, panels, buttons, etc. (Java).
   - **pl.board**: Contains the `Board` class representing the game world's layout and data.
   - **pl.resources.maps**: Includes classes for map definitions (`MapDefinition`) and default map implementations (`DefaultMap`).
   - **pl.gui**: Provides GUI elements like `MainWindow`, `GameOverWindow`, and `ObjectsPanel`.
   - **pl.population**: Contains the `Population` class managing characters in the game.
   - **pl.villainCreator**: Includes the `VillainCreator` class responsible for generating villains.
   - **pl.powerSource**: Contains the `PowerSourcesUpdater` class updating power source levels.



**7. Pseudo Code:**

```
// Class: Main

// Method: main(String args[])
  1. Create a DefaultMap object and read its definition from an XML file.
  2. Initialize a Population object and add a specified number of random civilians to the board.
  3. Create a MainWindow object, displaying the game world and user interface.
  4. Set the initial time of start (`timeOfStart`).
  5. Start two threads:
    - A VillainCreator thread that generates villains based on the map and population.
    - A PowerSourcesUpdater thread that updates power source levels in the game world.
  6. Enter a loop:
    - Repaint the objects panel to update the visual display.
    - Check if the capital city is destroyed:
      - If yes, set `gameRunning` to false and create a GameOverWindow displaying the final score and total time played.
    - Sleep for a short interval (`REPAINT_INTERVAL`) to control the frame rate.



```

**8. Edge Cases and Error Handling:**


The code handles edge cases by checking for valid data before performing operations, such as ensuring that the click coordinates fall within the bounding rectangle of an object before creating an information window. 
It also includes basic error handling using `try-catch` blocks to handle potential exceptions during thread execution.



