![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## MainWindow.java Documentation

**1. Overview:**

The `MainWindow` class represents the main graphical user interface (GUI) window for a game simulator featuring superheroes and villains. It displays a visual representation of the game world, allows users to interact with it through buttons, and provides feedback through text messages. 

**2. Package/module name:** `pl.gui`

**3. Class/file name:** `MainWindow.java`

**4. Detailed Documentation:**

   - **Constructor (`MainWindow(MapDefinition map, Board board, Population population)`)**:
     - **Description:** Initializes the main window with a given map definition, game board, and population of characters. Sets up the GUI layout, including buttons for controlling the game, adding superheroes and civilians, and displaying messages.
     - **Parameters:**
       - `map`: A `MapDefinition` object defining the visual appearance of the game world.
       - `board`: A `Board` object representing the game board where characters interact.
       - `population`: A `Population` object containing the superheroes and civilians in the game.
     - **Return Values:** None

   - **`setButtonsNotVisible()`**:
     - **Description:** Hides all buttons on the main window panel, likely used to disable user interaction during specific game states.
     - **Parameters:** None
     - **Return Values:** None

   - **`getObjectsPanel()`**:
     - **Description:** Returns a reference to the `ObjectsPanel`, which is responsible for displaying the visual representation of characters and objects on the game board.
     - **Parameters:** None
     - **Return Values:** An `ObjectsPanel` object.

   - **`setMessageText(String message)`**:
     - **Description:** Sets the text displayed in the message area at the top of the main window. Used to provide feedback and information to the user.
     - **Parameters:**
       - `message`: A string containing the text to be displayed.
     - **Return Values:** None

   - **`addCivilianButtonActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Called when the "Add Civilian" button is clicked. Creates a new window (`NewCivilianWindow`) for adding a civilian character to the game world.
     - **Parameters:** `evt`: An `ActionEvent` object representing the button click event.
     - **Return Values:** None

   - **`gameRunningButtonActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Called when the "Run Game" or "Stop Game" button is clicked. Toggles the game state between running and paused, updates the button text accordingly, and manages the time tracking for breaks during gameplay.
     - **Parameters:** `evt`: An `ActionEvent` object representing the button click event.
     - **Return Values:** None

   - **`addSuperheroButtonActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Called when the "Add Superhero" button is clicked. Creates a new window (`NewSuperheroWindow`) for adding a superhero character to the game world.
     - **Parameters:** `evt`: An `ActionEvent` object representing the button click event.
     - **Return Values:** None



**5. Pseudo Code:**

```
// Class: MainWindow

// Constructor: MainWindow(MapDefinition map, Board board, Population population)
  1. Set window title to "Game simulator of world with superheroes and villains".
  2. Set window size based on the board dimensions and top panel height.
  3. Initialize GUI components:
    - Create a panel for buttons (panelOfButtons).
      - Add buttons for "Run Game", "Add Superhero", and "Add Civilian".
      - Add a text area for displaying messages (messageTextArea).
    - Create an ObjectsPanel to display the game world.
  4. Set up event listeners for button clicks:
    - For "Add Superhero" button:
      - Open NewSuperheroWindow to add a new superhero.
    - For "Add Civilian" button:
      - Open NewCivilianWindow to add a new civilian.
    - For "Run Game" button:
      - Toggle the game state between running and paused.
      - Update the button text accordingly.
      - Manage time tracking for breaks during gameplay.

// Method: setButtonsNotVisible()
  1. Hide all buttons on panelOfButtons.

// Method: getObjectsPanel()
  1. Return the ObjectsPanel object.

// Method: setMessageText(String message)
  1. Set the text of messageTextArea to the provided message.



```


**Dependencies and Libraries:**

- **javax.swing**: Provides GUI elements like JFrame, JPanel, JButton, JLabel, etc. (Java).
- **java.awt**: Provides basic graphical primitives and layout managers (Java).
- **java.util.Date**: Used for time tracking (Java).



