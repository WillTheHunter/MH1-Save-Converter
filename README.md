# Monster Hunter 1 Save Converter

A browser tool that copies a **Monster Hunter** (PS2) character between the Japanese (SLPM-65495), NA (SLUS-20896) and European (SLES-52707) saves on a PCSX2 memory card, `saves.ps2`. Any of the 3 slots can be used.

Everything runs in your browser. Your memory card is not uploaded anywhere.
https://willthehunter.github.io/MH1-Save-Converter/

## Use
1. Make sure `saves.ps2` has a save from both games: the one you are copying from and the one you are copying to.
2. Close PCSX2.
3. Open the page and choose `saves.ps2`.
4. Pick the region and slot to copy from, and the region and slot to copy to.
5. Press **Convert**, then **Download**.
6. Replace the `saves.ps2` in your PCSX2 memory card folder with the downloaded one.

**Also download a backup** is on by default. It saves the card as you loaded it, as `saves_backup.ps2`. If your browser adds a number such as `(1)` to a file name, rename the modified card back to `saves.ps2`.

## What is transferred
The whole character: name, money, boxes, pouch, progress and guild card data. Item IDs are translated by name between JP and NA/EU. Items the target game lacks (such as Dengeki Ticket) are removed and reported. Converting to JP needs all equipment within the first 64 box slots. Chat phrases are not copied. NA and EU use the same item IDs.


## Save format
All integers are little-endian.

| Offset | Content |
|---|---|
| `0x0000` | `00 01` |
| `0x0002` | u16 cipher seed |
| `0x0004` | u16 checksum: sum of decrypted u16 words from `0x0008` to end minus 8 |
| `0x0006` | `0x5963` in every sample |
| `0x0008` to end minus 8 | XOR stream: `key = key * 0xB0 % 0xFF53`, starting at the seed |
| last 8 bytes | zero, not encrypted |

Three character slots start at `0x10248`.

| Region | Save size | Slot size | Equipment slots | Item box slots |
|---|---|---|---|---|
| JP | 70736 | `0x480` | 64 | 100 |
| NA | 72584 | `0x6E8` | 100 | 200 |
| EU | 72716 | `0x714` | 100 | 200 |

Each slot: `0x5C` bytes of hunter data (name at `+0x20`, money at `+0x38`), the equipment box (6 bytes per entry), the item box (u16 ID, u16 count), then a `0x114` byte block (progress, play time, item pouch at `+0x28`, guild card). EU slots have `0x2C` further bytes, which are left as they are.

## Sources and method
The save format was **reverse engineered for this tool**; no public documentation of it was found.

- **Cipher and checksum:** from comparing JP, NA and MH G saves made in PCSX2; EU from its checksum and saves with characters in slots 1 and 2.
- **Box and field offsets:** from JP/NA save comparison, in-game screenshots, and a NA save before and after one quest.
- **Item ID table:** item names read from PCSX2 save states of both games and matched by name. Item stats were located using the game executables (`SLPM_654.95`, `SLUS_208.96`). The JP game used showed English item names.
- **Equipment IDs:** weapon and armor name tables in the same save states match between regions.
- **Memory card file system:** Ross Ridge's [PlayStation 2 Memory Card File System](https://csclub.uwaterloo.ca/~rridge/mymc/ps2mcfs.html) and [mymc](https://github.com/ps2dev/mymc) (public domain) are the standard references. The reader and ECC code were written for this tool.
- **Product codes:** [GameFAQs release data](https://gamefaqs.gamespot.com/ps2/914914-monster-hunter/data).
- **Item price used to locate the stat table:** [Monster Hunter Wiki, MH1 item list](https://monsterhunter.fandom.com/wiki/MH1:_Item_List).

No game files or saves are included. Monster Hunter is a trademark of Capcom; this is an unofficial fan tool. Back up your memory cards.
This is an **AI-assisted project**: it was built by WillTheHunter together with Claude (Anthropic's AI model). Everything was tested by hand in the real game.
