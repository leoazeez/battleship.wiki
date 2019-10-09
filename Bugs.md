###  DeploymentController.vb
* Line 118,119,122,123,133,134,135,138,139,146,147 have been commented while they are an essential part of the code drawing screen grid.
### GameController.vb
* SwinGame.RefreshScreen() should be followed by line 119 and 129.
* Line 79 Case statement is missing the AIEasyPlayer which is overwritten by AIHardPlayer it should be swapped with AIEasyPlayer as default.
* Line 84 and 96 have been commented while it is a part of the code.
* Line 53 comment should be "current state will be quitting. If player exists main menu then the game is over".
### GameResources.vb
*  SwinGame.RefreshScreen() should be followed by line 172.
* Line 185 and 192 commented but are a part of code.
* Private Sub NewTransparentColourimage on line 224 has no values added like the rest therefore it does nothing.
### MenuController.vb
* Line 117, 127, and 140 should not be commented since that executes the part of the code to clear the screen to white.
* Summary on line 59 should indicate about setup menu not main menu.
### UtilityFunctions.vb
* line 69 DrawCustomField() has one less parameter.
* line 101,121, has been commented when it is the part of code.
* Add True after False to make it a large field.
### AlMediumPlayer.vb
* Line 68 inside SearchCoords() add function to check if grid was already hit.
* line 83 the code tests only if ship was attacked while it should check if ship was found.
* line 41, fix Exception message.
### ALPlayer
* Line 59 there is a = sign in function.
### Player.vb
* line 100 should be followed by a Else "Return _Ships.Item(name)" followed by an EndIf.
### Ship.vb
* Name function isn't complete
### ShipName.vb
* Ships names are incorrect.
* Change ship name.
### Title.vb
* Constructor name is wrong it should be the same as the file.

