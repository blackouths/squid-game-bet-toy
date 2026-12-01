# Squid game bet toy

An interactive page about bets in the classic squid game: a poker game where each player's first pot wins them a button, and the last player without one pays a penalty.

Winning a pot can also win a button, so the same pot is worth more to a player who still needs one. That extra value, the swing, is the same amount on every street. The page shows what it does to the usual bet sizes on the flop, turn and river, against regular poker.

The page has two tabs.

**Three streets** takes the bets a solver names (b25, b40, b67, b80, b100, 3e, 2e and all in) and follows the line you pick over the flop, turn and river. It can show two things:

- the equivalent bet: the same named bet taken on the pot the player without a button sees, which is the chips plus the swing;
- what a regular bet plays like: the regular bet as a share of that bigger pot, with the bluffing and calling frequencies that go with it.

Two figures under the table show where the swing matters most. Figure 1 is how much bigger the equivalent bet is on each street, for each of the usual sizes and their average. Figure 2 is how far the calling and bluffing frequencies move if the regular bet is kept. Each figure has its notes underneath: what is measured, and the pot, swing and stacks it was drawn for.

**River toy game** deals river hands at your table. Each hand gives a pot, who has a button, and a range built for a regular-poker bet size, and you set the bet that leaves your opponent indifferent between calling and folding. It then shows how far off you were and the working. Above the hand is the three-step way to do the sum in your head, with the swings for the table as set. Add `#practice` to the address to open the game directly.

Open `index.html` in a browser. It is one file. It loads one typeface, Archivo, from Google Fonts, and falls back to system fonts without it.

## The model

Two players with equal stacks. One of them bets once on each street, and the other calls or folds. The bettor holds either the best hand or a bluff, and the caller holds a hand that beats only a bluff. Whoever wins the pot takes a button if they need one, whichever street the hand ends on. Every player is assumed equally likely to win each later pot.

- The swing = (the penalty + one share of it) / the number of players still without a button
- Equivalent bet = the same named bet, taken on chips + swing
- What a regular bet plays like = bet / (chips + swing)
- Calls needed, so a bluff only breaks even = (chips + bettor's swing) / (chips + bettor's swing + bet)
- Equity a call needs to break even = bet / (chips + 2 x bet + caller's swing)
- 3e is the share of the pot that puts the stack in over three bets, and 2e over two, so 3e exists on the flop only and 2e on the flop and turn. With one street left the geometric bet is all in.
- A caller with a button has no swing. A caller without one has (penalty + one share) / the number of players still without a button if they lose this pot.

Raises, draws, split pots and pots with more than two players are left out.
