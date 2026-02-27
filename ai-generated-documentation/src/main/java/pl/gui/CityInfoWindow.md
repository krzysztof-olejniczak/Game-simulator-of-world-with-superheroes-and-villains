![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## CityInfoWindow.java Documentation

**1. Overview:**

The `CityInfoWindow` class displays information about a specific city in a game or simulation. It presents details like the city's name, number of citizens, size, destruction status, capital city designation, and a list of power sources within the city. The window also updates dynamically to reflect changes in the city's state.

**2. Package/module name:** `pl.gui`

**3. Class/file name:** `CityInfoWindow.java`

**4. Detailed Documentation:**

   - **Constructor (`CityInfoWindow(City city)`)**:
     - **Description:** Initializes a new `CityInfoWindow` object with the provided city data. Sets up the window's layout and content based on the city information.
     - **Parameters:**
       - `city`: A `City` object representing the city to be displayed.
     - **Return Values:** None

   - **`run()`**:
     - **Description:** The main thread function for updating the window's content. Continuously updates GUI elements with current city data until the `running` flag is set to false (when the window is closed).
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. Updates labels with city name, number of citizens, size, destruction status, capital city designation, and power source information.
       2. Uses `Thread.sleep(TIME_TO_SLEEP)` to control the update frequency (500 milliseconds).
       3. Handles potential `InterruptedException` during sleep.

   - **`formWindowClosed(java.awt.event.WindowEvent evt)`**:
     - **Description:** Called when the window is closed. Sets the `running` flag to false, indicating that the update thread should stop, and informs the city object that its info window has been closed by setting the `infoWindow` property to null.
     - **Parameters:**
       - `evt`: A `WindowEvent` object representing the window closing event.
     - **Return Values:** None

**5. Data Structures and Variables:**

   - `city`: A `City` object containing all information about the displayed city.
   - `running`: A boolean flag indicating whether the update thread is currently running.


**6. Dependencies and Libraries:**

   - **java.util.logging**: Used for logging messages (Level.SEVERE).
   - **javax.swing**: Provides GUI elements like JFrame, JLabel, etc.
   - **pl.board**: Contains the `City` class representing a city object.
   - **pl.powerSource**: Contains classes `PowerSource` and `Capability` related to power sources and their capabilities.
   - **pl.resources**: Contains the `Files` class for handling image loading.

**7. Pseudo Code:**



```
// Class: CityInfoWindow

// Constructor: CityInfoWindow(city)
  1. Initialize GUI elements (labels, etc.).
  2. Set window title to "City".
  3. Set city object.
  4. Start update thread.

// Method: run()
  1. While running flag is true:
    2. Get current city data from the `city` object.
    3. Update GUI elements with city name, number of citizens, size, destruction status, capital city designation, and power source information.
    4. Sleep for TIME_TO_SLEEP milliseconds.

// Method: formWindowClosed(evt)
  1. Set running flag to false.
  2. Inform the city object that its info window has been closed (set `infoWindow` property to null).



```


**8. Edge Cases and Error Handling:**

   - **InterruptedException**: The `run()` method handles potential `InterruptedException` during sleep using a `try-catch` block. It logs the error but does not explicitly rethrow it, allowing the thread to exit gracefully when interrupted.
   - **Null City Object**: The constructor assumes that a valid `City` object is provided. If a null object is passed, the code will likely throw an exception during initialization or access attempts.



