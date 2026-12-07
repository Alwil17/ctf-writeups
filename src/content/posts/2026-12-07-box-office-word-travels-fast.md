---
title: "Box Office: Word Travels Fast — a video that is secretly an ELF game"
date: 2026-12-07 10:00:00 +0000
categories: ["Advent of Cyber 2026", "Forensics"]
tags: [forensics, stego, mp4, elf, reversing, sokoban]
lang: en
ctf: "TryHackMe — Advent of Cyber 2026"
category_label: "Forensics"
difficulty: medium
points: 100
flag_format: "ABC-DEFGH"
author: alwil17
toc: true
---

> **TL;DR** — A `.mp4` carries a 7479-byte `free` atom holding a poem and a 128-char hex
> string. The hex is a 64-byte ELF header, and the catch is that the **whole MP4 is itself a
> broken ELF**: overwrite the file's first 64 bytes with that header and it becomes a runnable
> Linux binary. The binary is a tiny terminal **Sokoban**. Push crates `A B C D` onto the
> letter tiles so they read left-to-right in order, and the top row spells the flag
> (`ABC-DEFGH` format). Flag value redacted in this post.

## 1. Briefing

### Description
> The Bandit Yeti broadcasts a video message from Mt. Ransommit. The poem inside it:
> *"This humble little message is hiding a part. So look deep within, it's the game that we
> play."* There is **no target machine** — the whole challenge is the video.

### Provided assets
| File | Size | SHA-256 | Type |
|------|------|---------|------|
| `challenge-1794812965658.mp4` | 9 853 382 B | `050463a9951d4125ed5688d9f74ce06d3f32c6708c9dace9ee66396da6c92215` | MP4 (and, secretly, an ELF) |

### Target
| Field | Value |
|-------|-------|
| Scope | the Yeti's video message only |
| Flag format | `ABC-DEFGH` (three letters, hyphen, five letters) — not `THM{...}` |
| Note | multiple answer variants are accepted |

## 2. Environment & prerequisites
| Tool | Purpose |
|------|---------|
| `exiftool` | enumerate MP4 atoms, spot the oversized `free` atom |
| `tail` / Python | extract the hidden atom, rebuild the ELF |
| `file` | confirm the rebuilt binary is a valid ELF |
| a real terminal | run and play the game |
| *(optional)* Python BFS + Unicorn emulator | prove the answer without manual play |

## 3. Reconnaissance

Identify the file:

```bash
file challenge-1794812965658.mp4
# ISO Media, MP4 Base Media v1 — a normal-looking video
```

### 3.1 The classic dead end (documented so you skip it)

`binwalk -e` reports a **YAFFS filesystem** and extracts a folder. It is a **false positive**:
binwalk mistakes random MP4 compressed bytes for a YAFFS image.

```bash
find _challenge-*.mp4.extracted -type f
# the "filesystem" is empty; the only files belong to 'yaffshiv',
# which is just the helper tool binwalk downloaded to parse YAFFS
```

When a carved "filesystem" is empty and the only files are the carver's own scripts, the carve
is noise. Pivot to the container itself.

## 4. Analysis — the hidden `free` atom

An MP4 is a tree of boxes (`ftyp`, `moov`, `mdat`, …). List them and look for anomalies:

```bash
exiftool -a -u -g1 challenge-1794812965658.mp4 | grep -i free
# Free : (Binary data 0 bytes, ...)
# Free : (Binary data 7479 bytes, ...)
```

A `free` atom is meant to be empty padding. One holds **7479 bytes** of real data — the hidden
"part". It sits at the very end of the file, so the easiest extraction is the tail:

```bash
tail -c 7479 challenge-1794812965658.mp4 > hidden.txt
cat hidden.txt
```

```
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.

7f454c4602010100000000000000000002003e00...   (128 hex chars)

<blob of binary machine code>
```

Read the poem as instructions:

- `7f 45 4c 46` = **`\x7fELF`** → there is a Linux executable here (*"the elf beneath wakes"*).
- *"the first bytes you bend"* → the file's first bytes are deliberately wrong.
- *"sixty-four runes overwrite"* → replace **64 bytes** at the head with the hex string
  (128 hex chars = 64 bytes = exactly one ELF64 header).

**Root cause of the puzzle:** decode the ELF's program header and one field is
`0x9659C6 = 9 853 382` — the **exact MP4 file size**. The ELF is built to load the *entire
video* as one memory segment; only the first 64 bytes need to be a real ELF header. The MP4's
own `ftyp`/`moov` bytes are the "bent head" to fix.

## 5. Exploitation

### 5.1 Rebuild the ELF

Overwrite the whole MP4's first 64 bytes with the recovered header (full script in
**Appendix A**):

```bash
python3 rebuild.py
chmod +x yeti.elf
file yeti.elf
# ELF 64-bit LSB executable, x86-64, statically linked
```

