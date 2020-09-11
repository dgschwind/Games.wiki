This is a basic implementation of the game Tic Tac Toe, using React.js, such that a mouse is shared between the two players. I wrote this, starting from [a React tutorial for Tic Tac Toe](https://reactjs.org/tutorial/tutorial.html), then provided an implementation that appealed to my OO sensibilities. Just trying to learn the basics of React along the way.

# Initial Implementation
## Model
* `Player` : Knows only whether the instance's symbol is X or O
* `Square` : Knows how to render itself, and to update its rendered form when a Player has selected it
* `Board` : Knows of all nine Square instances and if the game has been won by the current Player or ended in a tie
* `TicTacToe` : Knows of the two Player instances that are playing the game, how to change the UI to reflect the next Player's turn, allows the end user the ability to elect to play again once a game has finished

## What I like about this implementation
* `Player` itself is just a simple class, not a `React.Component`.
* `Square` knows of the `Player` that has selected it and notifies its owner (`Board`), when an instance has been successfully selected
* `Board` is notified by the `Square` instance that was selected, when successfully selected. This in turn notifies its owner (`TicTacToe`) via its `onSquareSelected` callback so that the game itself can determine if the current Player has won or if the game has ended in a tie, or if it is simply the next Player's turn. Board has methods that can be used to determine if the game has been won by the current Player (hasCurrentPlayerWonGame) or if the game has ended in a tie (haveAllSquaresBeenChosen). The `clear` method is available for use when the players decide to play another game.
* `TicTacToe` is the only instance that knows of both `Player` instances. The `TicTacToe` instance is the only one that decides what to do when the current game has been won by the current `Player` or if the game has ended in a tie, or if it is simply the next player's turn. It does this by consulting certain methods of the `Board`, but the `Board` can only determine the current status of the game, it is `TicTacToe`'s responsibility to act upon that knowledge. If the game has been won by the current `Player` or has ended in a tie, an informative message is displayed beneath the `Board` itself and at that time also shows a **Play Again?** button. If the players do elect to play another game, the `Board` is `clear()`ed and the next `Player` begins the next game.

## Is this the React way?
This is a fair question. From what I can tell thus far, the answer is no. This implementation is much like an OO implementation in Swing where each component knows how to render itself on the client side. That is why use of ''refs'' is present, so that different components have access to component objects on which they depend and can ask questions of them. This does not appear to be the React way, the way that most experienced React developers would implement a tic-tac-toe game. More research on this particular topic is necessary.

# Alternate Implementation (found in index.js)
## Model
In this alternate implementation, I make no changes to the Model itself. There remains the initial `Square`, `Board`, and `Game` React Components.

## How this implementation works
The `Square` component receives a click handler in its properties that is actually defined on the `Board` component. When a Square is clicked, and that Square is not already owned by a Player and the game is not already over, the state of the game is re-evaluated. The state of the Board is updated such that the Square components will be re-rendered, it will be known at that point if the game has ended in a tie, as well as if a winner of the game is then known. Iff the game is over do we conditionally render the `Play Again?` button that appears below the board grid.

## What I like about this implementation
This is decidedly more the react way. Changing the state of a component causes the component to be re-rendered, and the logic for determining which player has won the game requires much fewer moving parts. I also like the conditional rendering of the `Play Again?` button.

## What do I not like about this implementation
First and foremost, we have `Square` components, and we introduce `squareOwners` state to the `Board` component. Would be ideal if the `Square` instances were consulted directly to see which `Player` owns which `Square` instance. Simply feels like duplicated state to me.

# What about testing?
Excellent point. More work forthcoming.