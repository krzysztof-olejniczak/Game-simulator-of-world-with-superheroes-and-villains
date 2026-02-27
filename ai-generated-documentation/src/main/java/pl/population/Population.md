![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Population.java Documentation

**1. Overview:**

The `Population` class manages all human characters within a game world. It stores lists of civilians, superheroes, and villains, allowing for easy access and manipulation of each character type. The class provides methods to add random civilians to the population, retrieve the entire population list, and access individual lists of civilians, superheroes, and villains.

**2. Package/module name:** `pl.population`

**3. Class/file name:** `Population.java`

**4. Detailed Documentation:**


   - **`civilians`**:
     - **Description:** A `LinkedList` containing all civilian characters in the game.
     - **Type:** List<Civilian>

   - **`superheroes`**:
     - **Description:** A `LinkedList` containing all superhero characters in the game.
     - **Type:** List<Character>

   - **`villains`**:
     - **Description:** A `LinkedList` containing all villain characters in the game.
     - **Type:** List<Character>

   - **`addRandomCivilians(int number, Board board)`**:
     - **Description:** Adds a specified number of random civilian characters to the population. 
     - **Parameters:**
       - `number`: Integer - The desired number of civilians to create.
       - `board`: Board - The game board object containing cities and locations.
     - **Return Values:** None
     - **Important Logic:**
       1. Finds cities with available empty neighborhoods on the board.
       2. Iterates until the desired number of civilians is created or all suitable cities are filled.
       3. For each civilian:
         - Generates a random city from the list of cities with empty neighborhoods.
         - Creates a new `Civilian` object with randomly generated name, surname, image, location within the chosen city, and references to the board and population object.
         - Adds the civilian to the `civilians` list.
         - Starts a new thread for the civilian (likely to handle its movement or actions).
         - Removes the city from the list if it has no more empty neighborhoods.
         - Breaks the loop if there are no suitable cities left.

   - **`getWholePopulation()`**:
     - **Description:** Returns a combined list containing all civilians, superheroes, and villains.
     - **Parameters:** None
     - **Return Values:** List<Human> - A list containing all characters in the population.

   - **`getCivilians()`**:
     - **Description:** Returns the list of all civilian characters.
     - **Parameters:** None
     - **Return Values:** List<Civilian> - The list of civilians.

   - **`getSuperheroes()`**:
     - **Description:** Returns the list of all superhero characters.
     - **Parameters:** None
     - **Return Values:** List<Character> - The list of superheroes.

   - **`getVillains()`**:
     - **Description:** Returns the list of all villain characters.
     - **Parameters:** None
     - **Return Values:** List<Character> - The list of villains.



**5. Pseudo Code:**


```
// Class: Population

// Constructor: Population()
  1. Initialize empty lists for civilians, superheroes, and villains.

// Method: addRandomCivilians(number, board)
  1. Get a list of cities with available empty neighborhoods from the board.
  2. While the number of civilians to create is greater than 0:
    - Select a random city from the list of cities with empty neighborhoods.
    - Create a new Civilian object with randomly generated name, surname, image, location within the chosen city, and references to the board and population object.
    - Add the civilian to the civilians list.
    - Start a new thread for the civilian.
    - If the chosen city has no more empty neighborhoods:
      - Remove it from the list of cities with available empty neighborhoods.
    - If there are no suitable cities left, break the loop.

// Method: getWholePopulation()
  1. Create a new list to store all characters.
  2. Add all civilians to the new list.
  3. Add all superheroes to the new list.
  4. Add all villains to the new list.
  5. Return the new list containing all characters.

// Method: getCivilians()
  1. Return the list of civilians.

// Method: getSuperheroes()
  1. Return the list of superheroes.

// Method: getVillains()
  1. Return the list of villains.



```


**6. Dependencies and Libraries:**

- **java.util.LinkedList**: Used for storing lists of characters. Equivalent libraries in other languages include `list` (Python), `std::vector` (C++).
- **pl.board.* (Board, City, District, Intersection, Place, Road)**: Classes representing game board elements and locations within the game world. These likely depend on a specific framework or library for handling game logic and representation. 



