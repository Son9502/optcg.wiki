Everywhere the engine is known to play differently from Bandai's [Comprehensive Rules](https://en.onepiece-cardgame.com/pdf/rule_comprehensive.pdf). This list is meant to be honest, not flattering: if you find something that isn't here, please [open an issue](https://github.com/Son9502/optcg/issues/new/choose).

For gaps in individual cards rather than general rules, see the [Card Coverage FAQ](Card-Coverage-FAQ).

## Not implemented yet

| What | Effect in a game | Tracked in |
|---|---|---|
| **Event `[Main]` effects** | Events with a `[Main]` effect can't be played for their effect during your Main phase | [#22](https://github.com/Son9502/optcg/issues/22) |
| **`[On Your Opponent's Attack]`** | These abilities never happen | [#23](https://github.com/Son9502/optcg/issues/23) |
| **`[On Block]`** | These abilities never happen when a Blocker is used | [#23](https://github.com/Son9502/optcg/issues/23) |
| **Replacement effects** ("if this would be K.O.'d… instead") | The original event happens; the replacement is ignored | v1 engine work ([phase 3 notes](https://github.com/Son9502/optcg/blob/main/documentation/planning/phase3.md)) |
| **Effects that negate abilities globally** (for example, stopping all `[On Play]` effects) | Only negating one targeted card works | v1 engine work |
| **Lasting effects that depend on their source** | Power or cost changes "while this card is in play" are stored when applied rather than recalculated, so they can be wrong after the board changes | v1 engine work |

## Behaves differently

| What | Official rule | What the engine does now |
|---|---|---|
| **Counter Events** | Counter Events cost DON!! like any other Event | They're played from hand during the Counter step without paying their cost |
| **Running out of cards** | *(check the exact § before publishing)* A player with no cards in their deck loses | The player loses only when they next try to draw from an empty deck |
| **Decks** | 50 cards matching the Leader's colors, at most 4 copies of each card | The CLI only offers 12 built-in test decks made of synthetic cards, so deck-building rules aren't checked. Real starter decks come in v1 ([#24](https://github.com/Son9502/optcg/issues/24)) |

## Correct, but worth knowing

- **No attacks on your first turn.** Neither player can attack on their own first turn. The engine enforces this, which is why the attack option is missing on turns 1 and 2.
- **The first player** skips their first draw and gets 1 DON!! instead of 2 on their first turn.
- **Choose-one effects** ask you which option you want; the engine doesn't pick for you.

## Fixed

When an item above is fixed, move it here with the PR number, so players can see what changed.

| What | Fixed in |
|---|---|
| Every menu choice on turns 1–2 ran the wrong action | [#15](https://github.com/Son9502/optcg/pull/15) |
