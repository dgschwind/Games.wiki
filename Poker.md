This portion of this repository is a Java based implementation that demonstrates the results of my exercise to determine how best to model the game of Poker. I currently have the following games of Poker implemented :

* **Western** : aka 5 card stud
* **Deuces Wild** : 5 card game where 2s are wild
* **One Eyed Jacks Wild** : 5 card game where the Jack of Spades and the Jack of Hearts are wild

The implementation includes a simple application that simulates some players playing the given game, what the game thinks the strength is of each player's hand, as well as the player(s) that have won a given hand.

Also included are unit tests that prove that the logic is correct for determining the strength of hand for each given player, as well as which player should be declared the winner.

Directories present :
* **simulation** : A bare bones Java application that demonstrate the playing of a given game that is specified by the end user, including the desired number of players. In this simulation, there are no opportunities for players to take cards such as what one would expect playing draw poker for example. Instead, the games assume the cards available to the player are those that have ended up in the players hand.
* **src** : Source code, Domain Model, common classes such as Card. This is a maven project and as such you will find a **main** and a **test** directory within.

# Domain Model
One interesting aspect of this work was to try and encapsulate the order of what kind of hand (e.g. Four of a Kind) can beat another kind of hand without resorting to if statements and the like in client code. So, what I did instead was to implement the `HandStrength` hierarchy of classes depicted below, and they know internally which type of hand beats another kind of hand based upon rank alone. This works well in trying to determine which player has won a given hand, as _usually_ `HandStrength` (e.g. four Tens, or Full House with Aces) alone can determine the winner of a hand. But of course, there are times when say the strongest hands for a given game are two King high Flushes, and further evaluation is required to determine which of those two hands is actually stronger by comparing the second, third, fourth, and sometimes fifth highest card.

![](https://github.com/dgschwind/Games/blob/master/src/main/java/org/douggschwind/games/cardgames/poker/common/HandStrengthClassDiagram.png)

This works fairly well, but in terms of unit testing, was not as clean as I would have liked. In particular, what I would like to have done was to implement an isX() family of methods (e.g. `isFiveOfAKind()`, `isFullHouse()`, `isStraightFlush()`, etc.) on `HandStrength` that all return `false`, overriding that method in each subclass as appropriate to return `true`. I could have then used those methods when testing the computed `HandStrength` for a given hand of Card instances. However, with the model above, that would have mean that for example the `RoyalFlush` class would return `true` to `isStraight()`, `isStraightFlush()`, and `isRoyalFlush()`, which I would think would be confusing at best to readers of this code. With that, I decided not to implement the isX() family of methods on the `HandStrength` hierarchy.