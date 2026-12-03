# Beryl - LOD Optimisation: the full guide (0.4.3 Beta)

Download the mod from [Nexus Mods](https://www.nexusmods.com/palworld/mods/6089) or [CurseForge](https://www.curseforge.com/palworld/lua-code-mods/beryl-lod-optimisation). The optional Detail Distance module is in this repository's [Releases](https://github.com/leloraxe/Beryl/releases/latest). This page holds every detail: what changes, the settings, the measurements, the limits and how it was tested.

![Beryl - LOD Optimisation](images/beryl-intro.webp)

*Choose how far, and how finely, Palworld draws its world.*

**Unofficial fan-made mod. Not affiliated with Pocketpair. Beta.**

Most models in Palworld have a list of simpler versions, their levels of detail (LODs), that the game swaps in as the model gets further away. Beryl keeps the game's own versions and adds lighter ones of its own between them, only where the change no longer shows. It covers the trees, the cliffs and mountains, many rocks, some plants, the stone mill, the terrain and the grass. Online, it also takes care of the pieces of NPC camps. It also gives you settings in the game's own Graphics menu to decide where those steps happen.

At the default settings, each of the game's own model versions appears exactly where the game shows it, with three exceptions described below: the mountains, up close and far away (new in 0.4.3), the stone mill, and, online, the pieces of NPC camps (both new in 0.4.0). For speed, see "Performance".

**Update recommended if you use 0.3.1.** Since 0.4.0, Beryl fixes a crash. The game could crash a few seconds after you joined a world or a server again, after leaving one in the same game session. Beryl kept references to objects of the previous world and used them in the next one; it now lets them go when a world is left. 0.3.1 has the same code and can crash the same way. We found the crash with a 0.4.0 test build and did not run the test on 0.3.1 itself. See "Limits and testing" for what was tested.

**Beta.** Beryl has been run on one machine only (Linux with Proton), and the parts that are newest (the mountain changes of 0.4.3, the NPC camp rule, the stone mill, the mining rocks and the plants) are the least tested. Read "Limits and testing" below before you install it.

### What Beryl changes

![What Beryl changes](images/page-1-changes.png)

### Mountains up close

![Mountains up close: the full model and the lighter version](images/mountains-up-close.png)

### Your settings

![Beryl's rows in the game's Graphics menu](images/page-2-settings.png)

### The game and Beryl, side by side

Same place, same camera, Medium preset. Left: the game. Right: Beryl as installed. More scenes in the [images folder](images/).

![Pines below the volcano: the game on the left, Beryl on the right](images/side-by-side-pines-below-the-volcano.jpg)

![Canyon bridge: the game on the left, Beryl on the right](images/side-by-side-canyon-bridge.jpg)

### Performance

| View | Without Beryl | With Beryl | Change |
|---|---|---|---|
| Sky | 49.5 | 50.9 | **+2.8 %** |
| Ground | 50.2 | 51.5 | **+2.6 %** |
| Cliffs | 48.5 | 49.7 | **+2.6 %** |
| Under the trees | 37.3 | 38.0 | **+1.9 %** |
| Grassy plain | 51.9 | 53.0 | **+2.3 %** |
| Pines below the volcano | 38.3 | 39.7 | **+3.5 %** |
| Lava fields | 54.3 | 55.2 | **+1.7 %** |
| Snowy valley | 41.0 | 42.0 | **+2.3 %** |
| Desert | 47.4 | 48.2 | **+1.6 %** |
| Coast and islands | 43.1 | 43.9 | **+2.0 %** |
| Canyon bridge | 44.5 | 45.8 | **+2.9 %** |
| Waterfall cliffs | 47.6 | 48.2 | **+1.3 %** |

Measured on 2 December 2026 at Medium, in a new world with no other mod, on a Ryzen 7 8700G with Radeon 780M integrated graphics (Linux with Proton): Beryl as installed (its default ground included, with the Detail Distance module) against the game without Beryl, the mean of a run just before and a run just after. The two runs without Beryl differ by up to 0.3 % on these views. Each figure is the change in frames per second for one view: no overall figure is claimed. The last eight views were picked across the map by the author, in game, for this version.

The 60 % rule of the module alone, against the steps cooked in the `.pak` file, in one game session: sky +0.2 %, ground +0.4 %, cliffs +1.0 %. Results on your machine may differ: please tell us what you see.

![Frames per second, view by view](images/page-4-speed.png)

### What it does

This version covers the **trees**, the **cliffs and mountains**, **many rocks**, **some plants**, the **stone mill**, the **terrain** and the **grass**. Most buildings, most plants, and the far-away blocks of the world, are not changed by this version.

- **One rule for trees, cliffs and the new rocks.** The game's own versions of a model are kept as they are: same shape, same switch distances (the stone mill and the mountains, below, are the exceptions). Between two of them, Beryl adds at most one lighter version, made from the game's version before it. It comes in only where the change no longer shows. Since 0.3.1, the game's own versions are no longer brought in sooner.
- **Mountains up close (new in 0.4.3).** With "Reduce Close-Up Detail (Mountains)", on by default, 1,027 mountains are drawn up close with a lighter version instead of the full one: the game's own lighter version for 977 of them (half the faces for most), and for 50 of them one of Beryl's own shapes, between the full and the game's lighter version. 45 mountains whose lighter version is much cruder (6 times fewer faces or more) keep their full version. As you walk toward a mountain, there is one shape change less, and the first one comes later. On our test machine it did not change the frames per second: it is a change in looks.
- **Mountains in steps (since 0.4.3).** A mountain changes shape in steps of 70 %: each shape takes over when the one before it has shrunk to 70 % of its size on screen (1, then 0.70, 0.49, 0.343 and so on, at most 8 shapes). At each step, Beryl picks the lightest shape, the game's or its own, that stays within 10 pixels of what the game shows and keeps the shading right (checked on the normals). 44 new shapes fill steps where no existing shape qualified. So the game's own far-away mountain shapes can now switch sooner, later or be skipped. On the two bench views (sky and ground), mountains at Medium are drawn with 75 % and 69 % fewer faces than in the game (calculated from the shapes and their switch points).
- **Mountains with the Detail Distance module (new in 0.4.3).** Mountains follow one rule. At Medium, the steps start when the mountain fills 60 % of the screen height (70 % without the module); after that, each switch comes at 70 % of the one before (0.60, 0.42, 0.294 and so on). The shapes are the same as above; each one starts within about 12 pixels of what the game shows, instead of 10 (calculated, not measured). Detail Distance moves the 60 % by 5 % per level: Very Low 70 %, Low 65 %, Medium 60 %, High 55 %, Very High 50 %, Epic 45 %. Without the module, mountains keep the steps above.
- **Trees.** 176 of the 177 tree models get lighter versions; the other one has a single version in the game. For trees that the game turns into a flat picture far away, one more light version usually comes before the picture. Trunks and branches keep their shape and never turn into flat cards. Each Beryl version must keep the outline of the game's version it replaces.
- **Cliffs, mountains and rocks.** Each lighter version starts only where it differs by 10 pixels or less from what the game shows, at Medium (mountains follow their own steps, above). Floating islands keep a round shape in the distance. 114 more rock models since 0.3.1: scree, ground stones, crystals, lava rocks and pillars.
- **Shading.** In 0.3.1, Beryl left out 1,612 lighter versions because their shading did not match the game's (a grassy top could show as bare grey rock). In 0.4.0, 429 of them, in 368 models, are back with their shading corrected (71 with a light correction, 358 with a full one). The other 1,183 stay left out: there, the version before is shown, most often the game's own.
- **Mining rocks.** 6 mining-rock models get 9 new lighter versions: the stone, the coal, metal and sulfur rocks, a beach rock and the crystal. The game's own versions of these models keep their shape and switch distances, and their collision is the game's own. Five other mining-rock models that were in the 0.3.1 file are given back to the game: they leave the .pak file, and the game reads its own.
- **Plants.** 27 plant models get 35 lighter versions, placed between the game's own versions, which keep their shape and switch distances: 13 bushes, 4 big-leaf plants (a heliconia, two monsteras and a small palm), 6 mushroom clusters, 3 tall grasses and a flower, and a fern. Example: one large grass patch, which the game draws with 368 triangles and then 183, keeps both and gets a 93-triangle version further out, from about 12 m at View Distance Medium.
- **Stone mill.** Besides the mountains, this is the one place where Beryl moves the game's own switch distances: two of the mill's thresholds are divided by 4. At View Distance Medium, its 901-triangle version now starts at about 110 m instead of about 28 m. Between those distances the mill is drawn with its 4,514-triangle version, about 3,600 triangles more per mill than in the game, so it costs a little more. At High and above the same change runs from about 55 m to about 220 m. These distances are calculated, for a 1960 x 1014 window; they are not measured, and the mill has not been looked at in game yet.
- **NPC camps (online only).** In the game, when the buildings of an NPC camp go away at a distance, some of its other pieces (doors, gate, tables, fountain, shelves, ladders) can stay standing on their own. On an online client, Beryl now hides these pieces from about 100 m once their camp is no longer around you, so that they go away with the buildings. While the game still has the camp loaded around you, a piece within 60 m of it keeps the game's own distance. Close to you, this rule never hides anything. Chests, boxes, storage, cages, coolers, the refrigerator and the altar are left out. The rule is off in single player and on a server. It concerns at most 491 objects in 35 camps, so it is about how the world looks, not about speed. It is new. Its log has been seen acting online once, but nobody has yet looked closely at what it does on screen (see "Limits and testing").
- **Smaller models.** Since 0.1.0, Beryl also gives lighter versions at a distance to about 350 smaller models (decor rocks, rocky ground pieces, 12 stone building pieces, and a few bushes and flowers). They keep the versions they have had since 0.1.0, minus those still left out for their shading, sometimes several between two of the game's versions: the one rule does not cover them yet.
- **Oil platform.** Since 0.1.0, the pieces placed on the oil platform (stairs, containers, lamps, the crane) disappear with the pillars that hold them. In the game, the pillars go away first at a distance and these pieces stay, floating over the ocean.
- **Terrain.** By default, Custom Terrain is off and the ground uses the light Low detail at every View Distance. Switch Custom Terrain on to choose how far the ground keeps its fine shape.
- **Grass.** Grass Distance is its own setting, separate from View Distance.
- **Settings in the game's own Graphics menu.** Beryl replaces the game's View Distance and Grass Details rows with its own View Distance and Grass Density rows, and adds Detail Distance (with the module), Reduce Close-Up Detail, Reduce Close-Up Detail (Mountains), Custom Terrain, Terrain Detail and Grass Distance. Tooltips in 17 game languages.

### The settings

- **View Distance**: how far objects and plants keep their detail. Seven levels, Very Low to Ultra. Ultra keeps detail about three times further than Medium, mostly visible on trees; far-away mountains do not change. Heavy: for powerful graphics cards.
- **Detail Distance** (with the optional module): how soon Beryl's lighter versions come in. Six levels, Very Low to Epic. Medium is the recommended level. For mountains, it moves where the steps start: the steps start when the mountain fills 70 % (Very Low), 65 %, 60 % (Medium), 55 %, 50 % or 45 % (Epic) of the screen height. The game's own versions of other models keep their distances at every level, except the stone mill. Without the module, the row is hidden and every model follows the steps cooked in the `.pak` file (Medium, with mountains in steps of 70 %).
- **Reduce Close-Up Detail**: up close, uses the game's original intermediate models where they exist. Mountains have their own row. Off by default.
- **Reduce Close-Up Detail (Mountains)**: up close, draws mountains and cliffs with a lighter version: the game's own for most, one of Beryl's shapes for 50 of them; 45 mountains whose lighter version is much cruder keep their full one. Looks almost the same. On by default.
- **Custom Terrain** and **Terrain Detail**: Custom Terrain is off by default, and the ground then uses the light Low detail at every View Distance. Switch it on to show Terrain Detail: how far the ground keeps its fine shape.
- **Grass Density** and **Grass Distance**: how much grass, and how far it is drawn. Grass Density starts at the game's own Grass Details level.

Your choices are saved in a small settings.ini file in the mod's folder. The two optional extra settings of 0.4.0 are gone: lines of them left in settings.ini are ignored.

### Getting started

**What you need**

- Palworld on PC. Built for v1.0.5.102999 (Steam build 25246127). The 22 November 2026 runs of 0.4.0 used the same game install (its executable has the same size as when that build number was read, on 10 November).
- [UE4SS Experimental (Palworld)](https://steamcommunity.com/sharedfiles/filedetails/?id=3625223587), Git SHA 2281fa31, installed separately. It is not included.
- About 435 MB of free disk space.

Do not use mods on Pocketpair's official servers: the publisher does not allow it.

**Two downloads**

- **Beryl** (main download, needed): the Beryl folder and Beryl_P.pak. It has no compiled code.
- **Detail Distance module** (optional, [in this repository's Releases](https://github.com/leloraxe/Beryl/releases/latest)): one small file, pk_s.dll, with its source code ([pk_s.c](pk_s.c)). It brings back the Detail Distance row. Without it, Beryl works and every model steps down as at Detail Distance Medium, the recommended level, except mountains, which keep steps of 70 % instead of the 60 % rule.

Why is the module here? pk_s.dll is compiled code. It lives in this repository, next to its source code, so the main download on Nexus Mods and CurseForge has none.

**Install**

All paths below are inside the Palworld game folder.

1. Close Palworld. Install UE4SS Experimental (Palworld) if you do not have it. Use only one copy of UE4SS.
2. Copy the **Beryl** folder into your UE4SS Mods folder: Pal/Binaries/Win64/ue4ss/Mods/ (installed by hand) or Mods/NativeMods/UE4SS/Mods/ (installed through the game's Workshop).
3. Copy **Beryl_P.pak** into Pal/Content/Paks/~mods/ (create the folder if it is missing). Do not rename it.
4. Optional: copy **pk_s.dll** from the [module](https://github.com/leloraxe/Beryl/releases/latest) into that Beryl folder, next to enabled.txt.
5. Start Palworld and open the Graphics settings.

Coming from 0.2.0, 0.3.0, 0.3.1 or 0.4.0? Save settings.ini from the old Beryl folder, replace the Beryl folder and Beryl_P.pak together, then put settings.ini back. The old Beryl folder held pk_s.dll: install the module to keep Detail Distance. The full steps, with update and removal, are in INSTALL.txt inside the download.

**Limits and testing**

- **Beta.** Run in the game on one machine only, on Linux with Proton, with Palworld v1.0.5.102999 and UE4SS 2281fa31. Native Windows is not verified. Other game or UE4SS versions are not verified.
- The mod does not check the game version. After any Palworld update, remove Beryl completely until a Beryl version names the new game version.
- Other mods that replace the same models can conflict. This is not tested. Since 0.4.0, Beryl replaces more game files than 0.3.1 did (27 plants, the crystal and the stone mill). If another mod replaces the same files, for example a stone mill, which one wins has not been studied.
- If the module cannot write the Detail Distance values, Detail Distance switches off and the other settings keep working.
- Run online on 22 November 2026, on the same machine (Linux with Proton): the author played in their usual game install, on their own dedicated server, with Beryl (main mod and Detail Distance module, View Distance Medium, Detail Distance Medium), two other mods, and Beryl not installed on the server. That build had the same .pak file and tables as 0.4.0 and an earlier version of the NPC camp rule. The log shows Beryl's table ready for 1,707 models, 187 of them loaded in the main world, 0 refused, and no error line from Beryl.
- **The NPC camp rule is the newest part and is little tested.** Its first version ran in that online run with no error, but the author measured that it hid a camp's buildings at about 150 m from the camp's centre while some of its pieces stayed standing. The rule was rewritten for this version. It was checked outside the game with our own test scripts. In a rare case (if the game briefly cannot read the world while a camp goes away), its pieces could stay drawn a little longer; the rule never hides anything close to you.
- Seen on 29 November 2026, in the author's game log (Linux with Proton, online, a test build with the same camp rule and the same .pak file, at the author's own settings, not the defaults): one NPC camp was seen at 148 m and was gone at 188 m, and the rule limited 70 of its pieces, among them door walls, with no error line from Beryl. The log shows that the rule acted. It does not show what was on screen, and one camp is a small sample.
- **Crash fix.** On the author's own dedicated server (Linux with Proton), 20 times in a row the author joined, stayed 75 seconds and went back to the title screen, with the fix in place and no crash. Without the fix, the same test crashed once in 20. This is a small test, not a proof. Long sessions, and other ways of changing world (teleports, fast travel), were not tested.
- The mountain steps were checked with measurements, side-by-side pictures and test runs in the game. The lighter shape up close and the 60 % rule of the module were played in game by the author, briefly, on one machine; the 60 % rule also ran in our bench. If you see something that looks wrong on a mountain, please tell us: a mountain whose lighter version looks bad up close can be given back its full version.
- Not seen in game: the stone mill, the new plant versions, and the coal, sulfur, metal and beach rock versions. Mining was not tried. Earlier test builds, in a separate test install, were looked at in game for the crystal, which looked like the game's, and the stone rock, which looked a little smoother at about 14 m than the game's; we judged that acceptable. Those were not the final files. If you see something that looks wrong, please tell us.
- The stone mill costs a little more to draw than in the game between about 28 m and about 110 m at View Distance Medium (see "What it does"); how much that costs in frames per second is not measured.
- The NPC camp rule is off in single player and on a server. Hosted co-op (a game that hosts for friends) was not tried: from the code, the host would keep the game's behaviour and the guests would have the rule, but that was not checked.
- Not verified: Windows without Proton, any other machine, the game without the module, a dedicated server other than the author's, and Beryl installed on a server. Install Beryl in the game that draws the world; on a server it has not been tried.
- Known issue: at the default settings, seen from high above, some far-away shores can show a straight edge where the game draws a smooth beach. It probably comes from the light Low ground (Custom Terrain off); this is not verified yet.
- The .pak file contains modified copies of Palworld game files. Palworld and its game assets belong to their respective owners. Please follow [Pocketpair's mod guidelines](https://guideline.palworldgame.com/palworld-mod-guideline).

### Share your experience

We would love to hear how Beryl looks and feels on your machine, and a beta especially needs it. Leave a comment or report a bug on [Nexus Mods](https://www.nexusmods.com/palworld/mods/6089?tab=bugs), on [CurseForge](https://www.curseforge.com/palworld/lua-code-mods/beryl-lod-optimisation), or in this repository's [Issues](https://github.com/leloraxe/Beryl/issues) so we can investigate and improve it. For bugs, please include your game and UE4SS versions, your settings, whether you use the module, what you expected and the steps to reproduce.

Made with OpenAI Codex and Claude under LeLorax's direction. Unofficial Palworld mod. Free to use; reuploads, published modifications and reuse require permission.

Optional tip jar: [Ko-fi](https://ko-fi.com/lelorax36667). Beryl is free and stays free.
