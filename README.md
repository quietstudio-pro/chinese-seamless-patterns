# Chinese Seamless Patterns

**104 free, tileable SVG patterns** — 13 traditional Chinese motifs × 8 colour palettes.
Every file is a clean, hand-coded vector (4000 × 4000 viewBox, no raster images), drawn procedurally with code — not with an image generator — and tiles seamlessly in any direction.

![All 104 patterns: 13 motifs across 8 palettes](preview/sheet-all.png)

---

## What's inside

| | |
|---|---|
| **Files** | `patterns/<palette>-<motif>.svg` — 104 SVGs, 3–70 KB each |
| **Canvas** | `viewBox="0 0 4000 4000"`, one seamless repeat per file |
| **Palettes** | porcelain, cinnabar, ink, sand, indigo, jade, ochre, rose |
| **Motifs** | 13 (see table below) |
| **Index** | `patterns.json` — palette hex values, motif descriptions, full file list |
| **Previews** | `preview/<palette>-<motif>.png` (480 px) and `preview/sheet-all.png` |
| **License** | [CC BY 4.0](LICENSE) — free for personal & commercial use, attribution required |

### Motifs

| id | name | notes |
|---|---|---|
| `dots` | Stippled Dots | Hand-placed dot field with varied dot sizes, evoking paste-resist dyeing |
| `stripes` | Layered Stripes | Diagonal bands in alternating weights, three tones |
| `scales` | Fish Scales | Overlapping semicircle scales, classic bronze & ceramic motif |
| `arches` | Arched Gates | Repeating round-headed arches with stepped pillars |
| `hex` | Hex Lattice | Hexagonal trellis with nested hexagons and centre dot |
| `shippo` | Shippo Seven Treasures | Interlocking circles (七宝 / shippo) |
| `octagram` | Octagram Windows | Square frames with eight-pointed star lines, from window lattice |
| `meander` | Key Fret Meander | Square spiral key-fret (回字纹 / hui-wen) on a fine ruled ground |
| `coin` | Linked Coins | Round coins with square holes (连钱纹 / lianqian) |
| `wave` | Seigaiha Waves | Concentric overlapping wave fans (青海波) |
| `grid` | Rounded Tiles | Rounded square tiles in a three-colour rhythm |
| `diamond` | Diamond Trellis | Diagonal lattice with solid diamonds at intersections |
| `crackle` | Ice Crackle | Jittered grid with branching fracture lines, after ge-ware crackle glaze |

### Palettes

| id | background | primary | dark | light |
|---|---|---|---|---|
| `porcelain` | `#F5F7F8` | `#4C6E8C` | `#1F3346` | `#B7C9D6` |
| `cinnabar` | `#FBF2EC` | `#B03A2E` | `#6E1F1A` | `#E7C3AE` |
| `ink` | `#F8F7F4` | `#1B1B1B` | `#4B4A46` | `#CFCEC6` |
| `sand` | `#F7F0E4` | `#B08968` | `#6B4F3A` | `#E2CDB0` |
| `indigo` | `#F2F4F8` | `#2F4B7C` | `#16233F` | `#AFC0DC` |
| `jade` | `#F1F6F2` | `#3F7D62` | `#1E4A38` | `#BFD8C6` |
| `ochre` | `#FBF6EA` | `#C1873B` | `#7A4E1D` | `#E8D3A8` |
| `rose` | `#FBF1F3` | `#B5586B` | `#6E2B3B` | `#E8C5CE` |

---

## How to use

**1. Download one file** — pick any `patterns/<palette>-<motif>.svg` and drop it into Figma, Illustrator, Inkscape, Affinity Designer, or your browser.

**2. Tile it to any size** — the SVG has a square 4000 × 4000 viewBox; scale it freely, it stays razor-sharp. The edges repeat seamlessly, so `background-repeat: repeat` works out of the box:

```css
.card {
  background-image: url("patterns/porcelain-wave.svg");
  background-size: 240px 240px;
  background-repeat: repeat;
}
```

**3. Recolour** — each palette uses 4 hex values (background, primary, dark, light) listed in `patterns.json`. Search-and-replace the hex codes in an SVG, or swap the colours in your vector editor.

**4. Need a different motif?** Open an issue with the traditional pattern name and a reference link.

---

## License & commercial use

The SVGs in this repository are released under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — see [LICENSE](LICENSE).

- ✅ Personal and commercial use, modification, redistribution of designs made with them.
- ✅ You may sell prints, fabric, packaging, products, and digital designs made from these patterns.
- 📌 **Attribution is required** (for any public/commercial use):

  > Patterns: *Chinese Seamless Patterns* by QuietStudio Pro — https://github.com/quietstudio-pro/chinese-seamless-patterns (CC BY 4.0)

  You may put this line in a credits page, product description, or a comment in your source files.

### No-attribution / ready-to-use pack

If you would rather not credit, or need ready-to-use raster files, there is a paid **Vol. 1 – Porcelain** pack ($12):

- 12 patterns from this collection (porcelain palette)
- 4000 × 4000 px, 300 DPI PNG + JPG
- 3 preview mockups (wallpaper / wrapping paper / fabric)
- Royalty-free commercial license, **no attribution required** (you may not resell the files themselves as a pattern pack)

→ **https://howler07160.gumroad.com/l/klpgih**

The paid pack is a separate 12-pattern set; the 104 SVGs in this repository remain free under CC BY 4.0.

---

## Keywords

`chinese pattern` · `seamless pattern` · `seamless svg` · `traditional chinese pattern` · `porcelain pattern` · `chinoiserie pattern` · `surface design` · `pattern library` · `background pattern` · `shippo` · `seigaiha` · `huiwen` · `ice crackle` · `vector pattern`

---

*All geometry is generated procedurally by code in the upstream workspace; no AI image generators were used.*
