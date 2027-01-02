# Chelo Custom Mod Pack

A self-contained offline `.zip` **chess mod pack** for **Chelo** and **CheloFlips** — customize chess pieces, board squares, app colors, sound effects, and move effects.

> **Starter Pack:** Grab the ready-to-edit starter archive at `https://chelo.in/chelo-starter-pack.zip` (all 12 chess piece images, board tiles, 4 move FX overlays, 5 starter sound effects, `theme.json`, and this guide).

## Quick Start
1. **Replace only what you want** — delete any file or folder you want left as Chelo defaults (including unused `OPTIONAL_*` placeholders).
2. **Keep exact filenames** — phone editors sometimes rename exports to `IMG_1234.png`; rename them back (e.g. `white_queen.png` or `white_queen.svg`) before zipping.
3. **Zip and try it live** — compress this folder into a `.zip` (max 6 MB), then import it in **Chelo -> Settings -> Custom mod packs** or upload it straight to **CheloFlips** (`https://chelo.in/flips`) to test and share it live.
   - **iPhone / iPad:** Long-press this folder in **Files** -> **Compress**.
   - **Android:** Select this folder in **My Files** or **Files by Google** -> **More -> Compress**.

## Crafting a Complete Pack
A great pack can be a single-layer tweak or a whole five-layer world — Chelo falls back cleanly for anything you leave out, and complete worlds feel especially alive in the CheloFlips Play Feed.

### Studio Rhythm (Recommended Workflow)
1. **Sketch the vibe first:** Start with a quick board-and-pieces mood test to check contrast, silhouette readability, and overall feel before crafting every file.
2. **Pick the medium that fits your style:** Use transparent `.png` or `.webp` for hand-drawn, painted, cutout, or pixel-art sets, or self-contained `.svg` (with optional subtle CSS `@keyframes`, never SMIL) for crisp vector or animated sets.
3. **Layer at your own pace:** Combine as many of the five layers as your idea calls for — `theme.json` (palette, `highlight`, `hint`, and optional `"shake": "soft"` or `"heavy"`), `board/` tiles, 12 or 32 `pieces/`, `fx/` trails and impact bursts, and `audio/` (keep everyday `move` crisp at ~0.1–0.3s, and save playful or dramatic clips for `capture`, `check`, `castle`, `end`, and per-piece hits like `move_n` or `capture_q`).

### Taste & Originality (Art Direction)
- **Define the world before drawing:** Pick a clear setting, lighting, and material (carved wood, matte ceramic, paper cutout, ink, brass, pixel art) so every piece belongs to the same table.
- **Keep a disciplined palette:** Build around 3–4 harmonious tones with clear contrast between light/dark squares and White/Black pieces, avoiding busy textures that blur together during fast play.
- **Silhouette first, detail second:** Every piece should read unmistakably at a glance on a phone screen — distinct silhouettes for King, Queen, Bishop, Knight, Rook, and Pawn before fine flourishes.
- **Restrained motion & sound:** Let subtle motion (a gentle idle sway, soft glow, or crisp capture ripple) and material-matched audio carry the atmosphere without visual clutter.

## Pack Structure
```text
my-pack/
  theme.json               # Pack info and UI colors (optional)
  pieces/                  # 12 standard pieces, or all 32 unique (optional)
  board/                   # light_square + dark_square, or full board.png (optional)
  audio/                   # move, capture, check, castle, end clips (optional)
  fx/                      # trail, capture, check, checkmate overlays (optional)
```

## Limits & Packaging
| Rule | Requirement |
| :--- | :--- |
| `.zip` size | **6 MB** max (Store or Deflate ZIP; no ZIP64, multi-disk, or password) |
| Uncompressed total | **16 MB** max on import — keep **under 6 MB** uncompressed for fast loading and sharing |
| File count | **96** files max (`__MACOSX`, `.DS_Store`, and `._*` are ignored) |
| Per-file caps | **2 MB** per image · **250 KB** per audio clip · **300 KB** per FX file · **64 KB** for `theme.json` |
| Image scaling | Max **4096×4096** (16 MP); static rasters >256 KB auto-scale to 512px (pieces) or 1024px (board) as WebP — SVGs and animated WebPs stay untouched |
| Filenames | `[a-z0-9_ -]+` before the extension (no parentheses, extra dots, or symbols) |
| Folder nesting | Keep folders at the ZIP root (up to 4 wrapper folders are stripped automatically) |

