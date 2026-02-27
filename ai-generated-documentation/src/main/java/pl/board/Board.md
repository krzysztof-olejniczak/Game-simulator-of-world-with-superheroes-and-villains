![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Board.java Documentation

**1. Overview:**

This Java class `Board` represents a game board containing cities, roads, intersections, power sources, and other elements crucial for gameplay. It manages the placement and interactions of these elements, providing methods to find specific locations, calculate distances, and track game state information like destroyed cities and available power sources. 

**2. Package/Module Name:** `pl.board`

**3. Class/File Name:** `Board.java`

**4. Detailed Documentation:**

   - **Constructor (`Board()`)**:
     - **Description:** Empty constructor required for XML serialization. It initializes the board object without any initial data. 
     - **Parameters:** None
     - **Return Values:** None

   - **`findNotBusyRoad()`**:
     - **Description:** Finds a random, unoccupied road on the board. The method iterates through roads and intersections until it finds an empty one. If no empty road is found immediately, it waits for a short period (100 milliseconds) before trying again to avoid busy roads.
     - **Parameters:** None
     - **Return Values:** A `Place` object representing the found unoccupied road.
     - **Important Logic:** Uses a random walk approach to traverse the board and checks if each location is occupied before returning it. Implements a sleep mechanism (`Thread.sleep()`) to handle potential race conditions with busy roads.

   - **`findOtherNotDestroyedRandomCity(City lastCity)`**:
     - **Description:** Finds a random city that is not destroyed, excluding the `lastCity` if provided. 
     - **Parameters:** `lastCity`: The city to exclude from the search (optional).
     - **Return Values:** A `City` object representing the found non-destroyed city or `null` if all cities are destroyed.
     - **Important Logic:** Removes the `lastCity` from the list of potential candidates and returns a random city from the remaining alive cities.

   - **`findClosestCityAndCapitalAtTheEnd(Place placeToSearchFrom)`**:
     - **Description:** Finds the closest not destroyed city to the given starting `placeToSearchFrom`. If all cities are destroyed, it returns the capital city.
     - **Parameters:** `placeToSearchFrom`: The starting location for the search.
     - **Return Values:** A `City` object representing the found closest non-destroyed city or the capital city if no other cities exist.
     - **Important Logic:** Uses a breadth-first search algorithm to explore neighboring cities and returns the first encountered non-destroyed city.

   - **`findCitiesWithEmptyNeighbourhood()`**:
     - **Description:** Finds all cities that have at least one empty neighborhood (road or intersection).
     - **Parameters:** None
     - **Return Values:** A `List<City>` containing cities with empty neighborhoods, or `null` if no such cities exist.
     - **Important Logic:** Iterates through each city and checks if any of its neighboring locations are empty.

   - **`getCitiesNames()`**:
     - **Description:** Returns an array of strings representing the names of all cities on the board.
     - **Parameters:** None
     - **Return Values:** A `String[]` containing city names.

   - **`findCityIndex(City city)`**:
     - **Description:** Finds the index of a given city within the `cities` array.
     - **Parameters:** `city`: The `City` object to search for.
     - **Return Values:** An integer representing the index of the city in the `cities` array, or -1 if not found.

   - **`findCity(String cityName)`**:
     - **Description:** Finds a city by its name within the `cities` array.
     - **Parameters:** `cityName`: The name of the city to search for.
     - **Return Values:** A `City` object representing the found city, or `null` if not found.

   - **`sumOfPowerSources(CapabilityType capability)`**:
     - **Description:** Calculates the sum of potentials from all power sources with a specific `capability`.
     - **Parameters:** `capability`: The `CapabilityType` to filter power sources by.
     - **Return Values:** A double representing the total potential of matching power sources.

   - **`calcMaxNumberOfSuperheroes()`**:
     - **Description:** Calculates the maximum number of superheroes that can be created based on the total potential of all power sources.
     - **Parameters:** None
     - **Return Values:** An integer representing the maximum number of superheroes.

   - **`getAliveCities()`**:
     - **Description:** Returns a list of all cities that are not destroyed.
     - **Parameters:** None
     - **Return Values:** A `List<City>` containing alive cities.

   - **`getNumberOfCities()`**:
     - **Description:** Returns the total number of cities on the board.
     - **Parameters:** None
     - **Return Values:** An integer representing the number of cities.

   - **`getNumberOfDestroyedCities()`**:
     - **Description:** Returns the number of destroyed cities.
     - **Parameters:** None
     - **Return Values:** An integer representing the number of destroyed cities.

   - **`getCities()`**:
     - **Description:** Returns the array of `City` objects representing all cities on the board.
     - **Parameters:** None
     - **Return Values:** A `City[]` containing all city objects.

   - **`setCities(City[] cities)`**:
     - **Description:** Sets the array of `City` objects for the board.
     - **Parameters:** `cities`: The new array of `City` objects to set.
     - **Return Values:** None

   - **`getDestroyedCities()`**:
     - **Description:** Returns the list of destroyed cities.
     - **Parameters:** None
     - **Return Values:** A `List<City>` containing destroyed city objects.

   - **`setDestroyedCities(List<City> destroyedCities)`**:
     - **Description:** Sets the list of destroyed cities for the board.
     - **Parameters:** `destroyedCities`: The new list of destroyed city objects to set.
     - **Return Values:** None

   - **`getCapitalCity()`**:
     - **Description:** Returns the capital city object.
     - **Parameters:** None
     - **Return Values:** A `City` object representing the capital city.

   - **`setCapitalCity(City capitalCity)`**:
     - **Description:** Sets the capital city for the board.
     - **Parameters:** `capitalCity`: The new capital city object to set.
     - **Return Values:** None

   - **`getPowerSources()`**:
     - **Description:** Returns the list of power sources on the board.
     - **Parameters:** None
     - **Return Values:** A `List<PowerSource>` containing all power source objects.

   - **`setPowerSources(List<PowerSource> powerSources)`**:
     - **Description:** Sets the list of power sources for the board.
     - **Parameters:** `powerSources`: The new list of power source objects to set.
     - **Return Values:** None

   - **`getBoardLengthX()`**:
     - **Description:** Returns the horizontal length of the board in units (not necessarily pixels).
     - **Parameters:** None
     - **Return Values:** An integer representing the horizontal board length.

   - **`setBoardLengthX(int boardLengthX)`**:
     - **Description:** Sets the horizontal length of the board.
     - **Parameters:** `boardLengthX`: The new horizontal board length.
     - **Return Values:** None

   - **`getBoardLengthY()`**:
     - **Description:** Returns the vertical length of the board in units (not necessarily pixels).
     - **Parameters:** None
     - **Return Values:** An integer representing the vertical board length.

   - **`setBoardLengthY(int boardLengthY)`**:
     - **Description:** Sets the vertical length of the board.
     - **Parameters:** `boardLengthY`: The new vertical board length.
     - **Return Values:** None

   - **`getPixelsPerField()`**:
     - **Description:** Returns the number of pixels per field on the board.
     - **Parameters:** None
     - **Return Values:** An integer representing the pixel size per field.

   - **`setPixelsPerField(int pixelsPerField)`**:
     - **Description:** Sets the number of pixels per field on the board.
     - **Parameters:** `pixelsPerField`: The new number of pixels per field.
     - **Return Values:** None

   - **`getWidthInPixels()`**:
     - **Description:** Calculates and returns the total width of the board in pixels.
     - **Parameters:** None
     - **Return Values:** An integer representing the board width in pixels.

   - **`getHeightInPixels()`**:
     - **Description:** Calculates and returns the total height of the board in pixels.
     - **Parameters:** None
     - **Return Values:** An integer representing the board height in pixels.

   - **`getVerticalMargin()`**:
     - **Description:** Returns the vertical margin around the board in pixels.
     - **Parameters:** None
     - **Return Values:** An integer representing the vertical margin.

   - **`setVerticalMargin(int verticalMargin)`**:
     - **Description:** Sets the vertical margin around the board.
     - **Parameters:** `verticalMargin`: The new vertical margin value.
     - **Return Values:** None

   - **`getHorizontalMargin()`**:
     - **Description:** Returns the horizontal margin around the board in pixels.
     - **Parameters:** None
     - **Return Values:** An integer representing the horizontal margin.

   - **`setHorizontalMargin(int horizontalMargin)`**:
     - **Description:** Sets the horizontal margin around the board.
     - **Parameters:** `horizontalMargin`: The new horizontal margin value.
     - **Return Values:** None

   - **`getHumanWidth()`**:
     - **Description:** Returns the width of a human character in pixels.
     - **Parameters:** None
     - **Return Values:** An integer representing the human width.

   - **`setHumanWidth(int humanWidth)`**:
     - **Description:** Sets the width of a human character in pixels.
     - **Parameters:** `humanWidth`: The new human width value.
     - **Return Values:** None

   - **`getHumanHeight()`**:
     - **Description:** Returns the height of a human character in pixels.
     - **Parameters:** None
     - **Return Values:** An integer representing the human height.

   - **`setHumanHeight(int humanHeight)`**:
     - **Description:** Sets the height of a human character in pixels.
     - **Parameters:** `humanHeight`: The new human height value.
     - **Return Values:** None



**5. Pseudo Code:**


```
// Board Initialization

1. Initialize cities array with default values or load from file/database.
2. Initialize destroyedCities list as empty.
3. Set capitalCity to a specific city object.
4. Initialize powerSources list as empty.
5. Set boardLengthX and boardLengthY based on game configuration.
6. Set pixelsPerField based on display resolution or game settings.
7. Calculate widthInPixels and heightInPixels using board dimensions and pixel size.

// Finding a Random Unoccupied Road

1. Start at a random city in the cities array.
2. While true:
    - If current location is a road, check if it's occupied. 
        - If not occupied, return the road as the result.
    - Otherwise, move to the next neighboring location (road or intersection).
3. Sleep for TIME_TO_SLEEP_IF_ROAD_BUSY milliseconds before repeating step 2.

// Finding a Non-Destroyed City

1. Get list of alive cities by removing destroyed cities from the total cities.
2. If lastCity is provided, remove it from the aliveCities list.
3. If aliveCities list is empty, return null (all cities are destroyed).
4. Otherwise, randomly select a city from the aliveCities list and return it.

// Finding Closest City to Starting Point

1. Create a queue of places starting with the placeToSearchFrom.
2. While the queue is not empty:
    - Dequeue a place from the queue.
    - If the place is a city and not destroyed, return it as the result.
    - Otherwise, enqueue all neighboring places (roads and intersections) that haven't been visited yet.

// Finding Cities with Empty Neighborhoods

1. Create a list of cities with empty neighborhoods.
2. Iterate through each city:
    - If any of its neighbors are empty, add the city to the list.
3. Return the list of cities with empty neighborhoods.



```




**6. Dependencies and Libraries:**


* **Java XML API (javax.xml.parsers):** Used for XML serialization/deserialization of the board data.

* **java.util.concurrent.CopyOnWriteArrayList:** Used to efficiently manage the `destroyedCities` list, ensuring thread safety when adding destroyed cities.
* **java.util.Queue and java.util.LinkedList:** Used in the `findClosestCityAndCapitalAtTheEnd()` method for breadth-first search traversal.

**7. Security Considerations:**


This code does not handle any sensitive data or user input, so there are no specific security concerns. However, it's important to note that if this class were integrated into a larger application handling user input or external data, appropriate security measures should be implemented to prevent vulnerabilities like injection attacks or data breaches.



