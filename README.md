# Squid game bet toy

An interactive page about bets in the classic squid game: a poker game where each player's first pot wins them a button, and the last player without one pays a penalty.

Winning a pot can also win a button, so the same pot is worth more to a player who still needs one. That extra value, the swing, is the same amount on every street. The page shows what it does to standard bet sizes on the flop, turn and river, against cEV poker (chip EV: the pot alone, with no swing).

The page has two tabs.

**Three streets** takes bet sizes in solver notation (b25, b40, b67, b80, b100, 3e, 2e and all in) and follows the line you pick over the flop, turn and river. It can show two things:

- the equivalent bet: the same bet size as a % of pot + swing, for the player without a button;
- the cEV bet as a % of pot + swing, with the bluff-to-value ratio and the minimum defence frequency that go with it.

Two figures under the table show where the swing matters most. Figure 1 is how much bigger the equivalent bet is than the cEV bet on each street, as a % of pot, for each standard size and their average. Figure 2 is how far the minimum defence frequency and the bluff-to-value ratio move if the cEV bet is kept. Each figure has its notes underneath: what is measured, and the pot, swing and stacks it was drawn for.

**River toy game** deals river hands at your table. Each hand gives a pot, who has a button, and a range balanced for a cEV bet size, and you set the bet that makes your opponent indifferent between calling and folding. It then shows how far off you were and the working. Above the hand is the three-step way to do the sum in your head, with the swings for the table as set. Add `#practice` to the address to open the game directly.

Open `index.html` in a browser. It is one file. It loads one typeface, Archivo, from Google Fonts, and falls back to system fonts without it. It is light or dark with your system setting, and has a switch.

## The model

Two players with equal stacks. One of them bets once on each street, and the other calls or folds. The bettor's range is polarised: the nuts or a bluff. The caller holds a bluff-catcher, and equities do not change on later streets. Whoever wins the pot takes a button if they need one, whichever street the hand ends on. Every player is assumed equally likely to win each later pot.

With f the bet as a fraction of the pot, and n the number of players still without a button:

- cEV bet = f × pot
- Swing = EV if they win the pot − EV if they lose it = (penalty + penalty ÷ (players − 1)) ÷ n
- Equivalent bet = f × (pot + swing)
- The cEV bet as a % of pot + swing = bet ÷ (pot + swing)
- Minimum defence frequency (MDF) = (pot + bettor's swing) ÷ (pot + bettor's swing + bet)
- Bluff-to-value ratio on the river = bet ÷ (pot + caller's swing + bet)
- Equity a call needs to break even = bet ÷ (pot + 2 × bet + caller's swing)
- 3e is the geometric size over three streets: the same % of pot on each street, all in on the last. 2e is the same over two streets. So 3e exists on the flop only and 2e on the flop and turn, and with one street left the geometric bet is all in.
- A caller with a button has a swing of $0. If you need a button too, n is counted after you win the pot, so it is one fewer.

Raises, draws, split pots and pots with more than two players are left out.
