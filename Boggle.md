I have loved playing the game Boggle for years, but am not all that good at it. I wondered how much would be involved to write some code that would randomly generate a game board like you do when shaking the dice in Boggle and then getting all the dice to settle into their positions on the board, and then seeing which words were actually present in that particular board.

One implementation choice I made was to have partial word checking be fast. This implementation takes the `Set<String>` of valid words and composes an [[n-ary tree|https://leetcode.com/articles/introduction-to-n-ary-trees/]]. The tree is then consulted at runtime when calls to `hasWordsThatBeginWith(String prefix)` against the `WordTree` instance are made. e.g. If the word that is being composed starts with `ct`, the implementation first find the `LetterNode` for all the words that begin with the letter `c`, then looks amongst its children to see if any of them have a LetterNode for `t`.

# Domain Model

The Class Diagram for the classes, interfaces, and enums I used can be found immediately below.

![](https://github.com/dgschwind/Games/blob/master/src/main/java/org/douggschwind/games/dicegames/boggle/boggle.png)

* `DieLetter` : This class represents the selected letter for a given die in the game board. It includes support for the Qu letter combination that can appear on just one of the dice in the 4x4 game board configuration.
* `BoggleDice` : This class and its two subclasses house the supported dice for a 4x4 or 5x5 game board, including the random configuration of a game board via its `shake()` method. The `shake()` method first randomly selects one of the remaining dice to be rolled and randomly rolls it settling it into the next position on the game board. This then results in the dice randomly being located into the game board per `shake()` call, for simulating how the game is played in real life.
* `LetterNode` : An instance of this class represents a single letter in the n-ary tree. It knows of the letter it contains as well as all of its children, if any exist.
* `WordTree` : This class houses the known set of valid words, as well as the n-ary tree for fast partial word lookup. Please see its `hasWordsThatBeginWith(String prefix)` method to see how this works.
* `BoardLocationsVisited` : This class has been introduced to handle the requirement that within the forming of any given word, a die on the game board can only be used once. Additionally, since there is a need to be able to clone which die locations have already been visited, the existence of this class can be where the clone logic can reside, nicely within its `clone()` method.
* `Boggle` : This is where all the implementation elements are brought together to form the playing of the game. See its `playGame()` method where the game board is randomly assigned, then the `findWordsPresent()` method where all valid words within the game board are found, and then lastly where the game board configuration and found words are reported to the user.

# Implementation

You will find all of the implementation classes in the `org.douggschwind.games.dicegames.boggle` package.

# Testing

This is part of a standard maven project, so you will find all of the test classes in the `org.douggschwind.games.dicegames.boggle` package as well, under the `src/test` directory within this repository.