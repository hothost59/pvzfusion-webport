# Plants vs. Zombies RH — WebGL

A webport of Plants vs Zombies Fusion (RH). Not translated, still in chinese. sadness for those of you who can't read. not done yet.

A single-file web player for the recovered **Plants vs. Zombies RH** Unity WebGL build.

Download **[index.html](https://raw.githubusercontent.com/hothost59/pvzrh-webgl/main/index.html)** and open it in a browser, or use the copy in this repository. Click the glowing **`./play`** button on the terminal boot screen; the game assets in `Build/` are streamed in 15 MB chunks, decompressed in the browser, and handed to Unity.

## How it works

- `index.html` is fully self-contained: CRT-terminal boot UI, styles, favicon, and the Unity loader are inlined.
- The Unity build is **Gzip-compressed** (`*.unityweb` gzip streams with the UnityWeb marker) and split so every file stays under jsDelivr's 20 MB per-file limit:
  - `build1.data.unityweb.part00` … `part33` (503,558,353 bytes total → 580,793,602 bytes raw)
  - `build1.wasm.unityweb.part00` (10,320,911 bytes → 33,232,692 bytes raw)
  - `build1.framework.js.unityweb.part00` (86,861 bytes → 440,528 bytes raw)
  - `build1.loader.js` (inlined into `index.html`, not fetched)
- At runtime the player fetches the chunks (5 parallel workers), joins them into the gzip streams, and decompresses them with the browser's native `DecompressionStream('gzip')`. The raw assets are passed to Unity as `Blob` URLs for `dataUrl` / `codeUrl` / `frameworkUrl`.
- If `DecompressionStream` is unavailable, the `.unityweb` gzip blobs are handed straight to Unity's loader, which unpacks them with its built-in gzip decoder.
- Assets are fetched from **jsDelivr** (`cdn.jsdelivr.net/gh/hothost59/pvzrh-webgl@main/...`) with automatic fallback to **raw.githubusercontent.com**. No tags or releases are used; `@main` is canonical.

The first launch downloads ~514 MB (gzip) and expands to ~614 MB in memory. jsDelivr caches `@main` files for about a week, so repeat visits are much faster.

## URL options

Append a query string to `index.html`:

| Option | Effect |
| --- | --- |
| `?cdn=raw` | Use `raw.githubusercontent.com` only (skip jsDelivr) |
| `?cdn=local` | Load from `./Build/` (for local development) |

## Rebuilding the chunks

The chunks are exact byte-for-byte splits of the Unity Gzip output (15,000,000 bytes each). Reassemble with:

```sh
cat Build/build1.data.unityweb.part* > build1.data.unityweb
cat Build/build1.wasm.unityweb.part* > build1.wasm.unityweb
cat Build/build1.framework.js.unityweb.part* > build1.framework.js.unityweb
```

## Notes

- Unity WebGL requires a modern browser with WebGL 2 and `DecompressionStream` support (Chrome 80+, Edge 80+, Firefox 113+, Safari 16.4+).
- Progress/saves are kept in the browser's IndexedDB for this site.
- This repository only hosts the playable build; it is not affiliated with PopCap, EA, the developers of PVZ Fusion, or Unity
