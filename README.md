# 술술리딩 English-Korean Dictionary: the 10,000 most common words

[한국어 안내](README.ko.md)

An open English-to-Korean dictionary for Korean speakers reading English. It holds **the 10,000 most common headwords** of the
dictionary behind the word panel of [술술리딩](https://readflow.online), an English reading app, under [CC BY-SA 4.0](LICENSE).

What makes it different from other free English-Korean word lists:

- **Many senses, in order of use.** Each headword has its senses grouped by part of speech, and both the parts of speech and the
  senses inside them are ordered by how often they are used in ordinary modern English, not by history or by a source's numbering.
  The first lines are the ones a reader most likely needs.
- **Reviewed entry by entry, by AI.** Every entry went through a whole-entry review with three goals: no wrong
  lines, no missing common senses, and frequency order. AI models wrote and checked the entries; no person has read all of them (see
  [How it was made](#how-it-was-made)).
- **Phrases and patterns.** 15,439 idioms, collocations, and phrasal verbs (*take place*, *get the better of A*) and 4,818 grammar
  patterns (*be able to do*), each with its Korean.
- **Countability.** Noun senses used uncountably are marked `U`, those used both ways `CU`; the rest are marked `C`.
- **Verbs split into transitive and intransitive** (`vt`, `vi`), as Korean learners' dictionaries do.

| | Count |
|---|---|
| Headwords | 10,000 |
| Sense lines | 42,267 |
| Phrases | 15,439 |
| Patterns | 4,818 |
| Links from an inflected form to its headword (`forms.tsv`) | 2,303 |

Release 2026.12.2, built from dictionary release `en-2026.12.8`.

### What is not in it

- **Words written with a capital letter, an apostrophe, or a hyphen, and one-letter words:** *Monday*, *don't*, *well-known*, *a*,
  and *I* are not headwords here. The ranking counts lowercase words of two letters or more. Some lowercase headwords do include a
  sense that is normally capitalized (*may*, 5월).
- **Plain inflected forms** (*children*, *went*, *walks*), unless the form has meanings of its own (*men*, *left*).
  `forms.tsv` links some forms to their headword, but it is not a full inflection table: use a lemmatizer.
- **Drug slang** (*pot* or *weed* as marijuana).
- **Pronunciations, English definitions, and example sentences.**

## The full dictionary

These words are part of a larger dictionary of **about 80,000 headwords**. About 20,000 of its most common words went through
the same whole-entry review. The full dictionary is not published here.

If you would like to use the full dictionary, license it for a product, use this data in a way share-alike does not suit, or
work with us on it, please write to **ksquarekr@gmail.com**.

Questions about this dataset, and reports of a wrong or missing meaning, are welcome as GitHub issues.

## Files

| File | What it is |
|---|---|
| `data/en-ko.jsonl` | One headword per line, as JSON (format below) |
| `data/en-ko.tsv` | The same entries flat, one line per row, for spreadsheets (without phrase types and `form_of`) |
| `data/forms.tsv` | Some inflected forms and their headword: `went  go  v` (`v` = verb) |
| `data/stats.json` | Counts for this release |
| `LICENSE` | CC BY-SA 4.0 |
| `NOTICE.md` | The sources this dataset builds on, and their licenses |
| `CHANGELOG.md` | Changes between releases |

## Format

One entry of `data/en-ko.jsonl`:

```json
{"word": "able", "rank": 313,
 "senses": [
  {"pos": "adj", "ko": "~할 수 있는, 능력이 있는", "src": "oewn", "id": "oewn-able__3.00.00.."},
  {"pos": "adj", "ko": "유능한, 능숙한", "src": "oewn", "id": "oewn-able__5.00.00.competent.00"},
  {"pos": "adj", "ko": "(타고난) 역량이 있는, 재능 있는", "src": "oewn", "id": "oewn-able__5.00.00.capable.00"},
  {"pos": "adj", "ko": "건강한, 건장한", "src": "oewn", "id": "oewn-able__5.00.00.fit.01"}],
 "phrases": [
  {"en": "able-bodied", "ko": "몸이 건강한, 장애가 없는", "type": "collocation"}],
 "patterns": [
  {"en": "be able to do", "ko": "~할 수 있다", "sense": 1}]}
```

A noun sense carries `"countability": "U"` (or `C`, `CU`), and an entry that is also an inflected form
carries `form_of`: `"form_of": [{"base": "make", "pos": "v"}]` on *made*. **Look up the base word too:** the entry *made* holds only the
meanings that are its own. The base is sometimes a word outside these 10,000, and a few links may be missing.

| Field | Meaning |
|---|---|
| `word` | The headword, in lowercase |
| `rank` | Order of frequency among the headwords of this file, 1 = most common (Google Books Ngram counts, books from 1980 to 2019) |
| `senses` | Sense lines in display order: parts of speech by frequency, then senses by frequency |
| `senses[].pos` | `n` noun, `vt` transitive verb, `vi` intransitive verb, `adj`, `adv`, `prep`, `pron`, `conj`, `det` determiner, `aux` auxiliary, `interj`, `num`, `part` particle (*to*), `pref`/`suf` prefix/suffix, `phrase` (contractions like *gonna*), `proper` proper noun |
| `senses[].ko` | The Korean meaning. A note in parentheses gives the context: `(건강이) 나아진`. `A`, `B`, `~`, and `…` stand for the object or the rest of the phrase |
| `senses[].src` | Where the sense comes from: `oewn` Open English WordNet, `wikidata` Wikidata lexemes, `webster` Webster 1913, `hand` not from an outside sense list: written for this dictionary, mostly by AI. The Korean is ours in every case |
| `senses[].id` | For `oewn`, the OEWN sense ID; for `wikidata`, the lexeme sense (`L2768-S1`). Absent for the others. Two lines of one word can share an `id`: a verb sense split into `vt` and `vi`, for example |
| `senses[].countability` | Nouns only: `C`, `U`, or `CU` |
| `senses[].labels`, `phrases[].labels` | Content labels when present, for filtering: `vulgar` (a coarse expression), `derogatory` (strongly insults a person or a group; mild words like *fool* are not labeled), `sexual` (about sexual acts or desire; anatomy, animal breeding, and sexual orientation are not labeled). The labels are a help, not a guarantee |
| `phrases` | Idioms, collocations, and phrasal verbs containing the word. `type` is `idiom`, `collocation`, or `phrasal_verb` when known. The same phrase appears more than once when it has several meanings (*run into*) |
| `patterns` | Grammar patterns. `sense` is the number (from 1) of the sense line in `senses` that the pattern belongs to |
| `form_of` | When the headword is also an inflected form of another word: `[{"base": "make", "pos": "v"}]` |

In `data/en-ko.tsv`, the `kind` column says `sense`, `phrase`, or `pattern`; for a pattern, the `id` column holds its sense
number.

## How it was made

The list of senses builds on Open English WordNet, Wikidata, and Webster's 1913 dictionary; `NOTICE.md` names every source and how
it was used. The Korean meanings, the phrases and patterns, the order, and the countability marks were written by AI models
(Anthropic's Claude) under editorial rules set by the publisher, then checked in a separate AI pass. A small share was written or
corrected by hand. The review also used a Wiktionary checklist (see `NOTICE.md`). Before each release, a script confirms that more
than 40,000 corrections made earlier (a meaning that must be there, or must not) are still in place.

Mistakes remain: our own spot checks still find a missing sense or an awkward order here and there. Please report any you find.

## License

The dataset is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE). You may use it, including
commercially, if you:

1. **Give credit**, for example: *"Contains data from the 술술리딩 English-Korean Dictionary (https://readflow.online), CC BY-SA 4.0."*
   If you changed the data, say so.
2. **Share alike:** if you share a changed version, or a dataset built on this one, license it under CC BY-SA 4.0 too.

Most of this dataset was generated by AI, and in some countries such material is not protected by copyright. The license covers
whatever copyright and database rights the publisher holds in the dataset, including the database producer's right under the
Korean Copyright Act; the conditions above apply only to the extent those rights exist. Nothing here restricts a use the law allows
without permission.

The sources keep their own terms (`NOTICE.md`): in particular, the Princeton WordNet license notice must stay with any copy.

The data is provided as is, without warranty of any kind.
