This repository houses Java 8 based implementations that demonstrate the results of my exercises to determine how best to model certain games of interest to me such as Poker and Monopoly. Of course, _best_ refers to my best efforts to implement such games where the Domain Model is well factored with regard to concept names, responsibilities, encapsulation, there are no Don't Repeat Yourself (DRY) violations, and I would like to think that someone other than me could review my code and easily fix a defect should one be found.

### Domain Models

As Eric Evans asserts in [Domain Driven Design](https://domainlanguage.com/ddd/), model choices are heavily influenced by _utility_, as opposed to their reflection of the real physical world. Those model choices that offer the easiest way to reliably implement, understand, and communicate the software solution to a given problem, are those that should rise to the top of the list for use.

It is entirely possible the Domain Model choices you find here can be improved upon. I haven't worked on these problems for a great length of time, and others who have may have started with some of the model choices you find here may later learned over time of better model choices that offered greater _utility_. However, the model choices you find here were generally those that struck me as being appropriate for this exercise, some of which were actively tuned as I increased the capabilities of the overall model and something I didn't exhaustively attempt to compare with a multitude of other model alternatives.

### What you will find here

Beyond the implementation of these games, I have also provided JUnit based unit tests that increase my confidence that I don't have a defect lurking somewhere.

I have created a wiki page per type of game to present that content specifically for that context.

* [[Monopoly|Monopoly]]
* [[Poker based games|Poker]]
