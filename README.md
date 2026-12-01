# Hangeul Stroke Data

Stroke order, direction and shape for all **11,172 Hangeul syllables** and **51 jamo**, stored as point coordinates.
Useful for handwriting stroke-order checking, writing practice apps, stroke animations and more.

Made by team King Sejong Hangeul Seodang with the stroke extractor of our
[correction engine](https://github.com/kingsejong-hangeul-seodang/Python-correction-engine),
which traces stroke centerlines from a font and assembles every syllable.

![Preview](preview.png)

*Numbers = stroke order, circles = stroke start points*

## Files

| File | Contents |
|---|---|
| `hangeul_strokes.json` | Stroke data (about 68 MB) |
| `preview.png` | A few characters drawn from the data |
| `LICENSE` | SIL Open Font License 1.1 |

## Format

Each character maps to a list of strokes.

```json
{
  "가": [
    {"order": 1, "jamo": "ㄱ", "role": "cho",  "points": [[0.1016, 0.1731], [0.1271, 0.168], ...]},
    {"order": 2, "jamo": "ㅏ", "role": "jung", "points": [...]},
    {"order": 3, "jamo": "ㅏ", "role": "jung", "points": [...]}
  ],
  "ㄱ": [...]
}
```

| Field | Meaning |
|---|---|
| `order` | Stroke order (starts at 1) |
| `jamo` | The jamo this stroke belongs to |
| `role` | Position of the jamo: `cho` initial consonant, `jung` vowel, `jong` final consonant |
| `points` | Points along the stroke as `[x, y]`, with the character cell scaled to 0–1 (x grows to the right, y grows downward). The point order is the writing direction |

- Characters: all 11,172 precomposed Hangeul syllables (가–힣) + 51 standalone jamo (ㄱ–ㅎ, ㅏ–ㅣ, double and compound jamo)
- About 32 points per stroke on average

## Usage

```python
import json

with open("hangeul_strokes.json", encoding="utf-8") as f:
    strokes = json.load(f)

for s in strokes["한"]:
    start, end = s["points"][0], s["points"][-1]
    print(s["order"], s["jamo"], s["role"], "start", start, "end", end)
```

```
1 ㅎ cho start [0.3222, 0.0781] end [0.3222, 0.1797]
2 ㅎ cho start [0.0781, 0.1856] end [0.5684, 0.1856]
3 ㅎ cho start [0.3025, 0.2872] end [0.3025, 0.2872]
4 ㅏ jung start [0.7148, 0.082] end [0.7148, 0.5469]
5 ㅏ jung start [0.7188, 0.3125] end [0.8594, 0.3125]
6 ㄴ jong start [0.2503, 0.6797] end [0.793, 0.9062]
```

A closed stroke such as the circle of ㅇ/ㅎ starts and ends at the same point.

## How it was made

1. Extract the shape of each jamo and the box where it sits from the font **Noto Sans KR** (Light, weight 300), tracing glyph outlines into stroke centerlines.
2. Attach the standard stroke order and direction to each jamo.
3. Place the jamo into their boxes to assemble all 11,172 syllables (boxes measured on the font's 2,350 common syllables are reused for the rest).

The data is mostly extracted automatically (with some hand fixes), so strokes may be slightly off in some characters. Please open an issue if you find one.

### Reproduce

| Item | Value |
|---|---|
| Font | Noto Sans KR variable font, version 2.004, from [google/fonts](https://github.com/google/fonts/tree/main/ofl/notosanskr) (`NotoSansKR[wght].ttf`), instanced at `wght=300` |
| Extractor | [Python-correction-engine](https://github.com/kingsejong-hangeul-seodang/Python-correction-engine) commit `7225ccd` (`app/core/stroke_vectorizer/`) |
| Manual fixes | Some jamo strokes (mainly ㅂ, ㅀ, ㅒ, ㅝ, ㄽ, ㅆ) were adjusted by hand with the extractor's editor (`app/core/stroke_vectorizer/editor.py`), so running the commands below gives slightly different data |

```bash
# 1. Make the Light (wght 300) instance of the variable font
python -c "from fontTools.ttLib import TTFont; from fontTools.varLib import instancer; \
instancer.instantiateVariableFont(TTFont('NotoSansKR[wght].ttf'), {'wght': 300}).save('data/fonts/NotoSansKR-Light.ttf')"

# 2. In the correction engine repo: extract jamo and boxes, then assemble all syllables
python -m app.core.stroke_vectorizer.extract --font NotoSansKR-Light
python -m app.core.stroke_vectorizer.compose --all --font NotoSansKR-Light
# → data/extracted/NotoSansKR-Light/composed_all.json (= hangeul_strokes.json)
```

## License

[SIL Open Font License 1.1](LICENSE)

The data is derived from Noto Sans KR (OFL 1.1), so it is released under the same license.
You may use, modify and redistribute it freely, including commercially.
However, the data may not be sold by itself, and modified versions must stay under the OFL.
