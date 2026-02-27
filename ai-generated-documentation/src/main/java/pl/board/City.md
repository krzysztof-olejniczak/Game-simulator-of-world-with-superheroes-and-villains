![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## City.java Documentation

**1. Overview:**

This Java class `City` represents a single city on a game board. It manages attributes like name, size, districts, inhabitants, power sources, and connections to other cities. The class also provides methods for interacting with the city, such as adding power sources, finding empty districts, and managing citizens.


**2. Package/Module Name:** `pl.board`

**3. Class/File Name:** `City.java`

**4. Detailed Documentation:**

   - **Constructor (`City(String name, int sideLength, boolean capital, int coordX, int coordY, int pixelsPerField, int subtitlesX, int subtitlesY, int subtitlesWidth, int subtitlesHeight)`)**:
     - **Description:** Initializes a new `City` object with the given parameters. 
     - **Parameters:**
       - `name`: The name of the city.
       - `sideLength`: The side length of the city grid (squared gives total number of districts).
       - `capital`: A boolean indicating whether this is the capital city.
       - `coordX`: X coordinate on the board.
       - `coordY`: Y coordinate on the board.
       - `pixelsPerField`: The number of pixels per field unit on the board.
       - `subtitlesX`, `subtitlesY`, `subtitlesWidth`, `subtitlesHeight`: Coordinates and dimensions for displaying the city name on the map.
     - **Return Values:** None

   - **Constructor (`City()`)**:
     - **Description:** Empty constructor required for XML serialization.
     - **Parameters:** None
     - **Return Values:** None

   - **`findEmptyNeighbourhood()`**:
     - **Description:** Searches for an empty district within the city's grid. 
     - **Parameters:** None
     - **Return Values:** A `District` object representing the found empty district, or `null` if no empty districts exist.
     - **Important Logic:** Iterates through each district in the `districts` array and returns the first one with an empty spot (`getOnSpot()` returns null).

   - **`findNotFightingHumanInCity(Class<? extends Human> classOfHuman)`**:
     - **Description:** Finds a human of the specified class within the city. If the class is `Character`, it additionally checks if the character is not currently fighting.
     - **Parameters:** 
       - `classOfHuman`: The class of the human to search for (e.g., `Warrior.class`).
     - **Return Values:** A `Human` object matching the specified class and conditions, or `null` if no such human is found.
     - **Important Logic:** Iterates through each district in the city grid. For each spot, it checks if:
       1. The spot contains an object of the given class (`classOfHuman.isInstance(this.districts[x][y].getOnSpot())`).
       2. If the spot is a `Character`, it's not currently fighting (`((Character) this.districts[x][y].getOnSpot()).getFightWith() == null`).

   - **`addPowerSourceToCity(PowerSource powerSource)`**:
     - **Description:** Adds a given `PowerSource` object to the city's list of power sources.
     - **Parameters:** 
       - `powerSource`: The `PowerSource` object to add.
     - **Return Values:** None

   - **`destroy()`**:
     - **Description:** Sets the `destroyed` flag of the city to true, indicating that the city has been destroyed.
     - **Parameters:** None
     - **Return Values:** None

   - **`incrementNumberOfCitizens()`**:
     - **Description:** Increases the number of citizens in the city by 1.
     - **Parameters:** None
     - **Return Values:** None

   - **`decrementNumberOfCitizens()`**:
     - **Description:** Decreases the number of citizens in the city by 1, ensuring the count doesn't go below zero.
     - **Parameters:** None
     - **Return Values:** None

   - **`getName()`, `setName(String name)`, `getSideLength()`, `setSideLength(int sideLength)`, `getDistricts()`, `setDistricts(District[][] districts)`, `setDistrict(int x, int y, Place district)`, `isCapital()`, `setCapital(boolean capital)`, `isDestroyed()`, `setDestroyed(boolean destroyed)`, `getNumberOfCitizens()`, `setNumberOfCitizens(int numberOfCitizens)`, `getEntry()`, `setEntry(Place entry)`, `getDeparture()`, `setDeparture(Place departure)`, `setEntryDeparture(Place entry, Place departure)`, `getPowerSources()`, `setPowerSources(List<PowerSource> powerSources)`, `getSubtitlesX()`, `setSubtitlesX(int subtitlesX)`, `getSubtitlesY()`, `setSubtitlesY(int subtitlesY)`, `getSubtitlesWidth()`, `setSubtitlesWidth(int subtitlesWidth)`, `getSubtitlesHeight()`, `setSubtitlesHeight(int subtitlesHeight)`, `getInfoWindow()`, `setInfoWindow(JFrame infoWindow)`**:
     - **Description:** These methods provide getters and setters for various attributes of the `City` object.

**5. Pseudo Code:**



```
// City Initialization

1. Initialize city name, side length, capital status, coordinates, pixels per field, subtitles coordinates and dimensions.
2. Create a 2D array to represent districts within the city.
3. Set the destroyed flag to false initially.
4. Set the number of citizens to zero.
5. Create an empty list to store power sources.

// Finding an Empty District

1. Iterate through each district in the 2D array.
2. For each district:
    - Check if the spot on the district is empty (returns null).
    - If empty, return the district object.
3. If no empty districts are found, return null.

// Finding a Human of Specific Class Not Fighting

1. Iterate through each district in the city grid.
2. For each district:
    - Check if the spot contains an object of the specified class using `classOfHuman.isInstance()`.
    - If it is of the correct class, check if it's a Character and not currently fighting (`((Character) this.districts[x][y].getOnSpot()).getFightWith() == null`).
    - If both conditions are met, return the human object.
3. If no matching human is found, return null.

// Adding a Power Source

1. Add the given power source to the list of power sources in the city.

// Destroying the City

1. Set the destroyed flag to true.

// Managing Citizens

1. Increment the number of citizens by 1.
2. Decrement the number of citizens by 1, ensuring it doesn't go below zero.



```


**6. Dependencies:**

- `District` class (assumed to be defined elsewhere)
- `PowerSource` class (assumed to be defined elsewhere)
- `Human` class (assumed to be defined elsewhere)
- `Character` class (assumed to be defined elsewhere)
- `JFrame` class (from Java Swing library)



