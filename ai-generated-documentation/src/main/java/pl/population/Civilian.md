![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Civilian.java Documentation

**1. Overview:**

The `Civilian` class represents a non-player character (NPC) inhabiting a game world. It extends the `Inhabitant` class and adds functionalities specific to civilian behavior, such as movement between cities, reacting to city destruction, and random actions like traveling or staying in a location. The code simulates basic civilian life within a structured environment.

**2. Package/module name:** `pl.population`

**3. Class/file name:** `Civilian.java`

**4. Detailed Documentation:**


   - **`TRAVEL_PROBABILITY`, `STOP_ON_ROAD_PROBABILITY`, `GO_AFTER_STOP_PROBABILITY`**:
     - **Description:** Constants defining probabilities for civilian actions like traveling, stopping on roads, and resuming movement after stopping. These values influence the randomness of civilian behavior within the game world.

   - **`Civilian(name, surname, image, location, board, population)`**:
     - **Description:** Constructor for the `Civilian` class. Initializes a new civilian with provided name, surname, image, initial location, game board, and population data. Calls the superclass constructor to set up basic inhabitant attributes.

   - **`run()`**:
     - **Description:** Main method executed by each civilian thread. Simulates the civilian's actions within the game loop. Continuously checks if the game is running and updates the civilian's state based on its current location and circumstances. Handles sleeping, traveling, and reacting to city destruction events.

   - **`city()`**:
     - **Description:** Method executed when the civilian is in a city. Checks for city destruction and adjusts travel plans accordingly. If the home town is destroyed, it seeks a new home town within the game board. Otherwise, it may choose to travel randomly or remain in the current city based on probabilities.

   - **`travelling()`**:
     - **Description:** Method executed when the civilian is traveling between locations. Checks for destination destruction and adjusts travel plans accordingly. If traveling on a road, there's a chance to stop or resume movement based on defined probabilities.

**5. Dependencies and Libraries:**


  - **java.awt.image.BufferedImage**: Used to represent images within the game.
  - **java.util.logging.Level, java.util.logging.Logger**: Used for logging messages related to thread execution and potential errors.
  - **pl.Main.Main**: Likely a class containing the main game loop and control logic.
  - **pl.board.Board, pl.board.City, pl.board.District, pl.board.Road**: Classes representing the game board, cities, districts, and roads within the game world.
  - **pl.resources.Files**: A class potentially handling file loading and image management.



**6. Pseudo Code:**

```
// Class: Civilian

// Constructor: Civilian(name, surname, image, location, board, population)
  1. Initialize attributes using provided values.
  2. Call superclass constructor to initialize Inhabitant attributes.

// Method: run()
  1. While game is running:
    - Check current state (IN_CITY or TRAVELING).
      - If IN_CITY:
        - Call city() method.
      - If TRAVELING:
        - Call travelling() method.
    - Sleep for a specified time based on the current state.

// Method: city()
  1. Check if home town is destroyed:
    - If true:
      - Find a new home town (not destroyed) and set it as the travel destination.
      - Update civilian's state to TRAVELING.
    - Else:
      - Check if current city is the home town.
        - If not, set travel destination to home town and update state to TRAVELING.
        - If yes:
          - Generate a random number.
            - If the number meets a probability threshold:
              - Set travel destination to a random non-destroyed city.
              - Update state to TRAVELING.

// Method: travelling()
  1. Check if travel destination is destroyed:
    - If true:
      - Find a new travel destination (not destroyed) and update it.
  2. Check if the civilian is stopped:
    - If true:
      - Sleep for a specified time.
    - Else:
      - Check if current location is a road:
        - Generate random numbers to determine stopping or resuming movement based on probabilities.

```



