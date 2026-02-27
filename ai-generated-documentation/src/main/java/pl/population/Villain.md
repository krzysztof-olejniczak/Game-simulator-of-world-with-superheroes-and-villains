![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Villain.java Documentation

**1. Overview:**

The `Villain` class represents a villain character within a game world. It extends the base `Role` class, inheriting common behaviors and attributes while implementing specific actions and logic unique to villains. The code defines how villains interact with their environment, other characters (particularly superheroes), and manage their state within the game.

**2. Package/module name:** `pl.population`

**3. Class/file name:** `Villain.java`

**4. Detailed Documentation:**


   - **Constructor: Villain(String name, BufferedImage image, Place location, Board board, Population population)**
     - **Description:** Initializes a new `Villain` object with the given parameters. It calls the parent class constructor (`Role`) to set initial values for name, image, location, travel destination, state, board, and population. 
     - **Parameters:**
       - `name`: String - The villain's name.
       - `image`: BufferedImage - An image representing the villain.
       - `location`: Place - The villain's initial location on the game board.
       - `board`: Board - The game board object containing cities, districts, roads, and other elements.
       - `population`: Population - The population object managing all characters in the game.

   - **Method: inCity()**
     - **Description:** Overrides the `inCity()` method from the parent class (`Role`) to define actions for villains while in a city. 
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. Attempts to attack any superheroes present in the city using `tryToAttackOnCity(Superhero.class)`. If successful, the method returns immediately.
       2. Iterates through all power sources within the city and:
         - Decreases their potential by `DECREASE_POTENTIAL_PER_LOOP` if it's greater than 0.
         - Increases the villain's power based on the power source's capability type by the same amount.
       3. Attempts to kill a non-fighting civilian in the city.
       4. If there are no more civilians left in the city and the city hasn't been destroyed, it destroys the city.
       5. If the city is destroyed and not the capital city, the villain sets its state to `TRAVELING` and chooses a new random non-destroyed city as its travel destination.

   - **Method: whileTravelling()**
     - **Description:** Overrides the `whileTravelling()` method from the parent class (`Role`) to define actions for villains while traveling between locations. 
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. If the current location is a road, it attempts to attack any superheroes present on that road using `tryToAttactFromList(humans, Superhero.class)`.
       2. If there's a city at the end of the road and a non-fighting civilian in it, it kills the civilian.
       3. Checks if the destination city is destroyed. If so, it chooses a new random non-destroyed city as its travel destination.

   - **Method: sleepInCity()**
     - **Description:** Overrides the `sleepInCity()` method from the parent class (`Role`) to define actions for villains while resting in a city. 
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:** Pauses execution for `TIME_CITY_DESTROY_INTERVAL` milliseconds using `Thread.sleep()`. Handles potential `InterruptedException` by logging the error using `Logger.getLogger(Character.class.getName()).log(Level.SEVERE, null, ex)`.

   - **Method: getDeadImage()**
     - **Description:** Overrides the `getDeadImage()` method from the parent class (`Role`) to return an image representing a dead villain. 
     - **Parameters:** None
     - **Return Values:** BufferedImage - An image of the dead villain.
     - **Important Logic:** Retrieves the image file path for a dead villain from `Files.VILLAIN_DEAD_IMAGE_FILE` and loads it using `Files.getImage()`.

   - **Method: tryToKillCivilianFromList(List<Human> humans)**
     - **Description:** Attempts to kill all civilians in the provided list of humans. 
     - **Parameters:**
       - `humans`: List<Human> - A list of characters, potentially containing both villains and civilians.
     - **Return Values:** None
     - **Important Logic:** Iterates through the list of humans and calls the `killInhabitant()` method on each civilian found in the list.

**5. Pseudo Code:**



```
// Class: Villain

// Constructor: Villain(name, image, location, board, population)
  1. Call parent class constructor (Role) with provided values.

// Method: inCity()
  1. Try to attack any superheroes present in the city using tryToAttackOnCity(Superhero.class).
    - If successful, return from method.
  2. Iterate through all power sources in the city:
    - If power source potential > 0:
      - Decrease power source potential by DECREASE_POTENTIAL_PER_LOOP.
      - Increase villain's power based on power source type by DECREASE_POTENTIAL_PER_LOOP.
  3. Try to kill a non-fighting civilian in the city.
  4. If no civilians left and city is not destroyed:
    - Destroy the city.
    - Add the destroyed city to the board's list of destroyed cities.
  5. If city is destroyed and not the capital city:
    - Set villain state to TRAVELING.
    - Choose a new random non-destroyed city as travel destination.

// Method: whileTravelling()
  1. If current location is a road:
    - Try to attack any superheroes present on the road using tryToAttactFromList(humans, Superhero.class).
  2. If there's a city at the end of the road and a non-fighting civilian in it:
    - Kill the civilian.
  3. Check if destination city is destroyed.
    - If so, choose a new random non-destroyed city as travel destination.

// Method: sleepInCity()
  1. Pause execution for TIME_CITY_DESTROY_INTERVAL milliseconds using Thread.sleep().
  2. Handle potential InterruptedException by logging the error.

// Method: getDeadImage()
  1. Retrieve image file path for a dead villain from Files.VILLAIN_DEAD_IMAGE_FILE.
  2. Load the image using Files.getImage().



```


**6. Dependencies and Libraries:**

- **java.awt.image.BufferedImage**: Used for handling images within the game.
- **java.util.List**: Used for storing lists of characters.
- **java.util.logging.Level**: Used for logging messages related to errors or exceptions.
- **java.util.logging.Logger**: Used for logging messages.
- **pl.board.* (Board, Road, District, City, Place)**: Classes representing game board elements and locations. These likely depend on a specific framework or library for handling game world representation.
- **pl.population.Human.State**: Enum representing different character states within the game.
- **pl.resources.Files**: Handles loading and managing game resources, such as images.
- **pl.powerSource.PowerSource**: Represents power sources in the game world.



