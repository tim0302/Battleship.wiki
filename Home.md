1. [Team and Title Details](#Team-and-Title-Details) 
2. [Overview of Battleship](#Overview-of-Battle-Ship)
3. [Game screens and flow](#Game-screens-and-flow)
4. [User Interface](#User-Interface)
5. [Rules](#Rules)
6. [Assets](#Assets)
7. [Coding Standard](#Coding-Standard)
8. [Documentation](#Documentation)

# Battleship
## Team and Title Details
Team member: 

Aiden Quinn (102363857) 

Tianyi Sun (102419310)

Hargun Singh Wadhwa (102011567)

Thrisen (102238751)

Title: Battleship
## Overview of Battle Ship
### Storyline
Battleship is a two-player war based board game in which the players try to guess the location of the other's various ships. A paper and pencil version of the game dates back to World War 1, but most people are familiar with the game through the plastic board game that was first marketed by the Milton Bradley Company in 1967. Since then, the game has spawned various video games and smartphone app variations. Today, the board game version is produced by Hasbro, which acquired Milton Bradley in 1984.
### Gameplay Overview
1. It is a 2 player game.
2. Each player gets 5 different kinds of ship.
3. Each player has 2 grids on their board i.e., ocean grid and target grid.
4. There are coordinate on each grid, A-J and 1-9
5. The ships can only be placed horizontally or vertically and not diagonally.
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
## Assets
### Images and Textures
* Ship images for all ships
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