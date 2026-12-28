# Beryl - LOD Optimisation: the full guide (0.5.2 Beta)

Download the mod from [Nexus Mods](https://www.nexusmods.com/palworld/mods/6089) or [CurseForge](https://www.curseforge.com/palworld/lua-code-mods/beryl-lod-optimisation). It is one download: it holds the one small compiled file, `pk_s.dll`, and its source code is in this repository ([pk_s.c](pk_s.c)). This page holds every detail: what changes, the settings, the speed figures, the limits and how it was tested.

![Beryl - LOD Optimisation](images/beryl-intro.webp)

*LOD optimisation for Palworld: choose how far, and how finely, the game draws its world.*

**Unofficial fan-made mod. Not affiliated with Pocketpair. Beta.**

Most models in Palworld have a list of simpler versions, their levels of detail (LODs), that the game swaps in as the model gets further away. Beryl keeps the game's own versions and adds lighter ones of its own between them, only where the change no longer shows. It covers the trees, the cliffs and mountains, some rocks, some plants, the stone mill, the terrain and the grass. Online, it also takes care of the pieces of NPC camps. It also gives you settings in the game's own Graphics menu to decide where those steps happen.

At the default settings, each of the game's own model versions appears exactly where the game shows it, with exceptions described below: the mountains and 64 tree models (both changed in 0.4.4; as of 0.5.1, 182 decor rocks follow the mountain rule too), the stone mill and, online, the pieces of NPC camps (both since 0.4.0), and the large terrain tiles and the top of one house (since 0.5.0). For speed, see "Performance".

**Tested on Palworld 1.1 (client build 27405241) with UE4SS for Palworld 4.0.0 (Git SHA 30afe5ff).** If you play 1.1 with Beryl 0.4.4 or older, update to this version (see "Other features in 0.5.2"). We checked the Graphics menu on Linux with Proton. NVIDIA hardware and native Windows remain unverified.

## How to install

![How to install Beryl: five steps, and where each file goes in your Palworld folder](images/install-beryl.png)

You need **Palworld 1.1 on Steam** and a free mod loader, **UE4SS for Palworld 4.0.0**. It is not in this download.

1. **Close Palworld.**
2. **Open your Palworld folder.** In Steam, right-click Palworld, then **Manage**, then **Browse local files**.
3. **Get UE4SS, once for all your mods.** Mods already work in your game? Skip this step. If not, download **UE4SS-Palworld.zip** from [UE4SS for Palworld 4.0.0](https://github.com/Okaetsu/RE-UE4SS/releases/tag/palworld-4.0.0), open `Pal` › `Binaries` › `Win64`, and unzip it there. You now see `dwmapi.dll` and a `ue4ss` folder.
4. **Drop the `Beryl` folder into `Pal` › `Binaries` › `Win64` › `ue4ss` › `Mods`.** Then put `Beryl_P.pak` in `Pal` › `Content` › `Paks` › `~mods` (make the `~mods` folder if it is not there).
5. **Start Palworld.** Settings › Graphics has **Reduce Close-Up Detail**: it works!

**Only ONE UE4SS.** Two loaders crash the game. We test with the UE4SS from step 3. If you use the Steam Workshop UE4SS instead, put the `Beryl` folder in `Mods` › `NativeMods` › `UE4SS` › `Mods`. `Beryl_P.pak` still goes in `~mods`. We have not tested that one yet.

**Server or friends?** Only your own game needs Beryl. A server does not.

**Updating from an older Beryl?** Delete the old files first and keep your `settings.ini`: see "Install" below.

**To remove it:** close Palworld and delete the `Beryl` folder and `Beryl_P.pak`. Then start Palworld and pick your Graphics levels again.

**Stuck?** Tell us on Nexus, CurseForge or GitHub: every report helps.

> **Update recommended if you use 0.3.1.** Since 0.4.0, Beryl fixes a crash. The game could crash a few seconds after you joined a world or a server again, after leaving one in the same game session. Beryl kept references to objects of the previous world and used them in the next one; it now lets them go when a world is left. 0.3.1 has the same code and can crash the same way. We found the crash with a 0.4.0 test build and did not run the test on 0.3.1 itself. See "Limits and testing" for what was tested.
>
> **Beta.** Beryl has been run on one machine only (Linux with Proton), and the parts that are newest (the changes made for Palworld 1.1 in the `.pak` file, the rocks that now follow the mountain rule, the new tree shapes, the Large Terrain Tiles row, the way Beryl applies its values right after a load, and the oil platform's whole-range loading) are the least tested. Read "Limits and testing" below before you install it.

## New in 0.5.2

- Beryl’s controls can disappear when a saved graphics choice is unavailable, even if the game hides that option. Beryl now keeps the game’s rows in place and puts its controls at the bottom of Graphics in that case. Look there if you use DLSS Frame Generation.
- The DLSS label and Beryl’s labels now keep their names when the menu rearranges the rows. This addresses labels that could read “None”.
- Your Beryl settings carry over from 0.5.1. The DLL and game assets are unchanged.

## Added in 0.5.1

- Ambient Occlusion is now in Graphics under Shadows. Light, the default, keeps soft shading in corners and under trees while skipping fine detail from individual objects. Choose Full for Palworld’s original shading.
- Beryl adds lighter shapes for 11 more decorative rocks and one type of bamboo.
- After you apply changes, the Graphics menu keeps Beryl’s rows visible as it fades out. This fixes a brief flash of the original rows.

## Other features in 0.5.2

- **Palworld 1.1.** Version 1.1 changed 120 of the models in Beryl's file (121 of those in the file of 0.4.4), mostly around the World Tree. 114 of them only changed their collision: they now carry 1.1's collision and keep Beryl's lighter shapes. 6 were reshaped by 1.1: three mountains get Beryl's extra shape again, cut from 1.1's shapes; two other mountains and an island cliff are left to the game, and Beryl only sets the two mountains' switch distances. 1.1 also changed about 100 game models that Beryl adjusts without replacing: Beryl's version check skips the ones whose number of shapes changed.
- A new row, "Large Terrain Tiles": the very large ground tiles of the desert, the coast and islands and the canyon can be drawn one or two steps lighter. By default it is one step lighter at View Distance Medium.
- Custom Terrain off now means the game's own ground detail.
- Beryl applies its values from the first frame after you arrive, return or fast travel, and the main parts of the oil platform appear and go away together.
- Rarely placed trees (boss arenas, dungeons, big trees and 98 tree models in all) are drawn by the game again. 64 tree models are under the tree switch, among them the yellow oak, which now reaches its far card.
- The three Norway spruces, four more trees (a bamboo, two coconut palms and a pink oak) and the two floating-island stalactite models get new shapes.
- 182 decor rocks follow the mountain rule; 25 of them get an in-between shape of Beryl's.
- The eight stone building pieces that you build with are the game's own again, and the floating top of one house now goes away with its walls.
- Beryl reads less while you play (not benched).
- The `.pak` file is about 246 MB instead of 301 MB. Settings backups: the last five are kept.

![What Beryl changes](images/page-1-changes.png)

## One download

The download holds everything: the `Beryl` folder and `Beryl_P.pak`, with a README, the install steps, the changelog and the licence. It also holds one small compiled file, `pk_s.dll` (8,704 bytes), inside the `Beryl` folder, and a `source` folder with its source code ([pk_s.c](pk_s.c)) and the script that builds it (`build_dll.sh`). The `source` folder is for reading: you do not install it. Both files are also in this repository.

`pk_s.dll` is the same file that 0.4.3 offered as an optional extra. There is no separate module any more. If you had it, there is nothing to remove: the folder you install replaces it.

What it does in 0.5.2: while the game runs, it writes into the game's memory, at each View Distance level, the on-screen sizes at which mountains and trees change shape. It writes nothing else in the game's memory. It talks with the scripts through two small text files in the `Beryl` folder: it reads its orders from `cmd.txt` and writes its answer to `res.txt`.

Why a compiled file? Beryl's scripts cannot write these sizes by themselves: UE4SS gives scripts no way to do it.

Without it (the file is missing, or an antivirus removed it), Beryl still runs and the menu looks the same. The close-up switches still work. But View Distance no longer moves the shape changes of mountains and trees as described below: they keep the sizes stored in the `.pak` file, and the 420 mountains (rocks included) drawn from the game's own file switch at the game's own sizes. `UE4SS.log` tells which case you are in: a line starting `[Beryl] Mountain and tree thresholds:` says either `1346 models (1282 mountains, 64 trees), DLL ready` or `off, PAK values kept`, followed by the reason.

Its SHA-256 is `0d8019f7d2175e28b89de984adf89f314a55c0add2792c5ddb0f531c74772e9f`. The source is there so that you can read it, build it yourself and compare.

## What it does

![Mountains up close: the full model and the lighter version](images/mountains-up-close.png)

- **One rule for the other trees, cliffs and rocks.** The game's own versions of a model are kept as they are: same shape, same switch distances (the mountains and the rocks that follow their rule, 64 tree models, the stone mill and the large terrain tiles, below, are the exceptions). Between two of them, Beryl adds at most one lighter version, made from the game's version before it. It comes in only where the change no longer shows. Since 0.3.1, the game's own versions are no longer brought in sooner.
- **Mountains (new rule in 0.4.4).** 1,100 mountain models follow one rule, among them the two floating-island stalactite models (since 0.5.0), and as of 0.5.1 182 decor rocks follow it too: 1,282 models in all. With "Reduce Close-Up Detail (Mountains)" on, a mountain usually shows three shapes: a lighter shape up close instead of the full model (usually the game's own, with about half the faces; for some, one of Beryl's own), an in-between shape, then the lightest. A few show one, two or four. At Very Low, most have two. The shape changes happen at fixed sizes, given as a share of the mountain's height on the screen, and View Distance sets them. 862 of them are drawn from Beryl's file; 420 are drawn from the game's own file (among them two mountains that Palworld 1.1 reshaped, and 157 rocks that already have an in-between shape of the game's), with the same rule applied to them.
- **Where the shape changes happen.** This table is for most mountains; some have their own sizes, for example where there is no in-between shape. A mountain changes to the in-between shape when it shrinks below the first size, and to the lightest below the second. With the switch off, which is possible from High, the full model is drawn until the third size, then the lighter shape up close takes over. At Very Low there is no in-between shape: the lighter shape goes straight to the lightest at 45 %.

| View Distance | In-between shape below | Lightest shape below | Switch off: full model until |
|---|---|---|---|
| Very Low | none (45 %, straight to the lightest) | n/a | locked on |
| Low | 54 % | 22 % | locked on |
| Medium | 50 % | 20 % | locked on |
| High | 46 % | 18 % | 92 % |
| Very High | 42 % | 16 % | 84 % |
| Epic | 38 % | 14 % | 76 % |
| Ultra | 34 % | 12 % | 68 % |

- **The lock.** At View Distance Very Low, Low and Medium, the close-up switches for mountains and for trees are always on: the row shows On and cannot be changed. From High up, you can turn them off to get the full models back. Your own choice is kept while the row is locked and comes back when you set View Distance to High or higher.
- **Trees (new switch in 0.4.4).** Beryl gives lighter versions to some tree models. 64 tree models follow "Reduce Close-Up Detail (Trees)", on by default. With it on, a tree shows a lighter shape of Beryl's up close instead of the game's full model; then a middle shape; then a light shape where the tree has one; then the game's flat picture, where the game has one, at its own size. That is four shapes at most. The first two shape changes happen at the same sizes as the mountains' (table above), and View Distance sets them. With the switch off (from High, with the same lock), the tree can show one more shape, five at most: the full model is drawn first, until the sizes of the last column of the table, then the lighter shape takes over. Since 0.5.0, 98 rarely placed tree models (the ones in boss arenas and dungeons, the big trees, and trees with fewer than 50 copies in the world) are drawn by the game again, and 58 of them used to follow the switch. They keep the game's own shapes and distances, and the general "Reduce Close-Up Detail" switch still caps them at the game's half. Since 0.5.0, the yellow "White Desktop Forest" oak, whose file never switched to its far card (it kept a shape of 880 faces to the end of the loaded area), follows the switch like its red twin and reaches its card at the twin's size; the game itself had never drawn that card. The other tree models are not under this tree switch either: like other models, they follow the general "Reduce Close-Up Detail" switch. Trunks and branches keep their shape: they are simplified with a small, bounded error and never turn into flat cards. Each Beryl version must keep the outline of the game's version it replaces; if it does not, a heavier one is used, or none.
- **Nine new light tree shapes (new in 0.4.4).** Nine common trees, six spruces and three yuccas, get a new light shape for far away. Since 0.5.0, the three Norway spruces (forests 1 to 3 and their snow twins) also get a new middle shape, remade from Beryl's near shape, and a new light shape. The small palm tree gets a fourth, far shape of 150 faces, after its three shapes of 1,002, 785 and 702 faces. Since 0.5.0, four more trees get a new light shape too: a bamboo, two coconut palms and a pink oak (11,142 copies in all). This palm is not one of the 64 trees: it keeps the game's full model up close and follows the general "Reduce Close-Up Detail" switch.
- **Cliffs and rocks.** Each lighter version starts only where it differs by 10 pixels or less from what the game shows, at Medium (mountains follow their own rule, above). Far away, new lighter versions stay within 2 % of the model's size and remove at least 30 % of the faces, or they are not added. Floating islands keep a round shape in the distance instead of turning into blocks.
- **Shading.** In 0.3.1, Beryl left out some of its lighter versions because their shading did not match the game's (a grassy top could show as bare grey rock). In 0.4.0, many of them came back with their shading corrected. The others stay left out: there, the version before is shown, most often the game's own.
- **Mining rocks.** 6 mining-rock models get 9 new lighter versions: the stone, the coal, metal and sulfur rocks, a beach rock and the crystal. The game's own versions of these models keep their shape and switch distances, and their collision is the game's own. Five other mining-rock models that were in the 0.3.1 file are given back to the game: they leave the `.pak` file, and the game reads its own.
- **Plants.** 27 plant models get 35 lighter versions, placed between the game's own versions, which keep their shape and switch distances: 13 bushes, 4 big-leaf plants (a heliconia, two monsteras and a small palm), 6 mushroom clusters, 3 tall grasses and a flower, and a fern. Example: one large grass patch, which the game draws with 368 triangles and then 183, keeps both and gets a 93-triangle version further out, from about 12 m at View Distance Medium.
- **Stone mill.** Besides the mountains, the rocks of their rule and the 64 trees, this is the one place where Beryl moves the game's own switch distances: two of the mill's thresholds are divided by 4. At View Distance Medium, its 901-triangle version now starts at about 110 m instead of about 28 m. Between those distances the mill is drawn with its 4,514-triangle version, about 3,600 triangles more per mill than in the game, so it costs a little more. At High and above the same change runs from about 55 m to about 220 m. These distances are calculated, for a 1960 x 1014 window; they are not measured, and the mill has not been looked at in game yet.
- **NPC camps (online only).** In the game, when the buildings of an NPC camp go away at a distance, some of its other pieces (doors, gate, tables, fountain, shelves, ladders) can stay standing on their own. On an online client, Beryl now hides these pieces from about 100 m once their camp is no longer around you, so that they go away with the buildings. While the game still has the camp loaded around you, a piece within 60 m of it keeps the game's own distance. Close to you, this rule never hides anything. Chests, boxes, storage, cages, coolers, the refrigerator and the altar are left out. The rule is off in single player and on a server. It concerns at most 491 objects in 35 camps, so it is about how the world looks, not about speed. It has been there since 0.4.0. Its log has been seen acting online once, but nobody has yet looked closely at what it does on screen (see "Limits and testing").
- **Smaller models.** Since 0.1.0, Beryl also gives lighter versions at a distance to some smaller models: rocky ground pieces and a few bushes and flowers (the eight stone building pieces that you build with are the game's own again since 0.5.0). They keep the versions they have had since 0.1.0, minus those still left out for their shading, sometimes several between two of the game's versions: the one rule above does not cover them yet.
- **Decor rocks.** In 0.4.4, 282 decor rock models went back to the game's own shapes, until they could be redone to the current standard: the author judged the lighter versions they had not good enough. As of 0.5.1, 182 of them follow the mountain rule (above): 157 keep the game's own shapes with the mountains' switch distances, and 25 get an in-between shape of Beryl's. The other 100 keep the game's own shapes and distances. How much this changes in frames per second was not measured.
- **Oil platform.** Since 0.1.0, the pieces placed on the oil platform (stairs, containers, lamps, the crane) disappear with the pillars that hold them. In the game, the pillars go away first at a distance and these pieces stay, floating over the ocean. Since 0.5.0, the platform's main parts also appear and go away together: Beryl sets the loading range of its part of the world from View Distance (about 609 m at Low, never more than about 1 km), so its cells come and go together, and the pieces are written right after a fast travel instead of one by one. Small pieces that the game itself draws only up close keep their short range.
- **A floating house top (new in 0.5.0).** On one house of the world, the roof and the upper walls stayed in view alone between about 100 m and 400 m, after the rest of the house had gone. Beryl now ends these 15 pieces with the walls, plus 13 to 16 m. The log says "House tops: N pieces aligned". Everywhere else, the game's own distances are kept.
- **Terrain.** The ground is drawn in tiles. By default, Custom Terrain is off and the ground keeps the game's own detail (0.4.4 used a lighter Low detail instead). Switch Custom Terrain on to choose with Terrain Detail how far the ground keeps its fine shape: the steps of Terrain Detail changed in 0.5.0. **Large Terrain Tiles (new in 0.5.0).** The desert, the coast and islands and the canyon are drawn with very large tiles. The game draws them in full detail far around you; this row (Game, 1 Step Lighter, 2 Steps Lighter) draws the nearby ones with less detail, never heavier than the game. With 2 steps, ground grass may show through rocks (seen at the canyon bridge). The row shows when Custom Terrain is on; with Custom Terrain off, its default applies: 1 step at View Distance Medium, the game's own elsewhere.
- **Grass.** Grass Distance is its own setting, separate from View Distance.
- **Settings in the game's own Graphics menu.** Beryl replaces the game's View Distance and Grass Details rows with its own View Distance and Grass Density rows, and adds Reduce Close-Up Detail, Reduce Close-Up Detail (Mountains), Reduce Close-Up Detail (Trees), Custom Terrain, Terrain Detail, Large Terrain Tiles, Grass Distance and Ambient Occlusion. View Distance has an Ultra step. Tooltips for the new rows, in 17 game languages; native speakers have not checked every translation.

Most buildings, most plants, and the far-away blocks of the world, are not changed by this version.

## The settings

![Beryl's rows in the game's Graphics menu](images/page-2-settings.png)

| Setting | What it does |
|---|---|
| **View Distance** | Moves the whole scale for objects and plants: how far they keep their detail. The ground follows Custom Terrain instead. Seven levels, Very Low to Ultra. Medium uses the game's own distance factor. Ultra keeps detail about three times further than Medium. It also moves where mountains and trees change shape (see "What it does"), and it is the only setting that does. It sets the two close-up locks: both are on at Very Low, Low and Medium. Ultra is heavy: for powerful graphics cards. |
| **Reduce Close-Up Detail** | Up close, uses the game's original intermediate models where they exist. Other models stay unchanged. Silhouettes or nearby details may change. Mountains and most trees have their own switches, below. Off by default. |
| **Reduce Close-Up Detail (Mountains)** | Up close, draws mountains and cliffs with a lighter version: the game's own for most, one of Beryl's shapes for some. Looks almost the same; silhouettes may change slightly. On by default. Locked on at View Distance Very Low, Low and Medium; from High, turn it off to get the full model back. |
| **Reduce Close-Up Detail (Trees)** | Up close, most trees show Beryl's lighter shape instead of the game's full model. On by default. Locked on at View Distance Very Low, Low and Medium; from High, turn it off to get the full model back. |
| **Custom Terrain** | Unlocks Terrain Detail and Large Terrain Tiles. When off, the ground keeps the game's own detail; Large Terrain Tiles use their default. Off by default. |
| **Terrain Detail** | Shown only when Custom Terrain is on. How far the ground keeps its fine shape. Higher looks better in the distance and costs more. Starts at Medium. |
| **Large Terrain Tiles** | Shown only when Custom Terrain is on. How much lighter the very large ground tiles of the desert, the coast and islands and the canyon are drawn near you: Game, 1 Step Lighter or 2 Steps Lighter. Never heavier than the game. Default: 1 step at View Distance Medium, Game at the other levels. |
| **Grass Density** | Replaces the game's Grass Details row: how much grass is drawn, with more steps. It starts at the game's own Grass Details level. |
| **Grass Distance** | A separate setting for how far ground grass is drawn around you. Six levels. Default: Medium. |
| **Ambient Occlusion** | Light is the default. Choose Full for the game’s original shading around objects. |

Before going back to 0.5.0, restore your previous settings.ini. If the file contains ambient_occlusion, 0.5.0 falls back to defaults.

Your choices are saved in a small `settings.ini` file in the mod's folder. The two optional extra settings of 0.4.0 are gone: lines of them left in `settings.ini` are ignored. So is the Detail Distance line of 0.4.3: a `settings.ini` saved by 0.4.3 keeps working, and its Detail Distance choice is dropped. If you turned a close-up switch off, Beryl remembers it, and it takes effect again from High. Going back to an older version: 0.4.3 does not read a `settings.ini` saved by 0.4.4 or 0.5.0 and starts on its default settings; 0.4.4 reads one saved by 0.5.0, unless it holds a Large Terrain Tiles choice, and then it starts on its default settings too.

At View Distance Very Low and Low, distant objects can disappear sooner than
with the game's own settings.

A change of View Distance, of the terrain settings or of a close-up switch reaches the objects around you in small steps, over 12 to 38 seconds in the author's game (measured on 0.4.4). Objects get their new values one after the other during that time. When you load a world, arrive, return or fast travel, Beryl instead applies its values from the first frame, while the cell is still hidden.

## The game and Beryl, side by side

Same place, same camera, Medium preset, taken with 0.4.3. Left: the game. Right: Beryl 0.4.3 as installed. More scenes in the [images folder](images/).

![Pines below the volcano: the game on the left, Beryl on the right](images/side-by-side-pines-below-the-volcano.jpg)

![Canyon bridge: the game on the left, Beryl on the right](images/side-by-side-canyon-bridge.jpg)

## Side by side, in motion

In motion: the game without mods on the left, an early test build of 0.5.0 on the right (14 December 2026, Palworld 1.0.5, Medium), same place and same camera path, a 16-second loop.

### View from the sky

![View from the sky, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-view-from-the-sky.webp)

### On the ground

![On the ground, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-on-the-ground.webp)

### Cliffs

![Cliffs, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-cliffs.webp)

### Under the trees

![Under the trees, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-under-the-trees.webp)

### Grassy plain

![Grassy plain, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-grassy-plain.webp)

### Pines below the volcano

![Pines below the volcano, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-pines-below-the-volcano.webp)

### Lava fields

![Lava fields, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-lava-fields.webp)

### Snowy valley

![Snowy valley, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-snowy-valley.webp)

### Desert

![Desert, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-desert.webp)

### Coast and islands

![Coast and islands, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-coast-and-islands.webp)

### Canyon bridge

![Canyon bridge, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-canyon-bridge.webp)

### Waterfall cliffs

![Waterfall cliffs, in motion: the game on the left, an early 0.5.0 build on the right](images/in-motion-waterfall-cliffs.webp)

## Performance

**No speed figure is claimed for 0.5.2 as a whole: it has not been benchmarked yet.** The mountain rule, the tree switch, the smaller file and the changes made for Palworld 1.1 have no figure of their own, and nothing here comes from a Steam Deck. The bench machine is a Ryzen 7 8700G with Radeon 780M integrated graphics, with Linux and Proton.

**Night of 14 December 2026, on Palworld 1.0.5:** at Medium, in a new world with no other mod, on the 12 views of the bench (geometric mean), 0.4.4 as published gave **+3.75 %** against the game without mods, and an early test build of 0.5.0 (with the rarely placed trees given back and the game's own ground; without Large Terrain Tiles and the changes made for Palworld 1.1) gave **+3.54 %**. That night the bench machine had its RAM at 5200 MHz. These are figures of those builds, not of the 0.5.2 files as shipped.

Parts measured on their own, at Medium, on that machine, with the part switched on against switched off:

- Large Terrain Tiles, one step lighter: +6.0 %, +6.3 % and +4.4 % on three views (the desert, the coast and islands, the canyon bridge), one 30-second reading per view, 14 December 2026, on a test build of this row.
- The game's own ground detail (Custom Terrain off, the 0.5.0 default) against a close copy of the light Low ground of 0.4.4: it costs up to about 1 % on four views, and 0.12 % on average (14 December 2026).
- In 0.4.4: the small palm tree's far shape, **+2.2 %** at a view of a palm grove on the beach, **+0.3 %** at a second view (4 December 2026); the new light spruce shapes, **+0.2 %** in a forest, within the noise of the bench (5 December 2026).

These are not figures of the 0.5.2 files as shipped, and all of them were measured on Palworld 1.0.5, before 1.1. The bench's own noise is up to about 1 %.

For comparison only, this is 0.4.3, which had a different mountain rule and no tree switch, so these figures do not carry over to 0.5.0. They were measured on 2 December 2026 at Medium, in a new world with no other mod, on the same machine: 0.4.3 as installed (its default ground included, with its optional Detail Distance extra) against the game without Beryl, the mean of a run just before and a run just after. Each figure is the change in frames per second for one view.

| View (0.4.3) | Without Beryl | With 0.4.3 | Change |
|---|---|---|---|
| Sky | 49.52 | 50.91 | **+2.81 %** |
| Ground | 50.22 | 51.54 | **+2.63 %** |
| Cliffs | 48.47 | 49.72 | **+2.59 %** |
| Under the trees | 37.26 | 37.98 | **+1.95 %** |

On the 12 views of those 0.4.3 runs, across the map, the change goes from +1.3 % to +3.5 %. The picture shows them all.

![Frames per second of 0.4.3, view by view](images/page-4-speed.png)

Results on your machine may differ: please tell us what you see.

## What you need

- **Palworld 1.1**, on a PC (client build 27405241). Beryl 0.5.2 is made for 1.1; older game versions were not tried with it.
- **UE4SS for Palworld**, version 4.0.0 (Git SHA **30afe5ff**), installed separately. It is not included.
  - [UE4SS for Palworld 4.0.0 on GitHub](https://github.com/Okaetsu/RE-UE4SS/releases/tag/palworld-4.0.0) (download `UE4SS-Palworld.zip`)
  - [UE4SS for Palworld on Nexus Mods](https://www.nexusmods.com/palworld/mods/2237)
  - [UE4SS for Palworld on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3625223587) (an older UE4SS build, not tested with this version)
  - Use ONE copy of UE4SS. Do not install the Workshop copy and a hand-made copy together: two loaders can crash the game.
  - No change to UE4SS settings is needed. Other UE4SS builds are not tested.
- About 250 MB of free disk space once installed, and about 750 MB while you download and unpack.
- Do not use mods on Pocketpair's official servers: the publisher does not allow it.

## What is in the download

- `Beryl` folder: the mod's 32 Lua scripts (in `Scripts`), `enabled.txt`, and `pk_s.dll` (8,704 bytes, see "One download").
- `Beryl_P.pak` (245,632,538 bytes, about 246 MB; it was about 301 MB in 0.4.4 and about 431 MB in 0.4.3), for `Pal/Content/Paks/~mods`: the tree, cliff, mountain, rock, plant, stone mill and grass models.
- `README.md`, `INSTALL.txt`, `CHANGELOG.md` and `LICENSE.txt`.
- `source` folder: the source code of `pk_s.dll` (`pk_s.c`) and the script that builds it (`build_dll.sh`). It is not part of the install.

The `.pak` file contains modified copies of Palworld game files. No UE4SS files are included.

## Install

Short version. The full steps, with update and removal, are in `INSTALL.txt` (in the download). All paths below are inside the Palworld game folder.

1. Close Palworld. Install UE4SS for Palworld if you do not have it. Use only one copy of UE4SS: never the Workshop copy and a hand-made copy together.
2. Copy the `Beryl` folder into your UE4SS `Mods` folder. Leave `pk_s.dll` where it is, next to `enabled.txt`.
   - Installed by hand: `Pal/Binaries/Win64/ue4ss/Mods/`
   - Installed through the game's Workshop: `Mods/NativeMods/UE4SS/Mods/`
3. Copy `Beryl_P.pak` into `Pal/Content/Paks/~mods/` (create the folder if it is missing). Do not rename it.
4. Start Palworld and open the Graphics settings. To check that `pk_s.dll` loaded, open `UE4SS.log` in your UE4SS folder and look for the `[Beryl] Mountain and tree thresholds:` line (see "One download").

Coming from an earlier version (0.1.0 to 0.5.1)? Close the game, copy `settings.ini` out of the old `Beryl` folder, delete the old `Beryl` folder and the old `Beryl_P.pak`, install the new files as in steps 2 and 3, then put `settings.ini` back into the new `Beryl` folder. A `settings.ini` from 0.4.3 or 0.4.4 keeps working, except that the Detail Distance choice of 0.4.3 is ignored. If you had the optional module of 0.4.3, there is nothing else to remove: the same `pk_s.dll` is in this download.

## Limits and testing

- **Beta.** Run in the game on **one machine** only, on Linux with Proton. The runs and looks in game described below were made on Palworld 1.0.5, with test builds and the UE4SS of that time. On Palworld 1.1 (client build 27405241) with UE4SS for Palworld 4.0.0 (Git SHA 30afe5ff), we tested the Graphics menu on AMD hardware with a simulated unavailable Frame Generation choice. Native Windows is **not verified**. Other game or UE4SS versions are not verified.
- The mod does not check the game version. Palworld 1.1 showed why this matters: it changed 121 of the models in the `.pak` file of 0.4.4, and that file, made for 1.0.5, puts the old copies back (older versions were not compared): it puts the collision of 1.0.5 back on 114 of them and, for two of them, may read data of the wrong size when the model loads (a possible crash, not seen in game). Beryl 0.5.1 is the version made for 1.1. After the next game update, look for a Beryl version that names it. Until there is one, the safe choice is to remove Beryl completely (see "Removing Beryl completely" in `INSTALL.txt` (in the download)); if the game fails to start after an update, remove the `.pak` file first. A game update that changes the mountain files can also make `pk_s.dll` refuse to write (see below).
- **Another mod that replaces models.** If another mod replaces the same files as Beryl's `.pak` file, for example a stone mill, which one wins has not been studied. `pk_s.dll` writes the shape sizes of a model only if the model in memory is Beryl's own or the game's own. A model that another mod replaced is left exactly as that mod made it, and the log counts it ("refused"). On Palworld 1.1, one mountain (an island cliff) changed its sizes, so Beryl leaves it to the game: the log counts it as refused whenever it is loaded, even with no other mod. That is expected and harmless. If four mountains or more are refused in one pass and none is accepted, Beryl takes it that these are not its files: it puts back what it wrote and switches the writing off until the game restarts, for mountains and trees alike (the log says `off, PAK values kept`). A refused tree never counts toward those four: a mod that replaces trees cannot switch the mountain sizes off. None of this has been seen in game, and no mod that replaces trees was tried.
- **`pk_s.dll` is the newest part.** If it is missing, removed by an antivirus, or cannot write (for example after a game update), Beryl keeps working with the sizes stored in the `.pak` file, as described in "One download". The menu says nothing; only `UE4SS.log` does. This fallback has been tested outside the game with our own test scripts, not seen in game.
- Run online on 22 November 2026, on the same machine (Linux with Proton), with a 0.4.0 test build: the author played in their usual game install, on their own dedicated server, with Beryl, two other mods, and Beryl not installed on the server. That build had the same `.pak` file and tables as 0.4.0 and an earlier version of the NPC camp rule. The log shows Beryl's table ready, 0 models refused, and no error line from Beryl.
- **The NPC camp rule is little tested.** Its first version ran in that online run with no error, but the author measured that it hid a camp's buildings at about 150 m from the camp's centre while some of its pieces stayed standing. The rule was rewritten for 0.4.0. It was checked outside the game with our own test scripts. In a rare case (if the game briefly cannot read the world while a camp goes away), its pieces could stay drawn a little longer; the rule never hides anything close to you.
- Seen on 29 November 2026, in the author's game log (Linux with Proton, online, a test build with the same camp rule and the same .pak file, at the author's own settings, not the defaults): one NPC camp was seen at 148 m and was gone at 188 m, and the rule limited 70 of its pieces, among them door walls, with no error line from Beryl. The log shows that the rule acted. It does not show what was on screen, and one camp is a small sample.
- **Crash fix.** On the author's own dedicated server (Linux with Proton), 20 times in a row the author joined, stayed 75 seconds and went back to the title screen, with the fix in place and no crash. Without the fix, the same test crashed once in 20. This is a small test, not a proof. Long sessions, and other ways of changing world (teleports, fast travel), were not tested.
- **The changes made for Palworld 1.1 were checked against the 1.1 files with our own tools, not looked at in game.** For the 114 models with 1.1's collision, the collision and the data before the shapes were compared with the files of 1.1, byte by byte (except one number that follows Beryl's own list of shapes), and Beryl's shapes and switch sizes with Beryl's earlier files. The extra data files of 1.1 for these models were checked for size and headers only, not for content. How they look in game, and how their collision plays, was not looked at, nor were the three mountains whose extra shape was cut again from 1.1 and the two left to the game. The oil platform, Large Terrain Tiles and the way Beryl applies its values right after a load were looked at in the author's game on test builds made after 0.4.4 (13 and 14 December 2026, on Palworld 1.0.5), not on this version. The mountain rule, the tree switch and the nine light tree shapes (0.4.4) were checked in the tables and with our own test scripts and have been looked at briefly in game. If you see something that looks wrong on a mountain, a tree or a rock, please tell us: a model whose lighter version looks bad up close can be given back its full version.
- Not looked at in game yet: the two new floating-island stalactite shapes, the 25 new rock shapes and the yellow oak's far card (whose look the game never showed before); the four new light tree shapes on this version (they were seen on a 0.4.4 test build); the tooltips of the new and changed rows in every language (whether they fit in the bubble); whether trees already standing around you take the new sizes after a View Distance change, without reloading the world; the first moments after a change; a tree that is struck or felled; the fade between shapes; trees that the game places as ordinary objects; and a pause that may happen when you turn the tree switch on or off in a forest at High or above, because every tree is rebuilt. Far-away tree copies that the game forces to one shape keep the game's shape. Where the game draws decor rocks, and where 182 of them now follow the mountain rule, the speed was not looked at.
- Not seen in game: the stone mill, the new plant versions, and the coal, sulfur, metal and beach rock versions. Mining was not tried. Earlier test builds, in a separate test install, were looked at in game for the crystal, which looked like the game's, and the stone rock, which looked a little smoother at about 14 m than the game's; we judged that acceptable. Those were not the final files. If you see something that looks wrong, please tell us.
- The stone mill costs a little more to draw than in the game between about 28 m and about 110 m at View Distance Medium (see "What it does"); how much that costs in frames per second is not measured.
- The NPC camp rule is off in single player and on a server. Hosted co-op (a game that hosts for friends) was not tried: from the code, the host would keep the game's behaviour and the guests would have the rule, but that was not checked.
- Not verified: Windows without Proton, any other machine, Beryl with `pk_s.dll` removed or refused, a dedicated server other than the author's, and Beryl installed on a server. Install Beryl in the game that draws the world; on a server it has not been tried.
- Known issue in 0.4.4: at the default settings, seen from high above, some far-away shores could show a straight edge where the game draws a smooth beach. It probably came from the light Low ground, which 0.5.0 no longer uses by default (Custom Terrain off now keeps the game's own detail); whether the edge is gone was not checked.
- The mod only changes what your own game draws. Multiplayer setups other than the author's are not verified.

## Share your experience

We would love to hear how Beryl looks and feels on your machine, and a beta especially needs it. Leave a
comment, share your experience or screenshots, or report a bug so we can
investigate and improve it, on the page where you found Beryl, or as an issue in this repository. For bugs, please include your game and UE4SS
versions, your settings, whether `pk_s.dll` loaded (the log line says so), what you expected and
the steps to reproduce. Remove personal information before sharing logs.

- Bugs: [the Bugs tab of the Nexus Mods page](https://www.nexusmods.com/palworld/mods/6089?tab=bugs)
- Comments and ideas: [the Posts tab of the Nexus Mods page](https://www.nexusmods.com/palworld/mods/6089?tab=posts)
- Comments on CurseForge: [the comments of the CurseForge page](https://www.curseforge.com/palworld/lua-code-mods/beryl-lod-optimisation)
- GitHub issues: [the issues of this repository](https://github.com/leloraxe/Beryl/issues)
- Optional tip jar: [Ko-fi](https://ko-fi.com/lelorax36667). Beryl is free and stays free.

## Credits and permissions

Made with OpenAI Codex and Claude under LeLorax's direction. Unofficial Palworld mod. Free to use; reuploads, published modifications and reuse require permission.

No AI service runs inside the mod. Beryl is not affiliated with Pocketpair.
Palworld and its game assets belong to their respective owners. Please follow
[Pocketpair's mod guidelines](https://guideline.palworldgame.com/palworld-mod-guideline).
All rights reserved: see [LICENSE.txt](LICENSE.txt).
