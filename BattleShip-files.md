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