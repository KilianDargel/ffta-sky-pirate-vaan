# FFTA2: Sky Pirate Vaan

A mod for FFTA DE-ReBuild that ports Vaan, Penelo and two maps from Final Fantasy Tactics A2 into
Final Fantasy Tactics Advance.

I mainly did this to:
- Not have to grind Steal Ability (Clan Level Negotation 30) early anymore.
- Don't miss blue goblins again.
- Learn the capabilities (and limitations) of FFTA modding tools. 

**This is an Alpha.** It was tried in a few battles on Windows, not through the whole story.

**It needs [FFTA DE-ReBuild](https://github.com/DragonautMk/FFTA-DE-ReBuild/releases) 1.4.0 or later**.

## Spoiler-Free Version
- Check the new **rumor "Sky Pirate"** in the pubs

## What it adds

- **Rumor "Sky Pirate"** in the pubs. Reading it opens the mission **"Sky Pirate Vaan"** (reward 1000 gil and a
  Manganese).
- **The mission** on the ported map **Muskmallow Field** from FFTA2 can be started in Cyril.
- Penelo fights beside two of your units.
  After you win, a generic Thief Vaan joins your clan as a Thief with Steal: Gil and Steal: Ability.
- **Vaan and Penelo** with their FFTA2 sprites and portraits, in FFTA's colors.
- **Mission "Rare Blue Goblin"**, in the pubs from the start, on the other map **Adventurer's Rest** from FFTA2. A
  repeatable hunt for a single goblin (600 gil, no rewards), so Blue Mages and Hunters still get their chance after
  goblins stop appearing.
- Texts in English. The mission's name, description and rumor are also in German; the other languages show
  English for now. That's WIP.

<img width="1920" height="1086" alt="image" src="https://github.com/user-attachments/assets/c0448ece-2108-4f8f-9134-fac7608ef12f" />

## Disclaimer:

The mod API has **no room** for new characters, sprites, jobs, etc. yet, so the mod reuses slots of the original game.
I tried to use placeholders/unused if possible, but there are still some limitations here.

While the mod is on:

1. **Penelo replaces the two blonde schoolgirls** in the intro in the real world. You see them in the opening snowball fight
   and in the ending.
2. **Llednar looks like Vaan** in his story battles and scenes.
3. **The man in the ending epilogue** who used to work for Mr. Randell looks like Vaan.
4. The hidden character **Quin cannot be recruited anymore**. The mission "Missing Prof" offers Vaan instead, every time, and Quin's name reads "Vaan".
5. **Another mod that changes the start or the victory of the pub missions** (events 173 and 175), or that uses one
   of the free slots below, does not work together with this one!

### Every slot it changes

| Kind | Slot | Original | Now | Effect on the original game |
|---|---|---|---|---|
| Sprite | 0055 | Llednar | Vaan, with 3 more animations (19, 35, 39) | Llednar looks like Vaan |
| Portrait | 0067 | Llednar | Vaan | Llednar's portrait is Vaan's |
| Sprite | 0058 | Schoolgirls (characters 0056, 0076) | Penelo, with 7 more animations (06 to 11, 15) | The schoolgirls look like Penelo |
| Portrait | 0100 | Schoolgirl (character 0076) | Penelo | Her portrait is Penelo's. The other girl (0056) keeps her own |
| Character | 0076 | Schoolgirl: Custodian (job 96) | Penelo: Hume White Mage (job 7) | None seen: she only appears in scenes |
| Character | 0093 | Epilogue man: sprite 0085, portrait 0102 | Vaan: sprite 0055, portrait 0067, red as an enemy | The epilogue man looks like Vaan |
| Recruit list | `quin` | Quin: Sage (job 27), 20 %, clan level +4, Ultima Blow and Giga Flare | Vaan: Thief (job 5), 100 %, clan level, Steal: Gil and Steal: Ability | Used by "Missing Prof" (mission 0066) and "Sky Pirate Vaan": both offer Vaan |
| Name | `story_names` 0097 | "Quin" | "Vaan" | Quin's name reads "Vaan" |
| Name | `story_names` 0100 | Unused placeholder | "Penelo" | None |
| Event | 0173 | Start of the pub missions | Adds the intros of "Sky Pirate Vaan" and "Rare Blue Goblin" | None: other missions take the original path |
| Event | 0175 | Victory of the pub missions | Adds the ending of "Sky Pirate Vaan" | None: other missions take the original path |
| Map | 0144 | Unused copy of the common field | Muskmallow Field | None |
| Map | 0146 | Unused copy of the common field | Adventurer's Rest | None |
| Mission | 0027 | Unused ("dummy") | "Rare Blue Goblin", description in `archive_15` 0026 | None |
| Mission | 0122 | Unused ("dummy") | "Sky Pirate Vaan", description in `archive_15` 0121 | None |
| Scene | 0171, 0172 | Unused | Scenes of the two missions | None |
| Battle | 0003 | Unused (map 0160) | Vaan and Penelo on map 0144 | None |
| Battle | 0330 | Unused (map 0068) | One goblin on map 0146; its 8 other units become character 0056 and are taken away at the start | None |
| Rumor | 0010 | Never told ("Famfrit") | "Sky Pirate", text in `archive_13` 0010, title in `misc_labels` 0011 | None |
| Lines | `bank_68` 0024 to 0039 | Empty lines of scene 0172 | The mission's dialogue | None |
| Flag | 548 | Cleared at the start of every battle | Marks "Sky Pirate Vaan" between its start and its victory | None |

### Known issues

- **Vaan can vanish all at once at the edge of the screen**, where other units are cut off bit by bit. He uses
  Llednar's slot, which is wider than a normal unit's, so culling is a bit weird.
- **Vaan joins as an ordinary Thief** with the usual Thief look. The game gives recruits the look of their job; only
  story characters have their own, and those are fixed in the game's code. I don't want to break any, until modding API support improves. 
- **Penelo has no staff.** Her sprite has no staff animations, so she fights with bare hands. The game prints a
  warning about it when it loads the mod. She isn't recruitable anyway (yet), as this storyline is WIP.
- If Penelo is knocked out, she says her lines of the ending lying down.
- Some of the map front-layers (e.g. [here](graphics/maps/0144_front.png)) kinda suck, since I did that partly manually. I'd need proper tooling to import FFTA2 -> FFTA, which I might get around. 

## Install

Copy this folder into your mods folder and restart. Or open **System > Mods** in the game and add the link of
this repository (it has to be public for that).

Turn the mod off to get the original slots back. **Units that already joined stay in your save**,
i.e. play the intro -> use this mod -> deactivate it for a seamless experience. His name may then read "Quin" (not tested yet).

## License

[MIT](LICENSE). It covers the files of this mod, not Final Fantasy Tactics Advance or Final Fantasy Tactics A2,
whose characters, pictures and maps belong to Square Enix.
Most of the sprites were used from [spriter-resource](https://www.spriters-resource.com/ds_dsi/ffta2/), credits to them.
