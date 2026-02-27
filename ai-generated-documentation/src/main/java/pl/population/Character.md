![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Character.java Documentation

**1. Overview:**

The `Character` class represents a generic character within a game environment. It extends the `Human` class and adds functionalities specific to characters, such as combat abilities, health points, and powers. The class provides methods for managing character attributes, initiating fights, and handling damage. 

**2. Package/module name:** `pl.population`

**3. Class/file name:** `Character.java`

**4. Detailed Documentation:**


   - **`POWERS_MULTIPLIER`**:
     - **Description:** A constant double representing the multiplier used to calculate initial power values for characters.
     - **Type:** double
     - **Value:** 3.0

   - **`POWERS_MIN_VALUE`**:
     - **Description:** A constant double representing the minimum value allowed for initial power values.
     - **Type:** double
     - **Value:** 1.0

   - **`STRENGTH_MULTIPLIER`**:
     - **Description:** A constant double representing the multiplier used to calculate initial strength values for characters.
     - **Type:** double
     - **Value:** 9.0

   - **`INITIAL_HEALTH_VALUE`**:
     - **Description:** A constant double representing the default health value assigned to new characters.
     - **Type:** double
     - **Value:** 100.0

   - **`fightWith`**:
     - **Description:** A reference to another `Character` object representing the character currently engaged in a fight with this character.
     - **Type:** Character

   - **`health`**:
     - **Description:** A double value representing the current health level of the character.
     - **Type:** double

   - **`powers`**:
     - **Description:** A `HashMap` storing the power levels of different capabilities possessed by the character. The keys are `CapabilityType` enums, and the values are double values representing the power levels.
     - **Type:** Map<CapabilityType, Double>



   - **`Character(String name, BufferedImage image, Place location, City travelTo, State state, Board board, Population population)`**:
     - **Description:** Constructor for the `Character` class. Initializes character attributes with provided values and sets initial power levels based on random values within defined ranges.
     - **Parameters:**
       - `name`: String representing the character's name.
       - `image`: BufferedImage representing the character's visual image.
       - `location`: Place object representing the character's current location.
       - `travelTo`: City object representing the character's intended destination.
       - `state`: State enum value representing the character's current state.
       - `board`: Board object representing the game board.
       - `population`: Population object managing all characters in the game.

   - **`killCharacter()`**:
     - **Description:** Sets the character's health to 0, effectively killing it, and calls the `kill()` method inherited from the `Human` class.
     - **Parameters:** None
     - **Important Logic:** This method handles character death by setting health to 0 and invoking a potentially overridden `kill()` method in the parent class.

   - **`getFightWith()`**:
     - **Description:** Returns the `Character` object currently engaged in a fight with this character.
     - **Parameters:** None
     - **Return Values:** Character - The character involved in the fight.

   - **`setFightWith(Character character)`**:
     - **Description:** Sets the `fightWith` attribute to the provided `Character` object, indicating that a fight is now taking place between these two characters.
     - **Parameters:**
       - `character`: Character object representing the opponent in the fight.

   - **`getHealth()`**:
     - **Description:** Returns the current health value of the character.
     - **Parameters:** None
     - **Return Values:** Double - The character's current health level.

   - **`healthDecrease(double value)`**:
     - **Description:** Reduces the character's health by the specified `value`.
     - **Parameters:**
       - `value`: Double representing the amount of health to decrease.

   - **`getPower(CapabilityType power)`**:
     - **Description:** Retrieves the power level associated with the specified `CapabilityType` from the `powers` map.
     - **Parameters:**
       - `power`: CapabilityType enum value representing the desired power.
     - **Return Values:** Double - The power level of the specified capability.

   - **`powerIncrease(CapabilityType power, double value)`**:
     - **Description:** Increases the power level associated with the specified `CapabilityType` by the given `value`.
     - **Parameters:**
       - `power`: CapabilityType enum value representing the power to increase.
       - `value`: Double representing the amount of increase.

   - **`setPowers(double speed, double fightingSkills, double strength, double intelligence, double energy, double force)`**:
     - **Description:** Initializes the character's powers by setting values for each capability type in the `powers` map.
     - **Parameters:**
       - `speed`: Double representing the initial speed power level.
       - `fightingSkills`: Double representing the initial fighting skills power level.
       - `strength`: Double representing the initial strength power level.
       - `intelligence`: Double representing the initial intelligence power level.
       - `energy`: Double representing the initial energy power level.
       - `force`: Double representing the initial force power level.



**5. Pseudo Code:**

```
// Class: Character

// Constructor: Character(name, image, location, travelTo, state, board, population)
  1. Initialize attributes (name, image, location, travelTo, state, board, population) using provided values.
  2. Set initial health to INITIAL_HEALTH_VALUE.
  3. Generate random power values for each capability type within defined ranges:
    - Speed = Math.random() * POWERS_MULTIPLIER + POWERS_MIN_VALUE
    - Fighting Skills = Math.random() * POWERS_MULTIPLIER + POWERS_MIN_VALUE
    - Strength = Math.random() * STRENGTH_MULTIPLIER + POWERS_MIN_VALUE
    - Intelligence = Math.random() * POWERS_MULTIPLIER + POWERS_MIN_VALUE
    - Energy = Math.random() * POWERS_MULTIPLIER + POWERS_MIN_VALUE
    - Force = Math.random() * POWERS_MULTIPLIER + POWERS_MIN_VALUE
  4. Store generated power values in the powers map using CapabilityType enums as keys.

// Method: killCharacter()
  1. Set health to 0.0.
  2. Call the inherited kill() method from the Human class.

// Method: getFightWith()
  1. Return the value of fightWith attribute.

// Method: setFightWith(character)
  1. Assign the provided character object to the fightWith attribute.

// Method: getHealth()
  1. Return the current value of health attribute.

// Method: healthDecrease(value)
  1. Subtract the provided value from the current health attribute.

// Method: getPower(power)
  1. Retrieve the power value associated with the specified CapabilityType from the powers map.

// Method: powerIncrease(power, value)
  1. Increase the power value associated with the specified CapabilityType in the powers map by the provided value.

// Method: setPowers(speed, fightingSkills, strength, intelligence, energy, force)
  1. Store the provided values for each capability type in the powers map using CapabilityType enums as keys.



```


**6. Dependencies and Libraries:**

- **java.awt.image.BufferedImage**: Used to represent images within the game.
- **java.util.HashMap**: Provides a data structure for storing character powers.
- **java.util.Map**: Defines the interface for map data structures.
- **pl.board.City, pl.board.Place, pl.board.Board**: These classes likely represent elements of the game board and its functionality.

- **pl.population.Human**: This class is a parent class to `Character` and provides basic functionalities shared by all characters in the game.
- **pl.powerSource.Capability.CapabilityType**: An enum defining different types of character capabilities (e.g., speed, fighting skills).



