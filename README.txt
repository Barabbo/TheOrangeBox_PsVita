HALF-LIFE 2: THE ORANGE BOX for PS Vita - PUBLIC BETA 4 (December 2026)
coded by Barabbo  -  Design by Lucky13x and Barabbo
====================================================================

A native port of the Source engine (2007, "Orange Box" branch) to the
PS Vita: Half-Life 2, Half-Life 2: Episode One, Half-Life 2: Episode
Two and Portal in a single package, started from one menu.

It is a BETA: the games are playable, but expect
slowdowns in large open areas, some visual glitches and occasional
crashes.

This package contains ONLY the program (the .vpk).
It does NOT contain any Valve game files, and this project never
distributes them. You must own The Orange Box
and copy the game data from your own copy (see section 3). The game
runs on the ORIGINAL, untouched .gcf files: nothing has to be
extracted or converted.


0. WHAT'S NEW
-------------
Portal
- Portal is no longer a preview: it has been played from the first test
  chamber to the end on a real PS Vita.

Speed
- Characters and weapons are now animated and lit by the GPU, and the
  drawing work runs on its own CPU core. Several areas of Episode Two
  that ran at 9-15 fps now run at about 30.
- The flashlight no longer slows the game down (in some places it used
  to cost half of the frame rate). It is now a real, per-pixel light.
- Large fights are lighter: shadows, debris and smoke are limited when
  too many of them are on screen.
- 60 fps by default. The old automatic 30/60 mode is still available
  in the settings.
- Fixed drops to 1 fps in places with many long sounds playing at the
  same time (for example the start of City 17 in Episode One).
- In heavy fights the game logic no longer snowballs: below about 20
  fps the action may slow down a little instead of stuttering.

Stability
- Much more free memory (up to 80 MB more in Episode Two): several
  memory leaks have been found and fixed.
- Fixed a crash that could happen while changing level.
- Fixed a crash at the start of Half-Life 2 when subtitles were off.
- Fixed the Vortigaunt scene in Episode Two (about 1 fps before).
- Fixed a crash in the physics when several objects hit each other.
- Save / Load menus open much faster, and new saves have a picture
  (older saves keep the generic one).
- The console no longer goes to sleep while a game is loading.
- Fixed a crash when quitting the game.

Graphics
- Fire and smoke particles are visible.
- Dark areas are easier to see, without washing out sunlit ones. Three
  levels in the settings.
- Faces: eyes, mouths and teeth are lit correctly, also under the
  flashlight. Characters on the big screens move their lips.
- The storm above the Citadel in Episode One, the Citadel core and the
  Citadel seen from far away are drawn correctly.
- Glows and warning lights have their real colour and strength, and no
  longer show bright squares around them.
- Cracked glass looks like glass instead of plain white.
- One flashlight beam instead of two in Half-Life 2.
- Bullet holes on doors and objects are no longer repeated vertically.
- The sky and its reflection in the water no longer show a visible edge.
- The surface of the water is now drawn when seen from below.

Menus
- Overwrite, cancel and quit dialogs work with every button.
- The menu background follows your progress, as on PC.

Other
- All the shaders are now inside the package: nothing has to be
  compiled the first time you play.
- Starting a level takes about one minute (it used to take about two).
- Sharper textures.
- Corrected stretched or deformed parts on characters and weapons.


1. REQUIREMENTS
---------------
- PS Vita / PS TV with HENkaku / Enso (homebrew enabled).
- VitaShell (to install the .vpk and to copy files over USB).
- libshacccg.suprx in ur0:data/ (runtime shader compiler needed by
  vitaGL). THIS IS MANDATORY: install it once with the ShaRKBR33D app.
  If it is missing, the game tells you on screen and exits.
- Your own copy of The Orange Box (Steam 2007 or the retail discs
  installed through Steam), with its .gcf files.
- A memory card or SD2Vita with enough free space for the .gcf files
  of the games you want to play (about 15 GB for HL2 + Episodes).
- Recommended: a CPU overclock plugin set to 444/500 MHz
  (the game does not change clock speeds by itself).


2. INSTALLING THE PROGRAM
-------------------------
1. Copy the .vpk to your Vita (e.g. ux0:downloads/).
2. Open VitaShell, select the .vpk, press X and install it.
3. The bubble "HL2 The Orange Box" (title ID HLTFTOB00) appears on the
   home screen.

The LiveArea has two buttons:
- the normal START gate opens the game menu;
- "Configuration" opens the settings. Changes apply from the NEXT
  launch.

This package is separate from the Half-Life 2 beta (HLTF00001): both
can be installed at the same time and they do not share files.


3. GAME DATA (REQUIRED)
-----------------------
Everything goes in:

    ux0:data/hl2tob/

with the SAME layout as the Steam 2007 "SteamApps" folder:

    ux0:data/hl2tob/
        *.gcf                               <- the .gcf files, as they are
        half-life 2/hl2/                    <- game folder (gameinfo.txt)
        half-life 2 episode one/episodic/
        half-life 2 episode two/ep2/
        portal/portal/

3.1  The .gcf files
    Copy the .gcf files from your SteamApps folder into
    ux0:data/hl2tob/ without changing them. For HL2 and the two
    Episodes these are, for example:
        source engine.gcf            base source engine 2.gcf
        source materials.gcf         source models.gcf
        source sounds.gcf            sourceinit.gcf
        source 2007 binaries.gcf     source 2007 shared materials.gcf
        source 2007 shared models.gcf  source 2007 shared sounds.gcf
        half-life 2 content.gcf      half-life 2 game dialog.gcf
        episode 1 shared.gcf         half-life 2 episode one.gcf
        episodic 2007 shared.gcf
        episode two content.gcf      episode two maps.gcf
        episode two materials.gcf    half-life 2 episode two <language>.gcf
    and, for Portal:
        portal content.gcf           portal <language>.gcf
    The game mounts by itself the archives that belong to the chosen
    game and skips the others.

