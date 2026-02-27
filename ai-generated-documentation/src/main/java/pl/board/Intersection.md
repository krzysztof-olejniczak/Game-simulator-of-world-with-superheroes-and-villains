![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Intersection.java Documentation

**1. Overview:**

The `Intersection` class represents a junction on a road network within a game or simulation environment. It extends the `Road` class and provides additional functionality for managing multiple entries and departures, allowing for more complex traffic flow and interactions. 

The class stores information about the coordinates, pixel size, and associated places (entries, departures) of the intersection. It also includes methods to retrieve humans present at the intersection, find a suitable departure point towards a specific city, and manage the second entry and departure points.


**2. Package/module name:** `pl.board`

**3. Class/file name:** `Intersection.java`

**4. Detailed Documentation:**

   - **Constructor (`Intersection(int coordX, int coordY, int pixelsPerField)`)**:
     - **Description:** Initializes a new `Intersection` object with the provided coordinates and pixel size per field. It calls the superclass constructor to initialize basic road properties.
     - **Parameters:**
       - `coordX`: X coordinate of the intersection on the board.
       - `coordY`: Y coordinate of the intersection on the board.
       - `pixelsPerField`: Number of pixels representing one field unit on the board.
     - **Return Values:** None

   - **Constructor (`Intersection()`)**:
     - **Description:** Empty constructor required for XML serialization.
     - **Parameters:** None
     - **Return Values:** None

   - **`getHumansAround()`**:
     - **Description:** Retrieves a list of all humans present at the intersection, including those on the entry, departure, reverse way, and optional second entry and departure points. 
     - **Parameters:** None
     - **Return Values:** A `List<Human>` containing all humans around the intersection.

   - **`getProperDeparture(City city)`**:
     - **Description:** Finds a suitable departure point from the intersection leading towards the specified city. It uses a breadth-first search algorithm to traverse connected roads and intersections until it finds a departure point that leads to the target city.
     - **Parameters:**
       - `city`: The target city for which to find a suitable departure point.
     - **Return Values:** A `Place` object representing the found departure point, or `null` if no suitable path is found.

   - **`setEntry2Departure2(Place entry2, Place departure2)`**:
     - **Description:** Sets the second entry and departure points for the intersection.
     - **Parameters:**
       - `entry2`: The second entry point to the intersection.
       - `departure2`: The second departure point from the intersection.
     - **Return Values:** None

   - **`getEntry2()`**:
     - **Description:** Returns the second entry point of the intersection.
     - **Parameters:** None
     - **Return Values:** A `Place` object representing the second entry point, or `null` if not set.

   - **`setEntry2(Place entry2)`**:
     - **Description:** Sets the second entry point for the intersection.
     - **Parameters:**
       - `entry2`: The new second entry point to be set.
     - **Return Values:** None

   - **`getDeparture2()`**:
     - **Description:** Returns the second departure point of the intersection.
     - **Parameters:** None
     - **Return Values:** A `Place` object representing the second departure point, or `null` if not set.

   - **`setDeparture2(Place departure2)`**:
     - **Description:** Sets the second departure point for the intersection.
     - **Parameters:**
       - `departure2`: The new second departure point to be set.
     - **Return Values:** None



**5. Pseudo Code:**

```
// Class: Intersection

// Constructor: Intersection(coordX, coordY, pixelsPerField)
  1. Call the superclass constructor (Road) with provided coordinates and pixel size.

// Method: getHumansAround()
  1. Create an empty list to store humans.
  2. Add humans from entry, departure, reverse way, entry2, and departure2 to the list.
  3. Filter out null values from the list.
  4. Return the filtered list of humans.

// Method: getProperDeparture(city)
  1. Create a queue to store pairs of Place objects and their corresponding Road objects.
  2. Add the current intersection's departure and departure2 to the queue.
  3. While the queue is not empty:
    - Dequeue a pair from the queue.
    - If the key (Place) is null, continue to the next iteration.
    - If the key is a City object and it matches the target city, return the value (Road).
    - If the key is an Intersection object:
      - Add its departure and departure2 to the queue.
    - Otherwise, add the Road's departure to the queue.
  4. Return null if no suitable path is found.

// Method: setEntry2Departure2(entry2, departure2)
  1. Set the entry2 attribute to the provided entry2 object.
  2. Set the departure2 attribute to the provided departure2 object.

// Method: getEntry2()
  1. Return the value of the entry2 attribute.

// Method: setEntry2(entry2)
  1. Set the entry2 attribute to the provided entry2 object.

// Method: getDeparture2()
  1. Return the value of the departure2 attribute.

// Method: setDeparture2(departure2)
  1. Set the departure2 attribute to the provided departure2 object.



```


**6. Dependencies and Libraries:**

- **javafx.util.Pair**: Used for storing pairs of objects (Place and Road). 
- **java.util.LinkedList**: Used as a data structure for lists and queues.
- **java.util.List**: Interface for list operations.



