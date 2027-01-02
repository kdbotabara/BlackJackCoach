# Blackjack Trainer

A single-page blackjack trainer in three stages, chosen from a menu when the app opens:

1. **Counting coach** (ready): learn to keep the Hi-Lo count yourself, with a guided tutorial and five levels.
2. **Learn strategy** (ready): play hands and get instant feedback on every decision against basic strategy.
3. **Casino floor** (ready): the test. A living table with other players and a pit boss, no help, and a report when you leave.

Each stage has its own address (`#counting`, `#coach`, `#casino`, plus `#progress` and `#chart`), and Esc goes back.

## Counting coach

- **Playable tutorial**: five guided hands on the blackjack table. You tap cards and give each its value, cancel pairs, play Hit, Stand and Double, keep the count in your head, then work out the true count and place the bet
- **Five levels**: Learner (self-paced, values shown), Steady, Quick, True count (discard tray, part-used shoe) and Casino pace (groups of cards)
- **Surprise checks** with a card-by-card recap showing where the count drifted
- **Pace setting**, best scores and pass marks, saved in the browser
- **Its own progress screen** with best scores per level and a reset that leaves strategy progress alone

True counts are marked right if they round the exact figure up or down.

## Learn strategy

### Features

- **One calm table**: place a bet, deal, play. Only the moves you can make are shown
- **How to play**: six short scenes on the real table for someone who has never played (card values, Aces, hit, stand, double, split). New players see it first, can skip it, and can open it again from Settings
- **A coach on every move**: a tick or cross with a one-line reason, and a "Why?" panel with the full explanation and the average result of every option in dollars
- **Hints** that describe the situation without giving away the answer
- **Progress screen**: accuracy by hard hands, soft hands and pairs, the one thing to work on next with a practice button, habits, recent mistakes and what they cost
- **Fix my mistakes**: hands you misplay go on a list and are dealt again, the most missed most often. Each leaves the list after you play it right twice in a row without a hint
- **Count plays**: six close hands whose best move changes with the true count (insurance, 16 against a 10, 12 against a 3 or 2, 11 against an Ace, 10 against a 10). The count is given, there's one decision per hand, and they have their own score. Six more open once the first six are learned: 13 against a 2, 12 against a 4 or 6, 9 against a 2 or 7, and 10 against an Ace
- **One step at a time**: the menu points to the next thing to learn. Strategy comes first, in three steps: hard hands (18 of the last 20 right), soft hands (13 of 15) and pairs (13 of 15), without hints. Then counting (pass level 4), then count plays, then the casino floor. Counting options and count plays stay out of sight until then, unless you choose "I already play" on the first screen or turn on "Show advanced practice" in Settings
- **Settings**: show the count, sound, practise only hard hands, soft hands or pairs, or practise your mistakes
- **Hi-Lo card counting** (hidden until you turn it on): running and true count at the top left, with +1 / 0 / −1 tags that move from each card to the count, and a suggested bet
- **Insurance and even money** whenever the dealer shows an Ace, graded by the count when it's showing (take it only at a true count of +3 or more), and by basic strategy when it's hidden
- **Sound effects** (synthesized, no audio files): soft taps for cards, a bell for correct plays and a buzzer for mistakes, quiet notes for menus and buttons, and a speaker button beside Back on every screen to mute it all
- **Strategy chart** with your last decision outlined
- Everything grows with the window on big monitors. The casino draws fewer frames while it waits for you, and drops its background movement on devices that can't keep up
- Works on phones (upright or sideways) and computers, in light and dark mode, and respects reduced motion

## Casino floor

- **Three tables**: Corner table ($10), Main floor ($25) and High limit ($100). High limit is open to anyone who can afford it, with a warning if your best counting score over 20 hands is below 80. Each has its own room, felt and outfits, from a brick back room to a velvet VIP suite. Harder tables deal faster, put a clock on your turn and have a stricter pit boss
- **A living table**: the dealer deals by hand, and other players join and leave at random, even mid-hand
- **No help**: no count, totals, hints or coach. The dealer asks for your count at each shuffle, and you see the answer in the report
- **The pit boss** reacts to how your bets change, most of all when they follow the count. Watch what he does: he can have you asked to leave
- **Every move**: hit, stand, double, split up to 4 hands, double after a split, surrender, insurance and even money
- **A report** with four scores (Counting, Playing, Betting, Unnoticed), how much of your result was luck, and the moments that mattered most. Well-known count-based plays are marked right
- **Its own sounds**: cards slide out of the shoe and land with a flick, chips click home, and a blackjack gets a short chime
- **Background sound**: chips and cards from other tables, heard quietly from across the room while you're at a table, with its own volume slider beside the speaker
- **Your last 10 scores** charted on the casino floor, from sessions of 20 hands or more
- **Small touches**: your bet shown as a number, winnings that count up, and tap the table to deal faster
- **A saved bankroll**. Going broke or being asked to leave starts you again at $1,000, and Start fresh clears the casino without touching your other progress

Keyboard at the table: 1 to 4 pick a bet, Enter deals, then H, S, D, P, R, and Y/N for insurance.

### Table rules

6 decks, shuffled only between hands, dealer stands on soft 17, double on any two cards (including after a split), late surrender, split up to 4 hands (split aces get one card), blackjack pays 3 to 2.

### Keyboard

H hit, S stand, D double, P split, R surrender, ? hint, Y/N insurance, C show/hide count, M sound on/off (on any screen), Enter deal or next hand, Esc back.

## Running it

It's one self-contained file: open `index.html` in a browser. Stats are saved in your browser's local storage.

## Guise SP

Inside [Guise SP](https://github.com/kdbotabara/guise), a full-screen app on a Surface Pro 4, the game switches to a mode of its own. It is found by the theme Guise hands over (`GUISE` at the top of `index.html`), never by screen size, and nothing of it runs anywhere else. `?guise` on the address turns it on for testing.

- **It wears the current theme**: felt, cards, chips, people and buttons use the colors, fonts and materials Guise hands over, and change along in the middle of a hand. Each theme has one small detail in the corners of the felt (`CORNER`)
- **Each theme is a place of its own** (`GZART`): card backs, dealer, pit boss, guests, the edge and the emblem of the table, and the room behind it. These are still drawings, made once. A theme without an entry there keeps the plain table in its colors
- **The three tables climb**: `GZART.tiers` holds the corner table (0) and high limit (2) of each theme; the main floor (1) is the theme itself. `base` is the normal game's own three
- **A theme the game doesn't know** gets the normal game's three rooms and outfits in that theme's colors (`plain`), until the owner asks for its own entry in `GZART` and `GZART.tiers`
- **The rooms stir a little** (`AMB`, and `mv(...)` in the art): all the time, at half pace in Guise (`amRest` while the table waits, by the owner's wish), except on slow devices and for people who asked for less motion
- **Apart from those small movements, it draws nothing while it waits.** The casino's clock (`gRun`) stops when nothing is on its way and runs at 30 frames a second at most. The turn clock counts in five steps (`gClock`)
- **The pit boss stays as strict.** While the picture rests, `bossMissed` gives him the looks he would have taken: 0.021, 0.124 or 0.2 a second, depending on how suspicious he is (`LOOKS`, measured in the normal game)
- The dealer keeps his natural pace even when Windows' "Show animations" is off, and only a tap on the table itself deals faster
- The background sound of the casino starts switched off
- Everything for it in the styles is under `.guise`. After a change, check both: the game in `Guise test frame.html`, and that the normal game looks the same as before
