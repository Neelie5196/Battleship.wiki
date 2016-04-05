![Lab1Team02's Battleship](wiki/images/BattleshipTitle.PNG)
<h2>Overview</h2>
<p>Battleship is a guessing game for two players. It is known worldwide as a pencil and paper game which dates from World War I. It was published by various companies as a pad-and-pencil game in the 1930s, and was released as a plastic board game by Milton Bradley in 1967.
</p>
<p>
The game is played on grids, two for each player. The grids are typically square – usually 10×10 – and the individual squares in the grid are identified by letter and number. On one grid the player arranges ships and records the shots by the opponent. On the other grid the player records his/her own shots.
</p>
<p>
Before play begins, each player secretly arranges their ships on their primary grid. Each ship occupies a number of consecutive squares on the grid, arranged either horizontally or vertically. The number of squares for each ship is determined by the type of the ship. The ships cannot overlap. The types and numbers of ships allowed are the same for each player. These may vary depending on the rules.
</p>

***

<h2>Game Screens and Flow</h2>
<p>The page first welcomes the players.</p>
![](wiki/images/Startscreen.PNG)

<p>When entered, players gets to choose the game modes or join other ongoing games.</p>
![](wiki/images/Menu.PNG)

<p>The blue board on the left is the enemy's board which the player needs to guess where the enemy's ships are. The blue board on the right with ships is the player's board. The enemy has to guess where the player's ships are.</p>
![](wiki/images/Gameplay2.PNG)

<p>Before the game starts, players are required to place their ships on the board. Players can choose to place the ships at their own will or let the machine randomly generate the position of their ships.</p>
![](wiki/images/Gameplay1.PNG)
<p>Once done, players can click ready to start.</p>

***

<h2>User Interface</h2>
<p>When either player clicked on the grid where a ship is, it is marked with an explode icon, else, a cross.</p>
![](wiki/images/Gameplay4.PNG)

<p>When the player makes a move, a green box pops out above the game indicating whether the player missed or not.</p>
![](wiki/images/Indicator.PNG)

<p>When the player wins, a window pops out and ends the game. The player can choose whether to play another game or head back to game lobby.</p>
![](wiki/images/Gameplay5.PNG)

***

# **Battleship Gameplay**

The Goal is to sink all of your opponent's ships by correctly guessing their location.

**Type of Battleship**

*Destroyer: The two-holed ship*

*Submarine: Three-holed vessel*

*Cruiser: Three-holed vessel*

*Battleship: Four-holed vessel*

*Carrier: Five-holed vessel (the largest in your fleet)*

**Preparing for Battle**

Set your ship horizontal or vertical position within the grid as show below.

![](http://www.battleshiponline.org/uartwork/battleship_game.png)
* The ships can be placed horizontal or vertical position anywhere within the grid
* No part of the ship can be out of the grid, nor can they overlap in any position with another ship. 
* They can be next to each other, as long as their grid positions do not overlap.
* You may not place ships diagonally within the grid.
* Ship placement is permanent and cannot be changed once the game has started.

**Gameplay**

Choose which player to go first. The first player may choose the grid to example "B8" it may "hit" or a "miss". Hits occur when the called shot hits any part of an enemy ship vessel. A miss occurs when the shot misses all enemy ship vessels.

* If a ship vessel was hit, the defending player must also name the ship vessel that was hit –“Hit. Submarine.”
* Track your hits and misses on your target grid, using "red peg" mark for hits and "grey peg" for misses.
* If your vessel is hit, track the hit by placing a red peg in the hole corresponding to the shot.
* A ship has been sunk when all of it’s holes have been filled with red hit pegs. The owner of the ship must announce 
* when a ship has been sunk (“You sunk my Battleship!”).

After a hit or miss has been determined, play passes to the other player who then calls their shot in the same manner.

**Winning Battleship**

The first player to sink all of the enemy fleet (battleship) wins the game.

***

<h2>Asset of Lab1Team02 Battleship game</h2>
<ul>
<li>fonts ( different font size are used to make the game more attractive and clearly shown the parts of the game; such as title, player's score, player's turn and result of the game )</li>
<li>images ( for effect purpose )</li>
<li>sound ( for effect purpose )</li>
<li>tracking grid( typically square set as background of the game, it is used for player to arranges ships and records the shots by the opponent )</li>
<li>red peg & grey peg( red peg will appear if a "hit" is mark on primary grid; grey peg will appear if misses are depicted, refer image below)</li>
</ul>
![](wiki/images/lol.PNG)
***

<h2>Files in BattleShip</h2>
<p>Table below list the file contain in Battleship</p>
<table>
<tr>
<th>lib</th>
<th>resources</th>
<th>src</th>
</tr>

<tr>
<td>*Godly(contains DYLIB File) <br />* Mac (contains DYLIB File)<br />* Sdl13 (contains DYLIB File)<br />* Win (contains Application Extensions and Resource Script)
</td>

<td>* animations (contains the splash and explosion animation, and SwinGame splash screen)<br />
<ul><li>splash.txt </li><li>startup.txt </li></ul>

* bundles (loads all of the resource used by the splash screen include images, fonts, sound and actual panel)<br />
<ul><li>FileDialog.txt</li><li>spalsh.txt</li></ul>

* Fonts (contains font type use in SwinGame)<br />
<ul><li>arial.ttf</li><li>cour.ttf</li><li>ffaccess.ttf</li><li>maven_pro_regular.ttf</li></ul>

* images  (contains images use in SwinGame)<br />
panels (load bitmaps for the panel, fonts for labels before creating panels, )<br />
<ul><li> FileDialog.txt</li></ul>

* Sounds (contains .mp3 and .wav file type for SwinGame sound effect)<br />
* highscocre.txt <br />
* SwinGame.icns<br />
* SwinGame.ico <br />

</td>


<td>

* Model<br />
<ul><li>AIHardPlayer.vb (hard level AI player logic)</li><li>
AIMediumPlayer.vb (medium level AI player logic)</li><li>
AIOption.vb (different AI levels)</li><li>
AIPlayer.vb (AI player as enemy)</li><li>
AttackResult.vb (Checks for result after shot made)</li><li>
BattleShipsGame.vb (add player to game, check ship deployed before starting, allow shoot and swap turns and check destroyed ship )</li><li>
Direction.vb (direction of the ship can be oriented)</li><li>
ISeaGrib.vb (read only interface of a grid, allow player to see and attack enemy grid)</li><li>
Player.vb (Contains player grid and enemy grid)</li><li>
ResultofAttack.vb (result of an attack)</li><li>
SeaGrid.vb (contains logic of grip upon which the ships are deployed)</li><li>
SeaGridAdapter.vb (Contains logic of changing ship tile to sea tile)</li><li>
Ship.vb (Contains ship details)</li><li>
ShipName.vb (Contains all the name of ships in the game)</li><li>
Tile.vb (Contains logic of tile knowing its location grid)</li><li>
TileView.vb (Contains the values that are visable for a given tile)</li><li>

</li></ul>
* DeploymentController.vb (controls the player actions during the deployment phase)<br />
* DiscoveryController.vb (handle battle phase)<br />
* EndingGameController.vb (responsible for managing the interactions at the end of the game)<br />
* GameController.vb (responsible for controlling the game)<br />
*  GameLogic.vb<br />
*  GameResources.vb<br />
*  GameState.vb (control actions and view displayed to the player)<br />
* HighScoreController.vb (controls displaying and collectinf high score data)<br />
* MenuController.vb (handles drawing and user interactions from menus in the game)<br />
* UtilityFunctions.vb (contains utility method for drawing and interacting with Mouse)<br />

</td>
</tr>
</table>