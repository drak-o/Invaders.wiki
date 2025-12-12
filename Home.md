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
 My Work in the Group Repository

This project is stored in our group GitHub repository:
https://github.com/darko-o/Invaders

Inside this repository, my main contribution was working on the Barriers (Shields) system for the Space Invaders game.

Files I worked on:
•barrier.py (or the file that contains the barrier class)
•main.py (where I added or updated the code for barrier placement and collisions)
•Any related sprite or image assets for the barriers

What I contributed:
•Created the barrier objects
•Placed barriers on the screen
•Added collision detection with bullets
•Tested and debugged barrier behaviour
•Adjusted spacing and alignment

These changes can be seen in the commit history under my GitHub username.
##commits
<img width="896" height="683" alt="image" src="https://github.com/user-attachments/assets/36516055-d52a-42a7-8f99-9a435b179ce8" />
 # A barrier entity that extends `Entity

<img width="763" height="382" alt="image" src="https://github.com/user-attachments/assets/19b2ec7c-10b7-4828-9188-2128f2aee7e9" />
 # Four barriers and append them to the barriers list
<img width="751" height="407" alt="image" src="https://github.com/user-attachments/assets/f0bb2995-6b36-42fa-816b-f1643c5c6407" />
 # barrier health test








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

Here are the assets:

