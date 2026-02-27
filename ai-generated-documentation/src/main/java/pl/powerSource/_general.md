![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for powerSource package

The `powerSource` package provides a framework for managing and simulating power sources within a game or simulation environment. It defines various classes and concepts related to power source types, their capabilities, potential levels, and how they interact with the game world. 

This package includes:

* **Capability**: Defines different types of capabilities that power sources can influence, such as intelligence, force, speed, energy, and fighting skills.
* **PowerSource**: Represents a single power source with attributes like name, capability type, and potential level. It allows for modifying the potential level based on factors like population growth or resource availability.
* **PowerSourcesUpdater**: Manages the dynamic updating of power source potentials over time. This class runs as a separate thread to ensure continuous updates without blocking other game processes.

The package aims to provide a flexible and extensible system for representing and managing power sources in a game, allowing developers to easily integrate them into their game logic and create engaging gameplay experiences.


## Table of Contents
- [Capability.md](Capability.md)
  - **Description:** This file details the different types of capabilities that power sources can possess within the game world, such as intelligence, force, speed, energy, and fighting skills. It explains how these capabilities are defined and used to influence various aspects of the game.
- [PowerSource.md](PowerSource.md)
  - **Description:** This document describes the `PowerSource` class, which represents a single power source within the game. It outlines its attributes like name, capability type, and potential level, as well as methods for modifying these attributes and retrieving information about the power source.
- [PowerSourcesUpdater.md](PowerSourcesUpdater.md)
  - **Description:** This file explains the `PowerSourcesUpdater` class, responsible for dynamically updating the potential levels of power sources over time based on factors like population growth or resource availability. It details how this class works as a separate thread to ensure continuous updates without interfering with other game processes. 



