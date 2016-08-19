# Main Menu #
The **Main Menu** screen will show 2 options to begin with; “Player vs. Player” and “Exit Game”. The “Player vs. Player” button sends the user to the Ship Placement screen.

_Extra options can be added in later should the project progress further; “Player vs. AI” and “Game Settings”._

# Ship Placement #
The **Ship Placement** screen shows an empty grid and the 5 ships to be placed by the player, as well as a greyed-out button for “Continue”. Clicking on a ship will highlight that ship with an outline, at which point the player can click on a tile to place the highlighted ship. The player can also select a different ship instead of clicking on a tile if they’ve clicked the wrong ship. 

_Once the “Continue” button is clicked, the game should go to the **Ship Placement** screen for player 2, if the game mode selected is “Player vs. Player”. Once all players have placed their ships, the “Continue” button should go to the **Main Game** screen._

#Main Game#
The **Main Game** screen shows the player’s grid with their ship placements on the left, and the opponent’s grid that shows nothing on the right. On their turn, when a player selects a cell on their opponent’s grid, that grid cell should change to one of two colours; Grey for an empty cell, and Red for a filled cell. These colours should denote whether the player’s cell selection had a hidden ship within it. There will also be a text indicator on the top of the screen to denote whose turn is currently being played. 

When one player has finally lost all their ships, the grids should reveal all the hidden ships, as well as a text indication of which player won, and a button to go back to the **Main Menu** screen.