| Filename      | Image |
|---------------|-------|
| Anchor.png    | ![Anchor](https://raw.githubusercontent.com/drak-o/Invaders/main/media/Anchor.png) |
| Background.jpg | ![Background](https://raw.githubusercontent.com/drak-o/Invaders/main/media/Background.jpg) |
| Barrier0.png  | ![Barrier0](https://raw.githubusercontent.com/drak-o/Invaders/main/media/Barrier0.png) |
| Barrier1.png  | ![Barrier1](https://raw.githubusercontent.com/drak-o/Invaders/main/media/Barrier1.png) |
| Barrier2.png  | ![Barrier2](https://raw.githubusercontent.com/drak-o/Invaders/main/media/Barrier2.png) |
| Barrier3.png  | ![Barrier3](https://raw.githubusercontent.com/drak-o/Invaders/main/media/Barrier3.png) |
| Boat.png      | ![Boat](https://raw.githubusercontent.com/drak-o/Invaders/main/media/Boat.png) |
| Bubble.png    | ![Bubble](https://raw.githubusercontent.com/drak-o/Invaders/main/media/Bubble.png) |

The following video shows the current state of the game:


https://github.com/user-attachments/assets/48fd2b2e-95ca-4f9b-b4e0-46ae142a98fc

[Commit 4fd4062 - bubbles(Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/4fd4062757f96e38af8f7411da361d439e875adf)
This commit scales the bullets of the invader appropriately, to fit the new sprites.

[Commit 06501a7 - fixed issue with removal of bullets](https://github.com/drak-o/Invaders/commit/06501a76d422faadf059716a93d292c1105d64f4)
Manual testing has revealed that whenever bullets would go offscreen or be "deleted" they would not be removed from the array in which they are stored. This is because previously event handlers would remove the bullet from a copy of the bullets list instead of the original one.

[Commit e43e104 - before testing (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/e43e10417b03d5ad3ebb62aaa5cc31199c46d613)
This commit involved naming the arguments passed to classes as part of main.py and changing some hard-coded values to be arguments instead, as part of the Player.py file. Opting for arguments instead of hard-coded values is crucial when eventually testing because you want components to be as controllable as possible.

[Commit 6c955a9 - testing wip (Ionut Cristian Ionescu)](https://github.com/drak-o/Invaders/commit/6c955a9e31c376b6ef454bb9e74d9c8b5ddc5222)
I've researched the unittest library, allowing me to have a basic understanding of key concepts. The README.md has been modified to feature some testing key concepts, the color of the rocks was slightly changed to be brighter and a medusa.png asset to be used for the invader has been added.

Two distinct automated tests have been made:
1. TestGame which asserts if we can make an instance of the Game class
2. TestPlayerMovement which, right now, asserts if we can move left, by simulating key presses



### Testing
To confirm that our solution meets the requirements specified in the brief, we must conduct targeted testing. This process validates functionality and improves the overall reliability of the final product.

| Test ID | Test Description                                                     | Why?                                                                                                                                              | Who?  | How?                                                                                                                                                | Test Data                                                                                           | Expected Result                                                                                                | Actual Result                                              |
| ------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| T01     | Verify that the game runs.                                           | One of the most important requirements is that the game must run.                                                                                 | Ionut | Run the game.                                                                                                                                       | Run the program and do nothing.                                                                     | The program should run, without error.                                                                         | PASS - the program is interpreted.                         |
| T02     | Verify that the Invader can hit the player.                          | The invader must be able to damage the player.                                                                                                    | Ionut | Spawn the main invader and the player.                                                                                                              | Run the program and do nothing.                                                                     | The player should get hit by the bullets of the invader which disappears on collision.                         | PASS – player hit.                                         |
| T03     | Verify that the Player respawns.                                     | The user must know if they have been hit, a respawn is a good way to do that.                                                                     | Ionut | Spawn the main invader and the player.                                                                                                              | Run the program and do nothing.                                                                     | The player should get hit by the bullet and "disappear" for a while.                                           | PASS – player hit and health decremented.                  |
| T04     | Verify that the player can move.                                     | The player must be able to move so that he can avoid the bullets of the invader.                                                                  | Ionut | Spawn the main invader and the player. Press the buttons to move.                                                                                   | Run the program and press the "left" key for 1 second, followed by the "right" key for 1 second.    | The player should move left and then right appropriately with not errors.                                      | PASS - the player moved left then right.                   |
| T06     | Verify that the player can hold shoot.                               | The player should shoot so that he can interact with the main environment.                                                                        | Ionut | Spawn the main invader and the player. Press the button to shoot.                                                                                   | Run the program and hold the "space" key.                                                           | The player should start shooting, eventually dying because they are hit by the invader.                        | PASS - the player can shoot by holding "space".            |
| T07     | Verify that the bullets of the player destroy the invader.           | The player must be able to destroy invaders.                                                                                                      | Ionut | Spawn the main invader and the player. The player shoots the invader.                                                                               | Set the health parameter of the invader to 1, run the game, press the button to shoot.              | Invader is removed and bullet disappears.                                                                      | PASS – invader destroyed correctly.                        |
| T08     | Verify that simultaneous inputs for the player function as expected. | The game must support multiple inputs at once allowing for a better user experience.                                                              | Ionut | Spawn the main invader and the player. Try to move and shoot at the same time.                                                                      | run the game, press the "left" button, without letting go, press "space" button.                    | The player should start shooting while moving left.                                                            | PASS - the player moved left while shooting.               |
| T09     | Verify that the player health decreases when hit by the invader.     | As specified in the brief the health of the player must be decreased by 1 when hit. This is a basic requirement of implementing "space invaders". | Ionut | Spawn the main invader and the player.                                                                                                              | Run the program and do nothing.                                                                     | The player should be hit and the "Health: int" text in the bottom left corner should be decremented,           | PASS - the health of the player is lowered by 1, when hit. |
| T10     | Verify that player death is handled appropriately.                   | The player must know that they have died and gameplay should be over.                                                                             | Ionut | Spawn the main invader and the player.                                                                                                              | Run the program and do nothing.                                                                     | The player should eventually die and a screen saying "game over :(" should show.                               | PASS - player death is handled appropriately.              |
| T11     | Verify that the player cannot shoot while not visible.               | Being able to interact with the game while in the respawn state is not an intended result. It would confuse the player as well.                   | Ionut | Spawn the main invader and the player. The player should be hit and the respawn logic should be triggered. During this stage press the shoot button | Run the program, wait to be hit by the Invader then press "space".                                  | The player is hit, going invisible, during this the tester is not able to shoot, the player shortly reappears. | PASS - shooting is not allowed during respawn.             |
| T12     | verify that bullets get removed from the state arrays.               | Bullets should be removed from memory when off the screen or after colliding with an entity.                                                      | Ionut | Spawn the main invader and the player. Play the game as normal and log the bullet arrays.                                                           | Uncomment lines 107-111 as part of the main.py file. Run the program, keep the "space" key pressed. | Each respective array for bullets should not accumulate bullets that are "deleted".                            | FAIL - Bullets were not removed from the correct arrays.   |

### Testing Footage
### UML
### Concepts Used
The **pillars of Object Oriented Programming** have been used to aid the creation of this project:
- **Inheritance**: done by having a class called `Entity` which all entities inherit from.
- **Abstraction:** done by "hiding" implementation details behind methods such as `shoot()`
- **Encapsulation:** the project is split up into classes that contain their related methods.
- **Polymorphism:** the project only implements this pillar of OOP in a weak manner through the update() function of each entity.

**Event-Driven Programming** is another key concept that has been used as part of this project. The architecture is clearly separated between event listeners and handlers allowing the game to react to the actions of a user. This architecture allows for the code to be easily maintainable in the potential future.

**The Game Loop** is another concept used by this implementation, going hand in hand with the Event-Driven architecture specified earlier.  This was used to make the gameplay deterministic.

**Collision Detection** was implemented between bullets and all entities. This required:
- each entity to have a bounding rectangle
- state updates on collision
- the reduction of health and object destruction logic via sprite changes
Collisions were a key requirement of the Space Invaders game, specified in the brief as well.

**Data Structures** were used such as:
- lists for storing active bullets, invaders 
- custom data types created by using classes that contained a series of attributes

**Version Control and collaborative development** through the means of Git and GitHub, allowing for appropriate collaboration and most importantly incremental commits. Having a centralized history for any project is very important, allowing development to be much more dynamic. If it would have been a larger project, the Issues feature and the project management tools offered by GitHub or Jira should have been used more. 

**Testing** has been done both manually and automated by the means of the unittest framework included in Python. These tests aimed to verify the core mechanics of the video game

### Progress Summary and Conclusion  
Both requirements were completed succesfully and integrated into the game. The player can shoot continously, the bullets interact appropriatelly with other entites, the player loses lives and respawns appropriately, and the barriers degrade when hit.

Version control has been used to ensure efficient development and the documentation of progress. Testing has been done both manually and automatically, to produce features that align with the learning outcomes of the module.

