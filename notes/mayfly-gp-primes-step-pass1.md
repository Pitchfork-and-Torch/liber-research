# Liber Primus Mayfly GP-primes-as-step pass 1 (onion 23-26)

Date: 2026-09-22 (America/New_York).
Source: public Liber Primus rune transcription on the cook box (`liber-primus-rtkd.txt`).
Method family: **GP prime as reading step / sort key / skip** on Mayfly (onion 23-26).
Sibling of `mayfly-numbers-direction-pass1.md` (GP **index** 0..28 as step). Explicit leftover there: “Using GP **primes** (2,3,5,...) instead of GP **indices** as the step.”

Not the GP-index Mayfly grid (already NULL). Not Mobius / sexagesimal / Spiral-Branches / Branches fork / Spirals 3-7 / rail / Playfair / Vigenere DJUBEI / totient / outguess reruns.

Honesty rail: no claimed solve unless A WARNING / WELCOME / AN END / PARABLE replay and continuous 3301-style English. Every gloss is HYPOTHESIS. Prefer FAIL.

## Alignment

Section stream: **n = 1021**, raw IOC **0.03427** (1/29 = 0.03448). Flat. **PASS_ALIGN.**

| onion | rtkd | n | lines | words | head | IOC |
|---|---|---|---|---|---|---|
| 23 | 38 | 213 | 10 | 52 | `UAWNGGXDGIBIEOTBIYEAGSAE` | 0.03189 |
| 24 | 39 | 270 | 12 | 73 | `DRFEJAENCHWEOIAPEAWMLWOE` | 0.03324 |
| 25 | 40 | 273 | 12 | 66 | `HNGWXCXYSPCOERBYJNGEINGA` | 0.03326 |
| 26 | 41 | 265 | 12 | 69 | `IAONEAOJYEOXEAAIANDNGHPE` | 0.03362 |

## Calibration

- A_WARNING: ok=True head=`AWARNNGBELIEUENOTHNGFROMTHISBOOCEXCEPTWHATYOUCNOWTOBETRUETES`
- WELCOME: ok=True head=`WELCOMEWELCOMEPILGRIMTOTHEGREATJOURNEYTOWARDTHEENDOFALLTHNGS`
- AN_END: ok=True head=`ANENDWITHINTHEDEEPWEBTHEREEXISTSAPAGETHATHASHESTOITISTHEDUTY`
- PARABLE: ok=True head=`PARABLELICETHEINSTARTUNNELNGTOTHESURFACEWEMUSTSHEDOUROWNCIRC`

**PASS_CALIB = True.** Engine self-test CONTROL_OK=True (order_by_prime roundtrip=True).

## Definition of the family

Number at each rune = Gematria Primus **prime** for that rune (PRIME = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109]), not the index 0..28.

| mode | rule |
|---|---|
| identity | control |
| skip_fwd_prime | emit; step = PRIME[g] forward; fill unseen |
| skip_back_prime | same, backward |
| cumulative_prime | walk i := (i + PRIME[g]) mod n; fill rest |
| direction_sign_prime | even prime => +1 else -1 (only F=2 even) |
| order_by_prime | stable sort by (PRIME[g], index) |
| order_by_prime_desc | stable sort by (-PRIME[g], index) |
| step_mod_prime | mul-mod step = PRIME[g0] nudged coprime to n |
| caesar_by_prev_prime | p[i]=(c[i]-PRIME[c[i-1]]) mod 29 |
| caesar_prev_prime_totient | p[i]=(c[i]-(PRIME[c[i-1]]-1)) mod 29 |
| skip_fwd_prime_m1 | step = PRIME[g]-1 forward |
| skip_back_prime_m1 | step = PRIME[g]-1 backward |

Targets: whole Mayfly concat + each onion page. F modes: none, drop_before. Total cells: 5 × 12 × 2 = **120** trials.

## Results

Identity on raw Mayfly stream: **0** cribs ≥5 (none).
Random-perm null (40, seed 3301): mean cribs=0.100, max=1.
Strict hits (new crib ≥6 or 3-word run): **0**.
Interesting near-misses (any new crib or run): **4**.
Non-identity cells with crib count > identity: **4** / 110.

### Top cells