## 1. `pieces/` — Chess Pieces
Use a **1:1 square** transparent canvas (`256×256` or `512×512` `.png`/`.webp`, or `viewBox="0 0 100 100"` `.svg`; `.jpg` also works). Illustrated, painted, or cutout packs shine in `.png`/`.webp`; for vector or animated sets, self-contained **`.svg`** with inline CSS `@keyframes` stays crisp at ~2–8 KB per piece.

**Readability guidelines:** Size pawns to ~70–75% and back-rank pieces to ~88–92% of canvas height, centered horizontally on a consistent baseline (~8–10% bottom margin) so pieces never float or clip when lifted. Ensure White and Black read unmistakably on both light and dark squares (a subtle rim, outline, or soft contact shadow keeps dark pieces from vanishing on dark squares). When providing all 32 square files (`a1`–`h8`), delete the 12 standard files to avoid duplicate bloat.

| Mode | Filenames |
| :--- | :--- |
| **12 Standard** | `white_pawn`, `white_knight`, `white_bishop`, `white_rook`, `white_queen`, `white_king` (short: `wp`–`wk`) and `black_*` (`bp`–`bk`) |
| **32 Unique (by square)** | White `a1`–`h1` (back rank), `a2`–`h2` (pawns); Black `a8`–`h8`, `a7`–`h7`. Any omitted piece falls back to the 12 standard files |
| **32 Unique (by number)** | `white_pawn_1`–`white_pawn_8` (`a2`–`h2`), `white_rook_1`/`2` (`a1`/`h1`), `white_knight_1`/`2` (`b1`/`g1`), `white_bishop_1`/`2` (`c1`/`f1`), `white_queen_1` (`d1`), `white_king_1` (`e1`), plus `black_*` (or `wp1`–`wp8`, `wr1`/`wr2`, etc.) |

**Animation & SVG rules:**
- **Animated `.svg`:** Pure inline CSS `@keyframes` inside `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100">...</svg>` (~2–8 KB, sharp on every display).
- **Animated `.webp`:** Ideal for pixel art or frame-by-frame sprites with alpha transparency *(avoid `.gif`)*.
- **Self-contained SVGs only:** Always include `xmlns="http://www.w3.org/2000/svg"`. Do not use `<!DOCTYPE>`, `<script>`, `on*` handlers, `<use>`, `<foreignObject>`, `<a>`, SMIL (`<animate>`, `<animateTransform>`, `<set>`), `@import`, or external URLs — Chelo's sanitizer strips them.

## 2. `board/` — Squares or Full Board
| Mode | Filenames |
| :--- | :--- |
| **Per-square tiles** | `light_square.png` (aliases: `light`, `white_square`) and `dark_square.png` (aliases: `dark`, `black_square`) in `.png`, `.webp`, `.svg`, or `.jpg` |
| **Full board (1:1, e.g. `1024×1024`)** | Rename `OPTIONAL_full_board.png` to `board.png` (aliases: `full_board`, `chessboard`) |

**Board craft:** If using a full `board.png`, align the 8×8 grid edge-to-edge with **zero outer border or margin** (exact 1/8th subdivisions so pieces land dead-center). Keep square textures calm and low-contrast with clear brightness separation between light and dark squares so pieces always read first on any phone screen.

## 3. `audio/` — Custom Sound Effects
`.mp3`, `.ogg`, or `.wav` (**max 250 KB** each; no hard duration cap — keep `move` SFX short, or use compressed `.mp3`/`.ogg` for 2–6s dialogues on `capture`, `check`, `castle`, or `end`; up to 2 sounds overlap).

- **General events:** `move` (`slide`), `capture` (`take`), `check`, `castle` (`castling`), `end` (`gameover`, `game_over`, `checkmate`, `mate`, `win`).
- **Per-piece overrides (`move`, `capture`, `check` only):** `move_r.mp3`, `capture_q.mp3`, `check_n.mp3` (`p`/`pawn`, `n`/`knight`, `b`/`bishop`, `r`/`rook`, `q`/`queen`, `k`/`king`). `castle` and `end` are general-only.
- Omitted sounds fall back to Chelo's built-in audio. Turning Sounds to *Muted* mutes custom audio too.

