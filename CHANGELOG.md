# Changelog

The full history of Beryl - LOD Optimisation. The downloads carry the last five versions only.

## 0.5.2-beta - Missing Graphics controls and labels

- Beryl’s controls can disappear when a saved graphics choice is unavailable, even if the game hides that option. Beryl now keeps the game’s rows in place and puts its controls at the bottom of Graphics in that case. Look there if you use DLSS Frame Generation.
- The DLSS label and Beryl’s labels now keep their names when the menu rearranges the rows. This addresses labels that could read “None”.
- Your Beryl settings carry over from 0.5.1. The DLL and game assets are unchanged.

Tested on Palworld 1.1 (client build 27405241) with UE4SS for Palworld 4.0.0 (Git SHA 30afe5ff). We checked the title-screen menu, Apply and reopening on Linux with Proton and an AMD GPU. We simulated an unavailable Frame Generation choice inside the game. Native Windows, NVIDIA hardware and dedicated server play remain unverified for this update.

- Coming from an earlier version (0.1.0 to 0.5.1): same folder and same file names, the `Beryl` folder and `Beryl_P.pak`. Close the game, copy `settings.ini` out of the old `Beryl` folder, delete the old `Beryl` folder and the old `Beryl_P.pak`, install the new files, and put `settings.ini` back (see "Updating Beryl" in `INSTALL.txt`).

## 0.5.1-beta - Ambient Occlusion, rocks, bamboo and the Graphics menu

- Ambient Occlusion is now in Graphics under Shadows. Light, the default, keeps soft shading in corners and under trees while skipping fine detail from individual objects. Choose Full for Palworld’s original shading.
- Beryl adds lighter shapes for 11 more decorative rocks and one type of bamboo.
- After you apply changes, the Graphics menu keeps Beryl’s rows visible as it fades out. This fixes a brief flash of the original rows.

Tested on Palworld 1.1 (client build 27199634) with UE4SS for Palworld 4.0.0 (Git SHA 30afe5ff). We checked the menu on Linux with Proton. Native Windows and the overall frame rate change remain unverified.

- Coming from an earlier version (0.1.0 to 0.5.0): same folder and same file names, the `Beryl` folder and `Beryl_P.pak`. Close the game, copy `settings.ini` out of the old `Beryl` folder, delete the old `Beryl` folder and the old `Beryl_P.pak`, install the new files, and put `settings.ini` back (see "Updating Beryl" in `INSTALL.txt`).
- Before going back to 0.5.0, restore your previous settings.ini. If the file contains ambient_occlusion, 0.5.0 falls back to defaults.

## 0.5.0-beta - Palworld 1.1, a ground that keeps the game's detail, Beryl at the first frame of a load (December 2026)

0.5.0 replaces 0.4.4-beta, the version published before it. This entry covers everything since 0.4.4-beta.

Tested on Palworld 1.1 (client build 27199634) with UE4SS for Palworld 4.0.0 (Git SHA 30afe5ff). On 1.1, this version was loaded into a saved game world and played for two minutes, with no error from Beryl and the log line that says the DLL works (16 December 2026); the parts looked at closely in a game world were seen on test builds on Palworld 1.0.5.

Beta is our choice of word for a version that has been run on one machine only (Linux with Proton), and whose newest parts are the least tested. In this version these are the changes made for Palworld 1.1 in the `.pak` file, the rocks that now follow the mountain rule, the new tree shapes, the Large Terrain Tiles row, the way Beryl applies its values right after a load, and the oil platform's whole-range loading. It does not promise more than that: read "Known issues and limits" below.

**Palworld 1.1**

- **1.1 changed 120 of the models in Beryl's file, mostly around the World Tree.** 114 of them only changed their collision: they now carry 1.1's collision and keep Beryl's lighter shapes. 6 were reshaped by 1.1. 5 of those are mountains. For three of them (Cliff Formation 2, a stone cliff rock and a crystal cluster), Beryl's extra shape is cut again from 1.1's shapes, and they are back in Beryl's file. The other two (the cliffs of a boss arena) are drawn from the game's file, and Beryl only sets their switch distances. The sixth, an island cliff with 3 copies, is not a mountain and is simply the game's.
- **1.1 also changed about 100 game models that Beryl adjusts without replacing.** Beryl's version check compares the number of shapes of a model with what it expects and skips the ones that differ (28 models). Most of the others have a single shape, so there is nothing to lighten (59), and 9 keep the same number of shapes. One mountain served by the game, an island cliff, changed its switch sizes in 1.1: `pk_s.dll` refuses to write it, which leaves the game's own sizes (the log counts it as refused; that is expected).
- **Beryl 0.4.4 and older were made for 1.0.5.** On 1.1, the `.pak` file of 0.4.4 puts back the old copies of 121 models (one more than above: a tree that 0.5.0 leaves to the game; older versions were not compared): it puts the collision of 1.0.5 back on 114 of them, and for two of them it may read data of the wrong size when the model loads (a possible crash; not seen in game). Update to 0.5.0.

**Changed**

