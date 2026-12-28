# Beryl helper: pk_s.dll

![Beryl - LOD Optimisation](images/beryl-intro.webp)

**Looking for the mod?** The full guide to Beryl - LOD Optimisation (what it changes, the settings, the speed figures, the limits) is in [GUIDE.md](GUIDE.md). The download is on the [Nexus Mods](https://www.nexusmods.com/palworld/mods/6089) and [CurseForge](https://www.curseforge.com/palworld/lua-code-mods/beryl-lod-optimisation) pages.

This is the source code of the one compiled file inside **Beryl - LOD Optimisation**, an unofficial fan-made mod for Palworld. Everything else in the mod is plain Lua and a .pak file. The download holds `pk_s.dll` next to its source code (the `source` folder: `pk_s.c` and `build_dll.sh`), so you can read it, build it and compare it.

## Beryl 0.5.2

- Beryl’s controls can disappear when a saved graphics choice is unavailable, even if the game hides that option. Beryl now keeps the game’s rows in place and puts its controls at the bottom of Graphics in that case. Look there if you use DLSS Frame Generation.
- The DLSS label and Beryl’s labels now keep their names when the menu rearranges the rows. This addresses labels that could read “None”.
- Your Beryl settings carry over from 0.5.1. The DLL and game assets are unchanged.

[Download the complete mod](https://github.com/leloraxe/Beryl/releases/tag/v0.5.2-beta) · [Update instructions](GUIDE.md)

## What the DLL does

Beryl's Lua code cannot write a model's level-of-detail thresholds by itself: UE4SS gives Lua no way to do it. `pk_s.dll` does that one job. In 0.5.2, Beryl asks it to write, at each View Distance level, the switch sizes of 1,346 models (1,282 mountains and rocks, 64 trees): the on-screen sizes at which they change shape. In 0.4.4 it did the same job for the mountains and trees of that version.

- It reads `cmd.txt` and answers in `res.txt`. Both files sit in the mod's own folder, next to the DLL.
- For each order, it checks that the memory it is given is readable and holds the expected old values, then writes the new thresholds. If the old values do not match, it writes nothing.
- It imports eight functions from `kernel32.dll` and nothing else: file read and write, memory query and allocation. No network, no registry, no process or thread creation, no other library.
- If it cannot write, or if the file is missing, Beryl keeps the values in its .pak file, writes one line about it in `UE4SS.log`, and the rest of the mod keeps working. When it works, that line reads `[Beryl] Mountain and tree thresholds: 1346 models (1282 mountains, 64 trees), DLL ready`.

The whole source is one file of 60 lines: [pk_s.c](pk_s.c). It is the same file as in 0.4.4 and as the optional module of 0.4.3. Beryl 0.5.1 updates the list of models in Lua and keeps the same DLL.

**Tested on Palworld 1.1 (client build 27199634) with UE4SS for Palworld 4.0.0 (Git SHA 30afe5ff).** See "Limits and testing" in [GUIDE.md](GUIDE.md) for what was run.

## Build it yourself

You need LLVM: `clang`, `lld-link` and `llvm-dlltool`.

```bash
./build_dll.sh
```

The build is reproducible (`/brepro`): the same source gives the same bytes. The file shipped in Beryl 0.5.2 Beta is 8,704 bytes, with this SHA-256:

```
0d8019f7d2175e28b89de984adf89f314a55c0add2792c5ddb0f531c74772e9f
```

Build it, run `sha256sum pk_s.dll`, and compare.

## Comments and bugs

We would love to hear how Beryl works on your machine. Leave a comment, share your experience or report a bug so we can investigate and improve it:

- Nexus Mods: https://www.nexusmods.com/palworld/mods/6089 (Posts and Bugs tabs)
- CurseForge: https://www.curseforge.com/palworld/lua-code-mods/beryl-lod-optimisation
- GitHub: this repository's [Issues](https://github.com/leloraxe/Beryl/issues)

## Credits and license

Made with OpenAI Codex and Claude under LeLorax's direction. All rights reserved; see [LICENSE.txt](LICENSE.txt).
