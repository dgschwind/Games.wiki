Wow, when you think of the game of Monopoly, and I am talking about the plain vanilla edition of it, not considering the later follow on versions of it that are Star Trek, Seinfeld, etc. variants, this game has a lot of things to model and get right. In particular, I am attempting to automate all of the game so it can be determined which playing strategies/policies are most effective in helping a Player win a game such as when improving a property, on which properties do you add a house/hotel, do you add two or more houses on any given property and if so which one, when under financial duress, which properties to mortgage, how to negotiate the purchase of a property from another player, etc.

For instance, here are the kinds of problems that one faces with trying to provide an implementation of the game:

* How to model the game board spaces? What responsibility do they have?
* How to model the concept of a Monopoly? e.g. The light blue properties of Park Place and Boardwalk
* How to model what it means to own one of the elements on the game board that can be privately held, which player owns it, is it in mortgage, are there any improvements (houses or hotels) made upon it?
* When a Player is in Jail, they get three chances to roll doubles to get themselves out of Jail or pay a $50 fine. What elements within the Domain Model are responsible for honoring these kinds of rules?
* How to model the Chance and Community Chest decks of cards, and more specifically, how to take the action noted on one of those cards when dealt to a player that lands on one of those spaces.

# Domain Model

## Top Level
These are the top level constructs used in my solution for this game. `Monopoly` aims to stand on the shoulders of the API granted it from `GameBoard`, `Player`, `BoardSpace`, and others, and where logic cannot reside in those other places, the logic is housed in `Monopoly` itself.

`GameBoard` houses much static information about the board itself including the available BoardSpaces, the order in which they are navigated, and the Chance and Community Chest decks of cards. `GameBoard` also maintains the `BoardSpace` on which each Player currently resides.

`Player` houses the information about which a Player should know about themselves such as their bank account balance, the properties, railroads, or utilities they own, the number of houses or hotels on each property, whether or not they hold a _Get out of Jail free_ card, and of course whether or not they are bankrupt. Once a `Player` is bankrupt, they cannot recover from that condition and are immediately eliminated from the game, turning over all of their assets to their debtor, be it the Bank or an opponent, at that time.

![](https://github.com/dgschwind/Games/blob/master/src/main/java/org/douggschwind/games/boardgames/monopoly/Main.png)

## Board Spaces

A `BoardSpace` instance represents one of the 40 spaces on which a Player can land in the game of Monopoly. At a high level, some of these spaces are public spaces such as Go! or Free Parking, and others are spaces which can be privately held such as Properties, Railroads, or Utilities. Note that `PrivateBoardSpace` instances have a Title which can be a `Title` or a `TitleDeed` instance.

This area of the implementation also leverages double dispatch wherein when a Player lands on a given BoardSpace, the BoardSpace instance is asked to `takeAction(Monopoly gameInProgress, Player player, int diceRollTotal)`, which in turn calls back upon a public method on the Monopoly class implemented specifically to handle that condition.

![](https://github.com/dgschwind/Games/blob/master/src/main/java/org/douggschwind/games/boardgames/monopoly/BoardSpace.png)

## Monopoly Definitions
This portion of the Domain Model serves to house what `Title`s (e.g. Park Place and Boardwalk) when held all by the same `Player`, constitute a Monopoly over those Titles by that Player and as such the Player can charge additional rent or usage fees. Also here is where is housed which `Player` owns a given `Title`, if any, purchase price, mortgage value, mortgage lifting price, whether or not the `Title` is currently in a state of being mortgaged, the cost to build a house or hotel, and rent prices.

![](https://github.com/dgschwind/Games/blob/master/src/main/java/org/douggschwind/games/boardgames/monopoly/Title.png)

## Game Playing Strategies
This part of the implementation attempts to shed light on the kinds of strategies that different players employ during the game. It could consume a large amount of time attempting to automate how two players would negotiate on the price of a given property should one Player be interested in buying a Title currently owned by an opponent, and as such, I made no effort to implement such a buying/selling type of policy.

![](https://github.com/dgschwind/Games/blob/master/src/main/java/org/douggschwind/games/boardgames/monopoly/Strategy.png)

## Chance and Community Chest
It turns out that these two decks of cards were fairly easy to implement since all of the variants of the cards that you can find between the two decks can be described as one of about nine different kinds. An interesting part of this implementation is that `ActionCard` instances do not themselves really take an interesting action. Instead, the concrete subclasses of `ActionCard` take a `Monopoly` (the game) instance and when one of these cards is dealt to a Player, the card is asked to `takeAction(Monopoly gameInProgress, Player player, DiceRollResult diceRollResult)` which results in the `Monopoly` game instance being called back in a double-dispatch kind of fashion to carry out the action prescribed on the dealt card.

This is a pretty nice separation of concerns as the dealt `ActionCard` knows what it represents, and can instruct the `Monopoly` game in progress instance of what needs to occur, leaving the executing of that that needs to occur to be handled by the `Monopoly` game in progress rather than attempting to carry out the action itself. That would simply make the `ActionCard` have to have too much information, and quite frankly, very likely break encapsulation of data for which some other entity in the mix is actually responsible.

![](https://github.com/dgschwind/Games/blob/master/src/main/java/org/douggschwind/games/boardgames/monopoly/ActionCard.png)

Here is what the different concrete subclasses handle:

* `AdvanceToCard` - This class of `ActionCard` are those where the card says advance to Boardwalk or Illinois Ave, go back three spaces, nearest Utility, etc., including go directly to Jail.
* `GetOutOfJailFreeCard` - Pretty straightforward here
* `PerOpponentCreditCard` - The Player is to receive a payment from each of their opponents
* `PlayerCreditCard` - The Player is to receive a payment from the Bank
* `PerPlayerDebitCard` - The Player is to make a payment to each of their opponents
* `PlayerDebitCard` - The Player is to make a payment to the Bank
* `PerPropertyDebitCard` - This represents those cards that mandate the Player dealt the card must make a payment to the Bank that represents some amount per House and some amount per Hotel owned on all properties.