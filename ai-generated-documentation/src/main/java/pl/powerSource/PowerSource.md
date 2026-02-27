![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## PowerSource.java Documentation

**1. Overview:**

The `PowerSource` class represents a single power source within a system. It stores information about the power source's name, type of capability it influences (e.g., intelligence, force), and its current potential level. The class provides methods to modify the potential level, retrieve information about the power source, and set its attributes.

**2. Package/module name:** `pl.powerSource`

**3. Class/file name:** `PowerSource.java`

**4. Detailed Documentation:**


   - **Class: PowerSource**
     - **Description:** Represents a single power source within a system. It stores information about the power source's name, type of capability it influences (e.g., intelligence, force), and its current potential level. 

   - **Variables:**
      - `name`: String - The name of the power source.
      - `capabilityType`: CapabilityType - An enum representing the type of capability influenced by this power source.
      - `potential`: double - The current potential level of the power source.

   - **Constructor:**
     - `PowerSource(String name, CapabilityType capabilityType, double potential)`: 
       - **Description:** Initializes a new PowerSource object with the given name, capability type, and potential level.
       - **Parameters:**
         - `name`: String - The name of the power source.
         - `capabilityType`: CapabilityType - An enum representing the type of capability influenced by this power source.
         - `potential`: double - The initial potential level of the power source.

   - **Methods:**
      - `potentialIncrease(double value)`: 
        - **Description:** Increases the potential level of the power source by the given value.
        - **Parameters:**
          - `value`: double - The amount to increase the potential by.
      - `potentialDecrease(double value)`: 
        - **Description:** Decreases the potential level of the power source by the given value, ensuring it doesn't go below zero.
        - **Parameters:**
          - `value`: double - The amount to decrease the potential by.
      - `getName()`: 
        - **Description:** Returns the name of the power source.
        - **Return Values:** String - The name of the power source.
      - `setName(String name)`: 
        - **Description:** Sets the name of the power source.
        - **Parameters:**
          - `name`: String - The new name for the power source.
      - `getCapabilityType()`: 
        - **Description:** Returns the capability type of the power source.
        - **Return Values:** CapabilityType - The enum representing the type of capability influenced by this power source.
      - `setCapabilityType(CapabilityType capability)`: 
        - **Description:** Sets the capability type of the power source.
        - **Parameters:**
          - `capability`: CapabilityType - The new capability type for the power source.
      - `getPotential()`: 
        - **Description:** Returns the current potential level of the power source.
        - **Return Values:** double - The current potential level.
      - `setPotential(double potential)`: 
        - **Description:** Sets the potential level of the power source.
        - **Parameters:**
          - `potential`: double - The new potential level for the power source.

**5. Pseudo Code:**



```
// Class: PowerSource

// Constructor: PowerSource(name, capabilityType, potential)
  1. Set the 'name' variable to the input 'name'.
  2. Set the 'capabilityType' variable to the input 'capabilityType'.
  3. Set the 'potential' variable to the input 'potential'.

// Method: potentialIncrease(value)
  1. Add the input 'value' to the current 'potential'.

// Method: potentialDecrease(value)
  1. Subtract the input 'value' from the current 'potential'.
  2. If the 'potential' becomes less than 0, set it to 0.

// Method: getName()
  1. Return the value of the 'name' variable.

// Method: setName(name)
  1. Set the 'name' variable to the input 'name'.

// Method: getCapabilityType()
  1. Return the value of the 'capabilityType' variable.

// Method: setCapabilityType(capability)
  1. Set the 'capabilityType' variable to the input 'capability'.

// Method: getPotential()
  1. Return the value of the 'potential' variable.

// Method: setPotential(potential)
  1. Set the 'potential' variable to the input 'potential'.



```


**6. Edge Cases and Error Handling:**

- The `potentialDecrease()` method handles the edge case where the potential level drops below zero by setting it to zero. This prevents negative potential values.

**7. Dependencies and Libraries:**

- This code does not appear to rely on any external libraries. It utilizes standard Java features like enums and basic arithmetic operations.



