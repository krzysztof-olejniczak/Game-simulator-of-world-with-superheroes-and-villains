![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Inhabitant.java Documentation

**1. Overview:**

The `Inhabitant` class represents a generic inhabitant within a simulated environment. It extends the `Human` class and adds specific attributes and behaviors related to an inhabitant's home town, stopping behavior, and death. 

This class provides methods for managing an inhabitant's surname, home town, stop status, and implements actions like killing an inhabitant and updating its home town population count.

**2. Package/module name:** `pl.population`

**3. Class/file name:** `Inhabitant.java`

**4. Detailed Documentation:**


   - **`surname`**:
     - **Description:** A string representing the surname of the inhabitant.
     - **Type:** String

   - **`homeTown`**:
     - **Description:** A `City` object representing the inhabitant's home town.
     - **Type:** City

   - **`stop`**:
     - **Description:** A boolean flag indicating whether the inhabitant is currently stopped or not.
     - **Type:** Boolean

   - **Constructor: `Inhabitant(name, surname, image, location, homeTown, board, population)`**
     - **Description:** Initializes a new `Inhabitant` object with provided values. Calls the parent class constructor to set initial human attributes and sets the inhabitant's surname, home town, and stop status. Increments the home town's citizen count.
     - **Parameters:**
       - `name`: String - The inhabitant's name.
       - `surname`: String - The inhabitant's surname.
       - `image`: BufferedImage - The image representing the inhabitant.
       - `location`: Place - The initial location of the inhabitant.
       - `homeTown`: City - The inhabitant's home town.
       - `board`: Board - The game board object.
       - `population`: Population - The population object managing all inhabitants.

   - **`killInhabitant()`**:
     - **Description:** Kills the inhabitant by calling the parent class's `kill()` method and decrements the home town's citizen count.
     - **Parameters:** None
     - **Return Values:** None

   - **`getSurname()`**:
     - **Description:** Returns the inhabitant's surname.
     - **Parameters:** None
     - **Return Values:** String - The inhabitant's surname.

   - **`getHomeTown()`**:
     - **Description:** Returns the inhabitant's home town.
     - **Parameters:** None
     - **Return Values:** City - The inhabitant's home town object.

   - **`setHomeTown(City homeTown)`**:
     - **Description:** Sets a new home town for the inhabitant.
     - **Parameters:** `homeTown`: City - The new home town object.
     - **Return Values:** None

   - **`isStop()`**:
     - **Description:** Returns true if the inhabitant is currently stopped, false otherwise.
     - **Parameters:** None
     - **Return Values:** Boolean - True if stopped, false otherwise.

   - **`setStop(boolean stop)`**:
     - **Description:** Sets the inhabitant's stop status to the provided boolean value.
     - **Parameters:** `stop`: Boolean - The new stop status.
     - **Return Values:** None

   - **`reverseStop()`**:
     - **Description:** Toggles the inhabitant's stop status between true and false.
     - **Parameters:** None
     - **Return Values:** None



**5. Pseudo Code:**


```
// Class: Inhabitant

// Constructor: Inhabitant(name, surname, image, location, homeTown, board, population)
  1. Call the Human constructor with provided name, image, location, travelTo, board, and population.
  2. Set the inhabitant's surname to the provided value.
  3. Set the inhabitant's home town to the provided city object.
  4. Increment the number of citizens in the provided home town.
  5. Set the stop status to false.

// Method: killInhabitant()
  1. Call the parent class's kill() method to handle death logic.
  2. Decrement the number of citizens in the inhabitant's home town.

// Method: getSurname()
  1. Return the inhabitant's surname.

// Method: getHomeTown()
  1. Return the inhabitant's home town object.

// Method: setHomeTown(City homeTown)
  1. Update the inhabitant's home town to the provided city object.

// Method: isStop()
  1. Return the current value of the stop status.

// Method: setStop(boolean stop)
  1. Set the inhabitant's stop status to the provided boolean value.

// Method: reverseStop()
  1. Toggle the inhabitant's stop status between true and false.



```


**6. Dependencies and Libraries:**

- **java.awt.image.BufferedImage**: Used for representing images within the game. Equivalent libraries in other languages include `PIL` (Python), `javax.imageio.ImageIO` (Java), `SDL_Surface` (C++).
- **pl.board.* (Board, City, District, Intersection, Place, Road)**: Classes representing game board elements and locations within the game world. These likely depend on a specific framework or library for handling game logic and representation. 
- **pl.population.Population**: A class managing the overall population of inhabitants in the game. This would likely be part of the same framework or library as `Board` and its related classes.



