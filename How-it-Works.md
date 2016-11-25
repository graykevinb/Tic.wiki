## How it All Works

The the game has three main components:
* Main Function
* get_cor function
* Rules class.

Now lets look at how they all work together.
Here is the suedo code for the main function:
* Start loop that continues until the board is filled up.
* Switch player's turn.
* prints the board out and which player's turn it is.
* Assigns two variables: move0 and move1, to the return value of function get_cor()
* Checks to see if that coordinate was a legal move with function move_check.legal()
* If the move is legal everything continues on, if not the loop restarts
* The player's move is then added onto the board.
* Checks to see if the player won with the win_check function.
* If the player won the script terminates, if not script continues.
* Loop restarts.