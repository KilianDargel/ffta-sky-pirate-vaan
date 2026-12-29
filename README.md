# FFTA2: Sky Pirate Vaan

A mod for FFTA DE-ReBuild that ports Vaan, Penelo and the map Muskmallow Field from Final Fantasy Tactics A2 into
Final Fantasy Tactics Advance.

I mainly did this to:
- Not have to grind Steal Ability (Clan Level Negotation 30) early anymore.
- Don't miss blue goblins again (that's its own mod now: [Repeat Blue Goblins](https://github.com/KilianDargel/ffta-repeat-blue-goblins)).
- Learn the capabilities (and limitations) of FFTA modding tools. 

**This is an Alpha.** It was tried in a few battles on Windows, not through the whole story.

**It needs [FFTA DE-ReBuild](https://github.com/DragonautMk/FFTA-DE-ReBuild/releases) 1.5.0 or later** (mod API 10).

> [!WARNING]
> Vaan and Penelo are added characters, so the game keeps **a separate save** while this mod is on, and it
> starts empty: you begin a new game. Your normal save stays where it is and comes back when you turn the mod off.

## Spoiler-Free Version
- Check the new **rumor "Sky Pirate"** in the pubs

## What it adds

- **Rumor "Sky Pirate"** in the pubs. Reading it opens the mission **"Sky Pirate Vaan"** (reward 1000 gil, a
  Manganese and a Cinquedea).
- **The mission** on the ported map **Muskmallow Field** from FFTA2 can be started in Cyril.
- Penelo fights beside two of your units.
  After you win, Vaan joins your clan as a Thief, with his own look and name.
- **Vaan and Penelo** with their FFTA2 sprites and portraits, in FFTA's colors.
- Texts in English. The mission's name, description and rumor are also in German; the other languages show
  English for now. That's WIP.

<img width="1920" height="1086" alt="image" src="https://github.com/user-attachments/assets/c0448ece-2108-4f8f-9134-fac7608ef12f" />

<img width="1019" height="577" alt="image" src="https://github.com/user-attachments/assets/22d5d54e-299d-4058-a479-cf464366f3b4" />


## Disclaimer:

Vaan and Penelo are added characters (0110 and 0111). The mod API has **no room** for new sprites, portraits or
recruit lists yet, so the mod still reuses some slots of the original game.
I tried to use placeholders/unused if possible, but there are still some limitations here.

While the mod is on:

1. **The two blonde schoolgirls look like Penelo** in the intro in the real world. You see them in the opening snowball fight
   and in the ending.
2. **Llednar looks like Vaan** in his story battles and scenes.
3. The hidden character **Quin cannot be recruited anymore**. The mission "Missing Prof" offers Vaan instead, until he is in your clan.
4. **Another mod that changes the start or the victory of the pub missions** (events 173 and 175), or that uses one
   of the free slots below, does not work together with this one! [Repeat Blue Goblins](https://github.com/KilianDargel/ffta-repeat-blue-goblins)
   0.2 is the exception: both mods carry the same event 0173.

### Every slot it changes

| Kind | Slot | Original | Now | Effect on the original game |
|---|---|---|---|---|
| Sprite | 0055 | Llednar | Vaan, with more animations (19, 35, 39; staff, rod and bow attacks 26 to 31 show his knife swing) | Llednar looks like Vaan |
| Portrait | 0067 | Llednar | Vaan | Llednar's portrait is Vaan's |
| Sprite | 0058 | Schoolgirls (characters 0056, 0076) | Penelo, with 7 more animations (06 to 11, 15) | The schoolgirls look like Penelo |
| Portrait | 0100 | Schoolgirl (character 0076) | Penelo | Her portrait is Penelo's. The other girl (0056) keeps her own |
| Added character | 0110 `vaan` | Free | Vaan: Thief (job 5), sprite 0055, portrait 0067 | None |
| Added character | 0111 `penelo` | Free | Penelo: White Mage (job 7), sprite 0058, portrait 0100 | None |
| Recruit list | `quin` | Quin: Sage (job 27), 20 %, clan level +4, Ultima Blow and Giga Flare | Vaan, 100 %, clan level | Used by "Missing Prof" (mission 0066) and "Sky Pirate Vaan": both offer Vaan until he joins |
| Event | 0173 | Start of the pub missions | Adds the intro of "Sky Pirate Vaan" and the start of "Rare Blue Goblin" | None: other missions take the original path |
| Event | 0175 | Victory of the pub missions | Adds the ending of "Sky Pirate Vaan" | None: other missions take the original path |
| Map | 0144 | Unused copy of the common field | Muskmallow Field | None |
| Mission | 0122 | Unused ("dummy") | "Sky Pirate Vaan", description in `archive_15` 0121 | None |
| Scene | 0172 | Unused | Scene of the mission | None |
| Battle | 0003 | Unused (map 0160) | Vaan and Penelo on map 0144 | None |
| Rumor | 0010 | Never told ("Famfrit") | "Sky Pirate", text in `archive_13` 0010, title in `misc_labels` 0011 | None |
| Lines | `bank_68` 0024 to 0039 | Empty lines of scene 0172 | The mission's dialogue | None |
| Flag | 548 | Cleared at the start of every battle | Marks "Sky Pirate Vaan" between its start and its victory | None |

### Known issues

- **Vaan can vanish all at once at the edge of the screen**, where other units are cut off bit by bit. He uses
  Llednar's slot, which is wider than a normal unit's, so culling is a bit weird.
- **Vaan starts without mastered abilities.** A recruit that is an added character can't bring any yet. The mission
  gives a Cinquedea instead: with it, Vaan learns Steal: Ability as a Thief.
- **Vaan looks the same in every job**, like the story characters. With a staff, rod or bow he swings his knife.
- **In the clan list Vaan shows as a blue Soldier.** The list has small pictures only for the jobs and the story characters.
- **The target area of a spell is drawn over Vaan's head** while he walks in place; other units cover it.
- **Penelo has no staff.** Her sprite has no staff animations, so she fights with bare hands. The game prints a
  warning about it when it loads the mod. She isn't recruitable anyway (yet), as this storyline is WIP.
- If Penelo is knocked out, she is invisible until the battle ends; for the ending she stands up again.
- Some of the map front-layers (e.g. [here](graphics/maps/0144_front.png)) kinda suck, since I did that partly manually. I'd need proper tooling to import FFTA2 -> FFTA, which I might get around. 

## Install

Copy this folder into your mods folder and restart. Or open **System > Mods** in the game and add the link of
this repository (it has to be public for that).

Turn the mod off to get the original slots and your normal save back. The save made with the mod stays in
`Data/saves/CharacterModSaves/` and needs the mod to load.

## License

[MIT](LICENSE). It covers the files of this mod, not Final Fantasy Tactics Advance or Final Fantasy Tactics A2,
whose characters, pictures and maps belong to Square Enix.
Most of the sprites were used from [spriter-resource](https://www.spriters-resource.com/ds_dsi/ffta2/), credits to them.
