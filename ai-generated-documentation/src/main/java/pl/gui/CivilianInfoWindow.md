![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## CivilianInfoWindow.java Documentation

**1. Overview:**

The `CivilianInfoWindow` class displays information about a specific civilian in a game or simulation. It presents details like the civilian's name, surname, hometown, current travel destination, and allows for interaction with their state (stopping/starting movement). The window also updates dynamically to reflect changes in the civilian's status and location.

**2. Package/module name:** `pl.gui`

**3. Class/file name:** `CivilianInfoWindow.java`

**4. Detailed Documentation:**

   - **Constructor (`CivilianInfoWindow(Civilian civilian, Board board)`)**:
     - **Description:** Initializes a new `CivilianInfoWindow` object with the provided civilian data and game board. Sets up the window's layout and content based on the civilian information.
     - **Parameters:**
       - `civilian`: A `Civilian` object representing the civilian to be displayed.
       - `board`: A `Board` object containing information about the game world, including cities.
     - **Return Values:** None

   - **`run()`**:
     - **Description:** The main thread function for updating the window's content. Continuously updates GUI elements with current civilian data until the `running` flag is set to false (when the window is closed).
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:**
       1. Updates labels with civilian's name, surname, hometown, and travel destination.
       2. Sets the "stop/go" button text based on the civilian's current movement state.
       3. Checks if the civilian is killed; if so, exits the loop and closes the window.
       4. Uses `Thread.sleep(TIME_TO_SLEEP)` to control the update frequency (500 milliseconds).
       5. Handles potential `InterruptedException` during sleep using a `try-catch` block.

   - **`deleteButtonActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Called when the "delete civilian" button is clicked. Kills the civilian and closes the window.
     - **Parameters:**
       - `evt`: An `ActionEvent` object representing the button click event.
     - **Return Values:** None
     - **Important Logic:**
       1. Sets `running` flag to false, indicating that the update thread should stop.
       2. Calls `civilian.killInhabitant()` to remove the civilian from the game world.
       3. Closes the window using `this.dispose()`.

   - **`stopButtonActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Called when the "stop/go" button is clicked. Toggles the civilian's movement state and updates the button text accordingly.
     - **Parameters:**
       - `evt`: An `ActionEvent` object representing the button click event.
     - **Return Values:** None
     - **Important Logic:**
       1. Calls `civilian.reverseStop()` to toggle the civilian's movement state.
       2. Updates the button text based on the new movement state: "go" if stopped, "stop" if moving.

   - **`cityComboBoxActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Called when a city is selected from the `cityComboBox`. Sets the civilian's travel destination to the selected city.
     - **Parameters:**
       - `evt`: An `ActionEvent` object representing the combobox selection event.
     - **Return Values:** None
     - **Important Logic:**
       1. Uses `board.findCityIndex()` to get the index of the selected city in the board's list of cities.
       2. Calls `civilian.setTravelTo()` with the found city object, updating the civilian's travel destination.

   - **`formWindowClosed(java.awt.event.WindowEvent evt)`**:
     - **Description:** Called when the window is closed. Sets the `running` flag to false and informs the civilian object that its info window has been closed.
     - **Parameters:**
       - `evt`: A `WindowEvent` object representing the window closing event.
     - **Return Values:** None
     - **Important Logic:**
       1. Sets `running` flag to false, stopping the update thread.
       2. Calls `civilian.setInfoWindow(null)` to inform the civilian object that its info window is no longer active.



**5. Data Structures and Variables:**

   - `civilian`: A `Civilian` object containing all information about the displayed civilian.
   - `running`: A boolean flag indicating whether the update thread is currently running.
   - `board`: A `Board` object containing information about the game world, including cities.



**6. Dependencies and Libraries:**

   - **java.util.logging**: Used for logging messages (Level.SEVERE).
   - **javax.swing**: Provides GUI elements like JFrame, JLabel, JComboBox, JButton, etc.
   - **pl.population**: Contains the `Civilian` class representing a civilian object.
   - **pl.board**: Contains the `Board` class representing the game world and its cities.



**7. Pseudo Code:**

```
// Class: CivilianInfoWindow

// Constructor: CivilianInfoWindow(civilian, board)
  1. Initialize GUI elements (labels, combobox, buttons).
  2. Set window title to "Civilian".
  3. Populate cityComboBox with names of cities from the board.
  4. Set civilian object and board variables.

// Method: run()
  1. While running flag is true:
    2. Update GUI elements with current civilian data:
      - ImageLabel: Set image to civilian's image.
      - NameLabel: Set text to civilian's name.
      - SurnameLabel: Set text to civilian's surname.
      - HomeTownLabel: Set text to civilian's hometown name.
      - CityComboBox: Select city based on civilian's travel destination.
      - StopButton: Set text to "go" if stopped, "stop" if moving.
    3. Check if civilian is killed:
      - If true, break the loop and close the window.
    4. Sleep for TIME_TO_SLEEP milliseconds.

// Method: deleteButtonActionPerformed(evt)
  1. Set running flag to false.
  2. Call civilian's killInhabitant() method.
  3. Close the window.

// Method: stopButtonActionPerformed(evt)
  1. Call civilian's reverseStop() method to toggle movement state.
  2. Update StopButton text accordingly.

// Method: cityComboBoxActionPerformed(evt)
  1. Get selected city index from combobox.
  2. Set civilian's travel destination to the corresponding city using board.findCityIndex().

// Method: formWindowClosed(evt)
  1. Set running flag to false.
  2. Inform civilian object that its info window is closed by calling setInfoWindow(null).



```


