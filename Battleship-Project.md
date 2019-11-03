1. [Team and Title Details](#Team-and-Title-Details) 
2. [Overview of Battleship](#Overview-of-Battle-Ship)
3. [Game screens and flow](#Game-screens-and-flow)
4. [User Interface](#User-Interface)
5. [Rules](#Rules)
6. [Bugs with the VB Code](#Bugs-with-the-VB-Code)
7. [Extension Ideas](#Extension-Ideas)
8. [Assets](#Assets)
9. [Coding Standard](#Coding-Standard)
10. [Documentation](#Documentation)
11. [Documentation Yet To Do](#Documentation-Yet-To-Do)
12. [File Name And Description ](#File-Name-And-Description)
13. [Identified Feature Issues With The C# Code](#Identified-Feature-Issues-With-The-C#-Code)

# Battleship
## Team and Title Details
Team member: 

Aiden Quinn (102363857) 

Tianyi Sun (102419310)

Hargun Singh Wadhwa (102011567)

Thrisen Sarvesh Punithan (102238751)

Bharat Sagar (102236962)

Title: Battleship
## Overview of Battle Ship
### Storyline
Battleship is a two-player war based board game in which the players try to guess the location of the other's various ships. A paper and pencil version of the game dates back to World War 1, but most people are familiar with the game through the plastic board game that was first marketed by the Milton Bradley Company in 1967. Since then, the game has spawned various video games and smartphone app variations. Today, the board game version is produced by Hasbro, which acquired Milton Bradley in 1984.
### Gameplay Overview
1. It is a 2 player game.
2. The players place their ships in position at the beginning of the game without the other players knowledge.
3. Each player gets 5 different kinds of ship.
4. Each player has 2 grids on their board i.e., ocean grid and target grid.
5. There are coordinate on each grid, A-J and 1-9
6. The ships can only be placed horizontally or vertically and not diagonally.
## Game screens and flow
[[https://github.com/102419310/Battleship/blob/master/Presentation1.png|alt=flow]]
## User Interface

When the player (user) launches the game, the introduction will be played (welcome screen) , after the introduction finished, the main game screen will be displayed. The game will have four buttons on the screen. Buttons are list as below : -
* Play: click to start the game
* Difficulty level 
    * Easy
    * Medium
    * Hard
* Score of the player
* Quit: to exit
The player can use the setup button to choose the intensity of the game before they start playing.
After the user clicked play button, there will be a 10x10 grids at the right-hand side that belongs to the player and there will be 5 ships; consist of a carrier, a battleship, a cruiser, a submarine and a destroyer at the left-hand side of the screen.
The user will be able to place their ships on the grid by clicking on the ship they want to position or reposition and click on where they want it to be. They also can use vertical and horizontal arrow to rotate their battleships or circle arrow to generate the random position of the ships which located at the top of the grid along with a play button.
After all the ships have been placed, the play button has been clicked, the player can start attacking the enemy ship by clicking on the 10x10 gird on the right-hand side which represented the player’s battlefield with the enemy. The smaller 10x10 gird at the left-hand side is represented the enemy’s battlefield with the player.
When the player hit the enemy’s ship, the square grid will be changed from blue to red, and change blue to white when the user missed the ships with some sound effect. The same rule also applied to the enemy side. The score of shots, splashes and hits can be seen above the smaller gird or on left-hand side of the player’s battlefield.
The player can pause the game or quit while playing by clicking ESC key and three buttons will be shown at the bottom left corner of the screen.
* Return: return to the main screen
* Surrender: to restart the game
* Quit: to quit the game or close the game
If the player wins the game, the player will be able to input their name to record the score on the highest score board if the player applicable.

Edited by @thrisen on 22 Aug 2019

## Rules
1. Each player secretly places their 5 ships on their ocean grid without telling.
2. Player 1 takes a random guess for the coordinate where any ship can be (for player 2 's ocean grid).
3. The guess either hits or misses, and player 2 shouts out either of the two.
4. If misses, player 1 places a peg(note:white) on the coordinate guessed but on the target grid.
5. Player 2 takes a random guess for the coordinate where any ship can be(for player 1's ocean grid).
6. The guess either hits or misses, and player 2 shouts out either of the two.
7. If hits, the player 2 places a peg(note:red) on the coordinate guessed on the target grid.
8. Player 1 places a red point on the ship on the coordinate it gets hit at.
9. In the end, the player whose all ships are found sinking in the water loses the game and the other player wins.
10. Each player gets only one guess per round.
## Bugs with The VB Code
### 1. Arrow Key Error
Arrows wouldn't place the ships in the direction they are supposed to. The upward direction key wouldn't even work   
[[https://github.com/102419310/Battleship/blob/master/arrowkeyerror.png]]
### 2. Ship Cannot Fit Error
When we try to move around the 5 peg ship(biggest ship) around the board, we get this error which says "Ship can't fit on the board". Also, we get this same error if the ships are placed at their default coordinates and we hit the play button. The 5 peg ship would simply disappear and we will get this same error  .
[[https://github.com/102419310/Battleship/blob/master/shipCannotFit.png]]
### 3. Ship Placement Error
When we click on any random coordinate to place a ship, the ship would always get placed 3 coordinates below it. For example, if we click the coordinate (2,7) to place the ship, it would get placed at coordinate (2,4).  
[[https://github.com/102419310/Battleship/blob/master/shipPlacementError.png]]
### 4. High Score wouldn't save
When the player wins the game, the game asks the player to enter his name and it cannot be more than three letters. However, the highscore wouldn't get saved even if you enter it.
[[https://github.com/102419310/Battleship/blob/master/Highscorenotsaving.PNG]]
## Extension Ideas
* Give the user an option to mute the sound effects.
* Add different sound effects to different game screens.
* Add restart game and exit game options.
* In an advanced mode, if a ship gets destroyed the cells(coordinate) surrounding the ship may also get destroyed, making the gameplay more faster and competitive.


## Assets
### Images and Textures
* Ship images for all ships
* Start up images.
* Images for buttons (menu).
* Water texture
* Textures for user interface
* Background images
### Audio
* Hit sound effect for when the ship gets hit
* Ship sinking sound effect
* Fire sound effect for when weapons are firing
* Background music for in-game
* Background music for the title screen
### Other
* Fonts for displaying text

## Coding Standard 
### Use:
Pascal casing for Class name. (ClassName)

Use a noun phrase to name a class (Object)

Pascal casing for Namespaces, no underscore and separate logical components with periods. (NameSpace)

Camel casing for variables and method parameters. (methodParameters)

Meaningful variable name (firstName, lastName)

Predefined type names (string, int, bool)

Implicit type var for local variable declaration (var time = new Counter(); ) except for primitive types (int, string, double, etc)

Prefix interfaces with I (public interface ICounter{})

User noun or adjectives as interface name (IRelative, IObject)

Name source files according to their main classes (public partial class Test (located in Test.cs))

Organize namespaces with a clearly defined structure (namespace Module.SubModule)

Vertically align curly brackets

Declare member variables at the top of class, with static variables leading.

Use singular names for enums (One, Two, Three) except for bit field enums (One = 1, Two = 2)

### Avoid:

Use Hungarian notation to name variables (datatype_variable)

Abbreviations for variable name (fstN, lstN)

Single character variable name (a,b,c) except within a loop

Using screaming caps for constants or readonly variables (CONSTANT)

Underscores in identifiers except for private static variables (public Counter hour_counter;)

System type names (String, Int32, Boolean)

Explicitly specify a type of an enum or values of enums (public enum Counter: many) except for bit fields

Suffix enum names with Enum (public enum CoinEnum)

Explicitly mentioning values to enumerators.

References:

https://www.dofactory.com/reference/csharp-coding-standards

https://www.c-sharpcorner.com/UploadFile/8a67c0/C-Sharp-coding-standards-and-naming-conventions/

http://businessinteriorsidaho.com/wp-content/uploads/2016/09/DotNetCodingStandard.pdf

## Documentation
All code files contain documentation. Below are some things to note about this documentation.
* Most functions have summaries describing their purpose
* Some functions are lacking summaries
* Comments within functions could be improved. Some functions do could do with more comments describing the purpose of code within them, especially the larger functions. Many functions contain summaries but are lacking comments.
* Many variables are lacking comments and summaries. Adding comments and summaries to these would help make their purpose more clear
* In general, more comments and summaries could be added
## Documentation Yet To Do
*  more Possible add-on features.
* Documenting all the C# code errors


## File Name And Description

<table>
<tbody>
<tr>
<td width="153">
<p>AIHardPlayer.vb</p>
</td>
<td width="400">
<p>IHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.</p>
</td>
</tr>
<tr>
<td width="153">
<p>AIMediumPlayer.vb</p>
</td>
<td width="400">
<p>The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>AIOption.vb</p>
</td>
<td width="400">
<p>The option that able to choose the different AI Level</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>AIPlayer.vb</p>
</td>
<td width="400">
<p>The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>AttackResult.vb</p>
</td>
<td width="400">
<p>AttackResult gives the result after a shot has been made.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>BattleShipGame.vb</p>
</td>
<td width="400">
<p>The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>Direction.vb</p>
</td>
<td width="400">
<p>The direction the ship can be oriented.</p>
</td>
</tr>
<tr>
<td width="153">
<p>ISeaGrid.vb</p>
</td>
<td width="400">
<p>The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>Player.vb</p>
</td>
<td width="400">
<p>Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>ResultOfAttact.vb</p>
</td>
<td width="400">
<p>This provide the result of an attack in the game</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>SeaGrid.vb</p>
</td>
<td width="400">
<p>The SeaGrid is the grid upon which the ships are deployed.</p>
<p>he grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>SeaGridAdapter.vb</p>
</td>
<td width="400">
<p>The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>Ship.vb</p>
</td>
<td width="400">
<p>A Ship has all the details about itself. For example the shipname,size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>ShipName.vb</p>
</td>
<td width="400">
<p>The names of all of the ships in the gam</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>Tile.vb</p>
</td>
<td width="400">
<p>Tile knows its location on the grid, if it is a ship and if it has been&nbsp; shot before</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>TileView.vb</p>
</td>
<td width="400">
<p>The values that are visible for a given tile.</p>
</td>
</tr>
<tr>
<td width="153">
<p>DeploymentControl.vb</p>
</td>
<td width="400">
<p>The DeploymentController controls the players actions during the deployment phase.</p>
<p>Handles user input for the Deployment phase of the game.</p>
<p>Involves selecting the ships, deploying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>Discoverycontrol.vb</p>
</td>
<td width="400">
<p>Handles input during the discovery phase of the game.</p>
<p>Escape opens the game menu. Clicking the mouse will attack a location.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>EndingGameControl.vb</p>
</td>
<td width="400">
<p>The EndingGameController is responsible for managing the interactions at the end of a game</p>
<p>Draw the end of the game screen, shows the win/lose state</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>GameController.vb</p>
</td>
<td width="400">
<p>The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>GameLogic.vb</p>
</td>
<td width="400">
<p>Opens a new Graphics Window</p>
<p>and main game.</p>
</td>
</tr>
<tr>
<td width="153">
<p>GameResources.vb</p>
</td>
<td width="400">
<p>Gets a Font Loaded in the Resources</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>GameState.vb</p>
</td>
<td width="400">
<p>The Game States represent the state of the Battleships game play. This is used to control the actions and view displayed to the player</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>HighScoreContoller.vb</p>
</td>
<td width="400">
<p>Controls displaying and collecting high score data.</p>
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>MenuController.vb</p>
</td>
<td width="400">
<p>The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.</p>
<p>&nbsp;</p>
</td>
</tr>
</tbody>
</table>
## Documentation Yet To Do

*  more Possible add-on features.
* Documenting all the C# code errors

