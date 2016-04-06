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

# **Document functional issues**
The game may not fully avoid glitch, but to improve the game by listing the problem.

**List of Issue and Bug**

* The pointer does not sync with board location.
* The Right and up arrow does not working properly and its should change to rotation and clear button.
* On the first run without pressing any button other than play button the game was able to run. After pressing these arrow button the play button start to glitch and the game wont start normally.
* Need to add back to main menu button.
* The game should list down the enemy ship name were destroy completely.



