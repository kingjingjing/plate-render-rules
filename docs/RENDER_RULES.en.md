# License Plate Rendering Rules — English Summary

> The authoritative specification is the Chinese document [`RENDER_RULES.zh-CN.md`](RENDER_RULES.zh-CN.md). This English summary is provided for international readers; in case of any discrepancy, the Chinese version prevails.
> Rule baseline: 2026-12-11 21:37 (final sign-off).

## Scope

This specification defines the definitive rendering parameters for 17 categories of Chinese license plates (18 variants, counting the police plate's front/rear separator split). It supports three linked uses: **rendering** standard plates from rules, **restoring** blurred plates already present in surveillance imagery, and **re-recognizing** the restored images with OCR. It is not for generating plates for real-world use. See the project README for the full legal-use statement.

## Global rules

| Item | Value |
|---|---|
| Scale | 2 px/mm; canvas margin 48 px |
| Corner radius | 10 mm (440/480-wide plates), 8 mm (220-wide plates) |
| Border | 3.4 mm, single flat stroke; outer gap 1.25 mm (blue plate 1.5 mm) |
| Contour holes | evenodd cut-outs; car plates 18×6 mm capsule; motorcycle/e-bike r=4.2 mm round; temporary plates none |
| Metallic texture | horizontal brushing + angled reflection + top reflection; two alpha presets (light/dark backgrounds) |
| Drop shadow | 4 layers: cold rim light, large soft, medium, contact |
| Emboss | 5-layer stamped-letter algorithm on all characters (shadow / back bevel / light bevel / face); black-text and white-text presets |
| Separator | Centered on the midpoint between the **visible ink edges** of adjacent characters, not the slot center; the EV badge and the greenLarge yellow/green boundary share this center |

## Typography

Three groups of solid outline glyph data, plus a dedicated EV mixed alphabet (no hand-drawn glyphs):

- **Group 1** `PLATE_CONTOUR_GLYPHS` (H=374): EV numerals 0–9, rounded bold.
- **Group 2** `PLATE_FONT_DIGITS` (H=1440): numerals for all non-EV plates, upright bold.
- **Group 3** `PLATE_FONT_LETTERS` (H=1440): letters A–Z for all plates, square-head bold.
- **EV mixed alphabet** `PLATE_ENERGY_MIX` (H=180, w=90): letters `C D G K Q R S W` use rounded glyphs (EV only); the other 18 letters stay square-head. Routed only for `greenSmall` / `greenLarge`.
- Chinese characters: province abbreviations use CNPlate with stroke weight `SW=0.006`; the seven suffix characters 「警/澳/港/学/领/使/挂」 use Microsoft YaHei regular with `SW=0.005`.

## Plate categories

| # | Category | Style ID | Size (mm) | Colors |
|---|---|---|---|---|
| 01 | Small passenger car | `blue` | 440×140 | deep blue / white |
| 02 | Large passenger car | `yellow` | 440×140 | yellow / black |
| 03 | New-energy (small) | `greenSmall` | 480×140 | green gradient / black |
| 04 | New-energy (large) | `greenLarge` | 480×140 | yellow-green / black |
| 05 | Police (front) | `whitePolice` | 440×140 | white / black + red suffix, round dot |
| 06 | Police (rear) | `whitePoliceRear` | 440×140 | white / black + red suffix, square dot |
| 07 | Hong Kong/Macao entry | `blackHkMo` | 440×140 | black / white, suffix 港/澳 |
| 08 | Diplomatic | `blackDiplomat` | 440×140 | black / white |
| 09 | Driving school | `yellowCoach` | 440×140 | yellow / black, suffix 学 |
| 10 | Civil aviation | `greenCivil` | 440×140 | green / white |
| 11 | Electric bicycle | `greenEbike` | 220×140 | green / white |
| 12 | Temporary (city) | `tempCity` | 220×140 | light blue / black |
| 13 | Temporary (intercity) | `tempCross` | 220×140 | brown-yellow / black |
| 14 | Large vehicle rear / trailer | `heavyRear` | 440×220 | yellow / black, two rows |
| 15 | Embassy car | `envoy` | 440×140 | black / white, suffix 使 |
| 16 | Consulate car | `consulate` | 440×140 | black / white, suffix 领 |
| 17 | Motorcycle | `motorcycle` | 220×140 | yellow / black, two rows |
| 18 | Police motorcycle | `policeMotor` | 220×140 | white / black + red suffix, two rows |

## Mounting hole positions

One "position" equals the hole's own dimension: horizontal shift = hole length 18 mm; vertical shift = hole width 6 mm.

- Default car plates: 4 holes (2 columns × 2 rows), 12.5 mm from top/bottom edges.
- `heavyRear`: left/right holes shifted outward 18 mm (x 100→82 / 340→358); top row down 6 mm; bottom row restored to y=207.5 mm.
- `motorcycle` / `policeMotor`: two round holes r4.2 mm at x=30/190, y shifted down 6 mm to 18.5 mm.
- `blue`, `yellow`, `greenCivil`, `blackHkMo`, `consulate`, `envoy`, `yellowCoach`, `whitePolice`, `whitePoliceRear`: left column shifted right 18 mm (x 100→118), right column unchanged.
- `greenEbike`: two round holes r4.2 mm shifted toward center by 36 mm (x 30/190 → 66/154), y=18.5 mm.
- Temporary plates: no holes.
- New-energy plates: x=120/360 mm.

## Colors

- Yellow (all yellow-family plates): solid `#f5a911`.
- Blue: deep blue `#011b7a`.
- Police red suffix: `#d5232b`.
- greenLarge: base yellow `#f5a911`, green inset `#80ff4c`; yellow/green boundary at the EV badge center (x=137 mm), with 10 mm yellow transitions on top/bottom/right and 10 mm green corner radius.
- EV badge radius: 16 mm; fuel-plate separator radius = `slot width × 0.56` (police front plate uses 10 mm as reference → radius 5.6 mm).

## Verification

Every parameter is backed by a rendered verification image in the [`gallery/`](../gallery/) directory, with hook-measured coordinates annotated. The 18-item, 1:1 overview is [`全类型号牌-总定稿完整图.png`](../gallery/overview/全类型号牌-总定稿完整图.png).
