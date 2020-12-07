In this implementation I provide a rudimentary way to play the game Chess by accepting input from the keyboard from a Player, accepting alternating input from two different players. As moves are made, the new state of the board is printed so that the next player to make a move can see the current state of the board.

A Player can provide a move instruction such as `7a 5a` to indicate to move the piece located at `Square` `7a` to `Square` `5a`. The game verifies that the given Player can move the piece identified at the from `Square`, to the to `Square`, before executing the actual move and possible capture that may result from such a move. Alternately, the Player can provide a move instruction such as `qsc` or `ksc` to indicate a [Castling move](https://www.chess.com/article/view/how-to-castle-in-chess) is being requested where `qsc` indicates a Queen Side Castle move or `ksc` indicates a King Side Castle move. In all cases, the game verifies the move instruction is valid, that there is a piece in the from Square owned by the Player making the move, and the piece in the to Square, if occupied, can in fact be captured.

# Domain Model
The Class Diagram for the classes, interfaces, and enums I used can be found immediately below.

![](https://github.com/dgschwind/Games/blob/master/src/main/java/org/douggschwind/games/chess/chess.png)

# Implementation

You will find all of the implementation classes in the `org.douggschwind.games.chess` package.

# Testing