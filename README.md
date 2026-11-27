# Squid game bet toy

An interactive page about river bets in the classic squid game: a poker game where each player's first pot wins them a button, and the last player without one pays a bill.

Winning a pot can also win a button, so the same pot is worth more to a player who still needs one. The page shows what that does to a bet of the same size, against regular poker: how often a bluff must work, the price of a call, the bluff-to-value ratio that leaves the caller indifferent, and the bet size that restores the regular numbers.

Open `index.html` in a browser. It is one file. It loads its typefaces from Fontshare and Google Fonts, and falls back to system fonts without them.

## The model

Two players reach the river. One bets once, and the other calls or folds. The bettor holds either the best hand or a bluff, and the caller holds a hand that beats only a bluff. Every player is assumed equally likely to win each later pot.

- Folds a bluff needs to break even = bet / (pot + bettor's swing + bet)
- Equity a call needs to break even = bet / (pot + 2 x bet + caller's swing)
- Equivalent bet = chosen share x (pot + swing)

The swing is what winning this pot is worth to a player beyond the chips. Raises, split pots and pots with more than two players are left out.
