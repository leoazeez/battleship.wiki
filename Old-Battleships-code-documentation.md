
  
Deployment controller.VB  
   
    The DeploymentController controls the players during the deployment phase.

Public sub HandleDeploymentInput


    Handles user input for Deployment phase of the game.
    Involves selecting the ships, deploying the ships, changing the direction of the ships to add, randomising deployment, and then ending deployment

Private Sub DoDeployClick   
  

    The user has clicked somewhere on the screen, check if its is a deployment and the current ship if that is the case.
    If the click is in the grid it deploys to the selected with the indicated direction

Private Sub DrawDeployment

    Draws the deployment screen showing the field and the ships that the player can deploy. (There's a few commented lines of code in this sub)


Private Sub GetShipMouseIsOver

    Gets the ship that the mouse is currently over in the selection panel.
    Returns the ship selected or none

DiscoveryController.VB

    The battle phase is handled by the DiscoveryController.
    Handles input during the discovery phase of the game.
    Escape opens the game menu. Clicking the mouse attack a location.

Private Sub DoAttack


    Attack the location that the mouse if over. Private Sub DrawDiscovery
    Draws the game during the attack phase.

EndingGameController.VB

    The EndingGameController is responsible for managing the interactions at the end of a game.
    Draw the end of the game screen, shows the win/lose state

Private Sub HandleEndOfGameInput

    Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame.

GameController.VB


    The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

Property CurrentState

    Returns the current state of the game, indicating which screen is currently being used
    Value: The current state
    Returns the current state

Property HumanPlayer

    Returns the human player.
    Value: The human player
    Returns the human player

Property ComputerPlayer

    Returns the computer player.
    Value: The computer player
    Returns the computer player

Sub New

    bottom state will be quitting. If player exits main menu then the game is over
    at the start the player is viewing the main menu

Public Sub StartGame

    Starts a new game.
    Creates an AI player based upon the _aiSetting.

Private Sub EndGame

    Stops listening to the old game once a new game is started

Private Sub GridChanged

    Listens to the game grids for any changes and redraws the screen when the grids change
    Sender: The grid that changed
    args: not used

Private Sub AttackCompleted

    Listens for attacks to be completed.
    Sender: The game
    Result: The result of the attack
    Displays a message, plays sound and redraws the screen

Public Sub EndDeployment

    Completes the deployment phase of the game and switches to the battle mode (Discovering state)
    This adds the players to the game before switching state.

Public Sub Attack

    Gets the player to attack the indicated row and column.
    Row: The row to attack
    Col: The column to attack
    Check the attack results once the attack is complete

Private Sub AIAttack

    Gets the AI to attack.
    Check the attack results once the attack is complete

Private Sub CheckAttackResult

    Checks the results of the attack and switches to Ending the Game if the result was game over.
    Result: Result of the last attack
    Gets the AI to attack if the result switched to the AI player.

Public Sub HandleUserInput

    Handles the user SwinGame.
    Reads key and mouse input and converts these into actions for the game to perform. The actions performed depend upon the state of the game.

Private Sub DrawScreen

    Draws the current state of the game to the screen.
    What is drawn depends upon the state of the game.

Public Sub AddNewState

    Move the game to a new state. The current state is maintained so that it can be returned to.
    State: The new game state

Public Sub SwitchState

    End the current state and add in the new state.
    newState: The new state of the game

Public Sub EndCurrentState

    Ends the current state, returning to the prior state

Public Sub SetDifficulty

    Sets the difficulty for the next level of the game.
    Setting: The new difficulty setting

GameResources.VB

Public Function GameFont

    Gets a Font Loaded in the Resources
    Font: Name of font
    Returns the font loaded with this name

Public Function GameImage

    Gets an Image loaded in the Resources
    Image: Name of image
    Returns the image loaded with this name

Public Function GameSound

    Gets a sound loaded in the Resources
    Sound: Name of sound
    Returns the sound loaded with this name

Public Sub Load Resources

    The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.

 
GameState.VB

    The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

Public Enum GameState

    ViewingMainMenu (The player is viewing the main menu.)
    ViewingGameMenu (The player is viewing the game menu)
    ViewingHighScores (The player is looking at the high scores)
    AlteringSettings (The player is altering the game settings)
    Deploying (Players are deploying their ships)
    Discovering (Players are attempting to locate each others ships)
    EndingGame (One player has won, showing the victory screen)
    Quitting (The player has quit. Show ending credits and terminate the game)

HighScoreController.VB

    Controls displaying and collecting high score data.
    Data is saved to a file.

Public Function CompareTo

    Allows scores to be compared to facilitate sorting
    obj: The object to compare to
    Returns a value that indicates the sort order

Private Sub LoadScores

    Loads the scores from the highscores text file.
    The format is "# of scores NNNSSS" Where NNN is the name and SSS is the score

Private Sub SaveScores

    Saves the scores back to the highscores text file.
    The format is "# of scores NNNSSS" Where NNN is the name and SSS is the score

Private Sub DrawHighScores

    Draws the high scores to the screen.

Public Sub HandleHighScoreInput

    Handles the user input during the top score screen.

Public Sub ReadHighScore

    Read the user's name for their highsSwinGame.
    Value: The player's sSwinGame
    This verifies if the score is a highsSwinGame.

MenuController.VB

    The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

Module Menu Controller

    The menu structure for the game.

Public Sub HandleMainMenuInput

    Handles the processing of user input when the main menu is showing

Public Sub HandleSetupMenuInput

    Handles the processing of user input when the main menu is showing

Public Sub HandleGameMenuInput

    Handle input in the game menu.
    Player can return to the game, surrender, or quit entirely

Private Function HandleMenuInput

    Handles input for the specified menu.
    Menu: the identifier of the menu being processed
    Level: the vertical level of the menu
    xOffset: the xoffset of the menu
    Returns false if a clicked missed the buttons. This can be used to check prior menus.

Public Sub DrawMainMenu

    Draws the main menu to the screen.

Public Sub DrawGameMenu

    Draws the Game menu to the screen

Public Sub DrawSettingsMenu

    Draws the settings menu to the screen
    Also shows the main menu

Private Sub DrawButtons

    Draw the buttons associated with a top level menu.
    Menu: The index of the menu to draw

Private Sub DrawButtons

    Draws the menu at the indicated level.
    Menu: The menu to draw
    level: The level (height) of a menu
    xOffset: The offset of the menu
    The menu text comes from the _menuStructure field. The level indicates the height of the menu, to enable sub menus. The xOffset repositions the menu horizontally to allow the submenus to be positioned correctly.

Private Function IsMouseOverButton

    Determined if the mouse is over one of the button in the main menu.
    Button: the index of the button to check
    Returns true if the mouse is over that button

Private Function IsMouseOverButton

    Determined if the mouse is over one of the button in the main menu.
    Button: the index of the button to check
    level: The level (height) of a menu
    xOffset: The offset of the menu
    Returns true if the mouse is over that button

Private Sub PerformMenuAction

    A button has been clicked, perform the associated action.
    Menu: the menu that has been clicked
    Button: the index of the button that was clicked

Private Sub PerformMainMenuAction

    The main menu was clicked, perform the button's action.
    Button: the index of the button that was clicked

Private Sub PerformSetupMenuAction

    The setup menu was clicked, perform the button's action.
    Button: the index of the button that was clicked

Private Sub PerformGameMenuAction

    The Game menu was clicked, perform the button's action.
    Button: the index of the button that was clicked

UtilityFunctions.VB

    This includes a number of utility methods for drawing and interacting with the Mouse.

Public Function IsMouseInRectangle

    Determines if the mouse is in a given rectangle.
    X: the x location to check
    Y: the y location to check
    Width: the width to check
    Height: the height to check
    Returns true if the mouse is in the area checked

Public Sub DrawField

    Draws a large field using the grid and the indicated player's ships.
    Grid: the grid to draw
    ThePlayer: the players ships to show
    ShowShips: indicates if the ships should be shown

Public Sub DrawSmallField

    Draws a small field, showing the attacks made and the locations of the player's ships
    Grid: the grid to show
    ThePlayer: the player to show the ships of

Private Sub DrawCustomField

    Draws the player's grid and ships.
    grid: the grid to show
    thePlayer: the player to show the ships of
    small: true if the small grid is shown
    showShips: true if ships are to be shown
    left: the left side of the grid
    top: the top of the grid
    width: the width of the grid
    height: the height of the grid
    cellWidth: the width of each cell
    cellHeight: the height of each cell
    cellGap: the gap between the cells

Public Property Message

    The message to display
    Value: The message to display
    Returns the message to display

Public Sub DrawMessage

    Draws the message to the screen

Public Sub DrawBackground

    Draws the background for the current state of the game

