![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Place.java Documentation

**1. Overview:**

The `Place` class represents a generic location on a board or map within a simulation or game environment. It stores coordinates (x, y) and can hold a reference to a `Human` object representing an individual present at that location. The class provides methods for accessing and modifying these attributes, as well as checking if a human is currently occupying the place.

**2. Package/module name:** `pl.board`

**3. Class/file name:** `Place.java`

**4. Detailed Documentation:**

   - **Constructor (`Place(int x, int y)`)**:
     - **Description:** Initializes a new `Place` object with the provided X and Y coordinates. Sets the initial state to empty (no human present).
     - **Parameters:**
       - `x`: The X coordinate of the place on the board.
       - `y`: The Y coordinate of the place on the board.
     - **Return Values:** None

   - **Constructor (`Place()`)**:
     - **Description:** Empty constructor required for XML serialization.
     - **Parameters:** None
     - **Return Values:** None

   - **`setEmpty(Human human)`**:
     - **Description:** Sets the place as empty if the provided `Human` object is currently occupying it. 
     - **Parameters:**
       - `human`: The `Human` object potentially present at the place.
     - **Return Values:** None

   - **`getX()`**:
     - **Description:** Returns the X coordinate of the place.
     - **Parameters:** None
     - **Return Values:** An integer representing the X coordinate.

   - **`setX(int x)`**:
     - **Description:** Sets the X coordinate of the place to the provided value.
     - **Parameters:**
       - `x`: The new X coordinate.
     - **Return Values:** None

   - **`getY()`**:
          - **Description:** Returns the Y coordinate of the place.
     - **Parameters:** None
     - **Return Values:** An integer representing the Y coordinate.

   - **`setY(int y)`**:
     - **Description:** Sets the Y coordinate of the place to the provided value.
     - **Parameters:**
       - `y`: The new Y coordinate.
     - **Return Values:** None

   - **`getOnSpot()`**:
     - **Description:** Returns the `Human` object currently occupying the place, or `null` if it is empty.
     - **Parameters:** None
     - **Return Values:** A `Human` object or `null`.

   - **`setOnSpot(Human onSpot)`**:
     - **Description:** Sets the `Human` object occupying the place to the provided value.
     - **Parameters:**
       - `onSpot`: The `Human` object to be placed at the location.
     - **Return Values:** None



**5. Pseudo Code:**

```
// Class: Place

// Constructor: Place(x, y)
  1. Set x coordinate to input value 'x'.
  2. Set y coordinate to input value 'y'.
  3. Set the 'onSpot' attribute to null (empty).

// Constructor: Place()
  1. No initialization required.

// Method: setEmpty(human)
  1. If the 'onSpot' attribute is equal to the provided 'human':
    - Set 'onSpot' attribute to null.

// Method: getX()
  1. Return the value of the 'x' coordinate.

// Method: setX(x)
  1. Update the 'x' coordinate with the input value 'x'.

// Method: getY()
  1. Return the value of the 'y' coordinate.

// Method: setY(y)
  1. Update the 'y' coordinate with the input value 'y'.

// Method: getOnSpot()
  1. Return the value of the 'onSpot' attribute.

// Method: setOnSpot(human)
  1. Set the 'onSpot' attribute to the provided 'human' object.



```


**6. Dependencies and Libraries:**

- **java.lang.Object**: Base class for all classes in Java, providing fundamental methods like `toString()`, `equals()`, etc. 
- **pl.population.Human**: A custom class representing a human individual within the simulation or game environment.



