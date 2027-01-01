# HD textures and other mods

Use packs made for **2 Ship 2 Harkinian**, with an `.o2r` or compatible `.otr` archive. Texture packs for SoH/Ocarina, GLideN64, Recomp/RT64 or PNG folders cannot be installed with this process.

## MM Reloaded HD

1. Download [mm-reloaded-v11.0.3-2ship-o2r-hd.7z](https://github.com/GhostlyDark/MM-Reloaded/releases/download/v11.0.2/mm-reloaded-v11.0.3-2ship-o2r-hd.7z) from [GhostlyDark's release page](https://github.com/GhostlyDark/MM-Reloaded/releases/tag/v11.0.2). The release tag and 2Ship pack version differ. Choose the single **2Ship O2R HD** download; the split 4K and PNG/emulator downloads are different formats or memory requirements.
2. Extract the `.7z` with 7-Zip or another compatible extractor. Copy **MM_Reloaded_v11.0.3_HD.o2r** (about 3 GB) into the installed title's `PPSA99621/assets/mods/` folder; create `mods` if it is missing. Don't copy the compressed `.7z` itself; the PS5 version can't unpack it.
3. Restart the game. **Settings → Mod Menu → Enable HD textures / mods** is on by default; an off choice you saved earlier is kept.

No `mods.txt` is needed for this pack: without one, the game looks for `mods/hd.o2r` and `mods/MM_Reloaded_v11.0.3_HD.o2r` by itself. Rename any other single pack to `hd.o2r`.

## Several packs, or other names

List the files in `assets/mods/mods.txt`, or create it on your computer and copy it with them:

```sh
python3 tools/index-mods.py output/PPSA99621/assets/mods
```

It is a plain UTF-8 text file with one **exact filename** per line, including case and `.o2r`. No quotes, absolute paths or Windows backslashes. Once there is a `mods.txt`, only the files in it are used, so list the HD pack too:

```text
MM_Reloaded_v11.0.3_HD.o2r
MM_OOT_Save_Label.o2r
```

If your binary predates touchpad support, edit its active JSON using the [settings helper](SETTINGS.md#find-the-active-configuration).

## Troubleshooting

- If `UserData/mods/mods.txt` exists, it takes precedence over `assets/mods/mods.txt`. Its entries refer to archives relative to **UserData/mods**. Update that manifest or back it up and remove the stale override so the installed assets manifest is used.
- A filename mismatch, a manifest that omits the pack or a missing archive prevents loading. Check the title on your computer with `python3 tools/check-mods.py output/PPSA99621`. It checks ZIP CRCs or legacy MPQ headers, not full MPQ integrity or mod gameplay compatibility.
- If the game looks unchanged, confirm alternate assets are enabled, the correct active JSON was edited, and the game was restarted.
- If it fails to launch after a mod change, back up and remove the new mod/index entries, then restart. Keep original `mm.o2r`, `2ship.o2r`, saves and config intact.

Native 2Ship mods may work; compatibility on PS5 is not guaranteed. No texture packs, ROMs or ROM-derived archives are bundled. The optional [OOT Save label](CONSOLE-SETUP.md#matching-oot-save-label) uses the same manifest and should be retained when adding HD packs.
