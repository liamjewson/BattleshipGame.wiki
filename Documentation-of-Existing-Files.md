This page contains details on all relevant files in the battleships game.

# BattleShips Main Folder
Build.sh- builds game
Clean.Sh - removes unnecessary data
Run.Sh-runs most recent build of game
README.md-Contains basic description of program and instruction for building on different operating systems.
Out.log -contains messages about possible issues with the program.
Contributors.txt- Contains the People who have contributed to the program.


# Src( all in .vb)
Deployment Controller- Handles user input for setting up the ships positions at start of game
Discovery Controller -Handle user input during game for menu or attack. Draws game during attack phase.
Ending Game Controller-Manages user input at the end of the game. Draws win/lose screen, high score.
Game Controller -Manages User input + current game state throughout game. Allows player to exit, start new game. Updates and draws game. 
Game Logic-Opens window, loads resources, creates game loop, relseases resources.
Game Resources-Loads all the resources needed for game, images,fonts,sounds,music
Game State- Enumeration of possible game states, used to control what is displayed to the player. MainMenu, Game Menu, HIgh Scores, Settings, Deploying, Discovering, Ending Game, Quitting.
HighScoreControler- Collects and displays high score. Pairs scores with names, sorts, draws high scores to screen.
Menu Controller-Draws and handles user input for main menu, game menu and settings menu.

Utility Functions-Variety of methods for user interacting with mouse and drawing. Includes determining if the mouse is in a given rectangle, drawing large and small grid, drawing players ships, Drawing messages to screen and drawing the background.
# Model
AI Hard Player- Defines attacking method for hard AI.
AI Medium Player -Defines attacking method for medium AI.
AIOption- Enum of AI options, easy medium, hard.
AIPlayer-Type of player, can randomly deploy ships, generate coordinates and shoot at tiles.
Attack Result-  Generates the result of an attack, its coordinates, whether it was successful and a message associated.
Battleships Game- Adds two Players to the game, Makes sure all ships are deployed before the game starts, allows players to shoot and swap turns, checks if player has been destroyed.
Direction - Enum of ship direction, left-right or up-down.
I Sea Grid- Defines the read only interface of the grid,allows player  to see where to attack.
Player- Player has player grid and enemy grid. Checks if all ships are deployed or destroyed.
Result of attack- Enum of possible attack results Hit, Miss, Destroyed,Shot Already,GameOver
SeaGrid-  Defines the grid the whips are deployed on. Used in conjunction With ISeaGrid & SeaGridAdapter.
SeaGrid Adapter- Allows the grid to be updated after events, changes the tiles to  ship or sea tile. 
Ship-Contains Details of a ship object. The name, size, number of hits taken and where, adds tiles,  whether it is deployed or destroyed.
Ship Name-Enum of ship names. None, Tug, Submarine, Destroyer, BattleShip, Aircraft carrier.
TIle Tile object knows its location, whether it is a ship or sea, and if it has been hit.
TIleView -enum of possible tile values, Sea,Ship,Miss,HIt.


# Resources
Contains standard SwinGame resources and additional resources for the game, additional resources are details here.
Fonts- arial, cour, ffaccess, maven_pro_regular (ttf)
Images-Explosions, Ships, Buttons, Splashes, Backgrounds and Menu Screens. Mostly png, some jpg.
Sounds- error, hit, horrordrone(mp3), lose, sink, watershot, winner. All in wav (except horrordrone).
highScores.txt -contains list of 10 name and score pairs.




