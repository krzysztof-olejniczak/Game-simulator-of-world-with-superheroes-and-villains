![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Road.java Documentation

**1. Overview:**

The `Road` class represents a linear path within a simulated environment, such as a board game or city map. It connects two specific locations (`entry` and `departure`) and has a corresponding reverse road (`reverseWay`). The class manages the positions of humans on the road and provides methods to access and modify these connections.

**2. Package/module name:** `pl.board`

**3. Class/file name:** `Road.java`

**4. Detailed Documentation:**

   - **Constructor (`Road(int coordX, int coordY, int pixelsPerField)`)**:
     - **Description:** Initializes a new `Road` object with the provided X and Y coordinates on a board, and the number of pixels per field side length. It calls the parent class constructor to set the initial position.
     - **Parameters:**
       - `coordX`: The X coordinate of the road's starting point.
       - `coordY`: The Y coordinate of the road's starting point.
       - `pixelsPerField`: The number of pixels representing one unit on the board.
     - **Return Values:** None

   - **Constructor (`Road()`)**:
     - **Description:** Empty constructor required for XML serialization.
     - **Parameters:** None
     - **Return Values:** None

   - **`getHumansAround()`**:
     - **Description:** Retrieves a list of all humans present on the road, its entry point, and its departure point. It returns an empty list if no humans are found.
     - **Parameters:** None
     - **Return Values:** A `List<Human>` containing all humans associated with the road.

   - **`setEntryDepartureReverseWay(Place entry, Place departure, Road reverseWay)`**:
     - **Description:** Sets the entry point (`entry`), departure point (`departure`), and corresponding reverse road (`reverseWay`) for this road object.
     - **Parameters:**
       - `entry`: The `Place` object representing the starting point of the road.
       - `departure`: The `Place` object representing the ending point of the road.
       - `reverseWay`: The `Road` object representing the opposite direction of this road.
     - **Return Values:** None

   - **`getEntry()`**:
     - **Description:** Returns the entry point (`Place`) of the road.
     - **Parameters:** None
     - **Return Values:** A `Place` object representing the entry point.

   - **`setEntry(Place entry)`**:
     - **Description:** Sets a new entry point (`Place`) for the road.
     - **Parameters:**
       - `entry`: The new `Place` object to be set as the entry point.
     - **Return Values:** None

   - **`getDeparture()`**:
     - **Description:** Returns the departure point (`Place`) of the road.
     - **Parameters:** None
     - **Return Values:** A `Place` object representing the departure point.

   - **`setDeparture(Place departure)`**:
     - **Description:** Sets a new departure point (`Place`) for the road.
     - **Parameters:**
       - `departure`: The new `Place` object to be set as the departure point.
     - **Return Values:** None

   - **`getReverseWay()`**:
     - **Description:** Returns the reverse road (`Road`) associated with this road.
     - **Parameters:** None
     - **Return Values:** A `Road` object representing the opposite direction of this road.

   - **`setReverseWay(Road reverseWay)`**:
     - **Description:** Sets a new reverse road (`Road`) for this road.
     - **Parameters:**
       - `reverseWay`: The new `Road` object to be set as the reverse way.
     - **Return Values:** None



**5. Pseudo Code:**

```
// Class: Road

// Constructor: Road(coordX, coordY, pixelsPerField)
  1. Call parent class constructor (Place) with provided coordinates and pixelsPerField.
  2. Initialize entry, departure, and reverseWay to null.

// Constructor: Road()
  1. No initialization required.

// Method: getHumansAround()
  1. Create an empty list of humans.
  2. Add the human from the entry point to the list.
  3. Add the human from the departure point to the list.
  4. Add the human from the reverse way to the list.
  5. Filter the list to remove null values (if any).
  6. Return the filtered list of humans.

// Method: setEntryDepartureReverseWay(entry, departure, reverseWay)
  1. Set the entry point to the provided 'entry' object.
  2. Set the departure point to the provided 'departure' object.
  3. Set the reverse way to the provided 'reverseWay' object.

// Method: getEntry()
  1. Return the value of the 'entry' attribute.

// Method: setEntry(entry)
  1. Update the 'entry' attribute with the provided 'entry' object.

// Method: getDeparture()
  1. Return the value of the 'departure' attribute.

// Method: setDeparture(departure)
  1. Update the 'departure' attribute with the provided 'departure' object.

// Method: getReverseWay()
  1. Return the value of the 'reverseWay' attribute.

// Method: setReverseWay(reverseWay)
  1. Update the 'reverseWay' attribute with the provided 'reverseWay' object.



```


**6. Dependencies and Libraries:**

- **java.util.LinkedList**: Used for creating a dynamic list to store humans around the road.
- **java.util.List**: Interface defining common operations for lists, used in `getHumansAround()` method.
- **pl.population.Human**: A custom class representing a human individual within the simulation or game environment.



