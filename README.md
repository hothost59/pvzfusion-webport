# Plants vs. Zombies RH — WebGL

A webport of Plants vs Zombies Fusion (RH). Not translated, still in chinese. sadness for those of you who can't read. not done yet.

A single-file web player for the recovered **Plants vs. Zombies RH** Unity WebGL build.

Download **[index.html](https://raw.githubusercontent.com/hothost59/pvzrh-webgl/main/index.html)** and open it in a browser, or use the copy in this repository. The start screen is just centered ASCII art and a **Start Game** button. Clicking it shows the loading readout underneath the banner (log, block-character progress bars, per-asset bars, timer) while the game assets in `Build/` are streamed in 15 MB chunks and handed straight to Unity.

## How it works

- `index.html` is fully self-contained: start screen, loading readout, styles and favicon are inlined. The Unity loader is fetched as a chunk like the rest of the build.
- The Unity build is **uncompressed** (Unity Compression Format: Disabled) and split so every file stays under jsDelivr's 20 MB per-file limit:
  - `build1.data.part00` … `part39` (593,679,751 bytes total)
  - `build1.wasm.part00` … `part02` (33,233,094 bytes total)
  - `build1.framework.js.part00` (440,528 bytes)
  - `build1.loader.js.part00` (22,267 bytes)
- At runtime the player fetches the chunks (5 parallel workers), evaluates the loader, joins the rest into typed `Blob`s (`application/octet-stream`, `application/wasm`, `application/javascript`), and passes them to Unity as `Blob` URLs for `dataUrl` / `codeUrl` / `frameworkUrl`. No decompression step is needed.
- Assets are fetched from **jsDelivr** (`cdn.jsdelivr.net/gh/hothost59/pvzrh-webgl@main/...`) with automatic fallback to **raw.githubusercontent.com**. No tags or releases are used; `@main` is canonical.

The first launch downloads ~627 MB. jsDelivr caches `@main` files for about a week, so repeat visits are much faster.

## URL options

Append a query string to `index.html`:

| Option | Effect |
| --- | --- |
| `?cdn=raw` | Use `raw.githubusercontent.com` only (skip jsDelivr) |
| `?cdn=local` | Load from `./Build/` (for local development) |

## Rebuilding the chunks

The chunks are exact byte-for-byte splits of the Unity uncompressed output (15,000,000 bytes each). Reassemble with:

```sh
cat Build/build1.data.part* > build1.data
cat Build/build1.wasm.part* > build1.wasm
cat Build/build1.framework.js.part* > build1.framework.js
cat Build/build1.loader.js.part* > build1.loader.js
```

## Notes

- Unity WebGL requires a modern browser with WebGL 2 (Chrome, Edge, Firefox, Safari 15+).
- Progress/saves are kept in the browser's IndexedDB for this site.
- This repository only hosts the playable build; it is not affiliated with PopCap, EA, the developers of PVZ Fusion, or Unity
- Music attributed to Rollerlhite, Xabdi, and Laura Shigihara

  Main Menu, Zen Garden - Starry Ceiling, GarZen Flora by Rollerlhite @ https://www.youtube.com/watch?v=aBj1MfvnHPE

  Adventure Music - Lumi-Lawn (Day), Undead of the Night (Night), GhOuL pOoL (Pool), Mortemlights (Fog), Praize the Hills (Roof), Brainless Wit, Steamroller, "Boss2" by Xabdi @ https://youtube.com/playlist?list=PLuKXe1tVSw8Sh4K5qrUn65gbRaVNTeqjs&si=heuMbZmlYoAGUf6M

  Everything Else - Original Game Soundtrack by Laura Shigihara @ https://www.youtube.com/playlist?list=PLBO2h-GzDvIbpXmK3uTNi6Fe_SE5sTFLY 
