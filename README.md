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

### DWDS Erweiterung (`packs/pack-extension.json`)

Optional pack with 54 words from two themes (Fußball, Weihnachten), curated
from the [DWDS](https://www.dwds.de) (Digitales Wörterbuch der deutschen
Sprache, BBAW):

- Lemmas taken from the DWDS-Themenglossare
  [Fußball](https://www.dwds.de/themenglossar/Fu%C3%9Fball) and
  [Weihnachten](https://www.dwds.de/themenglossar/Weihnachten),
  fetched once via their documented JSON interface (`Accept: application/json`).
- Every word verified against the DWDS lemma database
  (`dwdswb-headwords.json`) and filtered for everyday usability with the
  DWDS frequency API (`https://www.dwds.de/api/frequency`).

**Why the words are embedded instead of fetched live in the browser:** the
DWDS JSON endpoints used here (`themenglossar`, `api/wb/snippet`,
`api/frequency`) send no `Access-Control-Allow-Origin` header, so a browser
fetch from the game's origin is blocked by CORS; only `api/wb/random` is
CORS-enabled, and random dictionary entries are unsuitable for a guessing
game. On top of that, the [DWDS Nutzungsbedingungen](https://www.dwds.de/d/nutzungsbedingungen)
permit automated extraction and reuse of content only with explicit
permission, require source attribution, and limit results to the usual
quotation extent. The pack therefore ships as a small, curated starter list
(stichwörter only, no article content), clearly attributed in the pack file.
For a live-fed DWDS pack, permission from BBAW plus a small CORS-enabled
proxy would be needed.

Quelle/Source: DWDS – Digitales Wörterbuch der deutschen Sprache,
https://www.dwds.de (Berlin-Brandenburgische Akademie der Wissenschaften).

### Termux cheat sheet:

Must add the private key to the ssh agent on evey session so git can auhtorize
ssh-add <path to private key>

To get the files of Claude into termux one must open the file manager and "share" it with the termux app. Will be saved in the "downloads" folder inside termux (has its own workspace)
