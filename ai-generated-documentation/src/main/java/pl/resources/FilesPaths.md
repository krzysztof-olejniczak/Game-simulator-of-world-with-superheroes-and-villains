![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## FilesPaths.java Documentation

**1. Overview:**

The `FilesPaths` class provides a centralized repository for defining file paths and names used throughout a game application. It defines constants representing various image files (city, civilians, superheroes, villains) as well as the results file. The class also includes utility methods to construct complete file paths based on provided image or file names.

**2. Package/module name:** `pl.resources`

**3. Class/file name:** `FilesPaths.java`

**4. Detailed Documentation:**


   - **Class: FilesPaths**
     - **Description:** A utility class for managing file paths and names used in the game application.

   - **Constants:**
      - `IMAGES_BASE_PATH`:  A string representing the base path for all image files.
      - `EXTENSION`: A string representing the common file extension for all images (".png").
      - `CITY_IMAGE_NAME`, `DESTROYED_CITY_IMAGE_NAME`, `CIVILIAN_IMAGES_NAMES`, `CIVILIAN_DEAD_IMAGE_NAME`, `SUPERHERO_IMAGE_NAME`, `SUPERHERO_FIGHTING_IMAGE_NAME`, `SUPERHERO_DEAD_IMAGE_NAME`, `VILLAIN_IMAGE_NAME`, `VILLAIN_FIGHTING_IMAGE_NAME`, `VILLAIN_DEAD_IMAGE_NAME`: Strings representing the names of individual image files.
      - `FILES_BASE_PATH`: A string representing the base path for non-image files.
      - `RESULTS_FILE_NAME`: A string representing the name and extension of the results file.

   - **Methods:**
      - `getImagePath(imageName)`: 
        - **Description:** Constructs the full path to a given image file by combining the base image path, the provided image name, and the common file extension.
        - **Parameters:** `imageName`: A string representing the name of the image file without the extension.
        - **Return Values:** A string representing the complete file path to the image.
      - `getFilePath(fileName)`: 
        - **Description:** Constructs the full path to a given non-image file by combining the base file path and the provided file name.
        - **Parameters:** `fileName`: A string representing the name of the non-image file without the extension.
        - **Return Values:** A string representing the complete file path to the non-image file.



**5. Data Structures:**

   - **String**: Used extensively for storing file paths, names, and extensions.


**6. Dependencies and Libraries:**

- This code does not rely on any external libraries. It uses standard Java String manipulation functions.

**7. Assumptions:**

- The code assumes that the `IMAGES_BASE_PATH` and `FILES_BASE_PATH` constants are correctly set to point to the appropriate directories within the project structure.



**8. Pseudo Code:**



```
// Class: FilesPaths

// Method: getImagePath(imageName)
  1. Concatenate IMAGES_BASE_PATH, imageName, and EXTENSION.
  2. Return the resulting string as the complete image file path.

// Method: getFilePath(fileName)
  1. Concatenate FILES_BASE_PATH and fileName.
  2. Return the resulting string as the complete non-image file path.



``` 


