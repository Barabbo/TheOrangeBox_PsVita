# HL2 The Orange Box for PS Vita

![HL2 The Orange Box for PS Vita](media/banner.png)

Unofficial native port of the Source engine (2007) to PS Vita and PS TV:
**Half-Life 2, Episode One, Episode Two and Portal** in a single package, started from one menu.

> **Beta 4.** Expect some slowdowns, visual glitches and occasional crashes.

**No Valve game files are included or linked here.** You must own The Orange Box and copy the data from your own copy.

## Screenshots

Captured on a real PS Vita.

| Half-Life 2 | Episode One |
|---|---|
| ![Half-Life 2](media/half-life-2.png) | ![Episode One](media/episode-one.png) |
| **Episode Two** | **Portal** |
| ![Episode Two](media/episode-two.png) | ![Portal](media/portal.png) |

![Game selection menu](media/menu.png)

## Download

Get the `.vpk` from the [Releases](https://github.com/Barabbo/TheOrangeBox_PsVita/releases) page.

## Requirements

- PS Vita or PS TV with HENkaku / Enso
- `libshacccg.suprx` in `ur0:data/` (install it with ShaRKBR33D). **Mandatory**
- Your own copy of The Orange Box, with the original 2007 `.gcf` files
- About 15 GB free for Half-Life 2 and the Episodes
- Recommended: CPU at 444/500 MHz with an overclock plugin

## Installation

1. Install the `.vpk` with VitaShell (Title ID `HLTFTOB00`).
2. Copy your `.gcf` files, unchanged, to `ux0:data/hl2tob/`.
3. Copy the game folders created by Steam (`half-life 2`, `half-life 2 episode one`, `half-life 2 episode two`, `portal`) to the same place.

```
ux0:data/hl2tob/
    *.gcf
    half-life 2/hl2/
    half-life 2 episode one/episodic/
    half-life 2 episode two/ep2/
    portal/portal/
```

The full guide, settings and known issues are in [README.txt](README.txt).

## Performance

Usually 30 to 60 fps with the CPU at 500 MHz. Big fights and large open areas can drop below 20 fps for a short time.

## Reporting a crash

Open an issue with the file `ux0:data/psp2core-...-game.bin.psp2dmp`, the package version and what you were doing.

## Credits

Coded by **Barabbo**. Design by **Lucky13x** and **Barabbo**.

Thanks to Valve, nillerusr ([source-engine](https://github.com/nillerusr/source-engine)), Rinnegatamante (vitaGL, vitaShaRK), AnimMouse, noradninja, VitaSDK, TheFloW / Team Molecule, SDL, Anthropic Claude, Google Gemini, the beta testers and the PS Vita community. Full list in [README.txt](README.txt).

## Legal

Half-Life 2, Portal, The Orange Box and Source are (c) Valve Corporation. Free, non-commercial fan project, not affiliated with or endorsed by Valve or Sony.