### 5.2 Run it — "the game that we play"

```bash
./yeti.elf
```

A colourful terminal **Sokoban** appears:

```
                 BCD FGHIJ          <- 8 letter tiles (targets), gap in the middle
                 B C D  A           <- 4 crates labelled A B C D
                    @               <- player

   To get the flag, push crates A B C D onto letter tiles.
   Their final positions must ascend from left to right.
   For example, the flag could read:   ACB  FCHDJ

   arrows / wasd = move   u/z = undo   r = reset   q = quit
```

Rules, decoded:

- 8 target tiles: `B C D` · gap · `F G H I J`. 4 crates: `A B C D`.
- Push 4 crates onto 4 tiles; a crate on a tile shows **its own** letter over that tile.
- Crates must end in order **A→B→C→D left to right**.
- Flag = the whole top row read left to right (covered tiles = crate letter, uncovered = own
  letter, gap = hyphen) → `XXX-XXXXX`.

### 5.3 Solve

The board (`#` wall, `@` player, letters tiles/crates):

```
        # B C D # F G H I J #
        # . . # . . . . . . #
        # b . c # d # # a . #
        # . # . . . . . . . #
        # . . . # @ . # # # #
```

There is exactly **one** reachable arrangement with all four crates on tiles in ascending
order:

| Crate | Ends on tile (position) | Tile's printed letter |
|-------|-------------------------|-----------------------|
| A     | 3rd tile                | D                     |
| B     | 4th tile (after the gap)| F                     |
| C     | 7th tile                | I                     |
| D     | 8th tile                | J                     |

Reading the row:

```
tile:   B   C   D  |gap|  F   G   H   I   J
shows:  B   C  [A]   -   [B]  G   H  [C] [D]
                 →  █ █ █ - █ █ █ █ █   (nine cells = the flag)
```

Assemble the nine cells on screen to get the `ABC-DEFGH`-format code.

## 6. Flag

```
█████████   (redacted — appears on screen the moment the last crate lands)
```

Format: `ABC-DEFGH`. Multiple variants (e.g. with/without the hyphen) are accepted.

## 7. Dead ends & troubleshooting

- **binwalk YAFFS extraction** — false positive; wasted motion. Verify carves before trusting
  them (empty output + only the tool's own files = noise).
- **`exiftool -b -Free`** — dumps only the *first*, empty `free` atom. Grabbing the last 7479
  bytes of the file (or parsing the atom tree yourself) gets the real one.
- **Executing the carved binary blind** — avoid running untrusted carved code directly. I
  verified the output by (a) a Sokoban BFS solver and (b) a Unicorn CPU emulator that replays
  keystrokes and captures the rendered frame — proving the flag without a risky execute.

## 8. Lessons & remediation

| Weakness exploited | Why it worked | Takeaway |
|--------------------|---------------|----------|
| Data after `mdat` in an MP4 | players ignore trailing/`free` atoms | always enumerate the full atom tree |
| Polyglot MP4/ELF | both formats tolerate "junk" where the other has structure | magic bytes + size fields are strong tells |
| Tool over-trust | binwalk guesses aggressively | confirm every carve before chasing it |

## Appendix A — Full rebuild script

```python
#!/usr/bin/env python3
"""
Rebuild the hidden ELF from the Yeti's video.

The whole MP4 *is* a broken ELF: only its first 64 bytes are wrong. The correct
64-byte ELF header is the hex string found in the hidden 'free' atom at the end
of the MP4 (tail -c 7479 <video> > hidden.txt).

Usage:
    python3 rebuild.py                       # default filenames below
    python3 rebuild.py <input.mp4> <out.elf>
"""
import sys

IN  = sys.argv[1] if len(sys.argv) > 1 else "challenge-1794812965658.mp4"
OUT = sys.argv[2] if len(sys.argv) > 2 else "yeti.elf"

# 64-byte ELF header recovered from the hidden 'free' atom (128 hex chars)
HEADER = bytes.fromhex(
    "7f454c4602010100000000000000000002003e0001000000163ed60000000000"
    "de3d960000000000000000000000000000000000400038000100000000000000"
)
assert len(HEADER) == 64, "header must be exactly 64 bytes"

data = bytearray(open(IN, "rb").read())
data[:64] = HEADER                 # "strike the head from the reel, 64 runes overwrite"
open(OUT, "wb").write(data)

print(f"[+] wrote {OUT} ({len(data)} bytes). Now: chmod +x {OUT} && ./{OUT}")
```

## Appendix B — Reproduce in ~5 commands

```bash
tail -c 7479 challenge-1794812965658.mp4 > hidden.txt   # hidden atom (poem + hex)
cat hidden.txt
python3 rebuild.py                                       # MP4 → ELF (Appendix A)
chmod +x yeti.elf && ./yeti.elf                          # play the Sokoban
# push crates A B C D onto tiles in ascending order -> top row = the flag
```
