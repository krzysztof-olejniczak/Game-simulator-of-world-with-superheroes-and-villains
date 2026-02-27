![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Superhero.java Documentation

**1. Overview:**

The `Superhero` class represents a superhero character within a game world. It extends the base `Role` class, inheriting common behaviors and attributes while implementing specific actions and logic unique to superheroes. The code defines how superheroes interact with their environment, other characters (particularly villains), and manage their state within the game.

**2. Package/module name:** `pl.population`

**3. Class/file name:** `Superhero.java`

**4. Detailed Documentation:**


   - **Constructor: Superhero(String name, BufferedImage image, District location, Board board, Population population)**
     - **Description:** Initializes a new `Superhero` object with the given parameters. It calls the parent class constructor (`Role`) to set initial values for name, image, location, travel destination, state, board, and population.
     - **Parameters:**
       - `name`: String - The superhero's name.
       - `image`: BufferedImage - An image representing the superhero.
       - `location`: District - The superhero's initial location on the game board.
       - `board`: Board - The game board object containing cities, districts, and roads.
       - `population`: Population - The population object managing all characters in the game.

   - **Method: inCity()**
     - **Description:** Overrides the `inCity()` method from the parent class (`Role`) to define specific actions for superheroes while in a city. 
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. Attempts to attack any villains present in the current city using `tryToAttackOnCity(Villain.class)`. If successful, the method returns immediately.
       2. Checks if the superhero's current district is destroyed. If so, it sets a new travel destination to a random non-destroyed city and changes the state to TRAVELING.
       3. If the superhero's travel destination is different from the current city, it sets the state to TRAVELING.

   - **Method: whileTravelling()**
     - **Description:** Overrides the `whileTravelling()` method from the parent class (`Role`) to define actions for superheroes while traveling between locations.
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. If the superhero's current location is a road, it attempts to attack any villains present on that road using `tryToAttactFromList(((Road) this.getLocation()).getHumansAround(), Superhero.class)`.

   - **Method: sleepInCity()**
     - **Description:** Overrides the `sleepInCity()` method from the parent class (`Role`) to define actions for superheroes while resting in a city.
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. Checks if the superhero is currently in a city (state == IN_CITY) and is an instance of `Superhero`. If both conditions are true, it pauses execution for a specified time (`TIME_TO_SLEEP_IN_TOWN`) using `Thread.sleep()`. 
       2. Handles potential `InterruptedException` by logging the error using `Logger.getLogger(Character.class.getName()).log(Level.SEVERE, null, ex)`.

   - **Method: getDeadImage()**
     - **Description:** Overrides the `getDeadImage()` method from the parent class (`Role`) to return an image representing a dead superhero.
     - **Parameters:** None
     - **Return Values:** BufferedImage - An image of the dead superhero.
     - **Important Logic:** Retrieves the image file path for a dead superhero from `Files.SUPERHERO_DEAD_IMAGE_FILE` and loads it using `Files.getImage()`.

**5. Pseudo Code:**



```
// Class: Superhero

// Constructor: Superhero(name, image, location, board, population)
  1. Call parent class constructor (Role) with provided values.

// Method: inCity()
  1. Try to attack any villains present in the city using tryToAttackOnCity(Villain.class).
    - If successful, return from method.
  2. Check if the current district is destroyed.
    - If true:
      - Set a new travel destination to a random non-destroyed city.
      - Change state to TRAVELING.
      - Return from method.
  3. If the superhero's travel destination is different from the current city, change state to TRAVELING.

// Method: whileTravelling()
  1. Check if the current location is a road.
    - If true:
      - Try to attack any villains present on the road using tryToAttactFromList(((Road) this.getLocation()).getHumansAround(), Superhero.class).

// Method: sleepInCity()
  1. Check if the superhero is in a city (state == IN_CITY) and is an instance of Superhero.
    - If true:
      - Pause execution for TIME_TO_SLEEP_IN_TOWN using Thread.sleep().
      - Handle potential InterruptedException by logging the error.

// Method: getDeadImage()
  1. Retrieve image file path for a dead superhero from Files.SUPERHERO_DEAD_IMAGE_FILE.
  2. Load the image using Files.getImage() and return it.



```


**6. Dependencies and Libraries:**

- **java.awt.image.BufferedImage**: Used for handling images within the game.
- **java.util.logging.Level**: Used for logging messages related to errors or exceptions.
- **java.util.logging.Logger**: Used for logging messages.
- **pl.board.* (Board, Road, District)**: Classes representing game board elements and locations. These likely depend on a specific framework or library for handling game world representation.
- **pl.population.Human.State**: Enum representing different character states within the game.
- **pl.resources.Files**: Handles loading and managing game resources, such as images.



