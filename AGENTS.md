# AGENTS.md — FreeDOS Edit Zen Remix

## Project Overview
A 32-bit DOS (DOS/4GW) low-distraction writing editor derived from FreeDOS EDIT 0.9c (built on the D-Flat+ TUI windowing framework).

Key custom features in this remix:
- **32-bit flat memory model** (DOS/4GW via Open Watcom) supporting large files (`MAXTEXTLEN` up to 32 MB).
- **Zen fullscreen mode** (`/z` flag): hides window chrome and menu bar until `Alt` is pressed.
- **Dynamic visual word wrap**: visual-only line wrapping calculated in `BuildTextPointers()` without inserting `\n` into the document buffer.
- **Basic syntax highlighting** (`textbox.c`):
  - `.md` (`HL_MARKDOWN`): `#` headings in yellow, leading `-` or `*` bullets in light cyan.
  - `holidia.txt` (`HL_HOLIDIA`): `*` headings in yellow, leading `-` bullets in light cyan.
- **QBasic-style menus** and streamlined feature set (no clock, calendar, ASCII table, help, CGA, high-res modes, or config persistence).

---

## Build Instructions
Built with **Open Watcom 2.0** (`wcl386`, `wlink`, `wmake`):

```bash
export PATH=/opt/watcom/binl64:$PATH
export WATCOM=/opt/watcom
export INCLUDE=/opt/watcom/h
cd source && wmake -f Makefile UPX=1
```

- Output executable: `source/edit.exe` (ignored by `.gitignore`), compressed with `upx --best` when `UPX=1` is set.
- Uncompressed build: `wmake -f Makefile`
- Debug build: `wmake -f Makefile DEBUG=1`
- Clean build: `wmake -f Makefile clean`
- Runtime dependency: `dos4gw.exe` must be available in the mounted DOS directory or `PATH` (copy from `/opt/watcom/binw/dos4gw.exe` when testing in DOSBox).

---

## Testing & Verification in DOSBox
Interactive/visual changes can be verified headlessly using `Xvfb`, `dosbox`, `xdotool`, and ImageMagick `import`:

1. Ensure `source/dos4gw.exe` exists (copied from `/opt/watcom/binw/dos4gw.exe`; ignored by `.gitignore`).
2. Start a virtual framebuffer: `Xvfb :99 -screen 0 1024x768x24` with `DISPLAY=:99`.
3. Launch DOSBox with software texture rendering:
   ```bash
   dosbox --set output=texture --set texture_renderer=software \
     -c "mount c /workspace/edit-zen-remix/source" -c "c:" -c "edit test.md"
   ```
   (Add `/z` before the filename to test Zen mode.)
4. Drive input with `xdotool` (`type`, `key`, `keydown`/`keyup`) and capture screenshots with `import -window root <out.png>`, then inspect the screenshots with `read_file`.
5. Clean up temporary test files in `source/` when done.

---

## Codebase Map (`source/`)
- **`edit.c`**: Application entry (`main`/editor setup), `MemoPadProc`, `EditorProc`, file open/save, `Prep*Menu()` (including `PrepWindowMenu`).
- **`editbox.c`**: Text editing, cursor movement, word navigation, Shift-selection (`DoMultiLines`, `ExtendBlock`, `DeleteTextCmd`), `DoScrolling`, `DoKeyStroke`.
- **`textbox.c`**: Line storage/indexing (`BuildTextPointers`, `TextLineNumber`, `GetTextLine`), rendering (`WriteTextLine`), visual word wrap, syntax highlighting (`SetHighlightType`).
- **`window.c` / `video.c`**: Window borders, `writeline`, `LineLength`, low-level video memory output (`wputs`, `wputch`), color escape parsing.
- **`message.c` / `console.c`**: Event loop (`collect_events`, `dispatch_message`), `SendMessage`/`PostMessage`, BIOS keyboard handling (`getkey`, `getshift`).
- **`menus.c` / `menubar.c` / `popdown.c` / `menu.c`**: Menu definitions (`MainMenu`), menu bar, popdown rendering, `INACTIVE` item handling.
- **`classes.h` / `dflatp.h` / `dfpcomp.h`**: D-Flat+ class inheritance table (`NormalProc` -> `TextBoxProc` -> `EditBoxProc` -> `EditorProc`), macros, and control-character constants.

---

## Coding Conventions & Gotchas
1. **Preserve CRLF (`\r\n`) line endings**: Existing files in `source/` use CRLF. Keep CRLF when editing to avoid whole-file diffs.
2. **C89 / Open Watcom compatibility**: Declare variables at the start of blocks (avoid mid-block declarations and C99-only syntax) so `wcl386` compiles cleanly.
3. **Inline color escape codes**:
   - `CHANGECOLOR` (`19`) is followed by 2 bytes: `fg | 0x80` and `bg | 0x80`.
   - `RESETCOLOR` (`23`) is 1 byte.
   - `LineLength()` returns visible character length (excluding color tokens), while `strlen()` includes them.
   - In `WriteTextLine()`, `lp` and `svlp` alias the same line buffer — inspect/save original text properties (e.g., syntax highlight symbol & column) before inserting block-selection color tokens, and always skip control tokens before inspecting visible characters.
4. **D-Flat+ message flow**: Messages are sent directly to the target window's `wnd->wndproc` (not broadcast) and delegate unhandled messages up the class hierarchy via `DefaultWndProc` / `BaseWndProc`.
5. **Line index maintenance**: Any operation that modifies `wnd->text` or changes wrap width must update or rebuild line offsets via `BuildTextPointers(wnd)` (or `ModTextPointers` for same-line edits when wrap isn't affected).
6. **Selection state**: In `editbox.c`, deleting a marked block (`DeleteTextCmd`) must clear both `ClearTextBlock(wnd)` and the static marking flags (`KeyBoardMarking`, `TextMarking`) so stale selection state does not anchor at `(0, 0)`.
