This repository is a Java based implementation that demonstrates the results of my exercise to determine how best to model the game of Poker. I currently have the following games of Poker implemented :

* **Western** : aka 5 card stud
* **Deuces Wild** : 5 card game where 2s are wild
* **One Eyed Jacks Wild** : 5 card game where the Jack of Spades and the Jack of Hearts are wild

The implementation includes a simple application that simulates some players playing the given game, what the game thinks the strength is of each player's hand, as well as the player(s) that have won a given hand.

Also included are unit tests that prove that the logic is correct for determining the strength of hand for each given player, as well as which player should be declared the winner.

Directories present :
* **simulation** : A bare bones Java application that demonstrate the playing of a given game that is specified by the end user, including the desired number of players. In this simulation, there are no opportunities for players to take cards such as what one would expect playing draw poker for example. Instead, the games assume the cards available to the player are those that have ended up in the players hand.
* **src** : Source code, Domain Model, common classes such as Card.
* **test** : Houses all of the JUnit test classes.

### Domain Model
One interesting aspect of this work was to try and encapsulate the order of what kind of hand (e.g. Four of a Kind) can beat another kind of hand without resorting to if statements in the like in client code.

![](https://github.com/dgschwind/Games/blob/master/src/org/douggschwind/games/cardgames/poker/common/HandStrengthClassDiagram.png)