# ConsoleRenderer theory (labyrinth_game)

This page explains how to design a **ConsoleRenderer** for a roguelike / tile-based game in a way that:

- matches **modern C++20** practices,
- matches common **game development** patterns (data → view-model → render),
- supports **multiple symbol sets** (ASCII, Unicode box-drawing, emoji-lite, etc.),
- handles **terminal encoding** realities (Linux/macOS UTF‑8 terminals, Windows console code pages / UTF‑16).

The goal is a renderer that is **minimal now** but **future-proof** for richer visuals.

---

## 1. What a ConsoleRenderer is (and is not)

### 1.1. ConsoleRenderer *is*
A component that takes a **read-only snapshot** of the game state (or a render-friendly “view model”) and produces **text output** for a terminal.

It is responsible for:

- converting world entities (tiles, player, enemies, items) into **glyphs** (symbols),
- placing glyphs into a **2D character buffer** (a frame),
- outputting frames efficiently and correctly for the current platform.

### 1.2. ConsoleRenderer is *not*
It must not:

- own or mutate domain state,
- contain game rules (movement, combat, AI),
- decide gameplay (e.g., visibility rules); it only **renders** a result.

In Clean Architecture terms, ConsoleRenderer is **Infrastructure / UI**, depending inward on interfaces.

---

## 2. Recommended architecture for console rendering

### 2.1. Split into three layers

1) **Render Model (input)**  
A stable “what should be drawn” data structure, independent from the terminal:
- map dimensions,
- per-cell tile type,
- per-cell visibility (optional),
- actor positions (player/enemy),
- UI values (HP, messages).

This can be built by Application code from Domain state.

2) **Symbolization (mapping)**  
Convert render model elements into glyphs using a **SymbolSet**:
- wall tile → glyph,
- floor tile → glyph,
- player → glyph,
- enemy type → glyph, etc.

3) **Terminal backend (output)**  
Knows how to print the glyph buffer:
- plain `std::cout`,
- ANSI escape sequences for cursor movement,
- Windows console (UTF‑16) or enabling ANSI on Windows.

This separation keeps the design stable when you later switch:
- from plain printing to double buffering,
- from ASCII to Unicode,
- from Windows to Linux, etc.

### 2.2. Interfaces (recommended)

- `IRenderer` (application boundary)
  - `render(const RenderFrame& frame)` or `render(const RenderModel& model)`
- `ISymbolProvider` / `SymbolSet`
  - returns glyphs for tiles/entities
- `ITerminal` backend
  - `write(text)` / `flush()` / `move_cursor(x,y)` / `clear()` etc.

Key idea: **ConsoleRenderer** orchestrates symbolization + terminal output, but does not store gameplay state.

---

## 3. Frame concept and buffering

### 3.1. What is a “frame”?
A **frame** is the entire 2D view of the game at one moment:

- Map area (grid)
- HUD area (HP, turn count, last message)
- Optional side panel (stats, inventory)

### 3.2. Why buffering matters
Naively printing line-by-line each turn can cause:

- flicker,
- slow output,
- scrolling instead of updating the same screen.

Best practice for console games:

- maintain a **back buffer** (new frame),
- maintain a **front buffer** (last frame),
- compute a **diff** (only changed cells),
- update only changes using cursor movement (ANSI) or repaint a full frame when simple.

For minimal MVP you can repaint full screen each turn.  
For better UX, implement diff later.

### 3.3. Two common strategies

#### Strategy A: Full redraw (MVP)
- Clear screen
- Print full map + HUD
- Fast to implement, good enough for small maps

#### Strategy B: Diff redraw (recommended next)
- Compare new frame to previous frame
- Update only changed cells
- Significantly smoother

---

## 4. Glyphs vs “Symbols”: avoid hardcoding `@`

### 4.1. Why symbol sets
Hardcoding:
- player = `@`
- enemy = `E`
- wall = `#`

works for prototypes, but blocks future upgrades:
- nicer visuals (box drawing, shaded walls),
- localization,
- accessibility (high contrast),
- different terminals.

Instead, treat visuals as **data** via a `SymbolSet`.

### 4.2. SymbolSet concept
A SymbolSet is a collection of glyph definitions:

- `wall`
- `floor`
- `player`
- `enemy_generic`
- `enemy_strong`
- `unknown`
- UI icons (heart for HP, etc.)

A SymbolSet can be configured:
- by user preference,
- by environment detection,
- by platform.

### 4.3. Recommended built-in sets

#### Set 1: ASCII (maximum compatibility)
- wall `#`
- floor `.`
- player `@`
- enemy `E`

Works everywhere, even in limited terminals.

#### Set 2: Unicode “box drawing” (more human-eye)
- wall `█` or `▓` or box-drawing like `│─┌┐└┘`
- floor `·` (middle dot) or ` ` (space)
- player `☺` or `☻` or `@`
- enemy `☠` / `♞` / `⚔` (careful: width varies)

#### Set 3: Unicode “minimal emoji” (risky)
- player `🙂`
- enemy `👾`
- wall `🧱`

This looks cute but is often problematic due to **double-width** and font differences.
Use only as optional experimental mode.

---

## 5. Terminal encoding realities (critical for “human-eye” symbols)

### 5.1. UTF‑8 vs code pages
- Linux/macOS terminals are typically **UTF‑8**.
- Windows historically used **code pages**; modern Windows Terminal supports UTF‑8 well but legacy console may not.

If you want Unicode symbols, you must design for:

- UTF‑8 output,
- “wide character” output on Windows (UTF‑16),
- fallbacks when Unicode isn’t supported.

