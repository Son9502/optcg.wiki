The most common way to help: find a word the card-text lexer doesn't recognise, teach it the word, and watch the coverage numbers go up. This page walks through one fix from start to finish. Read the [contributing guide](https://github.com/Son9502/optcg/blob/main/CONTRIBUTING.md) first, especially the rule about not committing card text.

## How card text becomes something the engine can run

```
card text ──► EffectLexer ──► tokens ──► EffectParser ──► effects ──► CardCompiler ──► compiled JSON
                   ▲
             EffectTables (phrase → token type)
```

`EffectLexer` splits each ability into **tokens**: it looks up words and phrases in `EffectTables`, longest phrase first, and labels each one (`VERB`, `ZONE`, `QUANTITY`, `PLAYER`, and so on). A word with no entry becomes an `UNKNOWN` token. `EffectParser` can't build an effect around words it doesn't understand, so the card gets flagged `UNKNOWN_TOKENS`, and often `EMPTY_ABILITY` too.

The grammar and every token type are described in [effect-grammar.md](https://github.com/Son9502/optcg/blob/main/documentation/effect-grammar.md).

## 1. Get the card data and a baseline

```bash
mvn exec:java -Dexec.mainClass="tools.CardScraper"
mvn exec:java -Dexec.mainClass="tools.CardCompiler"
mvn exec:java -Dexec.mainClass="tools.CardCompatibilityReport"
```

Write down the "passing" count the report prints; you'll compare against it at the end.

## 2. Find a gap

```bash
mvn exec:java -Dexec.mainClass="tools.EffectTemplateCsvGenerator"
mvn exec:java -Dexec.mainClass="tools.LexerCoverageReport"
```

`LexerCoverageReport` prints the most frequent unknown tokens and writes:
- `csv/manual_overrides_{generic,unique}.csv`: the unknown tokens per template (committed, no card text)
- `csv/manual_overrides_{generic,unique}_examples.csv`: the same rows with the example text (local only, never commit these)

Pick a word that appears often. For this walkthrough, say the report lists **`hands`**: the lexer knows `hand` as a zone, but not its plural.

## 3. Decide what the word is

Ask what role the word plays in the sentence, and match it to an existing token type in `TokenType.java`:

| If the word is… | Token type | Examples already in the table |
|---|---|---|
| an action | `VERB` | draw, trash, rest, ko |
| a place cards live | `ZONE` | hand, trash, life area, cost area |
| a number or "up to" | `QUANTITY` | 1, 2, up to |
| whose card it is | `PLAYER` | you, your opponent |
| how long something lasts | `DURATION` | during this turn |
| grammar with no game meaning | `SKIP` | the, a |

`hands` is the plural of a zone, so it's a `ZONE`. If the word doesn't fit any existing type, or needs new engine behaviour (such as "treat this card's name as…"), stop and open an issue instead: that's a design question, not a table entry.

## 4. Add a failing test first

In `src/test/java/tools/EffectLexerTest.java`, next to the other zone tests:

```java
@Test
void parseEffect_pluralHands_emitsZone() {
    List<Token> tokens = EffectLexer.parseEffect("hands");
    assertEquals(List.of(TokenType.ZONE), types(tokens));
}
```

Use a short phrase you wrote yourself, not a card's full text. Run it and watch it fail:

```bash
mvn test -Dtest=EffectLexerTest
```

## 5. Add the table entry

In `src/main/java/tools/EffectTables.java`, in the matching `add…` method (here `addZones`):

```java
put(p, "hand",        TokenType.ZONE);
put(p, "hands",       TokenType.ZONE); // plural: "return their hands to the deck"
```

Phrases are matched longest first, so order inside the method doesn't change the result. The existing comments about order are there to keep the file readable.

Run the test again; it should pass. Then run the whole suite with `mvn test`.

## 6. Measure the result

```bash
mvn exec:java -Dexec.mainClass="tools.CardCompiler"
mvn exec:java -Dexec.mainClass="tools.LexerCoverageReport"
mvn exec:java -Dexec.mainClass="tools.CardCompatibilityReport"
```

Compare the passing count with your baseline. Sometimes a lexer fix unlocks nothing on its own, because the parser still can't use the new token in that sentence pattern. That's still worth a PR, as long as you say so: the next fix (in `EffectParser`) depends on it.

## 7. Open the PR

- Commit the test, the table entry, and the regenerated `csv/manual_overrides_generic.csv` and `csv/manual_overrides_unique.csv`. Nothing else from `csv/`.
- Title it like `parser: recognise "hands" as a zone`.
- In the description, give the before/after numbers from both reports and list a few affected card IDs (IDs only).

## When the fix belongs in the parser instead

If every word in a sentence is recognised but the card is still flagged `EMPTY_ABILITY`, the lexer is fine and `EffectParser` doesn't know the sentence pattern. Those fixes are bigger. Look at [#30](https://github.com/Son9502/optcg/issues/30) first, which is grouping these cards by pattern so they can be fixed largest group first.
