Special effects are an extensible, customizable feature of Crazy Cards.

Card entities don't naturally come with a special effect, users will need to set one. This can be done with a `CustomDeck` object.

The program comes with some existing special effects:
* `ForceDraw` - forces a player to draw a given number of cards.
* `RandomRank` - randomizes the current card's rank.
* `RandomSuit` - randomizes the current card's suit.
* `Reverse` - reverses the direction of play.
* `SkipTurn` - skips the next player(s) turn.

The following shows a way to create a `CustomDeck`, with cards that all have the `RandomRank`:
