# Plants vs. Zombies RH — WebGL

A webport of Plants vs Zombies Fusion (RH) 3.8.1. Now in English! You can switch back to 中文 in the options menu.

New in this build:

- English text and pictures (a few texts are still in Chinese)
- Switches in the options menu for the mod's pictures and music
- Small extras: Left Shift / Left Alt while planting fuses with the pumpkin / the pot, F10 hides fallen metal
- Lots of bug fixes. Newest: complete synergy descriptions, the "final wave" banner in English, a picture on the crater card in Beghouled, the Unity logo only once at the start
- Online levels are turned off. Your own custom levels still work.

A single-file web player for the recovered **Plants vs. Zombies RH** Unity WebGL build.

Download **[index.html](https://raw.githubusercontent.com/hothost59/pvzrh-webgl/main/index.html)** and open it in a browser, or use the copy in this repository. The start screen is just centered ASCII art and a **Start Game** button. Clicking it shows the loading readout underneath the banner (log, one progress bar with MB, speed and time left) while the game assets in `Build/` are streamed in 15 MB chunks and handed straight to Unity.

## How it works

- `index.html` is fully self-contained: start screen, loading readout, styles and favicon are inlined. The Unity loader is fetched as a chunk like the rest of the build.
- The Unity build is **uncompressed** (Unity Compression Format: Disabled) and split so every file stays under jsDelivr's 20 MB per-file limit:
  - `build4.data.part00` … `part41` (616,788,197 bytes total)
  - `build4.wasm.part00` … `part02` (33,312,667 bytes total)
  - `build4.framework.js.part00` (440,151 bytes)
  - `build4.loader.js.part00` (22,267 bytes)
- At runtime the player fetches the chunks (5 parallel workers), evaluates the loader, joins the rest into typed `Blob`s (`application/octet-stream`, `application/wasm`, `application/javascript`), and passes them to Unity as `Blob` URLs for `dataUrl` / `codeUrl` / `frameworkUrl`. No decompression step is needed.
- Assets are fetched from **jsDelivr** (`cdn.jsdelivr.net/gh/hothost59/pvzrh-webgl@main/...`) with automatic fallback to **raw.githubusercontent.com**. No tags or releases are used; `@main` is canonical.

The first launch downloads ~651 MB. The page then keeps the game in the browser (Cache storage), so the next visit starts without downloading it again; a new build replaces the old copy. Every chunk is checked against its SHA-256, a damaged or outdated one is fetched again, and **Retry** goes on where the download stopped.

The game is made for computers. On a phone or tablet held upright, the page asks you to turn it sideways.

## URL options

Append a query string to `index.html`:

| Option | Effect |
| --- | --- |
| `?cdn=raw` | Use `raw.githubusercontent.com` only (skip jsDelivr) |
| `?cdn=local` | Load from `./Build/` (for local development) |

## Rebuilding the chunks

The chunks are exact byte-for-byte splits of the Unity uncompressed output (15,000,000 bytes each). Reassemble with:

```sh
cat Build/build4.data.part* > build4.data
cat Build/build4.wasm.part* > build4.wasm
cat Build/build4.framework.js.part* > build4.framework.js
cat Build/build4.loader.js.part* > build4.loader.js
```

## Notes

- Unity WebGL requires a modern browser with WebGL 2 (Chrome, Edge, Firefox, Safari 15+).
- Progress/saves are kept in the browser's IndexedDB for this site.
- This repository only hosts the playable build; it is not affiliated with PopCap, EA, the developers of PVZ Fusion, or Unity
- English translation by the PvZ Fusion translation team @ https://github.com/Teyliu/PVZF-Translation (Mamoru-kun, NaKune, Climeron, Teyliu, Cassidy, JustNull, Dakosha), licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (no commercial use). Changes: the text files were merged into one and the mod's behaviour was rewritten for this port.
- Extra features based on Blooms QOL by cassidy
- Music attributed to Rollerlhite, Xabdi, and Laura Shigihara

  Main Menu, Zen Garden - Starry Ceiling, GarZen Flora by Rollerlhite @ https://www.youtube.com/watch?v=aBj1MfvnHPE

  Adventure Music - Lumi-Lawn (Day), Undead of the Night (Night), GhOuL pOoL (Pool), Mortemlights (Fog), Praize the Hills (Roof), Brainless Wit, Steamroller, "Boss2" by Xabdi @ https://youtube.com/playlist?list=PLuKXe1tVSw8Sh4K5qrUn65gbRaVNTeqjs&si=heuMbZmlYoAGUf6M

  Everything Else - Original Game Soundtrack by Laura Shigihara @ https://www.youtube.com/playlist?list=PLBO2h-GzDvIbpXmK3uTNi6Fe_SE5sTFLY 
