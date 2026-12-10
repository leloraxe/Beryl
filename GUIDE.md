# Beryl - LOD Optimisation: the full guide (0.4.4 Beta)

Download the mod from [Nexus Mods](https://www.nexusmods.com/palworld/mods/6089) or [CurseForge](https://www.curseforge.com/palworld/lua-code-mods/beryl-lod-optimisation). It is one download: it holds the one small compiled file, `pk_s.dll`, and its source code is in this repository ([pk_s.c](pk_s.c)). This page holds every detail: what changes, the settings, the speed figures, the limits and how it was tested.

![Beryl - LOD Optimisation](images/beryl-intro.webp)

*Choose how far, and how finely, Palworld draws its world.*

**Unofficial fan-made mod. Not affiliated with Pocketpair. Beta.**

Most models in Palworld have a list of simpler versions, their levels of detail (LODs), that the game swaps in as the model gets further away. Beryl keeps the game's own versions where it can and adds lighter ones of its own, only where the change no longer shows. It covers the trees, the cliffs and mountains, some rocks, some plants, the stone mill, the terrain and the grass. Online, it also takes care of the pieces of NPC camps. It also gives you settings in the game's own Graphics menu to decide where those steps happen.

At the default settings, each of the game's own model versions appears exactly where the game shows it, with four exceptions described below: the mountains and 121 tree models (new rules in 0.4.4), the stone mill, and, online, the pieces of NPC camps (both new in 0.4.0). For speed, see "Performance".

**Update recommended if you use 0.3.1.** Since 0.4.0, Beryl fixes a crash. The game could crash a few seconds after you joined a world or a server again, after leaving one in the same game session. Beryl kept references to objects of the previous world and used them in the next one; it now lets them go when a world is left. 0.3.1 has the same code and can crash the same way. We found the crash with a 0.4.0 test build and did not run the test on 0.3.1 itself. See "Limits and testing" for what was tested.

**Beta.** Beryl has been run on one machine only (Linux with Proton), and the parts that are newest (in 0.4.4: the mountain rule by View Distance, the tree switch and the tree shape changes, the nine new light tree shapes, and `pk_s.dll` now being inside the download) are the least tested. The NPC camp rule, the stone mill, the mining rocks and the plants have also been looked at very little. Read "Limits and testing" below before you install it.

### What Beryl changes

![What Beryl changes](images/page-1-changes.png)

### Mountains up close

![Mountains up close: the full model and the lighter version](images/mountains-up-close.png)

### Your settings

![Beryl's rows in the game's Graphics menu](images/page-2-settings.png)

### The game and Beryl, side by side

Same place, same camera, Medium preset, taken with 0.4.3. Left: the game. Right: Beryl 0.4.3 as installed. More scenes in the [images folder](images/).

![Pines below the volcano: the game on the left, Beryl on the right](images/side-by-side-pines-below-the-volcano.jpg)

![Canyon bridge: the game on the left, Beryl on the right](images/side-by-side-canyon-bridge.jpg)

### Performance

**No frames-per-second figure exists yet for 0.4.4 as a whole.** The table below was measured on 0.4.3 Beta, not on this version. It is kept so you can see what the earlier version did. No figure comes from a Steam Deck.

Measured on 0.4.3 Beta, on 2 December 2026:

| View | Without Beryl | With Beryl (0.4.3) | Change |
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

These runs were at Medium, in a new world with no other mod, on a Ryzen 7 8700G with Radeon 780M integrated graphics (Linux with Proton): Beryl 0.4.3 as installed (its default ground included, with its optional module) against the game without Beryl, the mean of a run just before and a run just after. The two runs without Beryl differ by up to 0.3 % on these views. Each figure is the change in frames per second for one view: no overall figure is claimed. The last eight views were picked across the map by the author, in game, for that version.

![Frames per second of 0.4.3, view by view](images/page-4-speed.png)

Two parts of 0.4.4 were also measured on their own, on the 0.4.3 files plus that part, at Medium, on the same machine, each time switched on against off in one game launch:

- The small palm tree's far shape (4 December 2026): +2.2 % at a beach view and +0.3 % at a second view.
- The new light spruce shapes (5 December 2026): +0.2 % in a forest, which is within the noise of the bench.

The mountain rule, the tree switch, the smaller file and the decor rocks given back to the game (see below) have no figure. Results on your machine may differ: please tell us what you see.

### What it does

This version covers the **trees**, the **cliffs and mountains**, **some rocks**, **some plants**, the **stone mill**, the **terrain** and the **grass**. Most buildings, most plants, and the far-away blocks of the world, are not changed by this version.

- **One rule for cliffs, rocks and the other models.** The game's own versions of a model are kept as they are: same shape, same switch distances (the stone mill, the mountains and the trees, below, are the exceptions). Between two of them, Beryl adds at most one lighter version, made from the game's version before it. It comes in only where the change no longer shows. Since 0.3.1, the game's own versions are no longer brought in sooner.
- **Mountains (new rule in 0.4.4).** 1,098 mountain models follow Beryl's own table. With "Reduce Close-Up Detail (Mountains)", on by default, most mountains show three shapes: a lighter one up close instead of the full model (the game's own lighter version for most, one of Beryl's shapes for 132 of them), an in-between, then the lightest. From Medium up, 1,017 of the 1,098 show three shapes; a few show fewer or more (see the notes under the table). The shapes change at fixed sizes on screen, and View Distance moves those sizes: it is the only setting that does. The sizes are in the table below. 837 of these mountains are drawn from Beryl's file, 261 from the game's own file: their three shapes are all the game's, so Beryl no longer ships a copy of them, and `pk_s.dll` writes their sizes. The 0.4.3 steps (each shape at 70 % of the size before) and the Detail Distance setting are gone. 46 other mountain models in Beryl's list have no row in this rule; 2 of them keep their full model, and what the others show was not checked.
- **Trees (new switch in 0.4.4).** With "Reduce Close-Up Detail (Trees)", on by default, 121 of the 177 tree models, 94 % of the tree copies in the world (184,268 of 195,747), show a lighter shape of Beryl's up close instead of the game's full model. Then come a middle shape, a light shape where the tree has one, and the game's flat picture (card) far away. The sizes are in the table below and follow View Distance. Nine common trees (six spruces and three yuccas) have a new light shape. The small palm tree gets a fourth, far shape of 150 faces; it is not one of the 121, so it keeps the game's full model up close and follows "Reduce Close-Up Detail". The other 55 tree models outside the tree switch (big trees, the arena boss trees, a few with a closed shape in their file) are left as they were in 0.4.3 and follow "Reduce Close-Up Detail". With the small palm, the 56 tree models outside the switch make 11,479 of the 195,747 tree copies.
- **Cliffs and rocks.** Each lighter version starts only where it differs by 10 pixels or less from what the game shows, at Medium (mountains and trees follow their own rules, above).
- **Decor rocks are back to the game's own shapes.** 282 decor rock models are no longer lightened: the game draws its own shapes for them. The author judged them not up to the standard of the rest, so they are out for now. A few other models were given back too, which makes 287 non-mountain models in all, and the 261 mountains above went the same way. Together with mountain shapes of Beryl's that the game never drew, this is why the .pak file is about 30 % smaller. The game's own shapes for those rocks have more faces; no frame rate was measured where they are drawn.
- **Shading.** In 0.3.1, Beryl left out many lighter versions because their shading did not match the game's (a grassy top could show as bare grey rock). In 0.4.0, a part of them came back with their shading corrected. The others stay left out: there, the version before is shown, most often the game's own.
- **Mining rocks.** 6 mining-rock models get 9 new lighter versions: the stone, the coal, metal and sulfur rocks, a beach rock and the crystal. The game's own versions of these models keep their shape and switch distances, and their collision is the game's own. Five other mining-rock models that were in the 0.3.1 file are given back to the game: they leave the .pak file, and the game reads its own.
- **Plants.** 27 plant models get 35 lighter versions, placed between the game's own versions, which keep their shape and switch distances: 13 bushes, 4 big-leaf plants (a heliconia, two monsteras and a small palm), 6 mushroom clusters, 3 tall grasses and a flower, and a fern. Example: one large grass patch, which the game draws with 368 triangles and then 183, keeps both and gets a 93-triangle version further out, from about 12 m at View Distance Medium.
- **Stone mill.** Besides the mountains and the trees, this is the one place where Beryl moves the game's own switch distances: two of the mill's thresholds are divided by 4. At View Distance Medium, its 901-triangle version now starts at about 110 m instead of about 28 m. Between those distances the mill is drawn with its 4,514-triangle version, about 3,600 triangles more per mill than in the game, so it costs a little more. At High and above the same change runs from about 55 m to about 220 m. These distances are calculated, for a 1960 x 1014 window; they are not measured, and the mill has not been looked at in game yet.
- **NPC camps (online only).** In the game, when the buildings of an NPC camp go away at a distance, some of its other pieces (doors, gate, tables, fountain, shelves, ladders) can stay standing on their own. On an online client, Beryl now hides these pieces from about 100 m once their camp is no longer around you, so that they go away with the buildings. While the game still has the camp loaded around you, a piece within 60 m of it keeps the game's own distance. Close to you, this rule never hides anything. Chests, boxes, storage, cages, coolers, the refrigerator and the altar are left out. The rule is off in single player and on a server. It concerns at most 491 objects in 35 camps, so it is about how the world looks, not about speed. It is new. Its log has been seen acting online once, but nobody has yet looked closely at what it does on screen (see "Limits and testing").
- **Smaller models.** Since 0.1.0, Beryl also gives lighter versions at a distance to some smaller models (rocky ground pieces, some building pieces, and a few bushes and flowers). They keep the versions they have had since 0.1.0, minus those still left out for their shading, sometimes several between two of the game's versions: the one rule does not cover them yet. The decor rocks, which were in this group in 0.4.3, are now the game's own (see above).
- **Oil platform.** Since 0.1.0, the pieces placed on the oil platform (stairs, containers, lamps, the crane) disappear with the pillars that hold them. In the game, the pillars go away first at a distance and these pieces stay, floating over the ocean.
- **Terrain.** By default, Custom Terrain is off and the ground uses the light Low detail at every View Distance. Switch Custom Terrain on to choose how far the ground keeps its fine shape.
- **Grass.** Grass Distance is its own setting, separate from View Distance.
- **Settings in the game's own Graphics menu.** Beryl replaces the game's View Distance and Grass Details rows with its own View Distance and Grass Density rows, and adds Reduce Close-Up Detail, Reduce Close-Up Detail (Mountains), Reduce Close-Up Detail (Trees), Custom Terrain, Terrain Detail and Grass Distance. Tooltips in 17 game languages.

#### When mountains change shape

Sizes are the mountain's size on screen, as a share of the screen height. This is the common mountain (906 of the 1,098) with its switch on: the lighter shape up close, the in-between from size A, the lightest from size B. With the switch off (possible from High up only), the full model is in front until size F.

| View Distance | A: close-up shape to in-between | B: to lightest | F: full model to close-up shape (switch off) |
|---|---|---|---|
| Very Low | none: close-up shape to lightest at 45 % | | locked on |
| Low | 54 % | 22 % | locked on |
| Medium | 50 % | 20 % | locked on |
| High | 46 % | 18 % | 92 % |
| Very High | 42 % | 16 % | 84 % |
| Epic | 38 % | 14 % | 76 % |
| Ultra | 34 % | 12 % | 68 % |

Some mountains are different. Of the 966 that stop at a game shape up close, 18 have no in-between: they go straight to the lightest at 45, 44, 40, 36, 32, 28 and 24 % from Very Low to Ultra. And 19 of the 132 mountains with a shape of Beryl's up close show four shapes at Medium (the changes at 60, 50 and 20 %).

#### When trees change shape

Sizes are the tree's size on screen, as for mountains. With the tree switch on: Beryl's near shape up close, a middle shape from size A, a light shape from size B where the tree has one, then the game's card at the size in the tree's own file. With the switch off (High and up only), the full model is in front until size F.

| View Distance | A: near to middle | B: to light | Card (most trees) | F: full model to near shape (switch off) |
|---|---|---|---|---|
| Very Low | none: near shape to lightest at 45 % | | 8 to 34 % | locked on |
| Low | 54 % | 22 % | from the file | locked on |
| Medium | 50 % | 20 % | 5, 6, 8, 10 or 15 % | locked on |
| High | 46 % | 18 % | 4, 5, 7, 9 or 13 % | 92 % |
| Very High | 42 % | 16 % | from the file | 84 % |
| Epic | 38 % | 14 % | from the file | 76 % |
| Ultra | 34 % | 12 % | from the file | 68 % |

At Medium, 12 of the 121 trees show two shapes, 65 show three and 44 show four. With the switch off, a tree shows one more shape, the full model.

### The settings

- **View Distance**: how far objects, trees and mountains keep their detail. Seven levels, Very Low to Ultra. Medium is the default. Ultra keeps detail about three times further than Medium, mostly visible on trees. View Distance also moves the sizes at which mountains and trees change shape (tables above). Heavy at Ultra: for powerful graphics cards.
- **Reduce Close-Up Detail**: up close, uses the game's original intermediate models where they exist. It leaves mountains and the 121 trees to their own rows and still applies to every other model, trees outside those 121 included. Off by default.
- **Reduce Close-Up Detail (Mountains)**: up close, draws mountains and cliffs with a lighter version: the game's own for most, one of Beryl's shapes for some. Looks almost the same. On by default. Locked on at View Distance Very Low, Low and Medium; from High up you can turn it off to get the full models back.
- **Reduce Close-Up Detail (Trees)**: up close, most trees show Beryl's lighter shape in place of the game's full model. On by default. Locked on at View Distance Very Low, Low and Medium; from High up you can turn it off to get the full model back.
- **Custom Terrain** and **Terrain Detail**: Custom Terrain is off by default, and the ground then uses the light Low detail at every View Distance. Switch it on to show Terrain Detail: how far the ground keeps its fine shape.
- **Grass Density** and **Grass Distance**: how much grass, and how far it is drawn. Grass Density starts at the game's own Grass Details level.

A locked row shows ON, its switch is greyed, it keeps its hover text, and a click is undone. Your own choice is kept while the row is locked and comes back when you set View Distance to High or above. The default View Distance is Medium, so at the default settings both switches are locked on.

A change of View Distance, of the terrain settings or of a close-up switch reaches the objects around you in small steps, over 12 to 38 seconds in the author's game. Objects get their new values one after the other during that time.

The Detail Distance row of 0.4.3 is gone: View Distance is now the only setting that moves Beryl's shape switches for mountains and trees.

Your choices are saved in a small settings.ini file in the mod's folder. A settings.ini from 0.4.3 keeps working: its old Detail Distance line is ignored, so a Detail Distance level you had chosen is lost. The two optional extra settings of 0.4.0 are gone too: lines of them left in settings.ini are ignored. If you go back to 0.4.3 with a settings.ini saved by 0.4.4, 0.4.3 does not accept it and starts on its defaults.

### Getting started

**What you need**

- Palworld on PC. Built for v1.0.5.102999 (Steam build 25246127). The 22 November 2026 runs of 0.4.0 used the same game install (its executable has the same size as when that build number was read, on 10 November).
- [UE4SS Experimental (Palworld)](https://steamcommunity.com/sharedfiles/filedetails/?id=3625223587), Git SHA 2281fa31, installed separately. It is not included.
- About 305 MB of free disk space. The .pak file is 300,914,353 bytes (about 301 MB; 0.4.3's was 431 MB).

Do not use mods on Pocketpair's official servers: the publisher does not allow it.

**One download**

The download holds the **Beryl** folder (26 Lua scripts, `enabled.txt` and `pk_s.dll`), **Beryl_P.pak**, a README, INSTALL.txt, CHANGELOG.md, the licence, and a `source` folder with the source code of `pk_s.dll` (`pk_s.c` and `build_dll.sh`), also in this repository ([pk_s.c](pk_s.c)). There is no separate module any more.

Why a compiled file? Beryl's Lua code cannot write a model's switch sizes by itself: UE4SS gives Lua no way to do it. `pk_s.dll` is 8,704 bytes, the same file as the optional module of 0.4.3. At each View Distance level it writes the on-screen sizes at which mountains and trees change shape. It imports eight functions from `kernel32.dll` and nothing else, and its whole source is one file of 60 lines. SHA-256: `0d8019f7d2175e28b89de984adf89f314a55c0add2792c5ddb0f531c74772e9f`. The README of this repository tells how to build it and compare.

If `pk_s.dll` is missing or your antivirus removed it, Beryl still runs and the menu looks the same: the close-up switches still work. But View Distance no longer moves the shape changes of mountains and trees as described above, and the 261 mountains drawn from the game's own file switch at the game's own sizes. `UE4SS.log` tells which case you are in: a line starting with `[Beryl] Mountain and tree thresholds` says "DLL ready" when the file works, or "off, PAK values kept" with the reason when it does not.

**Install**

All paths below are inside the Palworld game folder.

1. Close Palworld. Install UE4SS Experimental (Palworld) if you do not have it. Use only one copy of UE4SS.
2. Copy the **Beryl** folder (with `pk_s.dll` inside, next to enabled.txt) into your UE4SS Mods folder: Pal/Binaries/Win64/ue4ss/Mods/ (installed by hand) or Mods/NativeMods/UE4SS/Mods/ (installed through the game's Workshop).
3. Copy **Beryl_P.pak** into Pal/Content/Paks/~mods/ (create the folder if it is missing). Do not rename it.
4. Start Palworld and open the Graphics settings.

Coming from an earlier version (0.1.0 to 0.4.3)? Close the game, save settings.ini from the old Beryl folder, delete the old Beryl folder and the old Beryl_P.pak, install the new files as above, then put settings.ini back. If you had the optional module of 0.4.3, there is nothing to remove separately: the same pk_s.dll is in the new download. The full steps, with update and removal, are in INSTALL.txt inside the download.

**Limits and testing**

- **Beta.** Run in the game on one machine only, on Linux with Proton, with Palworld v1.0.5.102999 and UE4SS 2281fa31. Native Windows is not verified. Other game or UE4SS versions are not verified.
- The mod does not check the game version. After any Palworld update, remove Beryl completely until a Beryl version names the new game version. Beryl also writes switch sizes only into files that match what it expects; if a game update changed the mountains, Beryl may switch its writing off (see the next point), and the log says so.
- Other mods that replace the same models can conflict, and this was not tried with another mod. Beryl writes a model's switch sizes only if the model in memory is Beryl's own file or the game's own. A model that another mod replaced is left exactly as that mod made it, and the log counts it as refused. If at least four mountains are refused in one batch and none is accepted, Beryl takes it as "these are not my files": it puts back what it wrote and switches the writing off, for mountains and trees alike, until the game restarts (the log line says "off, PAK values kept"). A refused tree never counts toward those four, so a mod that replaces trees cannot switch off the mountains. None of this has been seen in game. Since 0.4.0, Beryl replaces more game files than 0.3.1 did (27 plants, the crystal and the stone mill); if another mod replaces the same files, for example a stone mill, which one wins has not been studied.
- If `pk_s.dll` is missing or cannot write, Beryl keeps the values in its .pak file and the other settings keep working (see "One download"). Running Beryl without `pk_s.dll` was not tried in game: what is said about it comes from the code.
- A short look in game: the author's game logs of two test builds of this version show Beryl's table ready for 1,219 models (1,098 mountains and 121 trees) with `pk_s.dll` loaded, and, at Medium in the author's world, 140 of them loaded, 55 written, 85 unchanged and 0 refused. The log does not show how it looked on screen.
- Run online on 22 November 2026, on the same machine (Linux with Proton): the author played in their usual game install, on their own dedicated server, with Beryl 0.4.0 (with its optional module, View Distance Medium), two other mods, and Beryl not installed on the server. That build had an earlier version of the NPC camp rule and the tables of that time. The log shows Beryl's table ready, 187 models loaded in the main world, 0 refused, and no error line from Beryl.
- **The NPC camp rule is little tested.** Its first version ran in that online run with no error, but the author measured that it hid a camp's buildings at about 150 m from the camp's centre while some of its pieces stayed standing. The rule was rewritten later. It was checked outside the game with our own test scripts. In a rare case (if the game briefly cannot read the world while a camp goes away), its pieces could stay drawn a little longer; the rule never hides anything close to you.
- Seen on 29 November 2026, in the author's game log (Linux with Proton, online, a test build with the same camp rule, at the author's own settings, not the defaults): one NPC camp was seen at 148 m and was gone at 188 m, and the rule limited 70 of its pieces, among them door walls, with no error line from Beryl. The log shows that the rule acted. It does not show what was on screen, and one camp is a small sample.
- **Crash fix.** On the author's own dedicated server (Linux with Proton), 20 times in a row the author joined, stayed 75 seconds and went back to the title screen, with the fix in place and no crash. Without the fix, the same test crashed once in 20. This is a small test, not a proof. Long sessions, and other ways of changing world (teleports, fast travel), were not tested.
- **The mountain rule and the tree changes are the newest part.** They were checked in the tables, with outside-the-game test scripts, and only briefly in game. If you see something that looks wrong on a mountain or a tree, please tell us. For both, you can turn the close-up switch off from High up to get the full model back.
- Not looked at in game yet for trees: whether trees pick up new switch sizes after you change View Distance, without reloading; the cost of the first pass after loading a world; a tree that is struck or felled; how the change between two shapes looks; tree copies that the game places as ordinary objects; and far-away tree copies that the game forces to one shape, which Beryl leaves as the game does. Turning the tree switch on or off at High or above in a forest rebuilds every tree, and a short hitch is possible.
- Not seen in game: the new and changed tooltips in every language. They are in the same 17 game languages as before, written with AI help and not checked by native speakers, and whether each fits in its box was not looked at. The stone mill, the new plant versions, and the coal, sulfur, metal and beach rock versions have not been seen either. Mining was not tried. Earlier test builds, in a separate test install, were looked at in game for the crystal, which looked like the game's, and the stone rock, which looked a little smoother at about 14 m than the game's; we judged that acceptable. Those were not the final files. If you see something that looks wrong, please tell us.
- The stone mill costs a little more to draw than in the game between about 28 m and about 110 m at View Distance Medium (see "What it does"); how much that costs in frames per second is not measured. The decor rocks the game draws again have more faces than Beryl's did; that cost was not measured either.
- The NPC camp rule is off in single player and on a server. Hosted co-op (a game that hosts for friends) was not tried: from the code, the host would keep the game's behaviour and the guests would have the rule, but that was not checked.
- Not verified: Windows without Proton, any other machine, a dedicated server other than the author's, and Beryl installed on a server. Install Beryl in the game that draws the world; on a server it has not been tried.
- Known issue: at the default settings, seen from high above, some far-away shores can show a straight edge where the game draws a smooth beach. It probably comes from the light Low ground (Custom Terrain off); this is not verified yet.
- The .pak file contains modified copies of Palworld game files. Palworld and its game assets belong to their respective owners. Please follow [Pocketpair's mod guidelines](https://guideline.palworldgame.com/palworld-mod-guideline).

### Share your experience

We would love to hear how Beryl looks and feels on your machine, and a beta especially needs it. Leave a comment or report a bug on [Nexus Mods](https://www.nexusmods.com/palworld/mods/6089?tab=bugs), on [CurseForge](https://www.curseforge.com/palworld/lua-code-mods/beryl-lod-optimisation), or in this repository's [Issues](https://github.com/leloraxe/Beryl/issues) so we can investigate and improve it. For bugs, please include your game and UE4SS versions, your settings, whether `pk_s.dll` loaded (the `[Beryl] Mountain and tree thresholds` line in UE4SS.log), what you expected and the steps to reproduce.

Made with OpenAI Codex and Claude under LeLorax's direction. Unofficial Palworld mod. Free to use; reuploads, published modifications and reuse require permission.

Optional tip jar: [Ko-fi](https://ko-fi.com/lelorax36667). Beryl is free and stays free.
