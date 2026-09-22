# Liber Primus sexagesimal 256-byte block — non-rune uses, pass 1

Date: 2026-09-22 (America/New_York).
Source: public scream314 `assets/2014/stage11/{49,50,51}.txt` (== onion `decimal.txt`). Block bytes rebuilt on the cook box; not committed.
Method family: **non-rune readings of the 256-byte sexagesimal block** (file magic, inflate, bitmap, XOR/permute against the published AN END 64-byte hash, AES smoke, 2048-bit self-structure). Explicit leftover after `sexagesimal-block-key-pass1.md` + `sexagesimal-block-transposition-pass1.md` (both NULL on the rune stream).

Not a third rune-side attack. Not SHA-512 preimage. Not a locator retrieve. AN END hex used only as local byte material (already public on the solved page).

Honesty rail: hypothesis only. Prefer FAIL. No solve claim.

## Block identity

- n = **256**, unique = **161**, entropy = **7.16184** bits/byte
- sha256 = `8db2a93497bc02bbf0ab07ac3cf96edd227fec630232c04ea35493d3a7d7b65e`
- head = `cbe7a7ba61ed7eb75cf99cdef704b7d479ca0f2166893b576de0ad1996428d85`
- Matches scream314 decimal listing byte-for-byte. **PASS_ALIGN.**

## Grid

| test | result |
|---|---|
| raw magic | (none) |
| zlib/gzip/raw inflate at off 0 | (none) |
| inflate at off 1..15 | 0 hits |
| XOR×ANEND magic | (none) |
| XOR printable>0.85 | (none) |
| perm tiled-ANEND magic/inflate | magic=[] inflate=False |
| RSA halves prime (BE) | p=False q=False |
| whole 2048-bit prime | BE=False LE=False |
| AES smoke magic | (none) |
| null random-256 magic/inflate (200) | 0/0 |

### Bitmap ones-fraction (not a decode)

- w8: ones_frac=0.493 (1010/2048 bits)
- w16: ones_frac=0.493 (1010/2048 bits)
- w32: ones_frac=0.493 (1010/2048 bits)
- w64: ones_frac=0.493 (1010/2048 bits)
- w128: ones_frac=0.493 (1010/2048 bits)
- w256: ones_frac=0.493 (1010/2048 bits)

## What kills the family (this grid)

1. **No file payload.** Raw block has no PNG/JPEG/ZIP/GZIP/ELF/PEM magic; inflate fails at every small offset.
2. **XOR / permute vs AN END stays high-entropy.** No magic, no high printable ASCII.
3. **Not a trivial RSA object.** Halves are not both prime; whole 2048-bit value is even or composite under MR.
4. **AES smoke does not emit a recognizable container.**
5. **Matches the null.** Random 256-byte blocks show the same (near-zero) magic/inflate rate.
6. **Rune-side already burned.** This pass was the named non-rune leftover; it does not reopen key/transposition.

## What was not run

- Full RSA against the 2014 Cicada public moduli (key material not on this box this cook).
- Permuting Liber Primus **page JPEG** bytes under rank(K1) (would need raw page streams; out of notes-only scope to commit).
- Using K1 as an outguess password (outguess family already burned).
- Publishing or fetching any locator derived from AN END.

## Verdict

**NULL_ATTACK** (PASS_ALIGN, non-rune grid inside the null).

On the public 256-byte sexagesimal block, non-rune readings (magic/inflate/bitmap/XOR-permute-vs-ANEND/AES-smoke/2048-bit self-structure) do not yield a recoverable payload. No solve. LP2 0–55 unsolved.

Leftover “non-rune uses of the 256-byte block” is **burned for this grid**. Reopen only with new external key material (e.g. verified 2014 modulus on box) or a newly located ciphertext the block could key.

Artifacts: `/workspace/cook-2026-09-22-cd/liber/sexagesimal-block-nonrune-pass1.json`, `/workspace/cook-2026-09-22-cd/liber/sexagesimal-block-nonrune-pass1.md`, script `sexagesimal-block-nonrune-pass1.py`, local `sexagesimal-k1.bin` (not for commit).
