# Doukoku Soshite... (Saturn) English translation v1.0

An unofficial fan translation patch for **Doukoku Soshite...** (Doukoku Soshite... / 慟哭 そして…).
It contains only the changes to the game's files, not the game. You need your own copy of
**Doukoku Soshite... (Japan)** (T-1315G), the Redump version.

Doukoku Soshite... is a horror adventure game from Data East, released in Japan in 1998 for the Sega Saturn. It is told in the first person, in text over painted pictures with Japanese voices, and it plays as a point-and-click search of one building, room by room, with many branches and endings. This release has the full game in English.

The last bus of the night runs through a dark forest. A high-school boy rides it home with his classmate Riyo, and their teacher Marie gets on a few stops later. People have been going missing around here, a girl from their school and a postman, and the bus never reaches the last stop. The boy wakes up locked in a room of an abandoned mansion, with no idea how he got there. The way out is through its rooms and the people trapped in them.

**[Download the patch (v1.0)](https://github.com/suddenlythis/doukoku-soshite-saturn-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the English menu and the credit under the copyright line">
</p>

## Progress

Version 1.0: the whole game in English, from the opening and every room to the menus, the save screen, the gallery, the staff roll and the pictures with text.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional English font, two letters per character code, with a dictionary of common words so the longer English fits the game's script buffer |
| Story | Done | All 105 script files, every room, every branch and every ending, and the opening |
| Menus and system text | Done | Title menu, command bar, item names and descriptions, the save and load screens, settings, name entry and the system messages |
| Pictures with text | Done | The title menu and copyright line, the name entry and settings screens, the save screen, the room labels on the move map, the gallery tabs and 33 pictures with lettering in the story |
| Gallery and credits | Done | The 224 picture titles of the gallery and the staff roll |
| Tested on | BizHawk | |

## About the game

| | |
|---|---|
| Released | 26 February 1998, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | Data East |
| Developer | Data East |
| Copyright | 1998 Data East Corp. and Studio Line |
| Platform | Saturn |
| Product code | T-1315G |

It was never released outside Japan.

The last bus of the night runs through a dark forest. A high-school boy rides it home with his classmate Riyo, and their teacher Marie gets on a few stops later. People have been going missing around here, a girl from their school and a postman, and the bus never reaches the last stop. The boy wakes up locked in a room of an abandoned mansion, with no idea how he got there. The way out is through its rooms and the people trapped in them.

## Screenshots

| | |
|---|---|
| ![Name entry. The hero's name is typed in Latin letters](screenshots/02_name_entry.png) | ![The opening. The last bus of the night](screenshots/03_opening.png) |
| ![Riyo, the classmate in the next seat](screenshots/04_riyo.png) | ![The first room. The hero wakes up locked in](screenshots/05_first_room.png) |
| ![A key found in the gap under the bed](screenshots/06_key.png) | ![The item screen, with the item's name and description](screenshots/07_items.png) |
| ![The key fits the iron door](screenshots/08_door.png) | ![The corridor outside the first room](screenshots/09_corridor.png) |
| ![The command bar: Items, Move, Talk, Save, Leave](screenshots/10_command_bar.png) | ![The move map, with the room names in English](screenshots/11_move_map.png) |
| ![The kitchen](screenshots/12_kitchen.png) | ![The garage](screenshots/13_garage.png) |
| ![The hall from the upper floor](screenshots/14_hall.png) | ![The save screen](screenshots/15_save.png) |
| ![The settings screen](screenshots/16_settings.png) |   |

## How to patch

Short version: patch your `Doukoku Soshite... (Japan) (2M) (Track 1).bin` with the `.xdelta` file and open the result
in a Saturn emulator such as Mednafen or BizHawk, or a console that runs disc images. Only Track 1 is patched. Put Doukoku Soshite... (English).cue from the zip next to the patched file and your untouched Track 2, renamed Doukoku Soshite... (English) (Track 2).bin, and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching.

## About this translation

- The story is told by the hero, and the English keeps his voice. The narration matches what the Japanese says, including its horror and its glances at the girls, no more and no less.
- Names are in Japanese order, surname first, such as Sasamoto Riyo and Aoki Chisa. The player names the hero on the name entry screen.
- Honorifics are kept, so the characters say Riyo-san, Aoki-san, Sensei and so on.
- Norma speaks a Kansai dialect in the Japanese. In English she is blunt and plain, with no made-up accent.
- A few rooms on the move map have names in English that are shorter than the Japanese, so they fit the label.

## What is in English

- All 105 script files, every room, every branch and every ending.
- The opening on the bus.
- The title menu, the command bar, the item names and descriptions.
- The save and load screens, settings and the name entry screen.
- The room labels on the move map.
- The picture titles and tabs of the gallery.
- The staff roll and 33 story pictures with lettering, such as the poster, the class lists, the newspaper and the signs.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- A proportional English font is drawn two letters per character code, and a dictionary of common words is added, so the English fits in the game's script buffer.
- The name entry screen takes Latin letters, and the default name is written in Latin letters.
- The scripts are longer in English, so some were moved to the end of the data track. Track 1 is a little larger than the original.
- The pictures with text listed above were redrawn in English in the style of the original.
- The title screen has the English credit below the copyright line, in the copyright line's own lettering.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text window.
- The title logo, which keeps its Japanese lettering and the romanised name that is part of the art.

## Known issues

- The patch is made for the Redump dump marked (2M). Another pressing of the disc may not match it.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English. |

---

This is an unofficial, non-commercial fan work. Doukoku Soshite... and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
