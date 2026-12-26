# Blackjack Trainer

A single-page blackjack trainer in three stages, chosen from a menu when the app opens:

1. **Counting coach** (ready): learn to keep the Hi-Lo count yourself, with a guided tutorial and five levels.
2. **Blackjack coach** (ready): play hands and get instant feedback on every decision against basic strategy.
3. **Casino floor** (in development): a full table with simulated players, real betting and a pit boss heat meter.

Each stage has its own address (`#counting`, `#coach`, `#casino`, plus `#progress` and `#chart`), and Esc goes back.

## Counting coach

- **Playable tutorial**: five guided hands on the blackjack table. You tap cards and give each its value, cancel pairs, play Hit, Stand and Double, keep the count in your head, then work out the true count and place the bet
- **Five levels**: Learner (self-paced, values shown), Steady, Quick, True count (discard tray, part-used shoe) and Casino pace (groups of cards)
- **Surprise checks** with a card-by-card recap showing where the count drifted
- **Pace setting**, best scores and pass marks, saved in the browser
- **Its own progress screen** with best scores per level and a reset that leaves blackjack progress alone

True counts are marked right if they round the exact figure up or down.

## Blackjack coach

### Features

- **One calm table**: place a bet, deal, play. Only the moves you can make are shown
- **A coach on every move**: a tick or cross with a one-line reason, and a "Why?" panel with the full explanation and the average result of every option in dollars
- **Hints** that describe the situation without giving away the answer
- **Progress screen**: accuracy by hard hands, soft hands and pairs, the one thing to work on next with a practice button, habits, recent mistakes and what they cost
- **Settings**: show the count, sound, practise only hard hands, soft hands or pairs
- **Hi-Lo card counting** (hidden until you turn it on): running and true count at the top left, with +1 / 0 / −1 tags that move from each card to the count, and a suggested bet
- **Insurance and even money** whenever the dealer shows an Ace, graded by the count when it's showing (take it only at a true count of +3 or more), and by basic strategy when it's hidden
- **Sound effects** (synthesized, no audio files): soft taps for cards, a bell for correct plays and a buzzer for mistakes, quiet notes for menus and buttons, and a speaker button beside Back on every screen to mute it all
- **Strategy chart** with your last decision outlined
- Works on phones and computers, in light and dark mode, and respects reduced motion

### Table rules

6 decks, shuffled only between hands, dealer stands on soft 17, double on any two cards (including after a split), late surrender, split up to 4 hands (split aces get one card), blackjack pays 3 to 2.

### Keyboard

H hit, S stand, D double, P split, R surrender, ? hint, Y/N insurance, C show/hide count, M sound on/off (on any screen), Enter deal or next hand, Esc back.

## Running it

It's one self-contained file: open `index.html` in a browser. Stats are saved in your browser's local storage.
