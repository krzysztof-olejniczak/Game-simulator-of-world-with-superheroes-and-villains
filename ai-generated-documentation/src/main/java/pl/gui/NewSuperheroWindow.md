![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## NewSuperheroWindow.java Documentation

**1. Overview:**

The `NewSuperheroWindow` class provides a graphical user interface (GUI) window for adding new superhero characters to a game simulation. Users can input a name for the superhero, and the system automatically generates an image and assigns the superhero to an empty district within the capital city of the game board. 

**2. Package/module name:** `pl.gui`

**3. Class/file name:** `NewSuperheroWindow.java`

**4. Detailed Documentation:**

   - **Constructor (`NewSuperheroWindow(Board board, Population population)`)**:
     - **Description:** Initializes the window with a given game board and population object. Sets up the GUI layout, including text fields for name input, a button labeled "add", and labels for instructions. 
     - **Parameters:**
       - `board`: A `Board` object representing the game world where superheroes will be placed.
       - `population`: A `Population` object containing all existing superhero characters in the game.
     - **Return Values:** None

   - **`addButtonActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Called when the "add" button is clicked. 
     - **Parameters:**
       - `evt`: An `ActionEvent` object representing the button click event.
     - **Return Values:** None
     - **Important Logic:**
       1. Checks if the maximum number of superheroes allowed on the board has been reached (`population.getSuperheroes().size() < board.calcMaxNumberOfSuperheroes()`).
         - If the limit is reached, displays a message in the main window informing the user.
       2. Finds an empty district within the capital city of the board (`district = board.getCapitalCity().findEmptyNeighbourhood()`).
         - If no empty district is found, displays a message "This city is full" in the main window.
       3. Creates a new `Superhero` object using:
         - The name entered by the user (`this.nameField.getText()`).
         - A randomly generated image (`SuperheroFieldsGenerator.generateImage()`).
         - The found empty district.
         - References to the board and population objects.
       4. Adds the new superhero to the game population (`population.getSuperheroes().add(superhero)`).
       5. Starts a new thread for the superhero (`Thread thread = new Thread(superhero); thread.start();`) to simulate its actions in the game world.
       6. Clears any previous messages in the main window.
       7. Closes the `NewSuperheroWindow`.

**5. Key Variables and Data Structures:**

   - **`board`**: A `Board` object representing the game world where superheroes are placed.
   - **`population`**: A `Population` object containing all existing superhero characters in the game.



**6. Dependencies and Libraries:**


- **javax.swing**: Provides GUI elements like JFrame, JPanel, JButton, JTextField, JLabel, etc. (Java).
- **java.awt**: Provides basic graphical primitives and layout managers (Java).
- **java.util.Date**: Used for time tracking (Java).

**7. Pseudo Code:**



```
// Class: NewSuperheroWindow

// Constructor: NewSuperheroWindow(Board board, Population population)
  1. Set window title to "New superhero".
  2. Initialize GUI components:
    - Create a button labeled "add".
    - Create a text field for name input.
    - Add labels for instructions.
  3. Set the initial value of the name field to a randomly generated name using SuperheroFieldsGenerator.generateName().

// Method: addButtonActionPerformed(java.awt.event.ActionEvent evt)
  1. Get the number of existing superheroes on the board.
  2. Check if the maximum allowed number of superheroes has been reached:
    - If yes, display a message "Actually you cannot add more than [maxNumberOfSuperheroes] superheroes" in the main window.
    - If no, proceed to step 3.
  3. Find an empty district within the capital city on the board.
    - If no empty district is found:
      - Display a message "This city is full" in the main window.
    - If an empty district is found:
      1. Create a new Superhero object using:
        - The name entered by the user.
        - A randomly generated image.
        - The found empty district.
        - References to the board and population objects.
      2. Add the new superhero to the game population.
      3. Start a new thread for the superhero to simulate its actions in the game world.
      4. Clear any previous messages in the main window.
      5. Close the NewSuperheroWindow.



```