**Sound craft & mixing (works on every phone speaker):**
- **Omit beats bad synth:** Great packs do not require custom audio — if you do not have real foley or material-accurate clips, **delete `audio/`** so Chelo's built-in handcrafted sound packs play cleanly. Harsh or mismatched audio breaks even the prettiest pack.
- **Real foley first:** A 1-second phone recording (tapping wood, peeling real tape, flicking paper, clinking ceramic) trimmed to ~150 ms beats raw synthetic beeps every time.
- **Match the material (300 Hz – 5 kHz):** Phone speakers lose sub-bass — **high-pass filter below 120 Hz** (avoid muddy `30–80 Hz` thuds) and **never use raw unfiltered white noise**. Shape filtered noise and body resonance to the material (e.g. paper/tape = crisp `1.8–6 kHz` rip/rustle + light `500–900 Hz` card tap; wood = warm `300–900 Hz` knock; glass/ceramic = damped `1.2–4 kHz` ping; retro = warm filtered chiptune).
- **Clean envelopes & gentle loudness:** Use a soft `2–5 ms` fade-in (prevents digital clicks) and smooth decay to silence (`move` `60–140 ms`, `capture` `120–240 ms`, `check` `180–320 ms`, `end` `350–700 ms`), normalized to **-3 to -6 dB (`0.50–0.70` peak)** so clips sit comfortably beside Chelo's voice.

## 4. `fx/` — Move Trails & Impact Visuals
Transparent `.svg`, `.webp`, or `.png` overlays inside `fx/` (**max 300 KB** each; `.jpg` is not supported).

| Effect | Filenames |
| :--- | :--- |
| **Path trail (~300ms)** | `fx/trail.svg` (alias: `path`; per-piece: `trail_r.svg`, `trail_q.webp`) |
| **Capture burst (~320ms)** | `fx/capture.svg` (aliases: `burst`, `impact`; per-piece: `capture_q.webp`) |
| **Check (~320ms) & Checkmate (~480ms)** | `fx/check.svg` and `fx/checkmate.svg` (alias: `mate`) |

Keep `capture`, `check`, and `checkmate` inside `fx/` (or prefix with `fx_`) so Chelo recognizes them as visual effects. Center effects in `viewBox="0 0 100 100"`, peak quickly, and fade cleanly to `opacity: 0` (`forwards`) using 3–6 material-matched shapes (paper scraps, ink drops, sparks, petals) rather than noisy particle clutter.

## 5. `theme.json` — Pack Info, Colors & Board Feel
```json
{
  "name": "My Chelo Pack",
  "author": "@handle",
  "description": "Short tagline",
  "bg": "#0c0a14",
  "panel": "#151222",
  "panel2": "#1d1830",
  "accent": "#b794f4",
  "light": "#e4e4ea",
  "dark": "#2b2b33",
  "highlight": "#f6e05e",
  "hint": "#b794f4",
  "shake": "soft"
}
```
- **Length caps:** `name` (32 chars), `author` (32 chars), `description` (120 chars).
- **Colors:** Valid `#RGB`, `#RRGGBB`, `rgb()`, `rgba()`, `hsl()`, or `hsla()` only (named CSS colors like `"purple"` are ignored).
- **Optional board cues:** `highlight` tints last-move squares (`--tp-highlight`) and `hint` tints legal-move indicators (`--tp-hint`). Omit either to keep Chelo's defaults.
- **Optional impact shake:** `"shake": "soft"` or `"heavy"` adds board impact shake on captures, checks, and checkmate. Automatically disabled when *Reduce motion* is enabled.
- **Adaptive contrast:** Chelo automatically derives readable text, borders, and button ink from `bg` and `accent`. AMOLED mode preserves pure black surfaces (applying `accent` only), and High Contrast preserves accessible borders.

## Quick Quality Check (Before Zipping)
- **Squint test (phone size):** Can you tell all 6 piece types and White vs. Black in half a second on a small screen?
- **Clean margins & alignment:** Full `board.png` has zero outer frame, and every piece shares a consistent baseline.
- **Audio honesty:** Tested on a phone speaker at medium volume — material-true, click-free, and gentle? If not, delete `audio/`.
- **Zero dead weight:** Unused `OPTIONAL_*` placeholders and duplicate 12-standard files (when all 32 squares exist) removed.

## Good to Know
- **Layer control:** Changing Theme, Board, Pieces, or Sounds in Settings overrides only that layer — tap **Re-apply** in Custom mod packs anytime to restore the full pack.
- **Sharing & Live PvP:** Publish your `.zip` on **CheloFlips** (`https://chelo.in/flips`) so anyone can play it in the Play Feed or challenge friends on it in Live matches via the **Pack** toggle.
- **Self-contained spec:** Share this starter folder as-is with any collaborator or editor — every filename, size limit, SVG rule, and `theme.json` key is documented above.
