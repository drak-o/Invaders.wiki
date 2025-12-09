# Project Wiki - Requirement Documentation
*Module code & title*: COM4008 Programming Concepts

# 1. Overview of the Requirement
### Team Members Responsible
- Ionut Cristian Ionescu
- Samipa Adhikari

### Chosen Codebase
We have chosen the Space Invaders Codebase to be done in Python

### Specific Requirements
- The defender (player) should be able to shoot multiple bullets continuously. Implement collision detection so that invaders are destroyed when successfully shot by the player, and that the player loses a life and respawns (until run out of lives) when shot by an invader. This will be implemented by Ionut Cristian Ionescu.

- The four green barriers should diminish every time they are shot by both the invaders and the defender/player. This will be implemented by Samipa Adhikari.

### Overview
The purpose of this assignment was not only to asses our programming skills but to evaluate teamwork, version control, and our ability to document and test our software as well.

### Requirement Analysis
Before starting with the process of development we analysed the Space Invaders game and the slides we were presented with as well.

### Tools and Technologies
- Programming Language: Python
- Framework: Pygame
- Version Control: GitHub
- Docs: Github Wiki
- Collaborative Tools: Issues, commit History, pull requests(was not necessary)

### Development Log
### [Commit ed18418 - Player Wip](https://github.com/drak-o/Invaders/commit/ed18418572b6fe9eab1706b92ddfc90ec39d945a)
This commit was done by Ionut Cristian Ionescu and it involved initializing the repository and creating an appropriate project layout where each distinct entity such as the invaders and the player inherit from a class called Entity. Listening for key presses has been implemented, allowing for the user to move left or right, while running a shoot() when the space bar is pressed.

<img width="616" height="657" alt="image" src="https://github.com/user-attachments/assets/18c59332-39df-4262-9afc-3fecce1b8492" />

### [Commit a38f3c5 - dirty bullets](https://github.com/drak-o/Invaders/commit/a38f3c546f5c5f009198448912e9bcd30794a799)
This commit was created by Ionut Cristian Ionescu and it implemented groups to fix an issue with drawing by using layers.
Groups provide the ability to run an update() every frame for all elements, featured now for all entities.
Created a new Bullet class and moved the logic for drawing within the constructor of the entity.
The entity class now inherits from pygame.sprite.Sprite to support groups.

Testing has revealead that simultaneous key presses are not supported.

<img width="605" height="650" alt="image" src="https://github.com/user-attachments/assets/89690ec5-8734-4ac0-b7a8-2c30baf859ce" />


### [Commit 59234ee - bullets](https://github.com/drak-o/Invaders/commit/59234ee90eb921fc067af077cfd58b3532d2f690)
Removed code for manual drawing as part of the Player class. Instead of checking for pygame.KEYDOWN or pygame.KEYUP, the eventHandler(), that is part of the Player class, has been changed to use pygame.key.get_pressed() which returns a list of currently pressed keys. This commit solved simultaneous key presses.

### [Commit f68ab29 - readme](https://github.com/drak-o/Invaders/commit/f68ab29215e4fe7da767c447ab035950510a5610)
Added Set Up Instructions to the README.md file, that could be followed by teammates.

### [Commit dca1e57 - Update README.md](https://github.com/drak-o/Invaders/commit/dca1e5722976be8521e1010be6cfb9583fecc8d0)
Minor formatting changes as part of the README.md file.

### [Commit 1c85517 - more comments](https://github.com/drak-o/Invaders/commit/1c855171102e35faf7a2950f5130ab27de0748cc)
This Commit was done by Ionut Cristian Ionescu and added comprehensive docstrings to the main classes.

### [Commit 45602e2 - setup instruction update](https://github.com/drak-o/Invaders/commit/45602e2b6d82cedefa4a508a749e924568ffb3c4)
This commit was done by Ionut Cristian Ionescu and updated the README.md file to feature set up instructions for university computers specifically. This is because university computers cannot create a virtual environment.

This commit included some minimal comments which reinforced code readability.

### Samipa should talk about her commits here

### [Commit 3d0682d - invader wip](https://github.com/drak-o/Invaders/commit/3d0682db2f874372839dfcbb546f8be8626caf16)
This commit was done by Ionut Cristian Ionescu and implemented one Invader type based on the code created for the Player class, along with collisions between the players bullet and the invader based on the code produced by Samipa for the bullet to barrier collision.

next picture features the Invaders bullet passing through the player:

<img width="612" height="652" alt="image" src="https://github.com/user-attachments/assets/2aadab8b-4ddf-483d-a0cc-991ab608c73e" />

### Testing

**Progress Summary:**  

