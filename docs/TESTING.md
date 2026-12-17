# Testing

How to check the port's file readers, its engine and its screens against the original. All commands run from the repository root, with the port built in `build/` and the CD image at `Jak To Działa.iso`. Several checks also need the CD extracted to `work/cd`; the Python tools need Pillow and numpy. `TWTW.PNG` is the original's compiled page file, not a picture.

## Readers and engine

```bash
build/twtw-tool check-vfs "Jak To Działa.iso" work/cd
```

compares the built-in ISO 9660 reader with an extracted copy (all 2534 files must match).

```bash
build/twtw-tool dump-dibs "Jak To Działa.iso" work/dibdump
```

```bash
python3 -I tools/check_dibs.py work/cd work/dibdump
```

decode all 1703 bitmaps with the port's decoder and compare pixels and palettes with Pillow.

```bash
build/twtw-tool dkmm-dump "Jak To Działa.iso" > work/dk_c.txt
```

```bash
python3 -I tools/dkmm.py canonical work/cd/DKCODE/TWTW.PNG > work/dk_py.txt
```

The two page-file dumps (strings, templates, index, all 1668 objects) must be identical: `cmp work/dk_c.txt work/dk_py.txt`.

```bash
build/twtw-tool ani-hash "Jak To Działa.iso" | sort > work/ani_c.txt
```

```bash
python3 -I tools/ani.py hash work/cd | sort > work/ani_py.txt
```

Frame and audio hashes of all 495 animations must be identical (the two damaged `QLVR` files fail in both).

```bash
build/twtw-tool res-dump "Jak To Działa.iso" work/res_c
```

writes the EXE's 41 UI bitmaps (byte-identical to `tools/ne_resources.py` output) and the hand cursor.

`build/twtw-tool selftest "Jak To Działa.iso"` checks every reference in the page data and opens every page and pop-up through the engine.

`tools/port.sh` drives the game headless (Xvfb, dummy audio) for screen tests: `start [--page N]`, `click X Y`, `shot FILE.png`, `stop`.

## Regression against the original

`tools/regress.py` plays a fixed list of screens (`python3 -I tools/regress.py list`) in the original program under Wine (`tools/orig.sh`, set up once with `tools/wine-setup.sh`) and in the port, and compares the pictures. It needs the extracted CD in `work/cd` and Xvfb, xdotool, ImageMagick, Wine.

```bash
python3 -I tools/regress.py capture-orig
```

captures the references once (a few minutes: every screen starts from a fresh launch and goes through the title).

```bash
python3 -I tools/regress.py run
```

captures the port and compares; the exit status is non-zero if any screen differs. Masked out are only the places where Wine itself differs from Windows: the system colours in pop-up title strips (Wine's caption and window-frame colours) and the white squares Wine paints in pop-up shadows, plus per-screen masks for the blinking A–Z lamp and font-rendered Index text. Results go to `work/regress/` (`report.txt`, and `diff/NAME.png` with differences in magenta, masks in blue). The shots are derived from the game's pictures, so they are never committed (the one exception in the repository is the README's `docs/screenshot.png`).
