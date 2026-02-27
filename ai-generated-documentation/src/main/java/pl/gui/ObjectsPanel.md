![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## ObjectsPanel.java Documentation

**1. Overview:**

The `ObjectsPanel` class is a graphical panel that displays game elements like humans (characters and civilians) and cities on a map background. It handles mouse events to display information windows about selected objects. 

**2. Package/module name:** `pl.gui`

**3. Class/file name:** `ObjectsPanel.java`

**4. Detailed Documentation:**

   - **Constructor (`ObjectsPanel(BufferedImage background, MainWindow mainWindow, Board board, Population population)`)**:
     - **Description:** Initializes the panel with a background image, a reference to the main window, a game board object, and a population of characters. 
     - **Parameters:**
       - `background`: A `BufferedImage` representing the map background.
       - `mainWindow`: A `MainWindow` object representing the main application window.
       - `board`: A `Board` object containing the game world's layout and data.
       - `population`: A `Population` object holding all characters in the game.
     - **Return Values:** None

   - **`paintComponent(Graphics graphic)`**:
     - **Description:** Overrides the default paint method to draw elements on the panel. It draws the background image, destroyed cities, and humans from the population.
     - **Parameters:**
       - `graphic`: A `Graphics` object used for drawing.
     - **Return Values:** None
     - **Important Logic:**
       1. Draws the background image using `graphic.drawImage()`.
       2. Iterates through destroyed cities in the board and draws their images at their respective coordinates.
       3. Iterates through humans in the population, filtering for those with images available, and draws them at their specified positions.

   - **`mouseReleased(MouseEvent event)`**:
     - **Description:** Handles mouse release events to display information windows about clicked objects.
     - **Parameters:**
       - `event`: A `MouseEvent` object containing information about the mouse click.
     - **Return Values:** None
     - **Important Logic:**
       1. Iterates through humans in the population and checks if the click coordinates fall within their bounding rectangle. If so, it creates an appropriate information window (CharacterInfoWindow or CivilianInfoWindow) based on the human's type.
       2. For each city in the board, it performs a similar check for clicks within its boundaries and creates a CityInfoWindow if necessary.
       3. The created windows are made visible and set to be disposed of when closed.

   - **`mouseClicked(MouseEvent e)`, `mousePressed(MouseEvent e)`, `mouseEntered(MouseEvent e)`, `mouseExited(MouseEvent e)`**:
     - **Description:** These methods are overridden but do nothing, indicating they are not currently used in the code.



**5. Key Variables and Data Structures:**

   - **`background`**: A `BufferedImage` representing the map background image.
   - **`mainWindow`**: A `MainWindow` object referencing the main application window.
   - **`board`**: A `Board` object containing the game world's layout and data.
   - **`population`**: A `Population` object holding all characters in the game.

**6. Dependencies and Libraries:**

   - **javax.swing**: Provides GUI elements like JPanel, Graphics, MouseListener, JFrame, etc. (Java).
   - **java.awt**: Provides basic graphical primitives and layout managers (Java).



**7. Pseudo Code:**


```
// Class: ObjectsPanel

// Constructor: ObjectsPanel(BufferedImage background, MainWindow mainWindow, Board board, Population population)
  1. Set the background image to 'background'.
  2. Store the reference to the main window as 'mainWindow'.
  3. Store the game board object as 'board'.
  4. Store the population of characters as 'population'.
  5. Add a mouse listener to the panel using 'addMouseListener(this)'.

// Method: paintComponent(Graphics graphic)
  1. Draw the background image on the panel using 'graphic.drawImage()'.
  2. Iterate through each destroyed city in the board:
    - Draw the city's image at its corresponding coordinates on the panel.
  3. Iterate through each human in the population:
    - If the human has an image:
      - Draw the human's image at its specified coordinates on the panel.

// Method: mouseReleased(MouseEvent event)
  1. Iterate through each human in the population:
    - Check if the click coordinates fall within the human's bounding rectangle:
      - If yes, create an information window based on the human's type (CharacterInfoWindow or CivilianInfoWindow).
      - Set the window to be visible and dispose of it when closed.
  2. Iterate through each city in the board:
    - Check if the click coordinates fall within the city's bounding rectangle:
      - If yes, create a CityInfoWindow.
      - Set the window to be visible and dispose of it when closed.



```

**8. Edge Cases and Error Handling:**


The code handles edge cases by checking for valid data before performing operations. For example, in `mouseReleased()`, it checks if the click coordinates fall within the bounding rectangle of a human or city before creating an information window. 
