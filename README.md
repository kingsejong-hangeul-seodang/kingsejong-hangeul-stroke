# Hangul Stroke Data

Stroke order, direction and shape for all **11,172 Hangul syllables** and **51 jamo**, stored as point coordinates.
Useful for handwriting stroke-order checking, writing practice apps, stroke animations and more.

Made by team King Sejong Hangul Seodang with the stroke extractor of our
[correction engine](https://github.com/kingsejong-hangeul-seodang/Python-correction-engine),
which traces stroke centerlines from a font and assembles every syllable.

![Preview](preview.png)

*Numbers = stroke order, circles = stroke start points*

## Files

| File | Contents |
|---|---|
| `hangul_strokes.json` | Stroke data (about 68 MB) |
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

- Characters: all 11,172 precomposed Hangul syllables (가–힣) + 51 standalone jamo (ㄱ–ㅎ, ㅏ–ㅣ, double and compound jamo)
- About 32 points per stroke on average

## How it was made

1. Extract the shape of each jamo and the box where it sits from the font **Noto Sans KR** (Light, weight 300), tracing glyph outlines into stroke centerlines.
2. Attach the standard stroke order and direction to each jamo.
3. Place the jamo into their boxes to assemble all 11,172 syllables (boxes measured on the font's 2,350 common syllables are reused for the rest).

The data is extracted automatically, so strokes may be slightly off in some characters. Please open an issue if you find one.

## License

[SIL Open Font License 1.1](LICENSE)

The data is derived from Noto Sans KR (OFL 1.1), so it is released under the same license.
You may use, modify and redistribute it freely, including commercially.
However, the data may not be sold by itself, and modified versions must stay under the OFL.
