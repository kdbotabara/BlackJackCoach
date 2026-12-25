# Blackjack Trainer

A single-page blackjack trainer in three stages, chosen from a menu when the app opens:

1. **Counting coach** (ready): learn to keep the Hi-Lo count yourself, with a guided tutorial and five levels.
2. **Blackjack coach** (ready): play hands and get instant feedback on every decision against basic strategy.
3. **Casino floor** (in development): a full table with simulated players, real betting and a pit boss heat meter.

Each stage has its own address (`#counting`, `#coach`, `#casino`), and Esc returns to the menu.

## Counting coach

- **Playable tutorial**: five guided hands on the blackjack table. You tap cards and give each its value, cancel pairs, play Hit, Stand and Double, keep the count in your head, then work out the true count and place the bet
- **Five levels**: Learner (self-paced, values shown), Steady, Quick, True count (discard tray, part-used shoe) and Casino pace (groups of cards)
- **Surprise checks** with a card-by-card recap showing where the count drifted
- **Pace setting**, best scores and pass marks, saved in the browser

True counts are marked right if they round the exact figure up or down.

## Blackjack coach

### Features

- **Strategy feedback** on every hit, stand, double, split or surrender, with an explanation of the best play and why
- **Instant animations**: a green stamp and chip burst for correct plays, a shake and red stamp naming the best play for mistakes
- **Hints** that describe the situation (dealer bust odds, your bust risk, soft/pair considerations) without giving away the answer
- **Session stats**: accuracy, streaks, and accuracy by hard totals, soft hands and pairs
- **Mistake report** that finds your weakest spots and habits and gives targeted advice, with one-click drills
- **Practice modes** for hard totals, soft hands or pairs
- **Hi-Lo card counting**: running and true count in the table corner, with +1 / +0 / −1 tags that fly from each card to the count (can be hidden)
- **Sound effects** (synthesized, no audio files): soft taps as cards hit the table, a bell for correct plays and a buzzer for mistakes, with an on/off toggle
- **Cost of mistakes**: every decision is priced with a built-in expected-value calculator, so you see what each mistake costs in dollars (and how much better the right play was)
- **Insurance and even money** offered whenever the dealer shows an Ace, graded by the count (take it only at a true count of +3 or more)
- **Bet size advice** from the true count, with the suggested chip outlined and a running tally of how often you followed it
- **Basic strategy chart** with your last decision highlighted

### Table rules

6 decks, dealer stands on soft 17, double on any two cards (including after a split), late surrender, split up to 4 hands (split aces get one card), blackjack pays 3 to 2.

### Keyboard

H hit, S stand, D double, P split, R surrender, ? hint, Y/N insurance, C show/hide count, M sound on/off, Enter deal, Esc menu.

## Running it

It's one self-contained file: open `index.html` in a browser. Stats are saved in your browser's local storage.
