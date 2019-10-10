AIHardPlayer.VB

AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.
Protected Class Target

Target allows the AI to know more things, for example the source of a shot target
Public ReadOnly Property ShotAt

The target shot at
Value: The target shot at
Returns the target shot at
Public ReadOnly Property Source

The source that added this location as a target.
Value: The source that added this location as a target.
Returns the source that added this location as a target.
Public ReadOnly Property SameRow

If source shot and shootat shot are on the same row then give a boolean true
Public ReadOnly Property SameColumn()

If source shot and shootat shot are on the same column then give a boolean true
Private Enum AIStates

Private enumarator for AI states. currently there are two states, the AI can be searching for a ship, or if it has found a ship it will target the same ship
Searching: The AI is searching for its next target
TargetingShip: The AI is trying to target a ship
HittingShip: The AI is locked onto a ship
Protected Overrides Sub GenerateCoords

GenerateCoords will call upon the right methods to generate the appropriate shooting coordinates
Row: the row that will be shot at
Col: the column that will be shot at
Private Sub TargetCoords

TargetCoords is used when a ship has been hit and it will try and destroy this ship
Row: row generated around the hit tile
Col: column generated around the hit tile
Private Sub SearchCoords

SearchCoords will randomly generate shots within the grid as long as its not hit that tile already
Row: the generated row
Col: the generated column
Protected Overrides Sub ProcessShot

ProcessShot is able to process each shot that is made and call the right methods belonging to that shot. For example, if its a miss = do nothing, if it's a hit = process that hit location
Row: The row that was shot at
Col: The column that was shot at
Result: The result from that hit
Private Sub ProcessDestroy

ProcessDetroy is able to process the destroyed ships targets and remove _LastHit targets. It will also call RemoveShotsAround to remove targets that it was going to shoot at
Row: The row that was shot at and destroyed
Col: The column that was shot at and destroyed
Ship: The ship that was shot at and destroyed
Private Sub RemoveShotsAround

RemoveShotsAround will remove targets that belong to the destroyed ship by checking if the source of the targets belong to the destroyed ship. If they don't put them on a new stack. Then clear the targets stack and move all the targets that still need to be shot at back onto the targets stack
Private Sub ProcessHit

ProcessHit gets the last hit location coordinates and will ask AddTarget to create targets around that location by calling the method four times each time with a new location around the last hit location. It will then set the state of the AI and if it's not Searching or targetingShip then start ReOrderTargets.
Private Sub ReOrderTargets

ReOrderTargets will optimise the targeting by re-orderin the stack that the targets are in. By putting the most important targets at the top they are the ones that will be shot at first.
Private Sub MoveToTopOfStack

oveToTopOfStack will re-order the stack by checkin the coordinates of each target. If they have the right column or row values it will be moved to the _Match stack else put it on the _NoMatch stack. Then move all the targets from the _NoMatch stack back on the _Targets stack, these will be at the bottom making them less important. The move all the targets from the _Match stack on the _Targets stack, these will be on the top and will there for be shot at first.
Row: The row of the optimisation
Col: The column of the optimisation
Private Sub AddTarget

AddTarget will add the targets it will shoot onto a stack
Row: The row of the targets locations
Col: The column of the targets location
AIMediumPlayer.VB

The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
Private Enum AIStates

Private enumarator for AI states. currently there are two states, the AI can be searching for a ship, or if it has found a ship it will target the same ship
Public ReadOnly Property ShotAt

The target shot at
Value: The target shot at
Returns the target shot at
Protected Overrides Sub GenerateCoordinates

GenerateCoordinates should generate random shooting coordinates only when it has not found a ship, or has destroyed a ship and needs new shooting coordinates
Row: The generated row
Col: The generated column
Private Sub TargetCoords

TargetCoords is used when a ship has been hit and it will try and destroy this ship
Row: row generated around the hit tile
Col: column generated around the hit tile
Private Sub SearchCoords

SearchCoords will randomly generate shots within the grid as long as its not hit that tile already
Row: the generated row
Col: the generated column
Protected Overrides Sub ProcessShot

ProcessShot will be called uppon when a ship is found. It will create a stack with targets it will try to hit. These targets will be around the tile that has been hit.
Row: the row it needs to process
Col: the column it needs to process
Result: the result of the last shot (should be hit)
Private Sub AddTarget

AddTarget will add the targets it will shoot onto a stack
Row: the row of the targets location
Col: the column of the targets location
AIOption.VB

The different AI levels.
Public Enum AIOptions

Easy: Easy, total random shooting
Medium: Medium, marks squares around hits
Hard: As medium, but removes shots once it misses
AIPlayer.VB

The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
Protected Class Location

Location can store the location of the last hit made by an AI Player. The use of which determines the difficulty.
Public Property Row

The row of the shot
Value: the row of the shot
Returns the row of the shot
Public Property Column

The column of the shot
Value: the column of the shot
Returns the column of the shot
Public Sub New

Sets the last hit made to the local variables
Row: the row of the location
Col: the column of the location
Public Shared Operator

Check if two locations are not equal
This: Location 1
Other: Location 2
true if location 1 and location 2 are not at the same spot
Protected MustOverride Sub GenerateCoords

Generate a valid row, column to shoot at
Row: output the row for the next shot
Col: output the column for the next shot
Protected MustOverride Sub ProcessShot

The last shot had the following result. Child classes can use this to prepare for the next shot.
Result: the result of the shot
Row: the row shot
Col: the column shot
Public Overrides Function Attack

The AI takes its attacks until its go is over.
Returns The result of the last attack
Private Sub Delay

Wait a short period to simulate the think time
AttackResult.VB

AttackResult gives the result after a shot has been made.
Public ReadOnly Property Value

The result of the attack
Value: The result of the attack
Returns: The result of the attack
Public ReadOnly Property Ship

The ship, if any, involved in this result
Value: The ship, if any, involved in this result
Returns the ship, if any, involved in this result
Public ReadOnly Property Text

A textual description of the result.
Value: A textual description of the result.
Returns a textual description of the result.
Public ReadOnly Property Row

The row where the attack occurred
Public ReadOnly Property Column

The column where the attack occurred
Public Sub New

Set the _Value to the PossibleAttack value
Value: either hit, miss, destroyed, shot already
Public Sub New

Set the _Value to the PossibleAttack value, and the _Ship to the ship
Value: either hit, miss, destroyed, shot already
Ship: The ship information
Public Overrides Function ToString()

Displays the textual information about the attack
Returns the textual information about the attack
