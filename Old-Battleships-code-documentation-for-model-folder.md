**AIHardPlayer.VB**  

* AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.


_Protected Class Target_   

* Target allows the AI to know more things, for example the source of a shot target

Public ReadOnly Property ShotAt


* The target shot at
* Value: The target shot at
* Returns the target shot at   

Public ReadOnly Property Source


* The source that added this location as a target.
* Value: The source that added this location as a target.
* Returns the source that added this location as a target.

Public ReadOnly Property SameRow

* If source shot and shootat shot are on the same row then give a boolean true

Public ReadOnly Property SameColumn()

* If source shot and shootat shot are on the same column then give a boolean true

Private Enum AIStates

* Private enumarator for AI states. currently there are two states, the AI can be searching for a ship, or if it has found a ship it will target the same ship
* Searching: The AI is searching for its next target
* TargetingShip: The AI is trying to target a ship
* HittingShip: The AI is locked onto a ship

Protected Overrides Sub GenerateCoords

* GenerateCoords will call upon the right methods to generate the appropriate shooting coordinates
* Row: the row that will be shot at
* Col: the column that will be shot at

Private Sub TargetCoords

* TargetCoords is used when a ship has been hit and it will try and destroy this ship
* Row: row generated around the hit tile
* Col: column generated around the hit tile

Private Sub SearchCoords


* SearchCoords will randomly generate shots within the grid as long as its not hit that tile already
* Row: the generated row
* Col: the generated column

Protected Overrides Sub ProcessShot


* ProcessShot is able to process each shot that is made and call the right methods belonging to that shot. For example, if its a miss = do nothing, if it's a hit = process that hit location
* Row: The row that was shot at
* Col: The column that was shot at
* Result: The result from that hit

Private Sub ProcessDestroy

* ProcessDetroy is able to process the destroyed ships targets and remove _LastHit targets. It will also call RemoveShotsAround to remove targets that it was going to shoot at
* Row: The row that was shot at and destroyed
* Col: The column that was shot at and destroyed
* Ship: The ship that was shot at and destroyed

Private Sub RemoveShotsAround

* RemoveShotsAround will remove targets that belong to the destroyed ship by checking if the source of the targets belong to the destroyed ship. If they don't put them on a new stack. Then clear the targets stack and move all the targets that still need to be shot at back onto the targets stack

Private Sub ProcessHit

* ProcessHit gets the last hit location coordinates and will ask AddTarget to create targets around that location by calling the method four times each time with a new location around the last hit location. It will then set the state of the AI and if it's not Searching or targetingShip then start ReOrderTargets.

Private Sub ReOrderTargets

* ReOrderTargets will optimise the targeting by re-orderin the stack that the targets are in. By putting the most important targets at the top they are the ones that will be shot at first.

Private Sub MoveToTopOfStack

* oveToTopOfStack will re-order the stack by checkin the coordinates of each target. If they have the right column or row values it will be moved to the _Match stack else put it on the _NoMatch stack. Then move all the targets from the _NoMatch stack back on the _Targets stack, these will be at the bottom making them less important. The move all the targets from the _Match stack on the _Targets stack, these will be on the top and will there for be shot at first.
* Row: The row of the optimisation
* Col: The column of the optimisation

Private Sub AddTarget

* AddTarget will add the targets it will shoot onto a stack
* Row: The row of the targets locations
* Col: The column of the targets location

**AIMediumPlayer.VB**

* The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

Private Enum AIStates

* Private enumarator for AI states. currently there are two states, the AI can be searching for a ship, or if it has found a ship it will target the same ship

Public ReadOnly Property ShotAt

* The target shot at
* Value: The target shot at
* Returns the target shot at

Protected Overrides Sub GenerateCoordinates

* GenerateCoordinates should generate random shooting coordinates only when it has not found a ship, or has destroyed a ship and needs new shooting coordinates
* Row: The generated row
* Col: The generated column

Private Sub TargetCoords

* TargetCoords is used when a ship has been hit and it will try and destroy this ship
* Row: row generated around the hit tile
* Col: column generated around the hit tile

Private Sub SearchCoords

* SearchCoords will randomly generate shots within the grid as long as its not hit that tile already
* Row: the generated row
* Col: the generated column

Protected Overrides Sub ProcessShot

* ProcessShot will be called uppon when a ship is found. It will create a stack with targets it will try to hit. These targets will be around the tile that has been hit.
* Row: the row it needs to process
* Col: the column it needs to process
* Result: the result of the last shot (should be hit)

Private Sub AddTarget

* AddTarget will add the targets it will shoot onto a stack
* Row: the row of the targets location
* Col: the column of the targets location

**AIOption.VB**

* The different AI levels.

Public Enum AIOptions

