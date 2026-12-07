What to do when a new booster, extra booster or starter deck comes out. The goal is to know, within a day or two, how much of the new set works and what's blocking the rest.

## 1. Wait for the data

The card data comes from the community-run [optcgapi.com](https://www.optcgapi.com), not from Bandai. Check that the new set is listed there before you start, and that its card count looks complete.

## 2. Rescrape and recompile

```bash
mvn exec:java -Dexec.mainClass="tools.CardScraper"
mvn exec:java -Dexec.mainClass="tools.CardCompiler"
```

`CardScraper` asks the API for its full list of sets, decks and promos, so a new set is picked up without code changes. Check the new set's file appears under `src/main/resources/raw/data/`.

## 3. Measure

```bash
mvn exec:java -Dexec.mainClass="tools.CardCompatibilityReport"
mvn exec:java -Dexec.mainClass="tools.EffectTemplateCsvGenerator"
mvn exec:java -Dexec.mainClass="tools.LexerCoverageReport"
```

- [ ] Note the new overall total and passing count
- [ ] Check the old sets' numbers haven't dropped. If they have, the API's data for existing cards changed, or `compiled/` was stale before (see [Troubleshooting](Troubleshooting))
- [ ] Note the most frequent new unknown tokens

## 4. Update the numbers

Coverage figures live in a few places. Update them together, in one PR:

- [ ] README "Current Status"
- [ ] `documentation/planning/phase3.md` (the baseline section)
- [ ] The [Coverage by Set](Coverage-by-Set) wiki page, with a new row for the set and today's date
- [ ] `csv/manual_overrides_generic.csv` and `csv/manual_overrides_unique.csv`, regenerated (they hold no card text)

## 5. File issues for what's new

- [ ] One `good first issue` per new unknown word that fits an existing token type (see [Fixing a Parser Gap](Fixing-a-Parser-Gap))
- [ ] One issue per new keyword or mechanic, labelled `engine`. New keywords need a design decision, so don't mark these as `good first issue`
- [ ] If a new starter deck is a candidate for v1, check every card in it against the report

## 6. ML track (once step 0 exists)

- [ ] Run the card-text model on the new set and compare its parses with the hand-written parser's on the gold set (see the [ML track](https://github.com/Son9502/optcg/blob/main/documentation/ml-track.md)). New sets are its held-out test data, so **don't add the new set to the training data until it's been evaluated.**
