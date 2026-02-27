![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## CharacterInfoWindow.java Documentation

**1. Overview:**

The `CharacterInfoWindow` class displays information about a character in a game or simulation. It presents details like health, intelligence, force, speed, strength, energy, fighting skills, state, and travel destination. The window also allows users to change the character's travel destination (for superheroes) and delete the character (for superheroes).

**2. Package/module name:** `pl.gui`

**3. Class/file name:** `CharacterInfoWindow.java`

**4. Detailed Documentation:**

   - **Constructor (`CharacterInfoWindow(Character character, Board board)`)**:
     - **Description:** Initializes a new `CharacterInfoWindow` object with the provided character and board. Sets up the window's layout and content based on the character type (superhero or villain).
     - **Parameters:**
       - `character`: A `Character` object representing the character to be displayed.
       - `board`: A `Board` object representing the game board where the character operates.
     - **Return Values:** None

   - **`cityComboBoxActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Handles user selection of a city from the `cityComboBox`. Updates the character's travel destination to the selected city.
     - **Parameters:**
       - `evt`: An `ActionEvent` object representing the event triggered by the user selecting an item in the combo box.
     - **Return Values:** None

   - **`deleteButtonActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Handles button click on the "delete superhero" button. Sets the character's state to killed, closes the window, and removes the character from the game.
     - **Parameters:**
       - `evt`: An `ActionEvent` object representing the event triggered by the user clicking the button.
     - **Return Values:** None

   - **`formWindowClosed(java.awt.event.WindowEvent evt)`**:
     - **Description:** Handles window closure event. Sets the character's `infoWindow` to null, indicating that the window is closed.
     - **Parameters:**
       - `evt`: A `WindowEvent` object representing the window closing event.
     - **Return Values:** None

   - **`run()`**:
     - **Description:** The main thread function for updating the window's content. Continuously updates character information, state, and travel destination until the character is killed or the window is closed.
     - **Parameters:** None
     - **Return Values:** None


**5. Pseudo Code:**

```
// Class: CharacterInfoWindow

// Constructor: CharacterInfoWindow(character, board)
  1. Initialize GUI elements (labels, buttons, combo box).
  2. Set window title based on character type ("Superhero" or "Villain").
  3. If character is a villain:
    - Hide city combo box and delete button.
  4. If character is a superhero:
    - Populate city combo box with cities from the board.
  5. Set initial values for GUI elements based on character data (name, health, powers, state, travel destination).

// Method: run()
  1. While running flag is true:
    2. Update GUI elements with current character data:
      - Image label: Set to character's image.
      - Name label: Display character's name.
      - Health label: Display character's health value.
      - Power labels: Display values for intelligence, force, speed, strength, energy, and fighting skills.
      - State label: Display character's current state (traveling, in city, fighting).
      - City label/combo box: Update based on character type and travel destination.
    3. Check if character is killed:
      - If true, break the loop and close the window.
    4. Sleep for TIME_TO_SLEEP milliseconds to control update frequency.

// Method: cityComboBoxActionPerformed(evt)
  1. Get selected city from combo box.
  2. Update character's travel destination to the selected city.

// Method: deleteButtonActionPerformed(evt)
  1. Set character's state to killed.
  2. Close the window.



```


**6. Dependencies and Libraries:**

- **java.util.logging**: Used for logging messages (Level.SEVERE).
- **javax.swing**: Provides GUI elements like JFrame, JLabel, JComboBox, JButton.
- **pl.population**: Contains classes `Character`, `Superhero`, and `Villain`.
- **pl.board**: Contains the `Board` class representing the game board.



