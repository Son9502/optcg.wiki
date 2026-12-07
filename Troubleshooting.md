## Building and running

**`mvn: command not found`**
Install Maven 3.8 or later (on macOS, `brew install maven`), or run `engine.Main` from your IDE.

**`invalid target release: 21` or `release version 21 not supported`**
The project needs Java 21. Check with `java -version` and `mvn -version`: Maven can use a different JDK from your shell. Set `JAVA_HOME` to a Java 21 install.

**`mvn exec:java` can't find the main class**
Run it from the project root (where `pom.xml` is), and use the full class name: `engine.Main`, `tools.CardCompiler`, and so on.

## Playing

**There's no attack option on my first turn.**
That's correct: neither player can attack on their own first turn, so the option is missing on turns 1 and 2.

**A card's ability didn't happen.**
Check whether it's a known gap in the [Card Coverage FAQ](Card-Coverage-FAQ) or [Known Differences](Known-Differences-from-the-Official-Rules). If it isn't, please [report it](https://github.com/Son9502/optcg/issues/new?template=card-bug.yml).

**Piping input into the game (`< moves.txt`) behaves oddly or skips prompts.**
`Main` and `InputHandler` each open their own reader on standard input, and the first one can swallow input meant for the second. This is fixed as part of the controller layer in v1 ([#20](https://github.com/Son9502/optcg/issues/20)). Until then, play interactively.

**Colors look like `[32m` codes instead of colors.**
Your terminal doesn't support ANSI colors. Most macOS and Linux terminals do; on Windows, use Windows Terminal.

## Card data

**`CardCompatibilityReport` shows far fewer cards than expected, or most cards fail.**
Your `compiled/` folder is probably stale: it was written by an older `CardCompiler`, and `CardDatabase` silently skips cards it can't read. Re-run `CardCompiler` and then the report.

**The `CardDatabaseTest` tests are skipped.**
They need compiled card data. Run `CardScraper` and `CardCompiler` first. Skipping is expected on a fresh clone and in CI.

**`LexerCoverageReport` says it can't find `effect_templates_generic.csv`.**
Run `EffectTemplateCsvGenerator` first; the coverage report reads its output.

**An unknown token is listed that the lexer clearly knows (for example, `must`).**
The override CSVs are only as fresh as the last time `LexerCoverageReport` ran. Regenerate the templates and run it again.

**`git status` shows `*_examples.csv` files.**
It shouldn't: `csv/` is ignored. If they show up, don't commit them. They contain card text.
