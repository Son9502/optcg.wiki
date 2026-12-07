How many cards in each set pass the engine's static check (`CardCompatibilityReport`). **Passing means every parsed ability uses only mechanics the engine implements. It does not mean the card has been played or tested in a game.** See the [Card Coverage FAQ](Card-Coverage-FAQ).

**Last measured:** 2026-11-15, after the OP15–OP17 and EB05 rescrape
**Overall:** 2242 of 2851 cards pass (78.6%)

Cards are counted by the set in their card ID. A reprint counts toward the set it was first printed in, and parallel or alternate-art versions count as one.

## Booster sets

| Set | Cards | Passing | % |
|---|---:|---:|---:|
| OP01 | 121 | 94 | 77.7 |
| OP02 | 121 | 101 | 83.5 |
| OP03 | 123 | 95 | 77.2 |
| OP04 | 119 | 88 | 73.9 |
| OP05 | 119 | 92 | 77.3 |
| OP06 | 119 | 96 | 80.7 |
| OP07 | 119 | 99 | 83.2 |
| OP08 | 119 | 97 | 81.5 |
| OP09 | 119 | 101 | 84.9 |
| OP10 | 119 | 99 | 83.2 |
| OP11 | 119 | 91 | 76.5 |
| OP12 | 119 | 89 | 74.8 |
| OP13 | 120 | 97 | 80.8 |
| OP14 | 120 | 91 | 75.8 |
| OP15 | 119 | 79 | 66.4 |
| OP16 | 119 | 88 | 73.9 |
| OP17 | 119 | 82 | 68.9 |

## Extra boosters and premium boosters

| Set | Cards | Passing | % |
|---|---:|---:|---:|
| EB01 | 61 | 49 | 80.3 |
| EB02 | 61 | 48 | 78.7 |
| EB03 | 62 | 53 | 85.5 |
| EB04 | 61 | 39 | 63.9 |
| EB05 | 61 | 43 | 70.5 |
| PRB01 | 1 | 1 | 100.0 |
| PRB02 | 18 | 15 | 83.3 |

## Starter decks

These matter most right now: v1 will be built on 4–6 of them, and every card in those decks has to pass *and* be played by a test (see [#24](https://github.com/Son9502/optcg/issues/24)).

| Deck | Cards | Passing | | Deck | Cards | Passing |
|---|---:|---:|---|---|---:|---:|
| ST01 | 17 | 15 | | ST19 | 5 | 4 |
| ST02 | 17 | 16 | | ST20 | 5 | 4 |
| ST03 | 17 | 15 | | ST21 | 17 | 14 |
| ST04 | 17 | 15 | | ST22 | 17 | 14 |
| ST05 | 17 | 15 | | ST23 | 5 | 4 |
| ST06 | 17 | 16 | | ST24 | 5 | 4 |
| ST07 | 17 | 14 | | ST25 | 5 | 3 |
| ST08 | 15 | 12 | | ST26 | 5 | 4 |
| ST09 | 15 | 14 | | ST27 | 5 | 4 |
| ST10 | 17 | 13 | | ST28 | 5 | 4 |
| ST11 | 5 | 2 | | ST30 | 17 | 14 |
| ST12 | 17 | 16 | | ST31 | 5 | 5 |
| ST13 | 19 | 16 | | ST32 | 5 | 4 |
| ST14 | 17 | 15 | | ST33 | 5 | 4 |
| ST15 | 5 | 5 | | ST34 | 5 | 4 |
| ST16 | 5 | 4 | | ST35 | 5 | 5 |
| ST17 | 5 | 5 | | ST36 | 5 | 4 |
| ST18 | 5 | 5 | | | | |

A starter deck's card IDs only cover the cards new to that deck. Its reprints count toward their original sets, so you need to check each card before choosing a deck.

## Promos

| Set | Cards | Passing | % |
|---|---:|---:|---:|
| P (promos) | 128 | 103 | 80.5 |

## Why the newest sets score lowest

OP15–OP17 and EB04–EB05 introduce wording the lexer and parser haven't met yet. That's expected after each release, and it's exactly what ML track step 0 (a model that parses new card text) is meant to speed up. See the [New Set Release Checklist](New-Set-Release-Checklist).

## Updating this page

After running `CardScraper`, `CardCompiler` and `CardCompatibilityReport` (see [Fixing a Parser Gap](Fixing-a-Parser-Gap) for the commands), count the cards per set prefix in `compiled/`, subtract the distinct card IDs per prefix in `csv/card_compatibility_report.csv`, and update the tables and the date above.