* Easy: Easy, total random shooting
* Medium: Medium, marks squares around hits
* Hard: As medium, but removes shots once it misses

**AIPlayer.VB**

* The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

Protected Class Location

* Location can store the location of the last hit made by an AI Player. The use of which determines the difficulty.

Public Property Row

* The row of the shot
* Value: the row of the shot
* Returns the row of the shot

Public Property Column

* The column of the shot
* Value: the column of the shot
* Returns the column of the shot

Public Sub New

* Sets the last hit made to the local variables
* Row: the row of the location
* Col: the column of the location

Public Shared Operator

* Check if two locations are not equal
* This: Location 1
* Other: Location 2
* true if location 1 and location 2 are not at the same spot

Protected MustOverride Sub GenerateCoords

* Generate a valid row, column to shoot at
* Row: output the row for the next shot
* Col: output the column for the next shot

Protected MustOverride Sub ProcessShot

* The last shot had the following result. Child classes can use this to prepare for the next shot.
* Result: the result of the shot
* Row: the row shot
* Col: the column shot

Public Overrides Function Attack

* The AI takes its attacks until its go is over.
* Returns The result of the last attack

Private Sub Delay

* Wait a short period to simulate the think time

**AttackResult.VB**

* AttackResult gives the result after a shot has been made.

Public ReadOnly Property Value

* The result of the attack
* Value: The result of the attack
* Returns: The result of the attack

Public ReadOnly Property Ship

* The ship, if any, involved in this result
* Value: The ship, if any, involved in this result
* Returns the ship, if any, involved in this result

Public ReadOnly Property Text

* A textual description of the result.
* Value: A textual description of the result.
* Returns a textual description of the result.

Public ReadOnly Property Row

* The row where the attack occurred

Public ReadOnly Property Column

* The column where the attack occurred

Public Sub New

* Set the _Value to the PossibleAttack value
* Value: either hit, miss, destroyed, shot already

Public Sub New

* Set the _Value to the PossibleAttack value, and the _Ship to the ship
* Value: either hit, miss, destroyed, shot already
* Ship: The ship information

Public Overrides Function ToString()

* Displays the textual information about the attack
* Returns the textual information about the attack

**BattleShipsGame.VB**

* The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

Public Class BattleShipsGame

* The attack delegate type is used to send notifications of the end of an attack by a player or the AI.
* Sender: the game sending the notification
* Result: the result of the attack

Public Sub AttackCompletedHandler

* The AttackCompleted event is raised when an attack has completed.
* This is used by the UI to play sound effects etc.

Public ReadOnly Property Player

* The current player.
* Value: the current player.
* Returns the current player.
* This value will switch between the two players as they have their attacks

Public Sub AddDeployedPlayer

* AddDeployedPlayer adds both players and will make sure that the AI player deploys all ships

Private Sub CompletedDeployment

* Assigns each player the other's grid as the enemy grid. This allows each player to examine the details visible on the other's sea grid.

Public Function Shoot

* Shoot will swap between players and check if a player has been killed. It also allows the current player to hit on the enemy grid.
* Row: the row fired upon
* Col: the row fired upon
* Returns the result of the attack

**Direction.VB**

* The direction the ship can be oriented.

Public Enum Direction

* LeftRight: The ship is oriented left/right
* UpDown: The ship is oriented up/down

**ISeaGrid.VB**

* The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

Public Interface ISeaGrid

* Indicates that the grid has changed.

ReadOnly Property Item

* Provides access to the given row/column
* Row: the row to access
* Col: the column to access
* Value: what the player can see at that location
* Returns what the player can see at that location

Function HitTile

* Mark the indicated tile as shot.
* Row: the row of the tile
* Col: the column of the tile
* Returns the result of the attack

Player.VB

* Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

Public Property Game

* Returns the game that the player is part of.
* Value: the game
* Returns the game that the player is playing

Public WriteOnly Property Enemy

* Sets the grid of the enemy player
* Value: the enemy’s sea grid

Public Property EnemyGrid

* he EnemyGrid is a ISeaGrid because you shouldn't be allowed to see the enemies ships

Public ReadOnly Property PlayerGrid

* The PlayerGrid is just a normal SeaGrid where the players ships can be deployed and seen

Public ReadOnly Property ReadyToDeploy

* ReadyToDeploy returns true if all ships are deployed

Public ReadOnly Property Ship

* Returns the Player's ship with the given name.
* Name: the name of the ship
* Returns the ship with the indicated name
* The none ship returns nothing/null

Public ReadOnly Property Shots

* he number of shots the player has made
* Value: shots taken
* Returns the number of shots

Public ReadOnly Property Missed

* Total number of shots that missed
* Value: miss count
* Returns the number of shots that have missed ships

Public Function GetShipEnumerator

* Makes it possible to enumerate over the ships the player has.
* Returns a ship enumerator

