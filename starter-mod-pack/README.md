# Chelo Custom Mod Pack

Customize pieces, board, app colors, audio, and move effects in one self-contained offline `.zip` file.

## Quick Start
1. **Replace only what you want** — delete any file or folder you want left as Chelo defaults (including unused `OPTIONAL_*` placeholders).
2. **Keep exact filenames** — mobile editors sometimes rename exports to `IMG_20261130_1234.png`; rename them back (e.g. `white_queen.svg`) before zipping.
3. **Zip and import** — compress this folder into a `.zip` (max 6 MB) and open **Chelo -> Settings -> Custom mod packs -> Import .zip pack**.
   - **iPhone / iPad:** Long-press this folder in **Files** -> **Compress**.
   - **Android:** Select this folder in **My Files** or **Files by Google** -> **More -> Compress**.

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
| Uncompressed total | **16 MB** max on import — keep **under 6 MB** uncompressed so re-exported Store-mode shares stay re-importable |
| File count | **96** files max (`__MACOSX`, `.DS_Store`, and `._*` are ignored) |
| Per-file caps | **2 MB** per image · **250 KB** per audio clip · **300 KB** per FX file · **64 KB** for `theme.json` |
| Image scaling | Max **4096×4096** (16 MP); static rasters >256 KB auto-scale to 512px (pieces) or 1024px (board) as WebP — SVGs and animated WebPs stay untouched |
| Filenames | `[a-z0-9_ -]+` before the extension (no parentheses, extra dots, or symbols) |
| Folder nesting | Keep folders at the ZIP root (up to 4 wrapper folders are stripped automatically) |

## 1. `pieces/` — Chess Pieces
Use a **1:1 square** transparent canvas (`256×256` or `512×512` `.webp`/`.png`, or `viewBox="0 0 100 100"` `.svg`; `.jpg` also works).

**Readability guidelines:** Size pawns to ~70–75% of canvas height and back-rank pieces to ~88–92%, with clear silhouette and color contrast between White and Black for fast games.

| Mode | Filenames |
| :--- | :--- |
| **12 Standard** | `white_pawn`, `white_knight`, `white_bishop`, `white_rook`, `white_queen`, `white_king` (short: `wp`–`wk`) and `black_*` (`bp`–`bk`) |
| **32 Unique (by square)** | White `a1`–`h1` (back rank), `a2`–`h2` (pawns); Black `a8`–`h8`, `a7`–`h7`. Any omitted piece falls back to the 12 standard files |
| **32 Unique (by number)** | `white_pawn_1`–`white_pawn_8` (`a2`–`h2`), `white_rook_1`/`2` (`a1`/`h1`), `white_knight_1`/`2` (`b1`/`g1`), `white_bishop_1`/`2` (`c1`/`f1`), `white_queen_1` (`d1`), `white_king_1` (`e1`), plus `black_*` (or `wp1`–`wp8`, `wr1`/`wr2`, etc.) |

**Animation & SVG rules:**
- **Animated `.svg` (recommended):** Pure inline CSS `@keyframes` inside `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100">...</svg>` (~2–8 KB, sharp on every display).
- **Animated `.webp`:** Ideal for pixel art or frame-by-frame sprites with alpha transparency *(avoid `.gif`)*.
- **Self-contained SVGs only:** Always include `xmlns="http://www.w3.org/2000/svg"`. Do not use `<!DOCTYPE>`, `<script>`, `on*` handlers, `<use>`, `<foreignObject>`, `<a>`, SMIL (`<animate>`, `<animateTransform>`, `<set>`), `@import`, or external URLs — Chelo's sanitizer strips them.

## 2. `board/` — Squares or Full Board
| Mode | Filenames |
| :--- | :--- |
| **Per-square tiles** | `light_square.png` (aliases: `light`, `white_square`) and `dark_square.png` (aliases: `dark`, `black_square`) in `.png`, `.webp`, `.svg`, or `.jpg` |
| **Full board (1:1, e.g. `1024×1024`)** | Rename `OPTIONAL_full_board.png` to `board.png` (aliases: `full_board`, `chessboard`) |

## 3. `audio/` — Custom Sound Effects
`.mp3`, `.ogg`, or `.wav` (**max 250 KB** each; no hard duration cap — keep `move` SFX short, or use compressed `.mp3`/`.ogg` for 2–6s dialogues on `capture`, `check`, `castle`, or `end`; up to 2 sounds overlap).

- **General events:** `move` (`slide`), `capture` (`take`), `check`, `castle` (`castling`), `end` (`gameover`, `game_over`, `checkmate`, `mate`, `win`).
- **Per-piece overrides (`move`, `capture`, `check` only):** `move_r.mp3`, `capture_q.mp3`, `check_n.mp3` (`p`/`pawn`, `n`/`knight`, `b`/`bishop`, `r`/`rook`, `q`/`queen`, `k`/`king`). `castle` and `end` are general-only.
- Omitted sounds fall back to Chelo's built-in audio. Turning Sounds to *Muted* mutes custom audio too.

## 4. `fx/` — Move Trails & Impact Visuals
Transparent `.svg`, `.webp`, or `.png` overlays inside `fx/` (**max 300 KB** each; `.jpg` is not supported).

| Effect | Filenames |
| :--- | :--- |
| **Path trail (~300ms)** | Rename `fx/OPTIONAL_trail.svg` to `fx/trail.svg` (alias: `path`; per-piece: `trail_r.svg`, `trail_q.webp`) |
| **Capture burst (~320ms)** | `fx/capture.svg` (aliases: `burst`, `impact`; per-piece: `capture_q.webp`) |
| **Check (~320ms) & Checkmate (~480ms)** | `fx/check.svg` and `fx/checkmate.svg` (alias: `mate`) |

Keep `capture`, `check`, and `checkmate` inside `fx/` (or prefix with `fx_`) so Chelo recognizes them as visual effects.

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

## Good to Know
- **Layer control:** Changing Theme, Board, Pieces, or Sounds in Settings overrides only that layer — tap **Re-apply** in Custom mod packs anytime to restore the full pack.
- **Live PvP sharing:** Enable *Allow others to download .zip* in Custom mod packs so friends can tap `↓` mid-match to save your pack.
- **Self-contained spec:** Share this starter folder as-is with any collaborator or editor — every filename, size limit, SVG rule, and `theme.json` key is documented above.
