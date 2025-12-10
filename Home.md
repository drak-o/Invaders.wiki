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
Before starting with the process of development we analysed the Space Invaders game and the slides we were presented with.

### Tools and Technologies
- Programming Language: Python
- Framework: Pygame
- Version Control: GitHub
- Docs: Github Wiki
- Collaborative Tools: Issues, commit History, pull requests(was not necessary)

### Development Log
### [Commit ed18418 - Player Wip (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/ed18418572b6fe9eab1706b92ddfc90ec39d945a)
This commit involved initializing the repository and creating an appropriate project layout where each distinct entity such as the invaders and the player inherit from a class called Entity. Listening for key presses has been implemented, allowing for the user to move left or right, while running a shoot() when the space bar is pressed.

The following gif demonstrates movement of the player:
![20251209-1843-41 6286377](https://github.com/user-attachments/assets/f0742c2b-98df-4f6e-a391-38f7648aa425)

### [Commit a38f3c5 - dirty bullets (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/a38f3c546f5c5f009198448912e9bcd30794a799)
Implemented groups to fix an issue with drawing by using layers.
Groups provide the ability to run an update() every frame for all elements, featured now for all entities.
Created a new Bullet class and moved the logic for drawing within the constructor of the entity.
The entity class now inherits from pygame.sprite.Sprite to support groups.

Testing has revealead that simultaneous key presses are not supported.

The following gif demonstrates the player shooting:
![20251209-1845-13 3171640](https://github.com/user-attachments/assets/be5d506a-6500-4e8a-a9f6-5a830a60415f)


### [Commit 59234ee - bullets (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/59234ee90eb921fc067af077cfd58b3532d2f690)
Removed code for manual drawing as part of the Player class. Instead of checking for pygame.KEYDOWN or pygame.KEYUP, the eventHandler(), that is part of the Player class, has been changed to use pygame.key.get_pressed() which returns a list of currently pressed keys. This commit solved simultaneous key presses.

### [Commit f68ab29 - readme (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/f68ab29215e4fe7da767c447ab035950510a5610)
Added Set Up Instructions to the README.md file, that could be followed by teammates.

### [Commit dca1e57 - Update README.md (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/dca1e5722976be8521e1010be6cfb9583fecc8d0)
This commit included minor formatting changes as part of the README.md file.

### [Commit 1c85517 - more comments (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/1c855171102e35faf7a2950f5130ab27de0748cc)
Added comprehensive docstrings to the main classes.

### [Commit 45602e2 - setup instruction update (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/45602e2b6d82cedefa4a508a749e924568ffb3c4)
Updated the README.md file to feature set up instructions for university computers specifically. This is because university computers cannot create a virtual environment.

This commit included some minimal comments which reinforced code readability as well.

### Samipa should talk about her commits here

### [Commit 3d0682d - invader wip (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/3d0682db2f874372839dfcbb546f8be8626caf16)
Implemented one Invader type based on the code created for the Player class, along with collisions between the players bullet and the invader based on the code produced by Samipa for the bullet to barrier collision.

The following gif shows the current game state:
![20251209-1841-04 6818850](https://github.com/user-attachments/assets/bcc4591a-d9c0-4b91-b59e-ba35c8633bc0)

### [Commit 14c6567 - Invader Bullet Collisions (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/14c6567ea9578ece3669b831e4814c02cfbacb64)
Implemented the collision of the Invader's bullets with the Player as part of the main.py file, based yet again on the collisions for the barriers. This commit started building towards the idea of Event Listeners and Event Handlers. 

The following gif demonstrates collsions and player death by quitting:
![20251209-1853-43 8549816](https://github.com/user-attachments/assets/c6f5f399-cc41-4a72-b1b9-7d5e8e788b3c)


### [Commit 7604fff - refactor and performance fix (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/7604fffe05b87de09f8677c52029e06ce419483e)
This commit solved an image based pygame problem affecting performance that would output:
```bash
libpng warning: iCCP: known incorrect sRGB profile
```
Instructions for solving this in the future are included as part of the README.md as well.

A new file called Events.py has been created, all event based functions from the project have been moved to this file. Centralizing events is much cleaner. This class currently takes an instance of game as an argument which is wrong.

### [Commit 65db94b - minor refactoring (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/65db94b04978385cd70753f6c6976cac08506ce9)
The class from Events.py called MainEvents does not take game as a paramenter anymore, it takes an instance of the player, the array of barriers, and the invaders as arguments.
As part of the same file, handle_events() has been created which is a master function calling most functions from the file so that the event listeners can be ran in one line in main.py as part of the game loop.

Player death now draws a black screen, waits and then quits, the gif demonstrates that:
![20251209-1934-33 7098437](https://github.com/user-attachments/assets/32d025e8-87b6-4da3-957e-992ead096dae)

### [Commit eb1e433 - player respawn and refactor (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/eb1e4333d328a884929cdbfc08b3845018268e62)
Added docstring to MainEvents, player death is now handled and listened for in the handle_events() that is part of MainEvents.
The main game loop does not feature a running flag anymore because I wanted to stop the loop from the event handler functions. The logic for player respawn has been implemented, we basically move the player of the screen and block inputs when respawning.

The following gif demonstrates player respawn and death:
![20251209-1949-56 2268089](https://github.com/user-attachments/assets/c71cc2d5-0793-47df-b3dc-a63fe4baa830)

### [Commit 26c949a - text wip (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/26c949a2c66653f7c974799add122479ce4250c7)
The class Octopus was renamed to a more generic Invader.
Because Fabiana left the group I improvised and increased the health of the invader to 25, making the Invader resemble a boss battle.
Basic Text has been implemented as part of the main.py file, which should be moved to a standalone file in the future.

The next gif showcases the new features:
![20251210-1900-40 7561121](https://github.com/user-attachments/assets/56d0e3fa-d560-412c-8331-9c8a42194b98)

### [Commit dff4506 - text (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/dff450696037191e99b7346afcb38432245c0da6)
The text elements have been moved to a Text class, a new function draw_centered_text() has been created to reuse as part of "game over :(" or "you won :)" screens.

draw_centered_text() is now called as part of the handle_events() part of the MainEvents class.

### [Commit f56e651 - game over refactor (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/f56e651023279de313512063f5642b9ccbe8cc45)
Instead of doing the cleanup of the pygame window as part of the event handlers it now happens as part of the main.py file after the while loop exits. This makes the code more maintainable and minimizes code rewrite.

### [Commit 09cb7f5 - reskin (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/09cb7f5271a5a709f219f28901240d99a8f98fe3)
Because the graphics were underwhelming previously, I decided to create some 3D sea-themed renders that I could use as part of the project, the background is from [cen.acs.org](https://s7d1.scene7.com/is/image/CENODS/09806-feature2-reef-hero?$hero$&fmt=webp). 

Here are the assets created:
[Anchor.png](https://github.com/drak-o/Invaders/commit/09cb7f5271a5a709f219f28901240d99a8f98fe3#diff-fdc0e1100d581c18e4f64cd77d8ec922440226487c747603b8045927754db282)

[‎media/Background.jpg](https://github.com/drak-o/Invaders/commit/09cb7f5271a5a709f219f28901240d99a8f98fe3#diff-dd1f5ac88225f6e2b7dfd23abff051df3cfc581a68f2b0e7ddf85ed9993372c5)

[‎media/Barrier0.png](https://github.com/drak-o/Invaders/commit/09cb7f5271a5a709f219f28901240d99a8f98fe3#diff-de5d963406d9b6afe9baf2aa3bcfd721155f89b886e31f05c67531b786314a69)

[media/Barrier1.png](https://github.com/drak-o/Invaders/commit/09cb7f5271a5a709f219f28901240d99a8f98fe3#diff-ea7a5a4e9c02bff583871be40999c3d3935600f75c80834a0109e07ac266168c)

[media/Barrier2.png](https://github.com/drak-o/Invaders/commit/09cb7f5271a5a709f219f28901240d99a8f98fe3#diff-37d8f620f7782046615587d38775174c93c91c109d367599fb7c4f290924ee7e)

[media/Barrier3.png](https://github.com/drak-o/Invaders/commit/09cb7f5271a5a709f219f28901240d99a8f98fe3#diff-ed7e1545b01a4b56a3ed3bddaecedbc38b5a78612d7c335ffa3357b792c47098)

[‎media/Boat.png](https://github.com/drak-o/Invaders/commit/09cb7f5271a5a709f219f28901240d99a8f98fe3#diff-b2062289adc67ce1414ae1429027387962d09f6a3e5805cd16f75aca77b9127f)

[‎media/Bubble.png](https://github.com/drak-o/Invaders/commit/09cb7f5271a5a709f219f28901240d99a8f98fe3#diff-0bc4176e9636db14a8c93aefc8d6a94eb2cb238e77b0a6a2f63898973473de1e)

### Testing

**Progress Summary:**  

