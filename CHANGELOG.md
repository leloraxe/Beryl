# Changelog

The full history of Beryl - LOD Optimisation. The downloads carry the last two versions only.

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

- Bugs: the Bugs tab of the Nexus Mods page, https://www.nexusmods.com/palworld/mods/6089?tab=bugs
- Comments and ideas: the Posts tab of the Nexus Mods page, https://www.nexusmods.com/palworld/mods/6089?tab=posts
