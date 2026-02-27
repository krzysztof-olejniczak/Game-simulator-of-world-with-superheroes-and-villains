![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Human.java Documentation

**1. Overview:**

The `Human` class represents a generic human character within a game environment. It defines attributes like name, image, state (IN_CITY, TRAVELING, FIGHT), location on the game board, and travel destination. The class also includes methods for movement, interaction with the game board, and handling states like being killed.

**2. Package/module name:** `pl.population`

**3. Class/file name:** `Human.java`

**4. Detailed Documentation:**


   - **`TIME_TO_SLEEP_IN_TOWN`, `TIME_TO_SLEEP_ON_STOP`, `TIME_TO_SLEEP_AFTER_BEING_KILLED`**:
     - **Description:** Constants defining time delays in milliseconds for various human actions like sleeping in a city, pausing while stopped during travel, and remaining visible after being killed.

   - **`MOVEMENT_NUMBER_OF_STEPS`, `MOVEMENT_TIME`**:
     - **Description:** Constants controlling the speed of human movement. `MOVEMENT_NUMBER_OF_STEPS` defines the number of steps taken for each movement unit, while `MOVEMENT_TIME` sets the delay between steps in milliseconds.

   - **`State` enum**:
     - **Description:** An enumeration defining possible states a human can be in: IN_CITY (within a city), TRAVELING (moving between locations), and FIGHT (engaged in combat).

   - **`Human(String name, BufferedImage image, State state, Place location, City travelTo, Board board, Population population)`**:
     - **Description:** Constructor for the `Human` class. Initializes human attributes with provided values. Sets initial location on the game board and sets up references to the game board and population object.

   - **`travel()`**:
     - **Description:** Simulates a single step of human movement. Determines departure point based on current location, checks for obstacles or pauses, and moves to the target destination. Handles city entry/exit logic and updates location accordingly.
     - **Parameters:** None
     - **Return Values:** The `Place` object representing the human's new location after travel.

   - **`slowMovement(int xInitial, int yInitial, int xTarget, int yTarget)`**:
     - **Description:** Simulates gradual movement by iteratively updating coordinates and pausing between steps. 
     - **Parameters:** `xInitial`, `yInitial`: Initial X and Y coordinates of the human. `xTarget`, `yTarget`: Target X and Y coordinates.

   - **`movement(Place from, Place to)`**:
     - **Description:** Moves the human from one location (`from`) to another (`to`) on the game board. Updates location, handles visual representation, and sets the previous location as empty.
     - **Parameters:** `from`: The starting location of the human. `to`: The target destination.

   - **`getName()`, `getImage()`, `setImage()`, `getState()`, `setState()`, `kill()`, `isKilled()`, `getLocation()`, `setLocation()`, `getTravelTo()`, `setTravelTo()`, `getX()`, `getY()`, `setCoordinates()`, `getInfoWindow()`, `setInfoWindow()`**:
     - **Description:** Getter and setter methods for various human attributes.

**5. Pseudo Code:**



```
// Class: Human

// Constructor: Human(name, image, state, location, travelTo, board, population)
  1. Initialize name, image, state, location, travelTo, board, and population references using provided values.
  2. Set initial coordinates based on the provided location.

// Method: travel()
  1. Determine departure point based on current location type (District, Intersection, Road).
  2. Check if the departure point is occupied.
    - If occupied, pause for TIME_TO_SLEEP_ON_STOP milliseconds and return current location.
  3. If departing from a city:
    - Check if travelTo is different from the current city.
      - If different, move to the city's departure point.
      - Otherwise, find an empty neighborhood within the city and move there.
  4. Move human to the target location using slowMovement() method.

// Method: slowMovement(xInitial, yInitial, xTarget, yTarget)
  1. Calculate step size for X and Y coordinates based on MOVEMENT_NUMBER_OF_STEPS.
  2. Iterate from 1 to MOVEMENT_NUMBER_OF_STEPS:
    - Update human's X and Y coordinates using the calculated step size.
    - Pause for MOVEMENT_TIME / MOVEMENT_NUMBER_OF_STEPS milliseconds.
  3. Pause for an additional MOVEMENT_TIME / MOVEMENT_NUMBER_OF_STEPS milliseconds after all steps are completed.

// Method: movement(from, to)
  1. Set target location as occupied by the human.
  2. Call slowMovement() method to move the human from `from` to `to`.
  3. Update human's location attribute.
  4. Mark the previous location as empty.



```

**6. Dependencies and Libraries:**


- **java.awt.image.BufferedImage**: Used for representing images within the game.
- **java.util.logging.Level, java.util.logging.Logger**: Used for logging messages related to thread execution and potential errors.
- **javax.swing.JFrame**: Used for displaying information windows related to the human character.
- **pl.board.* (Board, City, District, Intersection, Place, Road)**: Classes representing game board elements and locations within the game world.
- **pl.population.Population**: A class likely managing the overall population of humans in the game.



