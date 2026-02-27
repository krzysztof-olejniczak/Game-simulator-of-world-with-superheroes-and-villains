![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Capability.java Documentation

**1. Overview:**

The `Capability` class defines a framework for representing different types of capabilities within a game or simulation. It provides an enum to define capability types (e.g., intelligence, force, speed) and a utility method to translate these types into human-readable strings. This allows for clear communication of character abilities and power source functionalities to users.

**2. Package/module name:** `pl.powerSource`

**3. Class/file name:** `Capability.java`

**4. Detailed Documentation:**


   - **Class: Capability**
     - **Description:** An abstract class serving as a base for defining different types of capabilities within the game world. It provides a structure for representing and managing character abilities and power source functionalities.

   - **Enum: CapabilityType**
     - **Description:** Defines the possible types of capabilities that characters or power sources can possess. 
     - **Values:**
       - `INTELLIGENCE`: Represents intellectual capacity, problem-solving skills, etc.
       - `FORCE`: Represents physical strength and power.
       - `SPEED`: Represents agility, quickness, and movement speed.
       - `STRENGTH`: Represents raw physical power and ability to exert force.
       - `ENERGY`: Represents the capacity to generate or manipulate energy.
       - `FIGHTING_SKILLS`: Represents proficiency in combat techniques and strategies.

   - **Method: capabilityToString(CapabilityType capability)**
     - **Description:** Converts a given `CapabilityType` enum value into a human-readable string representation. 
     - **Parameters:**
       - `capability`: CapabilityType - The type of capability to convert.
     - **Return Values:** String - A string representation of the capability type.
     - **Important Logic:** Uses a `switch` statement to map each enum value to its corresponding string representation. If an invalid enum value is provided, it returns "No capability".

**5. Dependencies and Libraries:**


   - This code does not appear to rely on any external libraries. It utilizes standard Java features like enums and switch statements.



**6. Pseudo Code:**



```
// Class: Capability

// Method: capabilityToString(capability)
  1. Input: capability (CapabilityType)
  2. Switch statement based on the value of 'capability':
    - Case INTELLIGENCE: Return "Intelligence"
    - Case FORCE: Return "Force"
    - Case SPEED: Return "Speed"
    - Case STRENGTH: Return "Strength"
    - Case ENERGY: Return "Energy"
    - Case FIGHTING_SKILLS: Return "Fighting skills"
    - Default: Return "No capability"



```

**7. Edge Cases and Error Handling:**


   - The `capabilityToString()` method handles the edge case of an invalid `CapabilityType` input by returning "No capability". This prevents unexpected behavior and provides a clear indication that the input was not recognized. 