| name | f | n | ioc | cribs | runs | head |
|---|---|---|---|---|---|---|
| `mayfly_stream/skip_back_prime` | drop_before | 984 | 0.03552 | ['THNGS'] | [] | `UNGUAXEANGRLNCSTHIIOEGLIYIOEOEAUTHHIAJNGXNGYXWTH` |
| `mayfly_stream/skip_fwd_prime_m1` | drop_before | 984 | 0.03552 | ['THNGS'] | [] | `UWPOENONDAEPAEEADOAJAEOTCURNATWTMCCHUTEANYIAEASI` |
| `onion_25/skip_fwd_prime` | none | 273 | 0.03326 | ['DEATH'] | [] | `HGGEIAEBOEAEOBTHYJBOTHWCNSOLLXRLELIAECTHAEYGGOEC` |
| `onion_23/skip_fwd_prime_m1` | none | 213 | 0.03189 | ['THNGS'] | [] | `UWPSRIAESJATSULREAHAJCBFYCTRNGXCOEIAWEYBRDXGWUOO` |
| `onion_24/caesar_by_prev_prime` | drop_before | 258 | 0.03589 | [] | [] | `DTHWTHBACAPOESOEXXFWNGOJNTHEAAAJAEOTEOFFJOOFPSXO` |
| `onion_24/caesar_prev_prime_totient` | drop_before | 258 | 0.03571 | [] | [] | `DOHOEAEGAEXDTDSSUHOEREOIOFAEAEEOYRBPUUEORRUXTSRE` |
| `mayfly_stream/identity` | drop_before | 984 | 0.03552 | [] | [] | `UAWNGGXDGIBIEOTBIYEAGSAEPWMEAEOJEOWHIGEABUYHYNGW` |
| `mayfly_stream/skip_fwd_prime` | drop_before | 984 | 0.03552 | [] | [] | `UNGDBLRIAIAUXMEMEAYGYOEMNGUAXOCLBNGHIEANGIUOMYOE` |
| `mayfly_stream/cumulative_prime` | drop_before | 984 | 0.03552 | [] | [] | `UNGDBLRIAIAUXMEMEAYGYOEMNGUAXOCLBNGHIEANGIUOMYOE` |
| `mayfly_stream/direction_sign_prime` | drop_before | 984 | 0.03552 | [] | [] | `UNGJNGTGJLTOENGHUNGOWXOWSYHISEOBWHNCEAREAANRTATP` |
| `mayfly_stream/order_by_prime` | drop_before | 984 | 0.03552 | [] | [] | `UUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUTHTH` |
| `mayfly_stream/order_by_prime_desc` | drop_before | 984 | 0.03552 | [] | [] | `EAEAEAEAEAEAEAEAEAEAEAEAEAEAEAEAEAEAEAEAEAEAEAEA` |
| `mayfly_stream/step_mod_prime` | drop_before | 984 | 0.03552 | [] | [] | `UXIYPJGHREACEJRTNSTHGOUIACOEYAEWPMLAEMIAYAEJIAGU` |
| `mayfly_stream/skip_back_prime_m1` | drop_before | 984 | 0.03552 | [] | [] | `UJTRUJHYHOEXAXEAIAAECWSHDUJTEOOEICEOLUWINGMDNGXY` |
| `onion_24/caesar_by_prev_prime` | none | 270 | 0.03508 | [] | [] | `DTHETTHBACAPOESOEXXFWNGOJNTHEAAAJAEOTEOFFJOOXPPS` |

### Near-miss detail (HYPOTHESIS only)

- `mayfly_stream/skip_back_prime` f=drop_before: cribs=['THNGS'] new=['THNGS'] runs=[] head=`UNGUAXEANGRLNCSTHIIOEGLIYIOEOEAUTHHIAJNGXNGYXWTH`
- `mayfly_stream/skip_fwd_prime_m1` f=drop_before: cribs=['THNGS'] new=['THNGS'] runs=[] head=`UWPOENONDAEPAEEADOAJAEOTCURNATWTMCCHUTEANYIAEASI`
- `onion_23/skip_fwd_prime_m1` f=none: cribs=['THNGS'] new=['THNGS'] runs=[] head=`UWPSRIAESJATSULREAHAJCBFYCTRNGXCOEIAWEYBRDXGWUOO`
- `onion_25/skip_fwd_prime` f=none: cribs=['DEATH'] new=['DEATH'] runs=[] head=`HGGEIAEBOEAEOBTHYJBOTHWCNSOLLXRLELIAECTHAEYGGOEC`

## What kills the family (this grid)

1. **No continuous English.** No 3-word 3301 content run; no new crib ≥6 that beats the random-perm ceiling with surrounding readable text.
2. **Inside the null.** Crib counts match random-permutation noise on the same stream.
3. **IOC stays ~1/29** under permutations; caesar-by-prev-prime substitutions also stay flat.
4. **Section cut is not the excuse.** Per-page and whole-stream grids agree.
5. **Calibration is not the excuse.** A WARNING / WELCOME / AN END / PARABLE replay.
6. **Index sibling already NULL** (`mayfly-numbers-direction-pass1.md`); primes sibling matches.

## What was not run

- Whole LP2 0-55 under the same prime-step walk (longer null of same family).
- 2016 deep-web hash digits as the step stream (different artifact).
- Pixel-measured section-art geometry as numeric key (next leftover).
- GP-index Mayfly modes (already burned 2026-09-17).

## Verdict

**NULL_ATTACK** (PASS_ALIGN, PASS_CALIB, CONTROL_OK, attack inside the null).

On onion 23-26, reading with each rune's Gematria Primus **prime** as skip, sort key, mul-mod step, sign bit, or prior-rune differential does not yield continuous 3301-style English. No solve. LP2 0-55 unsolved.

Idle leftover “GP primes as step” (Mayfly sibling) is **burned for this grid**. Do not recook the same cells.

Artifacts: `/workspace/cook-2026-09-22-cd/liber/mayfly-gp-primes-step-pass1.json`, `/workspace/cook-2026-09-22-cd/liber/mayfly-gp-primes-step-pass1.md`, script `mayfly-gp-primes-step-pass1.py`.
