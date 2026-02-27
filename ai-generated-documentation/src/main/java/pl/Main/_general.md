![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for Main package 

The `Main` package serves as the core entry point for a strategy game where players manage resources, defend cities against villain attacks, and strive for survival.  It initializes the game world, constructs the graphical user interface (GUI), manages threads responsible for generating villains and updating power sources, and orchestrates the main game loop. 

The `Main` class itself acts as the central hub, coordinating various aspects of the gameplay experience. It sets up the initial game state, including loading map data from an XML file, creating a population of civilian characters, and establishing the visual representation through a `MainWindow`.  Two key threads are initiated: one for generating villains based on the map's layout and population density, and another for dynamically updating power source levels within the game world.

The main game loop continuously updates the visual display, checks for game-over conditions (such as the destruction of the capital city), and manages the frame rate to ensure smooth gameplay.  Additional features include tracking the number of villains defeated, recording break times during gameplay, and providing a clear user interface for interacting with the game world.

The `Main` package relies on several supporting packages (`pl.board`, `pl.resources.maps`, `pl.gui`, `pl.population`, `pl.villainCreator`, `pl.powerSource`) to handle specific aspects of the game logic, graphics rendering, and data management.


## Table of Contents
- [Main.md](Main.md) 
  - **Description:** This file provides a comprehensive overview of the Main package, detailing its purpose, functionality, and key components. It serves as a starting point for understanding the structure and operation of the entire game system.



