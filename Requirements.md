# 1. Introduction

## Purpose
The purpose of this document is to provide a list of requirements to design a digital Rubik's Cube game.  It will be used by the 2021 class of CSE 362 as they move into the design stage.

## Scope
The only software product to be implemented is a single program that will allow a user to play with a Rubik's Cube. It will simply be called "rubiks". The software will aid a player in learning how to properly solve a Rubik's cube by allowing them to test moves, and show hints as to what moves should be taken.

## Definitions, Acronyms, and Abbreviations
* Move - A move is a 90 degree rotation of a single side of the cube.  A 180 degree rotation of a single side will count as two moves.

## References
There were no references used within this document.

# 2. Overall Description

## Product Perspective

### System Interfaces
N/A

### Interfaces
The software will have a GUI that handles the display of the cube, controls to affect the viewing direction for the cube. There will be controls for the mouse to allow for intuitive control of the cube, as well as keyboard controls to allow faster interaction for power-users.

Available GUIs will be as follows:
* Set-up - Allows the user to define game parameters like cube size, load a saved state, or select the optimum solver.
* Game mode - Where the user is able to manipulate the cube, and request hints
* Solved - Where the user is presented with a celebratory screen
* File access - Where the user is able to save or load game states

In the Set-up mode, the user will be able to control the size of the cube by selecting dimensions in the form of <img src="https://render.githubusercontent.com/render/math?math=nxnxn">, where <img src="https://render.githubusercontent.com/render/math?math=n\in[2,4]">, however the default will be <img src="https://render.githubusercontent.com/render/math?math=3x3x3">.

### Hardware Interfaces
N/A

### Software Interfaces
The 3D representation will be built using OpenGL **NEED VERSION** using the C++ libraries.  OpenGL will also provide all of the keyboard and mouse controls to interface with the menus and cube.

The program will utilize the operating system's interfaces to save and load states from the hard drive.  It will also be able to load images for the purpose of building a digital representation of a physical cube.  File interfacing will be through the C++ standard library.

### Communications Interfaces
Files will be capable of storing a representation of the state of the current game including the time elapsed, moves made, and current cube layout.

### Memory Contraints
N/A.  Possibly add one in for the optimal search?

### Operations
N/A.  Possibly split off from "Interfaces" above.

### Site Adaptation Requirements
N/A

## Product Functions
**TAKE THIS DIRECTLY FROM MIRO**

## User Characteristics
Users can range from children to the elderly and may not have extensive experience working with computers.  User's may not be familiar with the concept of a Rubik's Cube.

## Constraints
N/A

## Assumptions and Dependencies
We will assume that the end-user will be working on a windows-based operating system.

## Apportioning of Requirements
The algorithms used to teach the user how to solve the cube, and to find the optimum path from the current state to a solved state will be determined during the design phase.

The data structure used to store the state of the cube, and the language used to represent the moves being made will be determined during the design phase.

# 3. Specific Requirements (This section can be laid out differently.  There are many options in the annexes of the SRS document)

## External Interfaces

## Functions

## Performance Requirements

## Logical Database Requirements

## Design Constraints

### Standards Compliance

## Software System Attributes

### Reliability

### Availability

### Security

### Maintainability

### Portability

## Organizing the Specific Requirements

### System Mode

### User Class

### Objects

### Feature

### Stimulus

### Response

### Functional Hierarchy

## Additional Comments

# 4. Change Management Process

# 5. Document Approvals

# 6. Supporting Information



