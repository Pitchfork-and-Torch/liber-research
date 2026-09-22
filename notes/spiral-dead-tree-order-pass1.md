# Liber Primus Spiral and Dead Tree layout-order pass 1 (onion 54-55)

Date: 2026-09-22 (America/New_York).
Source: public Liber Primus rune transcription on the cook box (`liber-primus-rtkd.txt`).
Method family: **spiral/ring + dead-tree reading-order transposition** on Spiral and Dead Tree (onion 54-55).
Motivated by inventory §1 section name; Spirals/Spiral-Branches layout burned on other cuts; Pass D pixel geometry on 54-55 is a different family.

Preceded by `notes/idle-reopen-2026-09-22.md` (reopen gates negative). Not a recook of spiral-branches / mayfly primes-step / pixel section-art / sexagesimal non-rune.

Honesty rail: no claimed solve unless A WARNING / WELCOME / AN END / PARABLE replay and continuous 3301-style English. Every gloss is HYPOTHESIS.

## Alignment

Section stream: **n = 161**, raw IOC **0.03362** (1/29 = 0.03448). Flat. **PASS_ALIGN.**

| onion | rtkd | n | lines | words | head | IOC |
|---|---|---|---|---|---|---|
| 54 | 69 | 76 | 4 | 19 | `NGAEMIWSBXMSEOGDTHAEFIAA` | 0.03789 |
| 55 | 70 | 85 | 5 | 28 | `AEJOESRMYLOHOAECTHGWWLAE` | 0.03249 |

## Calibration

- A_WARNING: ok=True head=`AWARNNGBELIEUENOTHNGFROMTHISBOOCEXCEPTWHATYOUCNOWTOBETRUETES`
- WELCOME: ok=True head=`WELCOMEWELCOMEPILGRIMTOTHEGREATJOURNEYTOWARDTHEENDOFALLTHNGS`
- AN_END: ok=True head=`ANENDWITHINTHEDEEPWEBTHEREEXISTSAPAGETHATHASHESTOITISTHEDUTY`
- PARABLE: ok=True head=`PARABLELICETHEINSTARTUNNELNGTOTHESURFACEWEMUSTSHEDOUROWNCIRC`

**PASS_CALIB = True.** Engine self-test CONTROL_OK=True.

## Grid

150 trials (2 pages + concat page-wise + concat rev-pages + concat section-wise × 15 modes × F none/drop_before).

Modes: identity, spiral_cw, spiral_ccw, spiral_center_cw, spiral_center_ccw, spiral_cw_then_rev, boustrophedon, reverse_rows, cols_then_rows, odd_then_even, even_then_odd, reverse_each_row, fallen_tree, short_lines_first, long_lines_first.

Identity cribs ≥5: ['DJUBEI'].
Random-perm null (40, seed 3301): mean cribs=0.050, max=1.
Strict hits (new crib ≥6 or 3-word run): **0**.
Interesting near-misses: **0**.

### Top cells

| name | f | n | ioc | cribs | head |
|---|---|---|---|---|---|
| `onion_54/identity` | drop_before | 73 | 0.03995 | ['DJUBEI'] | `NGAEMIWSBXMSEOGDTHAEIAABCUWRBEAXIMUCPHNGLEOMSDIA` |
| `onion_54/spiral_ccw` | drop_before | 73 | 0.03995 | ['DJUBEI'] | `NGEAEOCXDJUBEIBRWUCBAIAAETHDGEOSMXBSWIMAEEEAEIGX` |
| `onion_54/spiral_center_ccw` | drop_before | 73 | 0.03995 | ['DJUBEI'] | `EEAEIGXGSESEOTHTHESTHOECEAIMCEOHBPIADSMEOLNGHPCU` |
| `onion_54/spiral_cw_then_rev` | drop_before | 73 | 0.03995 | ['DJUBEI'] | `EEAEIGXGSESEOTHTHESTHOECEAIMCEOHBPIADSMEOLNGHPCU` |
| `onion_54/reverse_rows` | drop_before | 73 | 0.03995 | ['DJUBEI'] | `CXDJUBEIEOEEAEIGXGSESEOTHTHESTHOECEAIMEAXIMUCPHN` |
| `onion_54/odd_then_even` | drop_before | 73 | 0.03995 | ['DJUBEI'] | `EAXIMUCPHNGLEOMSDIAPBHEOCCXDJUBEINGAEMIWSBXMSEOG` |
| `onion_54/even_then_odd` | drop_before | 73 | 0.03995 | ['DJUBEI'] | `NGAEMIWSBXMSEOGDTHAEIAABCUWRBEOEEAEIGXGSESEOTHTH` |
| `onion_54/short_lines_first` | drop_before | 73 | 0.03995 | ['DJUBEI'] | `CXDJUBEIEAXIMUCPHNGLEOMSDIAPBHEOCEOEEAEIGXGSESEO` |
| `onion_54/long_lines_first` | drop_before | 73 | 0.03995 | ['DJUBEI'] | `NGAEMIWSBXMSEOGDTHAEIAABCUWRBEAXIMUCPHNGLEOMSDIA` |
| `onion_54/identity` | none | 76 | 0.03789 | ['DJUBEI'] | `NGAEMIWSBXMSEOGDTHAEFIAABCUWRBEAFXIMUCPHNGLEOMSD` |
| `onion_54/spiral_ccw` | none | 76 | 0.03789 | ['DJUBEI'] | `NGEAEOCXDJUBEIBRWUCBAIAFAETHDGEOSMXBSWIMAEFEEAEI` |
| `onion_54/spiral_center_ccw` | none | 76 | 0.03789 | ['DJUBEI'] | `FEEAEIGXGSESEOTHTHESTHOECEAIMCEOHBFPIADSMEOLNGHP` |

## What kills the family (this grid)

1. **No continuous English.** No credible 3-word 3301 run above null.
2. **Inside the null.** Crib counts match random-permutation ceiling.
3. **IOC stays ~1/29** under every permutation (expected).
4. **Calibration is not the excuse.** Known pages replay on the same parser.
5. **Section cut is not the excuse.** Spirals 3–7 and Spiral-Branches 40–53 already NULL; this closes 54–55 layout.

## What was not run

- Hand-traced spiral pitch (reopen gate; not present).
- 2014 Cicada modulus / RSA vs sexagesimal block (reopen gate; not on box).
- Hash-algo catalog (BLAKE/Streebog/…) on An End locator (secondary; not this family).
- Recook of burned Wave C grids.

## Verdict

**NULL_ATTACK** (PASS_ALIGN, PASS_CALIB, CONTROL_OK, attack inside the null).

On onion 54–55, spiral/ring/dead-tree layout readings do not yield continuous 3301-style English. No solve. LP2 0–55 unsolved.

Do not recook this layout-order grid on 54–55 without a new independent layout measurement.

Desk summary JSON / attack script stayed on the cook box and are not committed.
