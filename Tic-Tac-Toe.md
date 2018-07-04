This is a basic implementation of the game Tic Tac Toe, using React.js, such that a mouse is shared between the two players. I wrote this, starting from a React tutorial for Tic Tac Toe, then provided an implementation that appealed to my OO sensibilities. Just trying to learn the basics of React along the way.

## Model

* `Player` : Knows only whether the instance's symbol is X or O
* `Square` : Knows how to render itself, and to update its rendered form when a Player has selected it
* `Board` : Knows of all nine Square instances and if the game has been won by the current Player or ended in a tie

## What do I like about this implementation

## What about testing?