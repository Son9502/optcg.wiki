*No guides yet. They start rolling out with v1.5.*

Each guide will teach one Leader: what its ability does, how its deck wins, the key cards and plays, and common mistakes, with practice games against the AI and its advisor. See the [roadmap](https://github.com/Son9502/optcg/blob/main/ROADMAP.md#leader-guides-rolling-out-from-v15) for the plan.

## When a Leader gets a guide

Only once every card in its sample deck:
1. passes the engine's static check (see [Coverage by Set](Coverage-by-Set)), and
2. is played by a scripted test.

So guides will appear Leader by Leader, as engine support grows. The aim is most, and ideally all, Leaders.

## Guides available

| Color | Leader | Guide |
|---|---|---|
| | | |

## How guides are written

Plenty of players publish strategy for these Leaders, and we'll learn from them. To stay fair to them and to Bandai:

- **Written in our own words.** Strategy ideas are fair to build on; someone else's write-up isn't ours to copy.
- **Sources credited.** If a guide draws on an article, video or tournament decklist, it links to it.
- **Card IDs, not card text or images.** A guide names cards (for example, `OP01-001`) and describes what they do in its own words.
- **Checked against the engine.** Advice comes from the engine's own data and AI-vs-AI games where possible, and claims about rules cite the [Comprehensive Rules](https://en.onepiece-cardgame.com/pdf/rule_comprehensive.pdf).

## Guide template

```markdown
# <Leader name> (<card ID>)

**Colors:** …  **Style:** aggro / control / midrange / …  **Difficulty:** beginner / intermediate / advanced

## What the Leader does
In your own words, and when to use it.

## How this deck wins
The plan in two or three sentences.

## Key cards
| Card ID | Name | Why it matters |
|---|---|---|

## How to play it
- Early turns (1–3): …
- Middle turns: …
- Closing out: …

## Common mistakes

## Good and bad matchups

## Practice
How to play this Leader against the AI in optcg, and positions to try.

## Sources
```
