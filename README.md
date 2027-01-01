# Stirnraten AI demo

Webapp of the "Stirnraten" or "Heads up" game.

First properly working version built in ~2h.
Used Claude code for programming and committed via termux on mobile.

## Word packs

Word packs live in `packs/*.json` and are registered in `PACK_REGISTRY` inside
`index.html`. Players can toggle each pack in the in-game menu
(⚙️ → WORTPAKETE); the choice is persisted in `localStorage`
(`enabledPacks`) and is applied every time a new round starts
(`buildWordPool()` reads the current setting at game start).

### Wortschatz-Erweiterung (`packs/pack-extension.json`)

Optional pack with 150 words from five technical/scientific domains —
Informatik, Elektronik, Technik, Medizin and Mathematik, 30 words each —
sourced from the free German spelling dictionary
[igerman98](https://www.j3e.de/ispell/igerman98/) by Björn Jacke
(release 20161207):

- Words come from igerman98's own domain word lists
  (`dicts/informatik-xx-de_all.txt`, `elektronik-xx`, `technik-xx`,
  `medizin-xx`, `mathematik-xx`, ispell affix format `Wort/FLAGS`).
- Affix flags stripped, umlaut notation converted (`a"` → `ä`, `o"` → `ö`,
  `u"` → `ü`, `s"` → `ß`, `sS` → `ß`), then manually curated for a party
  guessing game: common nouns of ≥ 4 letters, no abbreviations, no proper
  names, deduplicated against the base pack.

License: igerman98 is distributed under the GNU GPL (v2 and v3 licence texts
ship inside the source package). Redistributing a curated subset with
attribution is therefore unproblematic — no special permission is needed.

### Wiktionary-Themen (`packs/pack-wiktionary.json`)

This optional pack groups concrete, party-friendly words into themes derived
from German topic categories on [Wiktionary](https://en.wiktionary.org/).
Wiktionary contributors are credited under the
[CC BY-SA 4.0 licence](https://creativecommons.org/licenses/by-sa/4.0/).
Every included word was checked against
[FreeDictionaryAPI.com](https://freedictionaryapi.com) and retained only when
the response contained a German noun entry with a definition. Wiktionary
category data and FreeDictionaryAPI.com are both credited in the pack metadata.

Category enumeration and dictionary verification use public APIs. Requests to
the Wiktionary API are paced at no more than one per second; after an HTTP 429
response, wait 30–60 seconds before resuming.

**Why DWDS was dropped:** an earlier revision embedded 54 football/Christmas
words curated from the DWDS-Themenglossare. The
[DWDS Nutzungsbedingungen](https://www.dwds.de/d/nutzungsbedingungen) permit
automated extraction and reuse of content only with explicit permission,
require source attribution, and limit reuse to the usual quotation extent —
permission was not granted, so the content was replaced with the GPL-licensed
igerman98 word lists (a static, freely redistributable dictionary). The
registry/pack id `pack-dwds-ext` is kept unchanged so saved pack settings in
`localStorage` keep working. Geografie (mostly proper names) and the small
Anglizismen list were not used for the game.

Quelle/Source: igerman98 — deutsches Wörterbuch von Björn Jacke,
https://www.j3e.de/ispell/igerman98/ (GPL).

### Termux cheat sheet:

Must add the private key to the ssh agent on evey session so git can auhtorize
ssh-add <path to private key>

To get the files of Claude into termux one must open the file manager and "share" it with the termux app. Will be saved in the "downloads" folder inside termux (has its own workspace)