- **Beryl decides from the first frame after a load.** After you enter a world, return to it or fast travel, Beryl now applies its values while the new cell is still hidden, instead of correcting the game afterwards. It catches up in bursts during a load, reads each piece once, raises the game's streaming budgets behind the loading screen, and starts with the oil platform. In the author's game, on test builds, one load's catch-up pass took 4,327 ms before this change and 306 ms after it (one reading each); part of the work now happens earlier, while the cell is hidden, so this is not the whole cost of a load.
- **The main parts of the oil platform appear and go away together.** Beryl sets the loading range of the platform's part of the world from View Distance (about 609 m at Low, never more than about 1 km), so its cells come and go together, and its big pieces are written right after a fast travel. The pylons standing in the water take the range of the legs. At Low, on a test build, the platform was shown whole at 593 m from its cell and gone whole at 618 m. Small pieces that the game itself draws only up close keep their short range.
- **Very Low and Low: the range cut goes through the game's own View Distance scale.** It used to be written on every piece after it appeared; the cut now applies as the models load.
- **The far copies of the walls of player bases keep the game's range.** They end where the game's Building Drawing Distance ends, times the game's View Distance scale, instead of being cut shorter at Very Low and Low.
- **Custom Terrain off now keeps the game's own ground detail.** 0.4.4 used a lighter Low detail instead. The author's bench shows a cost of up to about 1 % on four views and 0.12 % on average against a close copy of the light ground (14 December 2026, on Palworld 1.0.5): switch Custom Terrain on and choose a lower Terrain Detail if you want that speed back. With Custom Terrain on, the steps of Terrain Detail changed. The tooltip of Custom Terrain is rewritten in every language.
- **Rarely placed trees are drawn by the game again.** 98 tree models (the ones in boss arenas and dungeons, the big trees, and trees with fewer than 50 copies in the world) went back to the game: 58 of them were under the tree switch, which now covers 64 tree models (with the yellow oak, below). We measured Beryl's shapes against the game's for 35 open-world trees and for the big trees: most were worse or the same. The ones in boss arenas and dungeons went back to the game without a comparison. The general "Reduce Close-Up Detail" switch still caps them at the game's half. The `.pak` file is about 46 MB smaller for this.
- **The three Norway spruces (forests 1 to 3 and their snow twins) get new middle and light shapes.** The middle shape is remade from Beryl's near shape. Computed on the model, this draws about 12 % more spruce faces than before; it was not benched.
- **The floating-island stalactites follow the mountain rule.** 2 models (1,033 copies in all) show the game's half up close, an in-between shape of Beryl's, then the lightest, with the sizes of the mountains. The in-between shapes have 1,078 and 2,003 faces. We computed about 2.7 million faces fewer than 0.4.4 in the census of the world (about 1.8 million from the mountain rule and 0.9 million from the in-between shapes); this was not benched. These two shapes have not been looked at in a game yet.
- **171 decor rocks follow the mountain rule.** They now work like mountains, under "Reduce Close-Up Detail (Mountains)": up close the game's half instead of the full model, then an in-between shape, then the lightest, at the mountains' sizes. 157 of them already have an in-between shape in the game: they stay the game's own files, and Beryl only sets their switch distances. 14 have none: they get an in-between shape of Beryl's (half or 65 % of the faces of the game's half), in Beryl's file. Rocks with only two shapes in the game are left as they were. Not benched; the 14 new shapes were measured with our tools, not looked at in a game.
- **Four more trees get a light shape for far away.** A bamboo, two coconut palms and a pink oak (11,142 copies in all) get a new light shape between their middle shape and the far card, like the spruces and yuccas of 0.4.4. The author saw these shapes in game on a 0.4.4 test build, with other switch sizes; not on this version, and not benched.
- **The yellow oak reaches its far card.** One oak (the yellow "White Desktop Forest" oak, 1,971 copies) never switched to its far card, because its file closes it: it kept a shape of 880 faces to the end of the loaded area. Beryl now opens the card at the size its red twin uses, and the yellow oak follows the tree switch like its twin. The game itself had never drawn this card: tell us if it looks wrong. Without `pk_s.dll`, the oak stays as in the game.
- **The eight stone building pieces that you build with are the game's own again.** Beryl's file no longer replaces them.
- **A floating house top.** On one house of the world, the roof and the upper walls stayed in view alone between about 100 m and 400 m, after the rest of the house had gone. Beryl now ends these 15 pieces with the walls (plus 13 to 16 m). The log says "House tops: N pieces aligned". Palworld 1.1 did not change this house.
- **Beryl reads less while you play.** A model's name is kept by its address while the game's model registry is live, instead of being read at each visit; and two tables of model data are merged into one smaller table, so the `Scripts` folder is about 0.7 MB smaller. Neither change was benched.
- **The `.pak` file is smaller: 243,686,408 bytes (about 244 MB), against about 301 MB in 0.4.4.** About 46 MB less comes from the rarely placed trees given back to the game, and about 15 MB less with the 1.1 update (the 6 models it reshaped, left to the game at first, and the new collision of 114 models); the new shapes of this version (14 rocks, four trees and three mountains), less the eight stone pieces given back, add about 3 MB.
- **Settings backups:** Beryl keeps the last five copies of `settings.ini` (`.previous`, then `.previous.1` to `.previous.4`) instead of an ever longer pile.

**Added**

- **A new row, "Large Terrain Tiles".** The desert, the coast and islands and the canyon are drawn with very large ground tiles that the game draws in full detail far around you. The row (Game, 1 Step Lighter, 2 Steps Lighter) draws the nearby ones with less detail, never heavier than the game. Default: 1 step lighter at View Distance Medium, the game's own at the other levels. The row shows when Custom Terrain is on; with Custom Terrain off, the default applies and a stored choice is kept for later. Measured on a test build at Medium, on Palworld 1.0.5, one 30-second reading per view: +6.0 %, +6.3 % and +4.4 % on three views (14 December 2026). With 2 steps, ground grass may show through rocks on the canyon bridge. Its tooltips are in the same game languages as before, written with AI help and not checked by native speakers.
- **Read-only log lines.** `UE4SS.log` now carries a "Base probe" line (it counts what an online client holds around a base, and changes nothing), platform and fast-travel lines, and lines about what Beryl applied while a world loads and the loading screen is up. The line about new components also counts the trees, and a model that `pk_s.dll` refuses is named once. They are there to help with bug reports.
- Small fixes: a camp piece waiting while the game cannot read the world is retried one second later; the "probe N of 7 hooks" line counts the hooks of the session.

**Not changed**

- `pk_s.dll` is the same file as in 0.4.4 and 0.4.3 (8,704 bytes). The NPC camp rule, the stone mill, the plants, the mining rocks and the grass rows are as in 0.4.4. The mountain rule is the one of 0.4.4, and the tables of View Distance sizes are the same: it now covers 1,271 models, 1,100 mountains (1,098 in 0.4.4; the two new ones are the stalactite models) and the 171 rocks above, 851 of them drawn from Beryl's file and 420 from the game's own.

**Speed**

We have not measured 0.5.0 as a whole. No overall figure is claimed. The parts measured on their own are in the "Performance" section of [GUIDE.md](GUIDE.md#performance). Results on your machine may differ: please tell us what you see.

**Good to know**

- Coming from an earlier version (0.1.0 to 0.4.4): same folder and same file names, the `Beryl` folder and `Beryl_P.pak`. Close the game, copy `settings.ini` out of the old `Beryl` folder, delete the old `Beryl` folder and the old `Beryl_P.pak`, install the new files, and put `settings.ini` back (see "Updating Beryl" in `INSTALL.txt`).
- A `settings.ini` from 0.4.3 or 0.4.4 keeps working. Going back to 0.4.4 with a `settings.ini` that holds a Large Terrain Tiles choice makes 0.4.4 start on its defaults.
- Use one copy of UE4SS only: never the Workshop copy and a hand-made copy together.
- The log line that says the DLL works is now "Mountain and tree thresholds: 1335 models (1271 mountains, 64 trees), DLL ready".

**Known issues and limits**

- The changes made for Palworld 1.1 were checked with our own tools: for the 114 models, the collision and the data before the shapes against the files of 1.1, byte by byte, and Beryl's shapes against Beryl's earlier files; the extra data files of 1.1 were checked for size and headers only. What they look like in game, how their collision plays, and the five mountains left to the game, were not looked at.
- The oil platform, Large Terrain Tiles and the first-frame loading were looked at in the author's game on test builds made after 0.4.4, on Palworld 1.0.5; not on this version, and not on 1.1. On 1.1, this version was loaded into a saved game world and played for two minutes, with no error from Beryl and the log line that says the DLL works (16 December 2026).
- The new shapes of this version (three mountains cut again from 1.1, 14 rocks, four trees) and the yellow oak's far card were checked with our own tools, not looked at in a game.
- The limits of 0.4.4 below still apply, among them the NPC camp rule, which is little tested, and the fact that the mod does not check the game version: after the next game update, look for a Beryl version that names it, or remove Beryl completely (see "Removing Beryl completely" in `INSTALL.txt`).
- Hosted co-op, Windows without Proton and any other machine are not tried.

## 0.4.4-beta - one download, mountains and trees follow View Distance (December 2026)

0.4.4 replaces 0.4.3-beta, the version published before it. This entry covers everything since 0.4.3-beta.

Beta is our choice of word for a version that has been run on one machine only (Linux with Proton), and whose newest parts are the least tested. In this version these are the mountain rule by View Distance, the tree switch and the tree shape changes, the nine new light tree shapes, and `pk_s.dll` inside the main download. It does not promise more than that: read "Known issues and limits" below.

**Changed**

- **One download, with `pk_s.dll` inside.** The download now holds the `Beryl` folder (with `pk_s.dll` next to `enabled.txt`), `Beryl_P.pak`, and a `source` folder with the source code of `pk_s.dll`. The separate module of 0.4.3 is gone. `pk_s.dll` is a small compiled file (8,704 bytes), the same file as the 0.4.3 module. In 0.4.4, at each View Distance level, it writes the on-screen sizes at which 1,098 mountains and 121 trees change shape. Without it (an antivirus removed it, or the file is missing), Beryl still runs, the menu looks the same and the close-up switches still work. But View Distance no longer moves the shape changes of mountains and trees as described below: the trees and the mountains in Beryl's `.pak` file keep the sizes cooked in it, and the 261 mountains drawn from the game's own file (see "Removed") switch at the game's own sizes. `UE4SS.log` tells which case you are in: a line "Mountain and tree thresholds: ... DLL ready" means the file works, a line "Mountain and tree thresholds: off, PAK values kept (...)" means the sizes are not written, with the reason in brackets.
- **Mountains follow a new rule, set by View Distance. It replaces the 60 % and 70 % steps of 0.4.3.** Sizes below are the share of the screen height a mountain fills. With "Reduce Close-Up Detail (Mountains)" on (the default), 1,017 of the 1,098 mountains that follow the rule show three shapes from Medium up: the lighter shape up close (the game's own for most, one of Beryl's for some), an in-between shape, then the lightest. For most mountains, the in-between shape comes in at 50 % at Medium and the lightest at 20 %; from Low to Ultra, the in-between shape comes in at 54, 50, 46, 42, 38 and 34 %, and the lightest at 22, 20, 18, 16, 14 and 12 %. At Very Low, most mountains show two shapes: the lighter one, then the lightest at 45 %. The other mountains show one (8 of them), two (44) or four (29) shapes at Medium and above.
- **Mountains and trees: the "on" switch is locked below High.** At View Distance Very Low, Low and Medium, "Reduce Close-Up Detail (Mountains)" and "Reduce Close-Up Detail (Trees)" are locked on: the row shows on and a click is undone. From High, you can turn either off to get the game's full model back up close. For most mountains and trees, the full model then stays in front until the mountain or tree fills 92 % of the screen height at High, 84 % at Very High, 76 % at Epic and 68 % at Ultra. Your own choice is kept while the row is locked and comes back when you set View Distance to High or above. At the default settings (Medium), both are on.
- "Reduce Close-Up Detail" (off by default) has a new tooltip. It still does not touch mountains, and it no longer touches the 121 trees of the tree switch. It still works on every other model, including the small palm tree and the trees outside those 121.
- The new and changed tooltips of the three "Reduce Close-Up Detail" rows are in the same game languages as before. They were written with AI help and have not been checked by native speakers.
- **Changing View Distance stutters less.** After a change of View Distance, of the terrain settings or of a close-up switch, Beryl gives each object around you its new values in small steps spread over time. A step is now about 4 ms, with a pause of at least 10 ms before the next; it was about 20 ms, with a pause of 30 ms. In the author's game the longest step fell from 21-30 ms to 5-17 ms. The work is the same, so it takes longer to reach every object: 12 to 38 seconds in that game, against 11 to 14 before. Objects get their new values one after the other during that time. The same small steps run when you enter a world, apart from a few longer ones while Beryl first looks at what is around you (up to about 35 ms in the author's game).

**Added**

- **A new setting, "Reduce Close-Up Detail (Trees)", on by default.** It covers 121 of the 177 tree models, which are 94 % of the tree copies in the world. Up close, these trees show a lighter shape of Beryl's in place of the game's full model. With the switch on, a tree shows at most four shapes: that near shape, a middle shape (at 50 % of the screen height at Medium), a light shape where the tree has one (at 20 % at Medium), and last the game's own far shape. The sizes for the other levels are the same as for mountains. At Very Low there is the near shape, then the lightest at 45 %. The other 56 tree models are not under the switch.
- **Nine trees get a new light shape**: six spruces and three yuccas. It sits between their middle shape and the game's far shape.
- **The small palm tree gets a far shape of 150 faces**, after its shapes of 1,002, 785 and 702 faces. This palm is not under the tree switch: it keeps the game's full model up close and follows "Reduce Close-Up Detail".
- **In-between shapes for mountains.** 27 mountains that went straight from the game's lighter shape to the lightest now have an in-between shape. In 0.4.3, 45 mountains whose lighter shape was much cruder kept their full model; in 0.4.4 only 2 do. The others show a lighter shape of Beryl's up close (132 mountains stop at a shape of Beryl's, against 50 in 0.4.3).

**Removed**

- **The "Detail Distance" row, and with it the separate module that carried it.** View Distance is now the only setting that moves where mountains and trees change shape. The models Detail Distance used to move (bushes, buildings, rocks and the trees outside the 121) now keep the sizes they have in the `.pak` file, the ones of Detail Distance Medium (the models given back to the game, below, use the game's own); View Distance still moves them through the game's own scale, as before. If you used another Detail Distance level than Medium, that choice is gone.
- **Decor rocks: 282 models are no longer lightened.** The game draws its own shapes for them until they are redone. We judged them not up to the current standard. Far away, the game's shapes for these rocks have more faces than Beryl's had; we did not measure what this does to the frames per second where they are drawn.
- **261 mountains and 287 other models are now drawn from the game's own files** (282 of the 287 are the decor rocks above). The 261 mountains show three shapes that are all the game's own, so Beryl's copy added nothing (for 29 of them, Beryl's far shape saved fewer than 100 faces and was dropped). 558 mountains also lost shapes of Beryl's that were never drawn. The 261 mountains still follow the rule above: `pk_s.dll` writes their sizes at every level.
- **The `.pak` file is smaller: 300,914,353 bytes (about 301 MB), against about 431 MB in 0.4.3.** The models above account for the difference.

**Speed**

We have not measured 0.4.4 as a whole. No overall figure is claimed.

Two parts of 0.4.4 were measured on their own, on the 0.4.3 files plus that part, at Medium, on a Ryzen 7 8700G with Radeon 780M integrated graphics (Linux with Proton), in one game session, with the part switched on and off in turn:

- The small palm tree's far shape: +2.2 % at a palm grove and +0.3 % at a second view (4 December 2026). Its far shape is the one 0.4.4 ships; its switch size in the 0.4.4 `.pak` file was not checked against that run.
- The new light spruce shapes: +0.2 % in a forest, within the noise of the bench (5 December 2026). These were measured at other switch sizes than the ones shipped.

The mountain rule, the tree switch, the smaller file and the decor rocks given back to the game have no figure. No figure comes from a Steam Deck. For 0.4.3 as a whole, measured on 2 December 2026, the gains were +1.3 % to +3.5 % over twelve views (see the 0.4.3 entry below); they do not carry over to 0.4.4. Results on your machine may differ: please tell us what you see.

**Not changed**

- `pk_s.dll` is the same file as in 0.4.3. The NPC camp rule, the stone mill, the plants, the mining rocks, and the Custom Terrain, Terrain Detail, Grass Distance and Grass Density rows (labels and tooltips included) are as in 0.4.3.

**Good to know**

- Coming from an earlier version (0.1.0 to 0.4.3): same folder and same file names, the `Beryl` folder and `Beryl_P.pak`. Close the game, copy `settings.ini` out of the old `Beryl` folder, delete the old `Beryl` folder and the old `Beryl_P.pak`, install the new files, and put `settings.ini` back (see "Updating Beryl" in `INSTALL.txt`). If you had the Detail Distance module, there is nothing to remove separately: the same `pk_s.dll` is in this download.
- A `settings.ini` from 0.4.3 keeps working, and its old Detail Distance line is ignored. Going back to 0.4.3 with a `settings.ini` saved by 0.4.4 starts 0.4.3 on its defaults.
- If another mod replaces the same models: a model that another mod replaced is left exactly as that mod made it, and the log counts it as "refused". If at least four mountains are refused in one pass and no change at all is accepted, Beryl takes this to mean the files are not the ones it expects (another mod's mountains, or a game update). It then puts back what it wrote and switches the writing off until the game restarts, for mountains and trees alike; the log says so. A replaced tree never causes this.
- On 9 December 2026, in the author's game (Linux with Proton), a test build one step before this version started with the log line "Mountain and tree thresholds: 1219 models (1098 mountains, 121 trees), DLL ready". With the test build before that one, in the author's world at Medium, the log counted 140 of the 1219 models loaded, 55 written, 85 unchanged and 0 refused.

**Known issues and limits**

- The new mountain rule, the tree switch and the new tree shapes were checked in Beryl's tables and with our own test scripts. They have been looked at in game very little so far. If you see something that looks wrong on a mountain or a tree, please tell us.
- Not looked at in game: whether the new tooltip sentences fit their bubble in every language; the new lines in `UE4SS.log` other than the ones quoted above; whether trees already in the world pick up new sizes after a View Distance change without leaving the world; the cost of the first time `pk_s.dll` writes the sizes; a tree being struck or felled; the fade between shapes; trees far away whose shape the game forces, which keep the game's shape; and turning the tree switch off or on at High in a forest, which may cause a short hitch.
- The rule covers 1,098 of the 1,144 mountain models Beryl lists. We did not look at what the other 46 show.
- Another mod that replaces models: we have not tried one. A replaced tree model is left alone; the four-mountain case above has never been seen in game.
- The game without `pk_s.dll` was not tried in 0.4.4.
- The limits of 0.4.0 below still apply, among them the NPC camp rule, which is little tested, and the fact that the mod does not check the game version: after a game update, remove Beryl completely (see "Removing Beryl completely" in `INSTALL.txt`) until a Beryl version names the new game version.
- Hosted co-op, Windows without Proton and any other machine are not tried.

## 0.4.3-beta - mountains: a lighter shape up close, steps at Medium, one rule with the module (December 2026)

0.4.3 replaces 0.4.0-beta, the version published before it. This entry covers everything since 0.4.0-beta. A 0.4.1 and a 0.4.2 were prepared but never released: their changes are in this version.

Beta is our choice of word for a version that has been run on one machine only (Linux with Proton), and whose newest parts are the least tested. It does not promise more than that: read "Known issues and limits" below.

**Changed**

- **Mountains up close: a new setting, "Reduce Close-Up Detail (Mountains)", on by default.** Up close, 1,027 mountains are drawn with a lighter version instead of the full one: the game's own lighter version for 977 of them (half the faces for most), and for 50 of them one of Beryl's own shapes, between the full and the game's lighter version. 45 mountains whose lighter version is much cruder (6 times fewer faces or more) keep their full version. As you walk toward a mountain, there is one shape change less, and the first one comes later. On our test machine this did not change the frames per second (the difference was within the noise): it is a change in looks. Turn it off and mountains are drawn up close as before.
- "Reduce Close-Up Detail" (off by default) no longer touches mountains: they have their own row.
- Mountains at Medium: each shape takes over at 70 % of the on-screen size of the one before it (1, then 0.70, 0.49, 0.343 and so on, at most 8 shapes). At each step, Beryl picks the lightest shape, the game's or its own, that stays within 10 pixels of what the game shows and keeps the shading right (checked on the normals). The game's own far-away mountain shapes can therefore switch sooner, later or be skipped: this is the second place, after the stone mill, where Beryl moves the game's own switch distances. On the two bench views (sky and ground), mountains at Medium are drawn with 75 % and 69 % fewer faces than in the game (calculated from the shapes and their switch points).
- **With the optional Detail Distance module, mountains follow one rule.** At Medium, the steps start when the mountain fills 60 % of the screen height (70 % without the module); after that, each switch comes at 70 % of the one before (0.60, 0.42, 0.294 and so on). The shapes are the same; each one now starts within about 12 pixels of what the game shows, instead of 10 (calculated, not measured). Detail Distance moves the 60 % by 5 % per level: Very Low 70 %, Low 65 %, Medium 60 %, High 55 %, Very High 50 %, Epic 45 %. For mountains, Detail Distance now moves where the steps start instead of the space between them. Without the module, mountains keep the steps cooked in the `.pak` file (1, 0.70, 0.49 and so on).

**Added**

- 44 new mountain shapes fill steps where no existing shape qualified.

**Removed**

- The two optional extra settings of 0.4.0 (lines you could add to `settings.ini`). Lines of them left in `settings.ini` by 0.4.0 are ignored.
- 57 models that were byte for byte the same as the game's own are no longer in the `.pak` file: the game loads its own copy, which is identical. This alone makes the `.pak` file 24.7 MB smaller.

**Speed**

Beryl as installed against the game without Beryl, at Medium, in a new world with no other mod, on a Ryzen 7 8700G with Radeon 780M integrated graphics (Linux with Proton). Frames per second, one figure per view:

| Sky | Ground | Cliffs | Under the trees |
|---|---|---|---|
| **+2.8 %** | **+2.6 %** | **+2.6 %** | **+1.9 %** |

Eight more views, picked across the map by the author: grassy plain +2.3 %, pines below the volcano +3.5 %, lava fields +1.7 %, snowy valley +2.3 %, desert +1.6 %, coast and islands +2.0 %, canyon bridge +2.9 %, waterfall cliffs +1.3 %. "As installed" includes Beryl's default ground and the Detail Distance module. The two runs without Beryl differ by up to 0.3 %. The 60 % rule of the module alone, against the steps cooked in the `.pak` file, in one game session: sky +0.2 %, ground +0.4 %, cliffs +1.0 %.

No overall figure is claimed. Results on your machine may differ: please tell us what you see.

**Not changed**

- The optional Detail Distance module (`pk_s.dll` and its source code) is the same file as in 0.4.0: the module of 0.4.0 works with 0.4.3. Trees, and the rest of the menu and its settings, are as in 0.4.0.

**Good to know**

- Coming from 0.2.0, 0.3.0, 0.3.1 or 0.4.0: same folder and same file names, the `Beryl` folder and `Beryl_P.pak`. Replace them together and keep your `settings.ini` (see "Updating Beryl" in `INSTALL.txt`). The old `Beryl` folder held `pk_s.dll` up to 0.3.1: if you use the module, put `pk_s.dll` into the new `Beryl` folder.
- The `.pak` file is about 431 MB (about 475 MB in 0.4.0).

**Known issues and limits**

- The mountain steps were checked with measurements, side-by-side pictures and test runs in the game. The lighter shape up close and the 60 % rule were played in game by the author, briefly, on one machine; the 60 % rule also ran in our bench. If you see something that looks wrong on a mountain, please tell us: a mountain whose lighter version looks bad up close can be given back its full version.
- The limits of 0.4.0 below still apply, among them the NPC camp rule, which is little tested.

## 0.4.0-beta - crash fix, shading fixed, mining rocks, plants, the stone mill and NPC camps (29 November 2026)

0.4.0 replaces 0.3.1-alpha, the version published before it. This entry covers everything since 0.3.1-alpha. A 0.3.2 was prepared but never released: its one change, the shading fix, is in this version.

Beta is our choice of word for a version that has been run on one machine only (Linux with Proton), and whose new parts (the NPC camp rule, the stone mill, the mining rocks and the plants) are the least tested. It does not promise more than that: read "Known issues and limits" below.

**Fixed**

- **A crash after joining a world again.** The game could crash a few seconds after you joined a world or a server again, after leaving one in the same game session. Beryl kept references to objects of the previous world and used them in the next one; it now lets them go when a world is left. 0.3.1 has the same code and can crash the same way. We found the crash with a 0.4.0 test build and did not run the test on 0.3.1 itself. If you use 0.3.1, we recommend this update. On the author's own dedicated server (Linux with Proton), 20 times in a row the author joined, stayed 75 seconds and went back to the title screen, with the fix in place and no crash. Without the fix, the same test crashed once in 20. This is a small test, not a proof. Long sessions, and other ways of changing world (teleports, fast travel), were not tested.

**Changed**

- Shading. In 0.3.1, Beryl left out 1,612 of its lighter versions because their shading did not match the game's (a grassy top could show as bare grey rock). In 0.4.0, 429 of them, in 368 models, are back with their shading corrected: the directions their shading uses were recomputed ahead of time, from the shape of their faces. 71 of them needed a light correction (only the points that were far off), and 358 a full one (every point). The other 1,183 stay left out, as in 0.3.1: there, the version before is shown, most often the game's own.
- Stone mill. Two of its thresholds are divided by 4, so its 901-triangle version comes in later: at about 110 m instead of about 28 m at View Distance Medium (about 55 m to about 220 m at High and above). In between, the mill is drawn with its 4,514-triangle version, about 3,600 triangles more per mill than in the game. It costs a little more to draw there. The distances are calculated, for a 1960 x 1014 window; they are not measured, and the mill has not been looked at in game yet. The mill is the one model whose game versions Beryl moves.

**Added**

- Mining rocks: 6 models get 9 new lighter versions (the stone, the coal, metal and sulfur rocks, a beach rock and the crystal). The game's own versions of these models keep their shape and switch distances, and their collision is the game's own. 5 other mining-rock models that were in the 0.3.1 file are given back to the game: they leave the `.pak` file, and the game reads its own.
- Plants: 27 models get 35 lighter versions, placed between the game's own versions, which keep their shape and switch distances: 13 bushes, 4 big-leaf plants, 6 mushroom clusters, 3 tall grasses and a flower, and a fern.
- NPC camps, online only: in the game, when the buildings of a camp go away at a distance, some of its other pieces (doors, gate, tables, fountain, shelves, ladders) can stay standing on their own. On an online client, Beryl now hides these pieces from about 100 m once their camp is no longer around you, so that they go away with the buildings. While the game still has the camp loaded around you, a piece within 60 m of it keeps the game's own distance, and close to you this rule never hides anything. Chests, boxes, storage, cages, coolers, the refrigerator and the altar are left out. The rule is off in single player and on a server. It concerns at most 491 objects in 35 camps: it is about how the world looks, not about speed. It is new: its log has been seen acting online once (see below), and what it looks like on screen has not been checked.

**Not changed**

- The optional Detail Distance module (`pk_s.dll` and its source code) is the same file as in 0.3.1. Trees, the menu and its settings, and the switch distances of every other model are the same as in 0.3.1. The game's own versions of a model are still kept as they are, apart from the stone mill.

**Good to know**

- Coming from 0.2.0, 0.3.0 or 0.3.1: same folder and same file names, the `Beryl` folder and `Beryl_P.pak`. Replace them together and keep your `settings.ini` (see "Updating Beryl" in `INSTALL.txt`). The old `Beryl` folder held `pk_s.dll`: if you use the module, put `pk_s.dll` back into the new `Beryl` folder.
- The `.pak` file is about 475 MB (about 470 MB in 0.3.1).
- Run online on 22 November 2026, on one machine (Linux with Proton): the author played in their usual game install, on their own dedicated server, with the main mod, the Detail Distance module (View Distance Medium, Detail Distance Medium) and two other mods, Beryl not installed on the server. That build had the same `.pak` file as 0.4.0 and an earlier version of the NPC camp rule. The log shows Beryl's table ready for 1,707 models, 0 refused, and no error line from Beryl.
- Speed: see "Performance" in the README. No overall figure is claimed.
- Most buildings, most plants, and the far-away blocks of the world, are not changed yet.

**Known issues and limits**

- The NPC camp rule is little tested. Its first version ran online with no error, but the author measured that it hid a camp's buildings at about 150 m from the camp's centre while some of its pieces stayed standing; it was rewritten for this version, and checked outside the game with our own test scripts.
- Seen on 29 November 2026, in the author's game log (Linux with Proton, online, a test build with the same camp rule and the same .pak file, at the author's own settings, not the defaults): one NPC camp was seen at 148 m and was gone at 188 m, and the rule limited 70 of its pieces, among them door walls, with no error line from Beryl. The log shows that the rule acted. It does not show what was on screen, and one camp is a small sample.
- The crash fix: on the author's own dedicated server (Linux with Proton), 20 times in a row the author joined, stayed 75 seconds and went back to the title screen, with the fix in place and no crash. Without the fix, the same test crashed once in 20. This is a small test, not a proof. Long sessions, and other ways of changing world (teleports, fast travel), were not tested.
- Not seen in game: the stone mill, the new plant versions, and the coal, sulfur, metal and beach rock versions. Mining was not tried.
- Hosted co-op, Windows without Proton, any other machine, the game without the module, a dedicated server other than the author's, and Beryl installed on a server: not tried.
- Other mods that replace the same files (the stone mill, plants, rocks) can conflict. Which one wins has not been studied.
- Known issue, from 0.3.1: seen from high above at the default settings, some far-away shores can show a straight edge where the game draws a smooth beach. It probably comes from the light Low ground (Custom Terrain off); this is not verified yet.
- The mod does not check the game version. After any game update, remove Beryl completely (see "Removing Beryl completely" in `INSTALL.txt`) until a Beryl version names the new game version.
- Same test setup as before: Linux with Proton, Palworld v1.0.5.102999, UE4SS Experimental (Palworld) 2281fa31.

## 0.3.1-alpha - one rule (16 November 2026)

This entry covers everything since 0.2.0-alpha. 0.3.1 replaces 0.3.0-alpha, released earlier the same day. What it takes back from 0.3.0 comes first.

**Taken back from 0.3.0**

- The very light far versions made by hand for five trees with big leaves (a palm, two banana trees and two African palms) are removed. These trees keep the game's own far version again.
- The game's own versions of cliffs and mountains no longer come in sooner: they keep the game's own switch distances.
- The `.pak` file is about 470 MB instead of about 600 MB (511 MB in 0.2.0): it is compressed in bigger blocks.

**Added**

- Lighter trees at a distance: 176 of the 177 tree models get lighter versions (40 in 0.2.0). The other one has a single version in the game and stays as it is. Between two of the game's own versions of a tree, Beryl adds at most one lighter version, made from the game's version before it, so the tree keeps its look. For trees that the game turns into a flat picture far away, one more light version usually comes before the picture. Trees without a flat picture keep the game's last version to the end.
- 114 more rock models: scree, ground stones, crystals, lava rocks and pillars.
- **Ultra**, a seventh step of View Distance, above Epic: objects and trees keep their detail about three times further than at Medium. It shows mostly on trees. Far-away mountains are the game's own far-away blocks, which Ultra does not change. Heavy: for powerful graphics cards.

**Changed**

- One rule for trees, cliffs, mountains and the new rocks. The game's own versions of a model are kept as they are: same shape, same switch distances. Between two of them, Beryl adds at most one lighter version of its own, made from the game's version before it, and it comes in only where the change no longer shows. At the default settings (View Distance Medium, Detail Distance Medium), each of the game's own model versions appears exactly where the game shows it. In 0.2.0 and 0.3.0, the game's own versions of cliffs and mountains came in sooner: they no longer do.
- Cliffs, mountains and rocks: each lighter version starts only where it differs by 10 pixels or less from what the game shows, at Medium. Far away, new lighter versions stay within 2 % of the model's size and remove at least 30 % of the faces, or they are not added. About a third of these models keep a far version from earlier Beryl versions. Floating islands keep a round shape in the distance instead of turning into blocks.
- Shading: Beryl leaves out 1,612 of its lighter versions, in 969 cliff, mountain and rock models, smaller models included, because their shading did not match the game's (a grassy top could show as bare grey rock). There, the version before is shown, most often the game's own. 309 of these models now show only the game's own versions.
- Trees: trunks and branches are simplified with a small, bounded error (2 % of the tree's size) and never turn into flat cards. Each Beryl version must keep the outline of the game's version it replaces; if it does not, a heavier one is used, or none. The tree versions of 0.2.0 are replaced. A review of all 177 trees, picture by picture, found 28 visible defects before release; all are fixed.
- Detail Distance is now an optional module, a separate download: `pk_s.dll` and its source code. The main download has no compiled code. Without the module, the Detail Distance row is hidden and every model steps down as at Detail Distance Medium, built into the `.pak` file; all the other settings work, Ultra included. With the module (`pk_s.dll` in the `Beryl` folder), the row comes back with its six levels.
- Why: `pk_s.dll` is compiled code, and the automatic scan of Nexus Mods quarantined the Beryl downloads that carried it (0.1.0, 0.2.0 and 0.3.0). So it is now a separate, optional download, and the main download has none.
- Beryl no longer changes two models: the game draws them as before.

**Fixed**

- Some far-away pieces that the game draws as part of its far-away blocks showed a different version than in the game (in 0.2.0: 285 copies of 28 models; for example, a cliff of 4,536 faces shown with 88). Beryl now sends each of them to the version the game shows. Checked outside the game on every such piece we have listed in the world; not yet seen in game.

**Correction**

- Since 0.1.0, Beryl has also given lighter versions at a distance to about 350 smaller models: decor rocks, rocky ground pieces, 12 stone building pieces, a few mining rocks, and a few bushes and flowers. They keep the versions they have had since 0.1.0, minus those left out for their shading, sometimes several between two of the game's versions: the one rule above does not cover them yet. The notes of 0.1.0 and 0.2.0 said that buildings and mining nodes were not changed: that was wrong.
- 0.3.0 said that every tree model (177) had lighter versions. One of them has a single version in the game and never had any.
- Since 0.1.0, Beryl also makes the pieces placed on the oil platform (stairs, containers, lamps, the crane) disappear with the pillars that hold them, instead of floating over the ocean after the pillars are gone. The earlier notes did not say so.

**Good to know**

- Coming from 0.2.0 or 0.3.0: same folder and same file names, the `Beryl` folder and `Beryl_P.pak`. Replace them together and keep your `settings.ini` (see "Updating Beryl" in `INSTALL.txt`). The old `Beryl` folder held `pk_s.dll`: install the module to keep Detail Distance.
- If you pick Ultra and later go back to 0.2.0 or an older Beryl, your settings return to their defaults.
- At the default settings, Beryl 0.3.1 runs at about the same speed as the game (see "Performance" in the README). The small gains listed for 0.1.0 to 0.3.0 do not apply to this version. No overall figure is claimed yet.
- Most buildings, bushes and plants, and the far-away blocks of the world, are not changed yet.
- Same test setup and same limits as before: one machine, Linux with Proton, Palworld v1.0.5.102999, UE4SS Experimental (Palworld) 2281fa31.

## 0.3.0-alpha - all the trees (16 November 2026)

**Added**

- Lighter trees at a distance for the other 137 tree models: every tree model in the world (177) now has them.
- **Ultra**, a new step of View Distance above Epic: models keep their detail about three times further than at Medium, mostly visible on trees. Mountains far away are the game's own far-away blocks, which Ultra does not change. Heavy: for powerful graphics cards.
- A very light far version (about 20 faces: a crossed trunk and a few big leaves) for 5 tree models with big leaves that the game never turns into a flat picture: a palm, two banana trees and two African palms. It only appears when the tree is small on screen.

**Changed**

- Trees: a new, lighter recipe. Between two of the game's own versions of a tree, Beryl now adds only one lighter version, made from the game's previous version, so the tree keeps its look. It replaces the trees of 0.2.0 too. Trunks and branches keep their shape when simplified. Nearby pines may look a little fuller. Close to you, the game's full tree is kept. Trees that the game never turns into a flat picture keep the game's own far version.
- Cliffs and mountains: each lighter version now starts only where it no longer shows on screen, and the lightest far versions are kept only when they keep the shape. About 200 cliffs that turned too rough too close now keep their detail further away, and floating islands stay round in the distance instead of turning into blocks.

**Good to know**

- Same folder and same file names as before. Replace the `Beryl` folder and `Beryl_P.pak` together (see "Updating Beryl" in `INSTALL.txt`); your `settings.ini` can be kept. If you pick Ultra and later go back to an older Beryl, your settings return to their defaults.
- The `.pak` file is about 600 MB (about 90 MB more than 0.2.0).
- Correction: since 0.1.0, Beryl has also given lighter versions at a distance to about 350 smaller models from the same files (decor rocks, rocky ground pieces, 12 stone building pieces, some mining rocks and a few bushes and flowers). The notes of 0.1.0 and 0.2.0 said buildings and mining nodes were not changed: that was wrong.
- Most buildings, bushes and plants, and the far-away blocks of the world, are not changed yet.
- Same test setup and same limits as before: one machine, Linux with Proton, Palworld v1.0.5.102999, UE4SS Experimental (Palworld) 2281fa31.

## 0.2.0-alpha - trees (15 November 2026)

**Added**

- Lighter trees at a distance, for the 40 tree models with the most copies in the world. The lighter versions are made from the game's own close-up tree, so the tree keeps its look. Close to you, the game's full tree is kept.

**Good to know**

- Same folder and same file names as 0.1.0-alpha. Replace the `Beryl` folder and `Beryl_P.pak` together (see "Updating Beryl" in `INSTALL.txt`); your `settings.ini` can be kept.
- The `.pak` file is about 21 MB bigger.
- The other trees, buildings, mining nodes and the far-away blocks of the world are not changed yet.
- Same test setup and same limits as 0.1.0-alpha: one machine, Linux with Proton, Palworld v1.0.5.102999, UE4SS Experimental (Palworld) 2281fa31.

## 0.1.0-alpha - first public version (14 November 2026)

First public release of Beryl. Unofficial fan-made mod.

**Added**

- Settings in the game's Graphics menu. Beryl replaces the game's View Distance and Grass Details rows with its own View Distance and Grass Density rows, and adds Detail Distance, Reduce Close-Up Detail, Custom Terrain, Terrain Detail and Grass Distance, with tooltips in 17 languages. Grass Density has more steps.
- Lighter cliffs and mountains at a distance: the game's own lighter models come in sooner, and even lighter ones are added for the far distance. Close to you, the game's full models are kept.
- Terrain settings: how far the ground keeps its fine shape.
- Grass Distance, a setting of its own, separate from View Distance.

**Not in this version**

- Trees, buildings, mining nodes and the far-away blocks of the world are not changed yet.

**Good to know**

- Alpha. Tested on one machine, on Linux with Proton, with Palworld v1.0.5.102999 and UE4SS Experimental (Palworld) 2281fa31. Native Windows is not verified.
- Small frame-rate gains measured on one machine are listed in the README. No
  overall figure is claimed yet.
- The mod does not check the game version. Steam updates Palworld on its own. After any game update, remove Beryl completely (see "Removing Beryl completely" in `INSTALL.txt`) until a Beryl version names the new game version.
- Requires UE4SS Experimental (Palworld), installed separately. Do not use on official servers.

We would love to hear how it goes. Leave a comment, share your experience or
report a bug so we can investigate and improve Beryl:

- Nexus Mods: https://www.nexusmods.com/palworld/mods/6089 (Posts and Bugs tabs)
- CurseForge: the Comments section of https://www.curseforge.com/palworld/lua-code-mods/beryl-lod-optimisation
- GitHub: https://github.com/leloraxe/Beryl/issues

Made with OpenAI Codex and Claude under LeLorax's direction.
