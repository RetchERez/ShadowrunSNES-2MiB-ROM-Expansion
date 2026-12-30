# Shadowrun: 2 MiB ROM Expansion

By RetchERezzed

> Expands the clean unheadered USA Shadowrun SNES ROM from 1 MiB to 2 MiB for ROM-hacking projects

**[Download the latest version](https://github.com/RetchERez/ShadowrunSNES-2MiB-ROM-Expansion/releases/latest)**

Version 1.0

## Purpose

This is a technical ROM-hacking resource for Shadowrun on the Super Nintendo

The IPS expands the clean unheadered USA ROM from 1 MiB to 2 MiB, adds 1 MiB of blank space, and updates the internal ROM size and checksum information

It does not change dialogue, gameplay, graphics, maps, items, or game code. It only creates room that other ROM-hacking work can use

## Included Files

* Shadowrun_2MiB_ROM_Expansion_v1.0.ips
* README.txt

## Source ROM

Shadowrun  
USA  
Clean unheadered ROM

Required source size: 1,048,576 bytes  
Required source SHA256: E6BC0A595D5C7C4BC0BBB61FFE35A70288A77EB78544ED74682D489A9E6F07F4

## Patching

1. Keep a backup of the clean ROM
2. Open Floating IPS or another IPS patcher
3. Apply Shadowrun_2MiB_ROM_Expansion_v1.0.ips to the clean unheadered USA ROM
4. Save the expanded ROM as a new file

Do not apply this patch to a headered, modified, or already expanded ROM

## Technical Result

* Mapping remains FastROM/LoROM with map-mode byte 0x30
* File size changes from 0x100000 to 0x200000 bytes
* File offsets 0x100000 through 0x1FFFFF are filled with 0x00
* The final IPS record writes 0x00 at file offset 0x1FFFFF, causing the patcher to extend and zero-fill the ROM to 2 MiB
* ROM-size byte at file offset 0x7FD7 changes from 0x0A to 0x0B
* Checksum at file offset 0x7FDE becomes 0xF835
* Checksum complement at file offset 0x7FDC becomes 0x07CA
* IPS patch SHA256: 950BA019D4BF56414E760E546A8A4D95A9E81D2BD8A6B36AC0F7A5D1B6839E82
* Expanded ROM SHA256: 723139A3013ACF4C72BCC0F008D11E5352E90D656BA77A9C0116BBAD1F2F88B4

## Addressing The New Space

The expanded area maps to FastROM CPU banks A0 through BF at addresses 0x8000 through 0xFFFF. The same space is mirrored at banks 20 through 3F

For an unheadered file offset in this ROM:

FastROM bank = 0x80 + floor(file offset / 0x8000)

CPU address = 0x8000 + (file offset modulo 0x8000)

Examples:

* File offset 0x100000 maps to A0:8000
* File offset 0x108000 maps to A1:8000
* File offset 0x1FFFFF maps to BF:FFFF

## Using The New Space

Expansion only creates blank addressable storage. The original game does not automatically read from it

To use the expanded banks, place new data there and update the game code or pointers that load it. Larger changes may require 24-bit pointers, long addressing, a bank table, loader hooks, or bank-boundary handling

Plan data blocks carefully so they do not cross bank boundaries unless the loading code supports it

This patch is a clean technical starting point for new Shadowrun ROM hacks. It is not a universal SNES ROM expander and should not be applied to other games

## Linking Extra Dialogue

The expansion patch creates space only. Shadowrun's conversation records normally contain 16-bit pointers into the original compressed-text stream, so dialogue stored in the new banks requires a 24-bit routing system

Shadowrun: Expanded Dialogue uses this method:

1. Locate the two-byte compressed-text pointer used by the conversation response
2. Join the original response and new writing into one combined string
3. Compress the combined string with Shadowrun's original Huffman tree
4. Store the compressed text in expanded ROM space without crossing a 0x8000-byte bank boundary
5. Assign the response a reserved 16-bit extended reference beginning at 0xC000
6. Replace the response's original two-byte pointer with the extended reference
7. Add a three-byte pointer-table entry containing the expanded text pointer
8. Hook the original text loader so values below 0xC000 use the original path and values at or above 0xC000 use the new 24-bit table
9. Return both paths to the game's original text decoder and renderer
10. Rebuild the ROM checksum and verify every changed response in game

## Expanded Dialogue Layout

* Loader code begins at file offset 0x100000 and CPU address A0:8000
* The 24-bit pointer table begins at file offset 0x100100 and CPU address A0:8100
* Compressed expanded text begins at file offset 0x108000 and CPU address A1:8000
* Extended text IDs begin at 0xC000
* The original text-loader entry at file offset 0x7E33 and CPU address 00:FE33 is redirected to A0:8000
* Both original and expanded text return to the original decoder and renderer at CPU address 00:FE44

For an extended reference:

Pointer-table index = extended reference - 0xC000

Pointer-table file offset = 0x100100 + (pointer-table index * 3)

Each entry stores the CPU address low byte, CPU address high byte, and bank byte. The loader reads that 24-bit pointer and passes it to the original decoder

New dialogue must use the game's existing Huffman tree at file offset 0xE8000. Copying plain text bytes into the expanded area will not produce readable dialogue

Most portrait conversations reference text through their response records. Some scripted scenes store text references directly in event code and must be located and redirected separately

These offsets describe the working Expanded Dialogue implementation. Another project can use different expanded locations if its loader, pointer table, and hooks are updated together

## Related Project

This standalone resource is based on the same 2 MiB expansion used by my ROM hack, Shadowrun: Expanded Dialogue. Expanded Dialogue already includes the expansion, so do not apply both IPS patches

## Credits

* ROM expansion implementation, checksum correction, IPS creation, testing, release packaging, and documentation by RetchERezzed

## Legal

Patch only. You need your own copy of the game; no ROM is included. See [LEGAL.md](LEGAL.md).

\*AI-Directed by Retch
