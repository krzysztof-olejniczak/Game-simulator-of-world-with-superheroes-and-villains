![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for resources package 

The `resources` package provides essential tools for managing various game assets, including images, data files, and map configurations. It aims to streamline the process of loading, accessing, and utilizing these resources within a game application. The package includes classes responsible for handling image loading, defining file paths, and parsing map data from XML files. This ensures that game assets are readily available and organized for efficient use throughout the application.

The `Files` class serves as a central hub for accessing different types of images and data files. It defines constants representing input streams for various image categories (cityscapes, civilians, superheroes, villains) and the results file. Additionally, it provides a utility method to load images from input streams. The `FilesPaths` class manages file paths and names, offering methods to construct complete file paths for both images and non-image files based on predefined base paths and provided file names.

The package also includes a general documentation file for the `maps` subpackage, outlining its purpose, structure, and functionalities. This subpackage focuses on managing map data, including loading configurations from XML files and handling background images.


## Table of Contents
- [Files.md](Files.md) 
  - **Description:** This file details the implementation of the `Files` class, which provides a centralized way to access various image and data files required by a game application. It explains how to load images from input streams and defines constants for different types of files.
- [FilesPaths.md](FilesPaths.md) 
  - **Description:** This document outlines the `FilesPaths` class, which manages file paths and names within the resources package. It describes methods for constructing complete file paths for both images and non-image files based on predefined base paths and provided file names.
- [maps/_general.md](maps/_general.md) 
  - **Description:** This general documentation file provides an overview of the `maps` subpackage, which focuses on managing map data within the resources package. It includes information about loading map configurations from XML files and handling background images.



