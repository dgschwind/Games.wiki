In this implementation I provide a rudimentary way to play the game Chess by accepting input from the keyboard from a Player, accepting alternating input from two different players. As moves are made, the new state of the board is printed so that the next player to make a move can see the current state of the board.

## Move Instructions

* Common Moves : A Player can provide a move instruction such as `7a 5a` to indicate to move the piece located at `Square` `7a` to `Square` `5a`. The game verifies that the given Player can move the piece identified at the from `Square`, to the to `Square`, before executing the actual move and possible capture that may result from such a move.
* Castling : A Player can provide a move instruction such as `qsc` or `ksc` to indicate a [Castling move](https://www.chess.com/article/view/how-to-castle-in-chess) is being requested where `qsc` indicates a Queen Side Castle move or `ksc` indicates a King Side Castle move.
* Conceding : A Player can concede the game to their opponent with a move instruction of `x`.

In all cases, the game verifies the move instruction is valid, that there is a piece in the from Square owned by the Player making the move, and the piece in the to Square, if occupied, can in fact be captured.

# Domain Model
The Class Diagram for the classes, interfaces, and enums I used can be found immediately below.

![](https://github.com/dgschwind/Games/blob/master/src/main/java/org/douggschwind/games/chess/chess.png)

Let me describe the Domain Model parts here below:
* `Chess` : A rudimentary implementation of the game of Chess that allows alternating players to make moves by identifying from and to squares that are involved in a move, and then verifying that the move is in fact permitted before allowing the move to be carried out. If the move is not permitted, an error message is sent to `stderr` to inform the user that the identified move is not valid. As moves are executed, the updated state of the game is printed to `stdout` so that the next player to make a move can see the updated state of the game board.
* `BoardPosition` : This is a value object that is used to identify a given `Row` and `Column` on the game board.
* `Square` : This represents a given square within the game board that knows the `ChessPiece` that occupies the square, if in fact the instance is in fact occupied. A `Square` does not know of its relation to any other `Square` instances that comprise the game board.
* `ChessBoard` : A collection of `Square` instances that represent the state of the game board.
* `ChessPiece` : This abstract class represents any given type of Chess Piece, whether it be a `Pawn`, 'Rook', `Knight`, `Bishop`, `Queen`, or `King`. It houses several methods that the different subclasses need at runtime that afford a once and only once implementation.
* `Pawn` : Supports all Pawn behavior including the [En Passant](https://www.chess.com/terms/en-passant) move, and how an instance of the class can move once it reaches the far side of the game board.
* `Rook`, `Knight`, `Bishop`, `Queen`, `King` : Support standard movement and capturing, including Queen side Castling and King side Castling. Of note here is that these classes all implement the `CaptureUponAdvance` interface, which has a default method implementation readily available for the implementors as needed. This concept is reified to make it explicit that these pieces capture this way, which is different than how a `Pawn` is allowed to capture pieces.
* `CommonMove` : This is the type of move in Chess where one chess piece is moved from one Square to another, assuming such a move is permitted.
* `CastlingMove` : Supports Queen side Castling or King side Castling.

# Implementation

You will find all of the implementation classes in the `org.douggschwind.games.chess` package.

# Testing

This is part of a standard maven project, so you will find all of the test classes in the `org.douggschwind.games.chess` package as well, under the `src/test` directory within this repository.