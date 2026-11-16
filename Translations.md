Every word Tiny Trains shows lives in one language file per language. English (`en_us.json`) ships with the mod, and
anyone can add another language without touching any code.

## How the text works

- All text is in `assets/tinytrains/lang/<language code>.json`: item and block names, the train and station
  screens, tooltips, chat and action bar messages, station signs, sound subtitles and `/tinytrains` command replies.
- The file name is Minecraft's language code in lower case, for example `de_de` (German), `fr_fr` (French),
  `es_es` (Spanish), `pt_br` (Brazilian Portuguese), `ja_jp` (Japanese) or `zh_cn` (Simplified Chinese). The full
  list is on the [Minecraft Wiki](https://minecraft.wiki/w/Language).
- Text is translated **on each player's own game**, even for messages the server sends. Every player sees their own
  language, and a server doesn't need the translation at all.
- Any line missing from a translation shows in English, so a half-finished translation still works.
- Names that players type (stations and trains) are never translated.

## Making a translation

1. Get the English file. Open the Tiny Trains `.jar` with any zip tool (rename it to `.zip` if needed) and copy out
   `assets/tinytrains/lang/en_us.json`.
2. Rename the copy to your language code, for example `de_de.json`.
3. Translate the text on the **right** of each colon. Leave the keys on the left exactly as they are.

   ```json
   "message.tinytrains.next_stop": "Nächster Halt: %s",
   ```

4. Keep the placeholders:
   - `%s` is filled in by the game (a station name, a speed, a number). Keep one `%s` for each in the English line.
   - To change their order, number them: `%2$s` is the second value, `%1$s` the first. For example
     `"sign.tinytrains.due": "In %2$s: %1$s"`.
   - `%%` shows a single `%` sign.
5. Save the file as **UTF-8**. Most editors do this by default. Check that it is still valid JSON (every line but the
   last ends in a comma, and quotes inside text are written `\"`); [JSONLint](https://jsonlint.com) can check it.

## Trying it in game

Put the file in a resource pack, so you can see it without rebuilding the mod:

```
My Tiny Trains Translation/
├─ pack.mcmeta
└─ assets/tinytrains/lang/de_de.json
```

`pack.mcmeta` for the **Fabric edition (Minecraft 26.3)**:

```json
{ "pack": { "description": "Tiny Trains translation", "min_format": 97, "max_format": 97 } }
```

`pack.mcmeta` for the **NeoForge edition (Minecraft 1.21.1)**:

```json
{ "pack": { "description": "Tiny Trains translation", "pack_format": 34 } }
```

Put the folder in `.minecraft/resourcepacks`, turn it on under **Options → Resource Packs**, and pick your language
under **Options → Language**. After editing the file, press **F3 + T** in game to reload it.

Things to check while you play:

- The train and station screens: long words can run past a button. Shorter wording fixes it.
- The tooltips on the Locomotive, Passenger Coach and Station items.
- A station sign with a train due, and the announcements while riding an automatic train.
- `/tinytrains list` if you're an operator.

## Sharing it

Open an issue on the [issue tracker](https://github.com/pvvlvz/TinyTrains-Issue-Tracker/issues) titled
`Translation: <language> (<code>)`, for example `Translation: Deutsch (de_de)`, and attach your file (zip it if
GitHub won't take the `.json`). It will ship inside the mod in the next release, for both editions.

New versions of Tiny Trains sometimes add lines. They show in English until someone translates them. To find them,
compare your file with the newest `en_us.json`; any key that's only in the English file is new.

---

← [Resource Packs](Resource-Packs) · [Home](Home) · [Dynamic Lights](Dynamic-Lights) →
