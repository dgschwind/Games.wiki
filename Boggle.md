I have loved playing the game Boggle for years, but am not all that good at it. I wondered how much would be involved to write some code that would randomly generate a game board like you do when shaking the dice in Boggle and then getting all the dice to settle into their positions on the board, and then seeing which words were actually present in that particular board.

# Domain Model

* `DieLetter` This class represents the selected letter for a given die in the game board. It includes support for the Qu letter combination that can appear on just one of the dice in the 4x4 game board configuration.

# Implementation

You will find all of the implementation classes in the `org.douggschwind.games.dicegames.boggle` package.

# Testing

This is part of a standard maven project, so you will find all of the test classes in the `org.douggschwind.games.dicegames.boggle` package as well, under the `src/test` directory within this repository.