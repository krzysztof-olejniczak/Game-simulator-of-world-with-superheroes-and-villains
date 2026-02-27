![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Files.java Documentation

**1. Overview:**

The `Files` class provides a centralized way to access various image and data files required by a game application. It defines static constants representing input streams for different types of images (city, civilians, superheroes, villains) as well as the results file. The class also includes a utility method `getImage()` to load an image from an input stream.

**2. Package/module name:** `pl.resources`

**3. Class/file name:** `Files.java`

**4. Detailed Documentation:**


   - **Class: Files**
     - **Description:**  A utility class for loading and accessing game resources such as images and data files.

   - **Constants:**
      - `CITY_IMAGE_FILE`: An input stream pointing to the city image file.
      - `DESTROYED_CITY_IMAGE_FILE`: An input stream pointing to the destroyed city image file.
      - `CIVILIAN_IMAGES_FILES`: An array of input streams pointing to various civilian images.
      - `CIVILIAN_DEAD_IMAGE_FILE`: An input stream pointing to the dead civilian image file.
      - `SUPERHERO_IMAGE_FILE`: An input stream pointing to the superhero image file.
      - `SUPERHERO_FIGHTING_IMAGE_FILE`: An input stream pointing to the fighting superhero image file.
      - `SUPERHERO_DEAD_IMAGE_FILE`: An input stream pointing to the dead superhero image file.
      - `VILLAIN_IMAGE_FILE`: An input stream pointing to the villain image file.
      - `VILLAIN_FIGHTING_IMAGE_FILE`: An input stream pointing to the fighting villain image file.
      - `VILLAIN_DEAD_IMAGE_FILE`: An input stream pointing to the dead villain image file.
      - `RESULTS_FILE`: An input stream pointing to the game results file.

   - **Methods:**
      - `createImagesFiles(String[] imagesNames)`: 
        - **Description:** Creates an array of input streams for a given set of image names.
        - **Parameters:** `imagesNames`: An array of strings representing the names of the images to load.
        - **Return Values:** An array of `InputStream` objects, each pointing to the corresponding image file.
      - `getImage(InputStream file)`: 
        - **Description:** Loads an image from a given input stream.
        - **Parameters:** `file`: An `InputStream` object representing the image file.
        - **Return Values:** A `BufferedImage` object representing the loaded image.
        - **Important Logic:** Handles potential `IOException` during image loading by logging the error and returning `null`.

**5. Data Structures:**


   - **InputStream**: Used to represent a stream of bytes, typically used for reading data from files or other sources.
   - **BufferedImage**: A class representing an image in Java, allowing manipulation and display.



**6. Dependencies and Libraries:**

- **java.io.InputStream**: Standard Java library for handling input streams.
- **java.awt.image.BufferedImage**: Part of the Java AWT (Abstract Window Toolkit) library for working with images.
- **javax.imageio.ImageIO**:  Java Image I/O API for reading and writing various image formats.

**7. Assumptions:**


- The code assumes that all required image files exist in the specified locations relative to the classpath.
- It also assumes that `FilesPaths` is a separate class providing constants for file paths and names.



**8. Pseudo Code:**



```
// Class: Files

// Method: createImagesFiles(imagesNames)
  1. Create an array of InputStreams with the same size as the input array 'imagesNames'.
  2. Iterate through each image name in 'imagesNames'.
    - Construct the full file path using FilesPaths.getImagePath() and the current image name.
    - Use Files.class.getResourceAsStream() to get an InputStream for the constructed file path.
    - Store the obtained InputStream in the corresponding position of the array.
  3. Return the array of InputStreams.

// Method: getImage(file)
  1. Try to read the image from the provided 'file' using ImageIO.read().
  2. If successful, return the loaded BufferedImage.
  3. Catch IOException:
    - Log an error message using Logger.getLogger(Files.class.getName()).log(Level.SEVERE, null, ex).
    - Return null to indicate that the image loading failed.



``` 

**9. Edge Cases and Error Handling:**


- The `getImage()` method handles potential `IOException` during image loading by logging an error message and returning `null`. This prevents the program from crashing due to invalid or inaccessible files.




