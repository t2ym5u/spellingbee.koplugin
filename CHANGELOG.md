# Changelog

All notable changes to this project will be documented in this file.

## [1.3.6] - 2026-12-09

### Fixed
- The party round's clock counts whole seconds from the start (with the
  finer game-common Timer it would have skipped a second and ended about one
  second early).

### Changed
- Picks up game-common 1.26.0: sub-second timers, board-zoom drags
  that add up.


## [1.3.5] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [1.3.4] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.3.3] - 2026-12-09

### Fixed
- A timed round no longer ends on wake-up: the time the reader sleeps is not
  counted (game-common 1.23.0 pauses the clock).

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.
- Each second only the clock is repainted, not the whole screen (less work
  for the reader's single core).

## [1.3.2] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.3.1] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.3.0] - 2026-11-24

### Changed
- French accepts about 5,900 more bonus words (17,064 -> 22,895), taken from
  the Grammalecte lexicon (Dicollecte, MPL 2.0): long words of 10 letters and
  more (CHANTONNANT, AUTOPORTRAIT...) and forms the old list missed. They
  are worth no points, as before: puzzles, their answers, scores and the
  Daily Challenge are unchanged. Familiar, slang, pejorative and sexual words
  are left out.

## [1.2.12] - 2026-11-24

### Fixed
- Closing the multiplayer game now stops its countdown.
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.

## [1.2.11] - 2026-11-24

### Changed
- In French the game is called "La Ruche" (menu, title bar, Dashboard tile,
  rules). The plugin id and English name stay "Spelling Bee".

## [1.2.10] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.2.9] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.2.8] - 2026-11-19

### Changed
- The rules say that a letter's place in the hive does not matter: any letter
  can follow any other (it is not a Boggle-style path).

## [1.2.7] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.2.6] - 2026-11-18

### Fixed
- Tapping a letter in the hive shows it at once: typing, Delete and Shuffle
  redraw the board right away instead of waiting for Enter.

## [1.2.5] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.2.4] - 2026-11-09

### Fixed
- A language tried once in the game's Language menu no longer sticks for
  good: the game follows KOReader's language (French when KOReader is in
  French), and a language picked in the game holds until KOReader's language
  changes. A language picked with an earlier version is forgotten once.

## [1.2.3] - 2026-11-06

### Fixed
- French puzzles no longer accept or reveal "lyncher" and its forms: the
  three letter sets whose only pangram was LYNCHER are gone (2214 French
  puzzles left), and lynch and its forms join the family blocklists. The
  French daily puzzle changes once after updating.

## [1.2.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.2.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.
- Uses less memory: the word lists load when the game opens, only for the
  language played, and are freed when it closes.

## [1.2.0] - 2026-11-03

### Changed
- No more repeated hives: the game remembers the letter sets already played
  and draws a new one each time. The same seven letters no longer come back
  with another centre letter until every set has been played (1,316 in
  English, 719 in French). Solo games and multiplayer matches share this
  memory, and a match never plays the same letters twice. The Daily
  Challenge is unchanged (the same letters for everyone) and counts as
  played.

## [1.1.0] - 2026-11-02

### Added
- A multiplayer mode, "Spelling Bee · multiplayer" under Tools → Games →
  Party & quiz (or "Mode: Multiplayer" in the game's menu). The reader lies
  on the table and shows the hive big with a countdown; everyone writes words
  on paper. When time is up the full answer list comes up, grouped by length
  with the points of each length, pangrams marked +7.
- Scoring as in Boggle Party, worked out by the reader: each player in turn
  taps the words they wrote (already claimed words show grey), then a word
  written by one player only scores for them with the solo game's points,
  and a word written by several players is cancelled. The results show the
  scored words in bold and the cancelled ones struck through; tap a word to
  see who wrote it, "Details" lists each player's words.
- Settings: players and their names (remembered), rounds per match (1 to 5),
  timer (off, 3 to 10 min) with Pause, End round. The match ends with the
  final scoreboard and "New game"; a match in progress is saved apart from
  the solo game and restored (a round in play comes back paused).
- Rules has two complete texts, solo and multiplayer: it opens the one of the
  mode being played, with a button to read the other.

### Changed
- Family-friendly words: `tools/blocklist_<lang>.txt` now covers vulgar,
  sexual, scatological, slur and drug-related words and their inflections --
  25 English and 35 French answers are no longer revealed or hinted (plus 18
  / 38 rare bonus words). 38 English and 29 French letter sets that lost
  their pangram or fell under 20 answers were dropped (5636 / 2217 left).

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- Spelling Bee: seven letters in a honeycomb, words of 4+ letters that must
  contain the centre letter, at least one pangram per puzzle.
- NYT scoring (1 point for 4 letters, length above, +7 for a pangram) and its
  rank ladder, Beginner to Genius, then Queen Bee.
- English and French puzzles (5,674 and 2,246), language following KOReader's.
  Answers are common words; rarer valid words count as bonus words.
- Daily Challenge, Hint (word start and length, then the word), Reveal
  answers, word list, auto-save.
