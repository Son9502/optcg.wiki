Terms you'll meet while playing, and a few you'll meet in the code. For the rules themselves, see [How to Play](How-to-Play) or Bandai's [Comprehensive Rules](https://en.onepiece-cardgame.com/pdf/rule_comprehensive.pdf).

## Playing the game

| Term | Meaning |
|---|---|
| **Active** | A card standing upright. Active cards can attack, block or pay costs. |
| **Rested** | A card turned sideways after it attacked, blocked or paid a cost. Rested Characters can be attacked. |
| **Refresh** | The start of your turn, when your rested cards become active again and attached DON!! returns to your cost area. |
| **DON!!** | Your energy cards. You get 10 in a separate DON!! deck and add some to your cost area each turn. |
| **Cost area** | Where your DON!! cards sit. You rest them to pay for cards and abilities. |
| **Attach** | Putting an active DON!! card under your Leader or a Character. Each one gives +1000 power during your turn. |
| **DON!! −X** | A cost that returns X DON!! cards to your DON!! deck. |
| **[DON!! xX]** | A condition, not a cost: the ability only works if the card has at least X DON!! attached. |
| **Leader** | The card that starts in play and represents you. Its color sets your deck's colors and its life value sets your Life. |
| **Character** | A card played onto your field (5 at most) that can attack and block. |
| **Event** | A one-time effect that goes to the trash after use. |
| **Stage** | A card with a lasting effect. You can have one at a time. |
| **Life** | Face-down cards next to your Leader. Each hit on your Leader moves one to your hand. A hit with no Life left loses the game. |
| **Trash** | Your discard pile. K.O.'d Characters and used Events go here. |
| **K.O.** | A Character is defeated and goes to the trash. Leaders can't be K.O.'d. |
| **Power** | A card's strength in battle. The attacker wins if its power is equal to or higher than the defender's. |
| **Counter** | Power added to a defending card from your hand, either from a Character's counter value (+1000 or +2000) or from a Counter Event. |
| **Blocker** | A keyword: this Character can rest to take an attack aimed at another of your cards. |
| **Rush** | A keyword: this Character can attack the turn it's played. **Rush: Character** can only attack rested Characters that turn, not the Leader. |
| **Double Attack** | A keyword: a hit on the Leader removes 2 Life. |
| **Banish** | A keyword: the Life card it removes goes to the trash instead of the hand, and its Trigger can't be used. |
| **Unblockable** | A keyword: the defender can't use Blockers against this attack. |
| **[Trigger]** | An effect a Life card can use when it's revealed by a hit. |
| **[On Play]** | An ability that happens when the card is played. |
| **[When Attacking]** | An ability that happens when this card attacks. |
| **[Activate: Main]** | An ability you can choose to use during your Main phase. |
| **[Main]** | The effect of an Event card, used during your Main phase. |
| **[Counter]** | An Event effect you can use while you're being attacked. |
| **[On K.O.]** | An ability that happens when this Character is K.O.'d. |
| **[Once Per Turn]** | The ability can only be used once each turn. |
| **Mulligan** | Shuffling your opening hand back and drawing a new 5, allowed once. |
| **Summoning sickness** | Not an official term. Players use it for the rule that Characters can't attack the turn they're played. |

## In this project

| Term | Meaning |
|---|---|
| **CMU** | Command-line Minimum UI: the first milestone, a full game playable in the terminal. |
| **Raw / compiled data** | Card data as scraped from the API (`raw/`) and after `CardCompiler` has parsed it into abilities and effects (`compiled/`). Both stay on your machine. |
| **Static check** | What `CardCompatibilityReport` does: confirms each parsed ability uses only mechanics the engine implements. It doesn't play the card. See the [Card Coverage FAQ](Card-Coverage-FAQ). |
| **Flag** | A reason the static check failed a card, such as `UNKNOWN_TOKENS` or `UNIMPLEMENTED_TRIGGER`. |
| **Token** | One classified word or phrase from card text, such as a verb, a zone or a quantity. Produced by `EffectLexer`. |
| **Unknown token** | A word the lexer couldn't classify. Usually means a missing entry in `EffectTables`. |
| **Template** | Card text with names and numbers generalised, used to group cards that share wording. |
| **Duration** | How long an effect lasts: this battle, this turn, the opponent's next turn, or while the card stays in play. |
| **Controller** | (Planned for v1) Whoever makes a player's decisions: a human at the keyboard, the AI, or a scripted test. |
| **Advisor** | (Planned for v1) The feature that suggests the best move and explains why. |
| **Bot ladder** | (Planned) A ranking of AI opponents, from random to learned, used to measure whether a new AI is actually better. |