Public Function GetEnumerator

* Makes it possible to enumerate over the ships the player has.
* Returns a ship enumerator

Public Overridable Function Attack

* Virtual Attack allows the player to shoot

Friend Function Shoot

* Shoot at a given row/column
* Row: the row to attack
* Col: the column to attack
* Returns the result of the attack

**ResultOfAttack.VB**

* The result of an attack.

Public Enum ResultOfAttack

* Hit: The player hit something
* Missed: The player missed
* Destroyed: The player destroyed a ship
* ShotAlready: That location was already shot.
* GameOver: The player killed all of the opponents ships

**SeaGrid.VB**

* The SeaGrid is the grid upon which the ships are deployed.
* The grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.

Public ReadOnly Property Width

* The width of the sea grid.
* Value: the width of the sea grid.
* Returns the width of the sea grid.

Public ReadOnly Property Height

* The height of the sea grid
* Value: the height of the sea grid
* Returns the height of the sea grid

Public ReadOnly Property ShipsKilled

* ShipsKilled returns the number of ships killed

Public ReadOnly Property Item

* Show the tile view
* X: x coordinate of the tile
* Y: y coordinate of the tile

Public ReadOnly Property AllDeployed

* AllDeployed checks if all the ships are deployed

Public Sub New

* SeaGrid constructor, a seagrid has a number of tiles stored in an array

Public Sub MoveShip

* MoveShips allows for ships to be placed on the seagrid
* Row: the row selected
* Col: the column selected
* Ship: the ship selected
* Direction: the direction the ship is going

Public Sub AddShip

* AddShip add a ship to the SeaGrid
* Row: row coordinate
* Col: column coordinate
* Direction: the direction of the ship
* NewShip: the ship

Public Function HitTile

* HitTile hits a tile at a row/col, and whatever tile has been hit, a result will be displayed.
* Row: the row at which is being shot
* Col: the column at which is being shot
* Returns an attackresult (hit, miss, sunk, shotalready)

**SeaGridAdapter.VB**

* The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

Public Sub New

* Create the SeaGridAdapter, with the grid, and it will allow it to be changed
* Grid: the grid that needs to be adapted

Private Sub MyGrid_Changed

* MyGrid_Changed causes the grid to be redrawn by raising a changed event
* Sender: the object that caused the change
* E: what needs to be redrawn

Ship.VB

* A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
* Deployment information is supplied to allow ships to be drawn.

Public ReadOnly Property Name

* The type of ship
* Value: the type of ship
* Returns the type of ship

Public ReadOnly Property Size

* The number of cells that this ship occupies.
* Value: the number of cells that this ship occupies.
* Returns the number of cells that this ship occupies.

Public ReadOnly Property Hits

* The number of hits that the ship has taken.
* Value: the number of hits that the ship has taken.
* Returns the number of hits that the ship has taken.
* When this equals Size the ship is sunk

Public ReadOnly Property Row

* The row location of the ship
* The topmost location of the ship
* Returns the row location of the ship

Public Sub AddTile

* Add tile adds the ship tile
* Tile: one of the tiles the ship is on

Public Sub Remove

* Remove clears the tile back to a sea tile

Public ReadOnly Property IsDeployed

* IsDeployed returns if the ships is deployed, if its deplyed it has more than 0 tiles

Friend Sub Deployed

* Record that the ship is now deployed.
* Direction
* Row
* Col

**ShipName.VB**

* The names of all of the ships in the game

**Tile.VB**

* Tile knows its location on the grid, if it is a ship and if it has been shot before

Public Property Shot

* Has the tile been shot?
* Value: indicate if the tile has been shot
* Returns true if the tile was shot

Public ReadOnly Property Row

* The row of the tile in the grid
* Value: the row index of the tile in the grid
* Returns the row index of the tile

Public ReadOnly Property Column

* The column of the tile in the grid
* Value: the column of the tile in the grid
* Returns the column of the tile in the grid

Public Property Ship

* Ship allows for a tile to check if there is ship and add a ship to a tile

Public Sub New

* The tile constructor will know where it is on the grid, and if it’s a ship
* Row: the row on the grid
* Col: the column on the grid
* Ship: what ship it is

Public Sub ClearShip

* Clearship will remove the ship from the tile

Public ReadOnly Property View

* View is able to tell the grid what the tile is

Friend Sub Shoot

* Shoot allows a tile to be shot at, and if the tile has been hit before it will give an error

TileView.VB

* The values that are visable for a given tile.

Public Enum TileView

* Sea: the viewer can see sea (may be masking a ship if viewed via a sea adapter)
* Miss: The viewer knows that site was attacked but nothing was hit
* Ship: The viewer can see a ship at this site
* Hit: The viewer knows that the site was attacked and something was hit


