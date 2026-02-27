![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Role.java Documentation

**1. Overview:**

The `Role` class is a base class for characters in a game world. It defines common behaviors and attributes shared by all character types, such as superheroes, villains, and civilians. The class implements the `Runnable` interface to allow each character to run its own thread, enabling concurrent actions within the game. 

**2. Package/module name:** `pl.population`

**3. Class/file name:** `Role.java`

**4. Detailed Documentation:**


   - **Constructor: Role(String name, BufferedImage image, Place location, City travelTo, State state, Board board, Population population)**
     - **Description:** Initializes a new `Role` object with the given parameters. 
     - **Parameters:**
       - `name`: String - The character's name.
       - `image`: BufferedImage - An image representing the character.
       - `location`: Place - The character's current location.
       - `travelTo`: City - The city the character is traveling to.
       - `state`: State - The character's current state (e.g., IN_CITY, TRAVELING, FIGHT).
       - `board`: Board - The game board object containing cities and locations.
       - `population`: Population - The population object managing all characters in the game.

   - **Method: run()**
     - **Description:** This method is called when the character's thread starts running. It continuously updates the character's state and actions based on its current situation until it is killed.
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. Checks if the game is running (`Main.isGameRunning()`).
       2. Switches between different states (IN_CITY, TRAVELING, FIGHT) based on the character's current state.
       3. Calls appropriate methods for each state: `inCity()`, `whileTravelling()`, `fight()`, and `sleepInCity()`.
       4. Sleeps for a specified time interval depending on the character's speed capability.
       5. Handles game pause/stop by sleeping until the game resumes.

   - **Method: inCity()**
     - **Description:** This method defines actions performed by the character while in a city. It is abstract and must be implemented by subclasses.
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:** Subclasses implement specific actions for their characters within a city (e.g., interacting with NPCs, completing quests).

   - **Method: whileTravelling()**
     - **Description:** This method defines actions performed by the character while traveling between locations. It is abstract and must be implemented by subclasses.
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:** Subclasses implement specific actions for their characters during travel (e.g., moving across the board, encountering obstacles).

   - **Method: fight()**
     - **Description:** This method handles combat interactions between characters. It attacks the character it is currently fighting with and updates both characters' health.
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. Calls `hit()` to inflict damage on the target character.
       2. Checks if the target character's health reaches zero or disengages from combat.
       3. Updates the characters' images based on their roles (superhero vs. villain).
       4. Sets the state of both characters back to IN_CITY or TRAVELING depending on their location after the fight.

   - **Method: sleepInCity()**
     - **Description:** This method defines actions performed by the character while resting in a city. It is abstract and must be implemented by subclasses.
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:** Subclasses implement specific actions for their characters during rest (e.g., regenerating health, interacting with NPCs).

   - **Method: getDeadImage()**
     - **Description:** This method returns an image representing the dead character. It is abstract and must be implemented by subclasses.
     - **Parameters:** None
     - **Return Values:** BufferedImage - An image of the dead character.
     - **Important Logic:** Subclasses return specific images for their dead characters.

   - **Method: tryToAttackOnCity(Class<? extends Character> classOfcharacter)**
     - **Description:** Attempts to attack a random non-fighting character of the specified class within the current city.
     - **Parameters:** `classOfcharacter`: Class - The class of the target character.
     - **Return Values:** Boolean - True if an attack was successful, false otherwise.

   - **Method: tryToAttactFromList(List<Human> humans, Class<? extends Character> classOfCharacter)**
     - **Description:** Attempts to attack a random non-fighting character of the specified class from a given list.
     - **Parameters:** `humans`: List - A list of characters. `classOfCharacter`: Class - The class of the target character.
     - **Return Values:** Boolean - True if an attack was successful, false otherwise.

   - **Method: attack(Character character)**
     - **Description:** Initiates a fight with another character. Sets both characters' states to FIGHT and updates their images accordingly.
     - **Parameters:** `character`: Character - The target character to attack.
     - **Return Values:** None

   - **Method: hit(Character character)**
     - **Description:** Deals damage to the target character based on the attacker's capabilities and fighting skills.
     - **Parameters:** `character`: Character - The target character to be damaged.
     - **Return Values:** None



**5. Pseudo Code:**

```
// Class: Role

// Constructor: Role(name, image, location, travelTo, state, board, population)
  1. Initialize instance variables with provided values.

// Method: run()
  1. While game is running:
    - Switch on current state:
      - IN_CITY: Call inCity() method.
      - TRAVELING: Call whileTravelling() method.
      - FIGHT: Call fight() method.
    - Sleep for a time interval based on character's speed capability.
  2. If game is paused, sleep until it resumes.

// Method: inCity() (Abstract)
  1. Implement specific actions for the character while in a city.

// Method: whileTravelling() (Abstract)
  1. Implement specific actions for the character while traveling.

// Method: fight()
  1. Call hit() method to inflict damage on the target character.
  2. Check if target's health reaches zero or disengages from combat.
  3. Update characters' images based on their roles (superhero vs. villain).
  4. Set both characters' states back to IN_CITY or TRAVELING depending on their location after the fight.

// Method: sleepInCity() (Abstract)
  1. Implement specific actions for the character while resting in a city.

// Method: getDeadImage() (Abstract)
  1. Return an image representing the dead character.

// Method: tryToAttackOnCity(classOfcharacter)
  1. Find a random non-fighting character of the specified class within the current city.
  2. If found, call attack() method to initiate combat.
  3. Return true if an attack was successful, false otherwise.

// Method: tryToAttactFromList(humans, classOfCharacter)
  1. Iterate through the list of characters.
  2. Find a random non-fighting character of the specified class.
  3. If found, call attack() method to initiate combat.
  4. Return true if an attack was successful, false otherwise.

// Method: attack(character)
  1. Set both characters' states to FIGHT.
  2. Update characters' images based on their roles (superhero vs. villain).

// Method: hit(character)
  1. Calculate damage based on attacker's capabilities and fighting skills.
  2. Decrease target character's health by the calculated damage.



```


**6. Dependencies and Libraries:**

- **java.awt.image.BufferedImage**: Used for handling images within the game.
- **java.util.List**: Used for storing lists of characters.
- **java.util.logging.Level**: Used for logging messages related to errors or exceptions.
- **java.util.logging.Logger**: Used for logging messages.
- **pl.Main.Main**: Represents the main game class, likely responsible for managing game state and logic.
- **pl.board.* (Board, City, District, Place)**: Classes representing game board elements and locations. These likely depend on a specific framework or library for handling game world representation.
- **pl.population.fieldGenerators.SuperheroFieldsGenerator**: Generates images for superheroes based on their attributes.
- **pl.population.fieldGenerators.VillainFieldsGenerator**: Generates images for villains based on their attributes.
- **pl.powerSource.Capability**: Represents character capabilities and power sources.
- **pl.resources.Files**: Handles loading and managing game resources, such as images.



