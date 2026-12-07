## Does optcg support every card?

Not yet. As of 2026-11-15, **2242 of 2851 cards (78.6%) pass the engine's static check**. The numbers for each set are in [Coverage by Set](Coverage-by-Set).

## What does "passes the static check" mean?

`CardCompatibilityReport` reads every compiled card and asks one question: does each of its parsed abilities use only triggers, effects, conditions and costs the engine implements? If so, the card passes.

It **doesn't** play the card. A card can pass and still behave wrongly, because:
- the parser read its text slightly wrong (for example, the wrong target or the wrong number)
- two mechanics interact in a way nobody has tested
- the engine has a general gap that affects the card (see [Known Differences](Known-Differences-from-the-Official-Rules))

That's why the project never calls a card "fully playable" on the strength of this check alone. For v1, a card only counts as supported once it passes *and* a scripted test plays it.

## Why doesn't my card work?

The report gives each failing card one or more flags:

| Flag | What it means | Usually fixed in |
|---|---|---|
| `UNIMPLEMENTED_TRIGGER` | The ability's timing isn't handled yet: `[Main]` on Events (298 cards), `[On Your Opponent's Attack]` (56), `[On Block]` (12) | The engine. Tracked in [#22](https://github.com/Son9502/optcg/issues/22) and [#23](https://github.com/Son9502/optcg/issues/23) |
| `EMPTY_ABILITY` | The parser read the ability but produced no effects from it (213 cards) | The parser. Being grouped in [#30](https://github.com/Son9502/optcg/issues/30) |
| `UNKNOWN_TOKENS` | The text has words the lexer doesn't recognise (104 cards) | `EffectTables`. See [Fixing a Parser Gap](Fixing-a-Parser-Gap) |
| `COMPOUND_COST` | The ability has more than one cost (6 cards) | The compiler. Tracked in [#32](https://github.com/Son9502/optcg/issues/32) |
| `UNIMPLEMENTED_EFFECT` / `_CONDITION` / `_COST` | The parsed ability uses a mechanic the engine doesn't support | The engine |
| `WHILE_IN_PLAY_DURATION` | A lasting effect that depends on its source staying in play | The engine (a recalculation layer is planned for v1) |

A card can have several flags. To see a card's flags, run `CardCompatibilityReport` and search `csv/card_compatibility_report.csv` for its ID.

## A card passes but still does the wrong thing. What now?

Please [report it](https://github.com/Son9502/optcg/issues/new?template=card-bug.yml) with the card ID, what should happen (with a § reference to the Comprehensive Rules if you can), and what the engine did. Give the card ID and name only; don't paste the card's text.

## Why can't I see the card text in the repo?

Card text belongs to Bandai, so the repo ships code and card IDs only. Running the scraper and compiler fetches the text onto your own machine. See the [card pipeline doc](https://github.com/Son9502/optcg/blob/main/documentation/card-pipeline.md).

## Will every card be supported eventually?

That's the aim, but not the v1 target. v1 needs every card in 4–6 starter decks to be supported and tested. Coverage of everything else grows from there, and new sets will always lag a little behind their release.
