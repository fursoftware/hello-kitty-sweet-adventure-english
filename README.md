# Hello Kitty's Sweet Adventure: English translation

A fan-made English translation of **Hello Kitty no Sweet Adventure: Daniel-kun ni Aitai** (*I Want to See Daniel*),
a Japan-only Game Boy Color game from 2000. Kitty travels the world to find Daniel, trying on nine costumes with different powers along the way.

It has a companion game, [Dear Daniel's Sweet Adventure](https://github.com/fursoftware/dear-daniel-sweet-adventure-english), with its own translation.

| Title screen | Main menu | Changing costume | Witch in Laputa |
|:---:|:---:|:---:|:---:|
| ![Title screen](images/01-title.png) | ![The main menu with Start selected](images/02-main-menu.png) | ![Kitty changed into the Witch Costume](images/03-costume-change.png) | ![Kitty in the Witch Costume flying a broom in Laputa](images/04-witch.png) |
| **Kung Fu in China** | **Cheetah in Brazil** | **Angel in New Caledonia** | **Mermaid in Atlantis** |
| ![Kitty in the Kung Fu Costume jumping in China](images/05-kung-fu.png) | ![Kitty in the Cheetah Costume in Brazil](images/06-cheetah.png) | ![Kitty in the Angel Costume on a beach in New Caledonia](images/07-angel.png) | ![Kitty in the Mermaid Costume at the water of Atlantis](images/08-mermaid.png) |
| **Magician in Italy** | **Hiking in Nepal** | **Quiz minigame** | **Puroland** |
| ![Kitty in the Magician Costume in Italy](images/09-magician.png) | ![Kitty in the Hiking Costume in Nepal](images/10-hiking.png) | ![A quiz question about Kitty](images/11-quiz.png) | ![The Puroland map](images/12-puroland.png) |

## What is translated

- **Story:** the opening, the letters after each stage, the story scenes and the endings.
- **Gameplay:** stage and place names, costumes, the pause menu, stage results and Game Over.
- **Side content:** Puroland, the Quiz, Dance and 25 minigames with their rules, the album, the tune maker and the letter writer.
- **Link cable:** the screens for playing against a friend and sending letters, tunes, photos, costumes and items.
- **Graphics:** the title logo, menus, map labels, signs, buttons and the Super Game Boy border.

## How to play

You need your own copy of the Japanese game. **No ROM is included here, so please don't ask for one.**

| Original ROM | |
|---|---|
| Size | 1,048,576 bytes |
| CRC32 | `45F4159B` |
| SHA-1 | `c290dbd29a6246eb001f35f973c0e664af2c97b1` |

1. Download the patch: [`hello-kitty-sweet-adventure-english-v1.0.bps`](../../raw/main/patch/hello-kitty-sweet-adventure-english-v1.0.bps).
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your original ROM and the patch, then apply it.
4. Play the new ROM in a Game Boy Color emulator. It should also work on a flashcart, but that has not been tried yet.

If you have Python 3, you can download this whole repository and use the included script instead:

    python3 apply_bps.py "Original (Japan).gbc" patch/hello-kitty-sweet-adventure-english-v1.0.bps "English.gbc"

The patched ROM should be 2,097,152 bytes with CRC32 `7C6BB2BC`. It is bigger than the original to make room for the English text and graphics.

**Entering your name:** the name screen opens on A-Z. The Japanese letter pages are still there on purpose.

## Known issues

- The whole game has not been played through in English yet, so some screens may still have problems.
- It has not been tested on real hardware.
- Link cable features were tested with two emulated consoles, but not with real Game Boys. Sending a photo from Daniel's game to Kitty's sometimes says "The link failed". Trying again works, and the Japanese games do the same.
- Savestates only work with the version they were made in. Normal in-game saves are fine.

Found a bug or some leftover Japanese? Please open an [issue](../../issues) and say where you were in the game. A screenshot helps a lot.

## Changes

- **v1.0:** First public release.

## Credits

- **fursoftware:** project
- **Claude (Anthropic):** translation, programming and testing
- **mGBA** and **SameBoy**, used for testing

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Sanrio or the game's publisher.
Hello Kitty, Dear Daniel and the original game belong to their respective owners.
