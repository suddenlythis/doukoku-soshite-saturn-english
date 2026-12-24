# Installing Doukoku Soshite..., the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Doukoku Soshite... (Japan)** (T-1315G), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Doukoku Soshite... (Japan) (2M) (Track 1).bin` | 518,994,672 bytes | `6eb25d14fce0f7afadfc769f58ece8b5d2122a2a` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A Saturn emulator such as Mednafen or BizHawk, or a console that runs disc images. Only Track 1 is patched. Put Doukoku Soshite... (English).cue from the zip next to the patched file and your untouched Track 2, renamed Doukoku Soshite... (English) (Track 2).bin, and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `DoukokuSoshite-EN-v1.0.xdelta` | The patch |
| `Doukoku Soshite... (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Doukoku Soshite... (Japan) (2M) (Track 1).bin`
2. XDelta patch = `DoukokuSoshite-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Doukoku Soshite... (English) (Track 1).bin`.

### With the command line

```
xdelta3 -d -s "Doukoku Soshite... (Japan) (2M) (Track 1).bin" "DoukokuSoshite-EN-v1.0.xdelta" "Doukoku Soshite... (English) (Track 1).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Doukoku Soshite... (English) (Track 1).bin` | 520,243,584 bytes | `de2e5e91f9df99757c1bfadcbf653bb870d0d0fe` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