3.2  The game folders
    Copy the game folders created by Steam ("half-life 2",
    "half-life 2 episode one", "half-life 2 episode two" and "portal")
    from SteamApps/<your account name>/ into ux0:data/hl2tob/, keeping
    their gameinfo.txt.

3.3  Copying to the Vita
    The data is many GB: use VitaShell's USB mode (press SELECT in
    VitaShell, connect the cable, the memory card appears on the PC)
    instead of FTP.

At start the menu checks that the gameinfo.txt of the chosen game
exists: if it does not (wrong folder, one level too deep...), it tells
you on screen which path is missing.

Saves are stored in each game folder (e.g. ux0:data/hl2tob/
half-life 2/hl2/save/).


4. THE MENU
-----------
Left/right on the D-pad chooses the game, X or START launches it.
New Game in each game's main menu opens the chapter selection.


5. SETTINGS ("Configuration" button in the LiveArea)
----------------------------------------------------
Available in 10 languages: Italiano, English, Francais, Deutsch,
Espanol, Russian, Japanese, Korean, Simplified and Traditional Chinese.

GAME      subtitles (off / dialogue / all), aim assist, difficulty,
          fast weapon switch, crosshair.
CONTROLS  movement stick, vertical aim, aim speed, button mapping.
GRAPHICS  see-through glass, distant objects, distant detail,
          water reflections (off / world / everything), 3D sky,
          brightness, frames per second.
SYSTEM    audio, MULTICORE.
LANGUAGE  game, voice and subtitle language.

MULTICORE = YES (default) runs the game logic on a second CPU core and
gives clearly higher frame rates. If the game crashes or freezes in a
specific place, try MULTICORE = NO.


6. PERFORMANCE
--------------
Measured with the CPU at 500 MHz: 30 to 60 fps in most of the places we
tried. The heaviest ones are the streets of City 17 in Episode One
(about 18-30 fps), the large outdoor areas of Episode Two and big
fights, which can drop below 20 fps for a short time. Without an
overclock plugin expect lower values.
Starting a level takes about one minute.


7. KNOWN ISSUES
---------------
- Under water, the view of what is above the surface is approximate.
- Vortigaunt portals are drawn as plain bright surfaces.
- Water: the frame rate is lower next to large reflecting surfaces.
- The final battle of Episode Two has not been verified on a real
  console yet: reports are welcome.
- Japanese, Korean and Chinese: the settings are translated, but the
  in-game menus and subtitles still lack the CJK fonts.
- Frame rate drops in very large open areas and in big fights.
- Short hitches can still happen in the Vortigaunt scene of Episode Two.
- Saves made with earlier test builds that crashed while saving can
  be damaged and may not load: start from an older save.
- When a game is launched, the screen is black for a moment while the
  Vita loads the program (about 70 MB) from the memory card.
- Some effects and shaders are simplified compared to the PC (no
  refraction behind glass, simplified water, no advanced model
  shaders).


8. REPORTING A CRASH
--------------------
If the game crashes, the Vita writes a crash dump named
    ux0:data/psp2core-<numbers>-game.bin.psp2dmp
Please send that file together with the version of the package and a
short description of what you were doing.


9. CREDITS
----------
HL2 The Orange Box for PS Vita
Coded by Barabbo  -  Design by Lucky13x and Barabbo

Thanks to
Valve - Source engine, Half-Life 2 and The Orange Box.
nillerusr - the "source-engine" fork this port is built on
  (https://github.com/nillerusr/source-engine).
Rinnegatamante - vitaGL, vitaShaRK.
AnimMouse - SceShaccCg (shader compiler extraction).
noradninja - technical advice on multicore and draw-call ordering.
VitaSDK - toolchain, libraries and samples.
TheFloW / Team Molecule - HENkaku, Enso, VitaShell.
SDL - SDL2 (PS Vita port).
Anthropic Claude - Google Gemini.
The beta testers.
PS Vita Community (Telegram / Discord / Reddit).
GenerationAmiga.com
Special guests: Ceccia - Akabuccio - CCE

Open-source libraries
vitaGL, vitaShaRK ..... Rinnegatamante
minimp3 ............... lieff (CC0)
SDL2 .................. Sam Lantinga and the SDL contributors
FreeType .............. The FreeType Project (www.freetype.org)
libpng ................ The PNG Reference Library authors
zlib .................. Jean-loup Gailly and Mark Adler
bzip2 ................. Julian Seward
TLSF .................. Matthew Conte
math-neon ............. Lachlan Tychsen-Smith
Barlow font (menu) .... The Barlow Project Authors (SIL Open Font License)

Portions of this software are copyright (c) The FreeType Project
(www.freetype.org). All rights reserved.


LEGAL
-----
Half-Life 2, Half-Life 2: Episode One, Half-Life 2: Episode Two,
Portal, The Orange Box, Source and all related content are (c) Valve
Corporation. This is an unofficial, free, non-commercial fan project.
It is not affiliated with or endorsed by Valve or Sony. The engine
code is based on the community "source-engine" project; do not use it
for commercial purposes. No Valve game files are included: you must
own The Orange Box and copy the game data from your own copy.
