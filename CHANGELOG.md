# Changelog

## 2026.12.6

A small correction. Built from dictionary release `en-2026.12.12`.

- *weed*, *pot*, and *nickel* no longer give slang for drugs, which the README says this dataset leaves out. The slang had come in with 2026.12.3; *nickel* had it from the first release.
- *fix* as a noun now gives the everyday use (a coffee fix) in place of a drug dose.

## 2026.12.5

A pass for missing meanings. Built from dictionary release `en-2026.12.11`.

- 40,591 sense lines, up from 39,087. One AI reader listed the meanings of each of the 10,000 words without seeing the entry, a second looked for each one in the entry, and a separate judge decided on every gap. Another reader then checked all additions.
- 336 existing lines widened or corrected, as in *handsome* → `(액수·승리의 차이가) 상당한, 두둑한`.

## 2026.12.4

A correction of 2026.12.3. Built from dictionary release `en-2026.12.10`.

- 14 words had taken wording that belongs to another word, because related words share a line in our source files. Restored, among them *mountain* (산), *fully* (완전히), *formulate*, and *projecting*.
- *wilderness*, *abstraction*, *necessity*, and *reduction* no longer name a set phrase that belongs to another word.

## 2026.12.3

A third AI pass: one reader checked every line, a second looked at every entry for missing and repeated meanings, and a separate judge decided on each complaint. Built from dictionary release `en-2026.12.9`.

- 39,087 sense lines, down from 42,267: wrong lines, repeated lines, and meanings a reader would practically never meet are gone.
- Several hundred missing meanings added.
- Meanings that hold only in a set phrase now name it in many more entries.
- The Korean README named the wrong version (2026.12.1) in the last release.

## 2026.12.2

Built from dictionary release `en-2026.12.8`.

- A targeted check of meanings that hold only in a set phrase: 193 more lines now name it, as in *amount* → `(amount to의 꼴로) ~와 다름없다`.

## 2026.12.1

A second AI pass read all 10,000 entries again. Built from dictionary release `en-2026.12.7`.

- Meanings that hold only in a set phrase now name it: *due* → `(due to의 꼴로) ~ 때문에`.
- Wrong lines removed or corrected, among them *shortly* "잠시", *rail* as a transitive verb, and *diverse* marked as archaic.
- Neutral phrases (*get ready*, *stand by*) no longer carry the label `derogatory`; other labels corrected.
- When a sense is split into `vt` and `vi`, its patterns now point to the `vt` line.
- Both READMEs: clearer wording, and drug slang listed among what is left out.

## 2026.12 (first public release)

- The 10,000 most common headwords of the 술술리딩 English-Korean Dictionary, each reviewed as a whole entry by AI.
- Built from dictionary release `en-2026.12.6`.
