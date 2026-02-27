![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## GameOverWindow.java Documentation

**1. Overview:**

The `GameOverWindow` class displays the results of a game, including the player's score, best scores from previous games, and allows the player to save their name and score if they achieved a top ranking. It presents this information in a graphical user interface (GUI) window with labels for displaying text and buttons for closing the window or saving the result.

**2. Package/module name:** `pl.gui`

**3. Class/file name:** `GameOverWindow.java`

**4. Detailed Documentation:**

   - **Constructor (`GameOverWindow(int villainsKilled, int timeOfGame)`)**:
     - **Description:** Initializes the `GameOverWindow` object with the number of villains killed and the total game time. Sets up the GUI elements, reads existing best scores from a file, calculates the player's score, and displays the results.
     - **Parameters:**
       - `villainsKilled`: An integer representing the number of villains killed by the player during the game.
       - `timeOfGame`: An integer representing the total time (in seconds) taken to complete the game.
     - **Return Values:** None

   - **`readResults()`**:
     - **Description:** Reads best scores from a file (`pl.resources.Files.RESULTS_FILE`) and populates the `results` list with `Result` objects.
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:** Uses an XMLDecoder to read each `Result` object from the file sequentially until the end of the file is reached.

   - **`writeResults()`**:
     - **Description:** Writes the current list of best scores (`results`) to a file (`pl.resources.Files.RESULTS_FILE`).
     - **Parameters:** None
     - **Return Values:** None
     - **Important Logic:** Uses an XMLEncoder to write each `Result` object from the `results` list to the file. It only writes the top 5 scores (defined by `NUMBER_OF_BEST_SCORES`).

   - **`getResultsText()`**:
     - **Description:** Generates a formatted HTML string containing the best scores from the `results` list.
     - **Parameters:** None
     - **Return Values:** A String representing the formatted HTML text for displaying best scores.
     - **Important Logic:** Iterates through each `Result` object in the `results` list and constructs an HTML string with player name, killed villains, and game time for each result.

   - **`saveButtonActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Called when the "save" button is clicked. Saves the player's name and score to the best scores file if their score is better than any existing score. Closes the window after saving.
     - **Parameters:** `evt`: An `ActionEvent` object representing the button click event.
     - **Return Values:** None
     - **Important Logic:** Gets the player's name from the text field, creates a new `Result` object with the player's name, score, and time. Compares the new result with existing results in the `results` list. If it's better than any existing result, inserts it into the appropriate position in the list and writes the updated list to the file. Closes the window using `this.dispose()`.

   - **`closeButtonActionPerformed(java.awt.event.ActionEvent evt)`**:
     - **Description:** Called when the "close" button is clicked. Simply closes the window using `this.dispose()`.
     - **Parameters:** `evt`: An `ActionEvent` object representing the button click event.
     - **Return Values:** None

**5. Data Structures and Variables:**

   - `results`: A `List<Result>` containing the best scores from previous games. Each `Result` object holds information about a player's name, number of villains killed, and game time.
   - `lastResult`: A `Result` object representing the current player's score.



**6. Dependencies and Libraries:**

   - **java.beans**: Used for serialization with XMLDecoder and XMLEncoder.
   - **java.io**: Provides classes for reading and writing files (`FileInputStream`, `FileOutputStream`).
   - **javax.swing**: Provides GUI elements like JFrame, JLabel, JTextField, JButton, etc.



**7. Pseudo Code:**

```
// Class: GameOverWindow

// Constructor: GameOverWindow(villainsKilled, timeOfGame)
  1. Initialize GUI window with title "Game over".
  2. Create a new Result object (lastResult) with the provided villainsKilled and timeOfGame values.
  3. Call readResults() to load existing best scores from file.
  4. Set text for labels: killedLabel, timeLabel, resultsLabel based on lastResult and loaded results.
  5. Check if lastResult is better than any existing result in the results list:
    - If true:
      1. Make the "save" button visible.
      2. Hide the "close" button.
    - If false:
      1. Make the "close" button visible.
      2. Hide the "save" button.

// Method: readResults()
  1. Open file `pl.resources.Files.RESULTS_FILE` for reading using XMLDecoder.
  2. While there are more results to read from the file:
    - Read a Result object from the file.
    - Add the read Result object to the results list.
  3. Close the file.

// Method: writeResults()
  1. Open file `pl.resources.Files.RESULTS_FILE` for writing using XMLEncoder.
  2. Iterate through the top 5 best scores in the results list.
  - Write each Result object to the file.
  3. Close the file.

// Method: getResultsText()
  1. Create an HTML string with a heading "Best scores:".
  2. For each Result object in the results list:
    - Append player name, killed villains, and game time to the HTML string.
  3. Return the formatted HTML string.

// Method: saveButtonActionPerformed(evt)
  1. Get the player's name from the text field.
  2. Create a new Result object with the player's name, score, and time.
  3. Iterate through the results list:
    - If the new result is better than any existing result:
      1. Insert the new result at the appropriate position in the list.
      2. Call writeResults() to save the updated list to file.
      3. Close the window using `this.dispose()`.

// Method: closeButtonActionPerformed(evt)
  1. Close the window using `this.dispose()`.



```