### 5.2. What can go wrong
1) Wrong encoding → garbage symbols (mojibake)  
2) Glyph width mismatch → alignment breaks (emoji often take width=2)  
3) Font missing glyph → boxes/tofu “□”  
4) Different terminals → different rendering of same codepoint

### 5.3. Best practice policy
- Always have an **ASCII fallback**.
- Prefer **single-column glyphs** (width=1) for the map grid.
- Treat emoji as optional “fun mode”, not default.

### 5.4. Implementation-level platform notes (future work)
- On Linux/macOS: ensure your process locale supports UTF‑8 (commonly `LANG=en_US.UTF-8`).
- On Windows:
  - Prefer using Windows Terminal or enabling UTF‑8 output.
  - If using classic console, consider wide APIs (`WriteConsoleW`) and internal `std::wstring`.
  - If using ANSI sequences, enable “virtual terminal processing”.

ConsoleRenderer design should allow multiple output backends so you can adapt without touching game logic.

---

## 6. Cell size, alignment, and “wcwidth” problem

### 6.1. The grid assumes fixed cell width
A classic roguelike grid assumes:
- each tile occupies exactly **one terminal cell**.

If you print a glyph with width 2 (many emoji), the whole grid shifts.

### 6.2. Practical rule
For the map grid:
- choose glyphs with width=1,
- avoid combining characters,
- avoid emojis.

For HUD/panels, you can be more flexible.

### 6.3. Optional advanced: width detection
Some games compute terminal width of Unicode glyphs (wcwidth-like).
This is advanced and platform-specific; start with “only width=1” policy.

---

## 7. Visibility and layering (game development approach)

### 7.1. Render layers (typical)
Rendering is usually done in layers, from background to foreground:

1) base tile (wall/floor)  
2) overlays (blood, traps, items)  
3) actors (player/enemies)  
4) UI (HUD)

Even if you do not implement overlays now, design the renderer to support layering.

### 7.2. Visibility / FOV integration
Domain systems (LOS/FOV) compute what tiles are visible.
Renderer uses that information to decide:

- visible tiles: render normally,
- explored-but-not-visible: render dim (future),
- unseen: render blank.

Keep the rule:
- **Domain computes visibility**
- **Renderer just displays it**

---

## 8. Configuration and extensibility (C++20-friendly)

### 8.1. Configuration via GameRules / Config
Store renderer settings in config, not code:

- symbol set name (`ascii`, `unicode_box`, `unicode_simple`)  
- whether to use ANSI cursor updates  
- frame rate / turn-based redraw  

This allows students to extend visuals without touching core logic.

### 8.2. SymbolSet representation
Recommended design direction:

- `enum class SymbolSetId { Ascii, UnicodeBox, UnicodeSimple, ... }`
- `struct Glyph { std::string utf8; /* maybe color later */ }`
- `struct SymbolSet { Glyph wall, floor, player, enemy, ... }`

Keep glyphs as UTF‑8 strings to support Unicode.
On Windows backend, convert UTF‑8 → UTF‑16 only at the terminal output boundary.

---

## 9. Terminal control: ANSI escape sequences (future upgrade)

### 9.1. Why ANSI
ANSI allows:
- clear screen,
- move cursor to (x,y),
- hide cursor,
- draw only diffs.

This gives a smoother UX (no scrolling).

### 9.2. Recommended minimal set
- Clear screen  
- Move cursor to top-left  
- Print full frame  

Later:
- diff updates per cell/line

### 9.3. Platform note
- Linux/macOS: ANSI works in most terminals.
- Windows: Windows Terminal supports ANSI; legacy console may require enabling VT mode.

Again: keep this behind `ITerminal` backend.

---

## 10. Minimum viable ConsoleRenderer (what to implement now)

### MVP responsibilities
1) Build a **frame buffer** (vector of lines or vector of glyph cells).  
2) Use a **SymbolSet** to map:
   - tile → wall/floor glyph
   - actor positions → player/enemy glyph  
3) Print:
   - map area  
   - HUD line (HP, message)  
4) Use ASCII by default; allow Unicode via config.

### MVP constraints
- Use width=1 glyphs.  
- Full redraw each turn is acceptable.  
- Keep backend simple (`std::cout`) initially.

---

## 11. Next upgrades after MVP

1) **Diff rendering** (no flicker)  
2) **Colors** (ANSI color codes) via glyph attributes  
3) **FOV shading** (dim explored tiles)  
4) **Panels** (stats/inventory)  
5) **Resizable viewport** (camera)  
6) **Key prompts/help overlay**  
7) **Localization of HUD strings**

All of these are possible if you keep:
- Domain logic separate,
- SymbolSet configurable,
- Terminal backend abstracted.

---

## 12. Checklist for your repo / architecture alignment

- [ ] `ConsoleRenderer` lives in Infrastructure/UI layer.  
- [ ] Domain does not know about glyphs or terminal.  
- [ ] RenderModel or RenderFrame is produced by Application.  
- [ ] Symbol sets are data-driven, with ASCII fallback.  
- [ ] UTF‑8 output is used, but Windows backend can adapt.  
- [ ] Map grid uses width=1 glyphs by default.  
- [ ] Terminal backend can evolve from plain output to ANSI diff.  

---

## 13. Quick example of symbol sets (conceptual)

### ASCII
- wall: `#`
- floor: `.`
- player: `@`
- enemy: `E`

### UnicodeSimple (safe-ish, mostly width=1)
- wall: `█` or `▓`
- floor: `·`
- player: `☻` (or keep `@`)
- enemy: `☠`

Always verify width and terminal/font support; keep fallback.

