# GurgleApps Word Clock — Faceplate Technical Reference

**Version 1.1.1 · Raspberry Pi Pico W / WS2812B 8×8 matrix**

This document is an authoritative technical reference for the fixed 8×8 LED
faceplate used in the GurgleApps Word Clock. It covers the physical letter
layout, all bitmap encodings, word locations, pixel usage maps and free pixel
analysis. It is intended to remove the need to reverse-engineer bitmaps during
future development.

---

## 1. Coordinate System

The matrix is addressed as **row × column**, both zero-indexed, with the
origin at the **top-left**.

```
         Col 0  Col 1  Col 2  Col 3  Col 4  Col 5  Col 6  Col 7
Row 0  [  H      A      T      W      E      N      T      Y  ]
Row 1  [  F      I      F      V      T      E      E      N  ]
Row 2  [  L      F      *      P      A      S      T      O  ]
Row 3  [  N      I      N      E      I      G      H      T  ]
Row 4  [  O      N      E      T      H      R      E      E  ]
Row 5  [  T      W      E      L      E      V      E      N  ]
Row 6  [  F      O      U      R      F      I      V      E  ]
Row 7  [  S      I      X      S      E      V      E      N  ]
```

**Pixel index** (used by the WS2812B color array):  
`index = row × 8 + col`  (0–63, row-major order)

**Bitmap bit encoding** within a single row byte:  
`bit 7 = col 0` (MSB), `bit 0 = col 7` (LSB)  
A pixel at column `c` is lit when: `byte & (1 << (7 - c))` is non-zero.

---

## 2. Faceplate Letter Map

```
     C0  C1  C2  C3  C4  C5  C6  C7
R0 [  H   A   T   W   E   N   T   Y ]   HATWENTY
R1 [  F   I   F   V   T   E   E   N ]   FIFVTEEN
R2 [  L   F   *   P   A   S   T   O ]   LF*PASTO
R3 [  N   I   N   E   I   G   H   T ]   NINEIGHT
R4 [  O   N   E   T   H   R   E   E ]   ONETHREE
R5 [  T   W   E   L   E   V   E   N ]   TWELEVEN
R6 [  F   O   U   R   F   I   V   E ]   FOURFIVE
R7 [  S   I   X   S   E   V   E   N ]   SIXSEVEN
```

Note: `*` at R2C2 is a decorative pixel with no letter value. It is the only
pixel that is **permanently free** — never lit by any clock word under any
hour/minute combination.

---

## 3. Word Bitmap Reference

Each entry lists: the word displayed, which rows and columns are lit, and the
8-byte bitmap (one byte per row, R0–R7).

Columns are listed as the physical faceplate letters that light up. Where a
word uses non-contiguous columns in the same row (e.g. FIVE from `FIFVTEEN`),
the skipped columns are noted.

---

### 3.1 Connectors

#### `past` → PAST

| Attribute | Value |
|---|---|
| Faceplate letters | P A S T |
| Row | 2 |
| Columns | 3, 4, 5, 6 |
| Contiguous | Yes |

```
Bitmap:  [0x00, 0x00, 0x1e, 0x00, 0x00, 0x00, 0x00, 0x00]
Row 2:   0x1e = 0001 1110  →  C3(P) C4(A) C5(S) C6(T)
```

Visual:
```
R0 [ .  .  .  .  .  .  .  . ]
R1 [ .  .  .  .  .  .  .  . ]
R2 [ .  .  .  P  A  S  T  . ]
R3 [ .  .  .  .  .  .  .  . ]
...
```

---

#### `to` → TO

| Attribute | Value |
|---|---|
| Faceplate letters | T O |
| Row | 2 |
| Columns | 6, 7 |
| Contiguous | Yes |

```
Bitmap:  [0x00, 0x00, 0x03, 0x00, 0x00, 0x00, 0x00, 0x00]
Row 2:   0x03 = 0000 0011  →  C6(T) C7(O)
```

Note: `TO` shares column 6 (T) with `PAST`. They are never displayed
simultaneously — PAST is used for minutes 5–30, TO for minutes 35–55.

---

### 3.2 Hour Words

#### `h_1` → ONE

| Attribute | Value |
|---|---|
| Faceplate letters | O N E |
| Row | 4 |
| Columns | 0, 1, 2 |

```
Bitmap:  [0x00, 0x00, 0x00, 0x00, 0xe0, 0x00, 0x00, 0x00]
Row 4:   0xe0 = 1110 0000  →  C0(O) C1(N) C2(E)
```

---

#### `h_2` → TWO

| Attribute | Value |
|---|---|
| Faceplate letters | T W (R5), O (R6) |
| Rows | 5, 6 |
| Columns | R5: 0,1 · R6: 1 |
| Contiguous | No — spans two rows, non-contiguous columns |

```
Bitmap:  [0x00, 0x00, 0x00, 0x00, 0x00, 0xc0, 0x40, 0x00]
Row 5:   0xc0 = 1100 0000  →  C0(T) C1(W)
Row 6:   0x40 = 0100 0000  →  C1(O)
```

Note: TWO is the only hour word spanning two rows. The T and W are from
`TWELEVEN` (R5), the O from `FOURFIVE` (R6). The word reads diagonally
down-left on the physical clock face.

---

#### `h_3` → THREE

| Attribute | Value |
|---|---|
| Faceplate letters | T H R E E |
| Row | 4 |
| Columns | 3, 4, 5, 6, 7 |

```
Bitmap:  [0x00, 0x00, 0x00, 0x00, 0x1f, 0x00, 0x00, 0x00]
Row 4:   0x1f = 0001 1111  →  C3(T) C4(H) C5(R) C6(E) C7(E)
```

Row 4 contains both ONE (cols 0–2) and THREE (cols 3–7) — they share the row
but never conflict because only one hour is ever displayed.

---

#### `h_4` → FOUR

| Attribute | Value |
|---|---|
| Faceplate letters | F O U R |
| Row | 6 |
| Columns | 0, 1, 2, 3 |

```
Bitmap:  [0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xf0, 0x00]
Row 6:   0xf0 = 1111 0000  →  C0(F) C1(O) C2(U) C3(R)
```

---

#### `h_5` → FIVE

| Attribute | Value |
|---|---|
| Faceplate letters | F I V E |
| Row | 6 |
| Columns | 4, 5, 6, 7 |

```
Bitmap:  [0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x0f, 0x00]
Row 6:   0x0f = 0000 1111  →  C4(F) C5(I) C6(V) C7(E)
```

Row 6 contains both FOUR (cols 0–3) and FIVE (cols 4–7) — they partition the
row cleanly with no overlap.

---

#### `h_6` → SIX

| Attribute | Value |
|---|---|
| Faceplate letters | S I X |
| Row | 7 |
| Columns | 0, 1, 2 |

```
Bitmap:  [0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xe0]
Row 7:   0xe0 = 1110 0000  →  C0(S) C1(I) C2(X)
```

---

#### `h_7` → SEVEN

| Attribute | Value |
|---|---|
| Faceplate letters | S E V E N |
| Row | 7 |
| Columns | 3, 4, 5, 6, 7 |

```
Bitmap:  [0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1f]
Row 7:   0x1f = 0001 1111  →  C3(S) C4(E) C5(V) C6(E) C7(N)
```

Row 7 contains both SIX (cols 0–2) and SEVEN (cols 3–7). Together they cover
**every column in row 7** — there is no free pixel in row 7 at any time,
because one of h_6 or h_7 is always active. This is a critical constraint for
any overlay feature.

---

#### `h_8` → EIGHT

| Attribute | Value |
|---|---|
| Faceplate letters | E I G H T |
| Row | 3 |
| Columns | 3, 4, 5, 6, 7 |

```
Bitmap:  [0x00, 0x00, 0x00, 0x1f, 0x00, 0x00, 0x00, 0x00]
Row 3:   0x1f = 0001 1111  →  C3(E) C4(I) C5(G) C6(H) C7(T)
```

Note: NINE and EIGHT share row 3 and meet at column 3. NINE occupies cols 0–3
and EIGHT occupies cols 3–7, meaning **column 3 (E/E overlap) is shared**.
Since NINE and EIGHT are different hours and never displayed together this is
not a conflict, but any new word using R3C3 would clash with both.

---

#### `h_9` → NINE

| Attribute | Value |
|---|---|
| Faceplate letters | N I N E |
| Row | 3 |
| Columns | 0, 1, 2, 3 |

```
Bitmap:  [0x00, 0x00, 0x00, 0xf0, 0x00, 0x00, 0x00, 0x00]
Row 3:   0xf0 = 1111 0000  →  C0(N) C1(I) C2(N) C3(E)
```

---

#### `h_10` → TEN (vertical)

| Attribute | Value |
|---|---|
| Faceplate letters | T (R3C7), E (R4C7), N (R5C7) |
| Rows | 3, 4, 5 |
| Column | 7 (all three) |
| Contiguous | Vertical — single column, three consecutive rows |

```
Bitmap:  [0x00, 0x00, 0x00, 0x01, 0x01, 0x01, 0x00, 0x00]
Row 3:   0x01 = 0000 0001  →  C7(T)
Row 4:   0x01 = 0000 0001  →  C7(E)
Row 5:   0x01 = 0000 0001  →  C7(N)
```

TEN is the only hour word arranged **vertically**. Column 7 is otherwise
occupied by EIGHT (R3), THREE (R4), and ELEVEN (R5) for their respective
hours — TEN's vertical column lands on what would be the last letter of each
of those words, but since they are different hours there is no conflict.

---

#### `h_11` → ELEVEN

| Attribute | Value |
|---|---|
| Faceplate letters | E L E V E N |
| Row | 5 |
| Columns | 2, 3, 4, 5, 6, 7 |

```
Bitmap:  [0x00, 0x00, 0x00, 0x00, 0x00, 0x3f, 0x00, 0x00]
Row 5:   0x3f = 0011 1111  →  C2(E) C3(L) C4(E) C5(V) C6(E) C7(N)
```

---

#### `h_12` / `h_0` → TWELVE

| Attribute | Value |
|---|---|
| Faceplate letters | T W E L E V E (R5) — non-contiguous |
| Row | 5 |
| Columns | 0, 1, 2, 3, 5, 6 (col 4 skipped) |
| Contiguous | No — col 4 (E) is skipped |

```
Bitmap:  [0x00, 0x00, 0x00, 0x00, 0x00, 0xf6, 0x00, 0x00]
Row 5:   0xf6 = 1111 0110  →  C0(T) C1(W) C2(E) C3(L) ·skip C4· C5(V) C6(E)
```

h_12 and h_0 use identical bitmaps — midnight and noon display identically.
TWELVE skips column 4 (E, which is part of ELEVEN at C4). The physical word
TWELEVEN shares letters between TWELVE and ELEVEN; the firmware selects only
the subset needed for each.

Row 5 contains both TWELVE and ELEVEN. Their column sets overlap at C2, C3,
C5, C6 — but again, these are different hours and never co-displayed.

---

### 3.3 Minute Words

#### `m_5` → FIVE (minutes)

| Attribute | Value |
|---|---|
| Faceplate letters | F I V E (from FIFVTEEN) |
| Row | 1 |
| Columns | 0, 1, 3, 5 (non-contiguous — skips C2 and C4) |

```
Bitmap:  [0x00, 0xd4, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00]
Row 1:   0xd4 = 1101 0100  →  C0(F) C1(I) ·skip C2(F)· C3(V) ·skip C4(T)· C5(E)
```

The faceplate reads `FIFVTEEN`. The firmware picks F(C0), I(C1), V(C3), E(C5)
— extracting FIVE by skipping the second F and T. This is the most complex
non-contiguous word selection in the codebase.

---

#### `m_10` → TEN (minutes)

| Attribute | Value |
|---|---|
| Faceplate letters | T E N (from FIFVTEEN) |
| Row | 1 |
| Columns | 4, 5, 7 (non-contiguous — skips C6) |

```
Bitmap:  [0x00, 0x0d, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00]
Row 1:   0x0d = 0000 1101  →  C4(T) C5(E) ·skip C6(E)· C7(N)
```

---

#### `m_15` → FIFTEEN

| Attribute | Value |
|---|---|
| Faceplate letters | F I F T E E N (from FIFVTEEN) |
| Row | 1 |
| Columns | 0, 1, 2, 4, 5, 6, 7 (skips C3 = V) |

```
Bitmap:  [0x00, 0xef, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00]
Row 1:   0xef = 1110 1111  →  C0(F) C1(I) C2(F) ·skip C3(V)· C4(T) C5(E) C6(E) C7(N)
```

The V at C3 is skipped. All other 7 columns of row 1 are lit.

---

#### `m_20` → TWENTY

| Attribute | Value |
|---|---|
| Faceplate letters | T W E N T Y |
| Row | 0 |
| Columns | 2, 3, 4, 5, 6, 7 |

```
Bitmap:  [0x3f, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00]
Row 0:   0x3f = 0011 1111  →  C2(T) C3(W) C4(E) C5(N) C6(T) C7(Y)
```

Row 0 cols 0–1 (H, A) are **never lit by any clock word** when TWENTY is
active, but they are also unused by any other word, making them the only
"free" pixels in row 0 during TWENTY states.

---

#### `m_25` → TWENTY + FIVE

| Attribute | Value |
|---|---|
| Faceplate letters | TWENTY (R0 C2–7) + FIVE from FIFVTEEN (R1 C0,1,3,5) |
| Rows | 0, 1 |

```
Bitmap:  [0x3f, 0xd4, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00]
Row 0:   0x3f  →  TWENTY (C2–C7)
Row 1:   0xd4  →  FIVE   (C0,C1,C3,C5)
```

This is the most pixel-dense minute state, lighting 10 pixels across 2 rows.

---

#### `m_30` → HALF

| Attribute | Value |
|---|---|
| Faceplate letters | H A (R0 C0,1) and L F (R2 C0,1) |
| Rows | 0, 2 |
| Columns | 0, 1 on both rows |

```
Bitmap:  [0xc0, 0x00, 0xc0, 0x00, 0x00, 0x00, 0x00, 0x00]
Row 0:   0xc0 = 1100 0000  →  C0(H) C1(A)
Row 2:   0xc0 = 1100 0000  →  C0(L) C1(F)
```

HALF spans rows 0 and 2 with a gap at row 1. The word reads by treating the
two pairs as the top and bottom halves of the word (H-A / L-F → HALF).

---

## 4. Pixel Usage Map

### 4.1 Global Usage (union of all words)

The following grid shows which pixels are used by **at least one** clock word.
A cell marked `·` is permanently free (never lit by any word).

```
     C0  C1  C2  C3  C4  C5  C6  C7
R0 [  H   A   T   W   E   N   T   Y ]   all used (HALF: C0,C1 / TWENTY: C2-C7)
R1 [  F   I   F   V   T   E   E   N ]   all used (m_5, m_10, m_15)
R2 [  L   F   ·   P   A   S   T   O ]   C2 free  (HALF: C0,C1 / PAST: C3-C6 / TO: C6,C7)
R3 [  N   I   N   E   I   G   H   T ]   all used (NINE: C0-C3 / EIGHT: C3-C7)
R4 [  O   N   E   T   H   R   E   E ]   all used (ONE: C0-C2 / THREE: C3-C7 / TEN: C7)
R5 [  T   W   E   L   E   V   E   N ]   all used (TWO: C0,C1 / TWELVE: C0-C3,C5,C6 / ELEVEN: C2-C7 / TEN: C7)
R6 [  F   O   U   R   F   I   V   E ]   all used (TWO: C1 / FOUR: C0-C3 / FIVE: C4-C7)
R7 [  S   I   X   S   E   V   E   N ]   all used (SIX: C0-C2 / SEVEN: C3-C7)
```

**Only one pixel is globally free: R2C2 (`*`)**

### 4.2 Per-Row Free Pixel Summary

| Row | Faceplate | Used columns | Permanently free |
|---|---|---|---|
| 0 | HATWENTY | 0–7 (all) | none |
| 1 | FIFVTEEN | 0–7 (all) | none |
| 2 | LF*PASTO | 0,1,3,4,5,6,7 | **C2 (`*`)** |
| 3 | NINEIGHT | 0–7 (all) | none |
| 4 | ONETHREE | 0–7 (all) | none |
| 5 | TWELEVEN | 0–7 (all) | none |
| 6 | FOURFIVE | 0–7 (all) | none |
| 7 | SIXSEVEN | 0–7 (all) | none |

### 4.3 Per-State Free Pixels in Row 0 and Row 7

Row 0 and row 7 are the primary targets for overlay indicators because they
border the display. This table shows which columns are free in each row for
each minute state, taking the **union of all 12 hours** as the worst case.

Row 7 is **always fully blocked**: h_6 (SIX) uses C0–2 and h_7 (SEVEN) uses
C3–7, and since every display state shows exactly one of the 12 hours, at
least one of those will block columns in row 7. The union across all 12 hours
leaves no free columns in row 7 for any minute state indicator.

| Rounded min | Components | Row 0 free cols | Row 7 free cols |
|---|---|---|---|
| 0 | (on the hour) | 0,1,2,3,4,5,6,7 | none |
| 5 | PAST + FIVE | 0,1,2,3,4,5,6,7 | none |
| 10 | PAST + TEN | 0,1,2,3,4,5,6,7 | none |
| 15 | PAST + FIFTEEN | 0,1,2,3,4,5,6,7 | none |
| **20** | **PAST + TWENTY** | **0, 1 only** | **none** |
| **25** | **PAST + TWENTY FIVE** | **0, 1 only** | **none** |
| 30 | HALF | 2,3,4,5,6,7 | none |
| **35** | **TO + TWENTY FIVE** | **0, 1 only** | **none** |
| **40** | **TO + TWENTY** | **0, 1 only** | **none** |
| 45 | TO + FIFTEEN | 0,1,2,3,4,5,6,7 | none |
| 50 | TO + TEN | 0,1,2,3,4,5,6,7 | none |
| 55 | TO + FIVE | 0,1,2,3,4,5,6,7 | none |

---

## 5. Display State Reference

### 5.1 Full Display State Matrix

Each clock display is a combination of one hour word plus zero, one, or two
minute/connector words. The table below lists all 12 canonical minute states;
each applies across all 12 hours.

| Actual minutes | Rounded | Connector | Minute word | Hour adjustment |
|---|---|---|---|---|
| 0–2, 58–59 | 0 | — | — | current hour |
| 3–7 | 5 | PAST | FIVE | current hour |
| 8–12 | 10 | PAST | TEN | current hour |
| 13–17 | 15 | PAST | FIFTEEN | current hour |
| 18–22 | 20 | PAST | TWENTY | current hour |
| 23–27 | 25 | PAST | TWENTY FIVE | current hour |
| 28–32 | 30 | — | HALF | current hour |
| 33–37 | 35 | TO | TWENTY FIVE | hour + 1 |
| 38–42 | 40 | TO | TWENTY | hour + 1 |
| 43–47 | 45 | TO | FIFTEEN | hour + 1 |
| 48–52 | 50 | TO | TEN | hour + 1 |
| 53–57 | 55 | TO | FIVE | hour + 1 |

Rounding uses standard `round(minute / 5) * 5`. When the result is 60, the
display advances to the next hour with no minute word shown.

### 5.2 Minute State Bitmaps (connector + minute word combined)

For quick reference, the combined bitmap for each minute state (before OR-ing
the hour word):

| Rounded min | Hex (R0–R7) | Pixels lit |
|---|---|---|
| 0 | `[0x00×8]` | none |
| 5 | `[0x00, 0x00, 0x1e, 0x00, …]` + `[0x00, 0xd4, …]` | R1:C0,C1,C3,C5 · R2:C3,C4,C5,C6 |
| 10 | PAST + `[0x00, 0x0d, …]` | R1:C4,C5,C7 · R2:C3,C4,C5,C6 |
| 15 | PAST + `[0x00, 0xef, …]` | R1:C0-C2,C4-C7 · R2:C3-C6 |
| 20 | PAST + `[0x3f, …]` | R0:C2-C7 · R2:C3-C6 |
| 25 | PAST + `[0x3f, 0xd4, …]` | R0:C2-C7 · R1:C0,C1,C3,C5 · R2:C3-C6 |
| 30 | `[0xc0, 0x00, 0xc0, …]` | R0:C0,C1 · R2:C0,C1 |
| 35 | TO + m_25 | R0:C2-C7 · R1:C0,C1,C3,C5 · R2:C6,C7 |
| 40 | TO + m_20 | R0:C2-C7 · R2:C6,C7 |
| 45 | TO + m_15 | R1:C0-C2,C4-C7 · R2:C6,C7 |
| 50 | TO + m_10 | R1:C4,C5,C7 · R2:C6,C7 |
| 55 | TO + m_5 | R1:C0,C1,C3,C5 · R2:C6,C7 |

---

## 6. Non-Contiguous Word Encoding

Three words are encoded using **non-contiguous column selections** within a
single row. This is a key design feature of the faceplate — the same row
(`FIFVTEEN`) encodes three different words by lighting different column subsets.

### Row 1 — FIFVTEEN

```
C0  C1  C2  C3  C4  C5  C6  C7
 F   I   F   V   T   E   E   N
```

| Word | Columns lit | Columns skipped | Hex |
|---|---|---|---|
| FIVE | 0(F), 1(I), 3(V), 5(E) | 2(F), 4(T), 6(E), 7(N) | `0xd4` |
| TEN | 4(T), 5(E), 7(N) | 0,1,2,3,6 | `0x0d` |
| FIFTEEN | 0(F), 1(I), 2(F), 4(T), 5(E), 6(E), 7(N) | 3(V) | `0xef` |

The V at col 3 is the delimiter — it is never lit because no displayed word
contains a V in that position relative to the surrounding letters. This is the
only column in row 1 that is ever unlit.

### Row 5 — TWELEVEN

```
C0  C1  C2  C3  C4  C5  C6  C7
 T   W   E   L   E   V   E   N
```

| Word | Columns lit | Columns skipped | Hex |
|---|---|---|---|
| TWELVE | 0(T), 1(W), 2(E), 3(L), 5(V→treated as E), 6(E) | 4(E), 7(N) | `0xf6` |
| ELEVEN | 2(E), 3(L), 4(E), 5(V), 6(E), 7(N) | 0(T), 1(W) | `0x3f` |
| TWO (T,W) | 0(T), 1(W) | — | `0xc0` (partial row) |

TWELVE and ELEVEN overlap at cols 2,3,5,6. The V at col 5 serves double duty
— it is part of ELEVEN (correctly) and of TWELVE (where it represents the
second E in TWELVE; the faceplate letter is V but it reads as part of the
word in context).

---

## 7. Hardware & Encoding Notes

### 7.1 WS2812B Matrix Wiring

The 8×8 WS2812B matrix is driven by a single data pin (GPIO 27 on Pico W).
Pixels are addressed as a flat array of 64 LEDs in row-major order:

```
pixel_index = row * 8 + col
```

The GRB byte order used internally: `(G << 16) | (R << 8) | B` in the
`PioNeoMatrix` buffer (from `pio_neopixel.py`).

### 7.2 HT16K33 Matrix (I2C)

The HT16K33 driver (`ht16k33_matrix.py`) uses I2C address `0x70` by default.
Before writing to the device, each row byte is **bit-reversed**:
```python
bytes.append(((item & 0xFE) >> 1) | ((item & 0x01) << 7))
```
This rotates the display horizontally to match the physical wiring. The
firmware calls `i2c_matrix.reverse_char(word)` before displaying.

### 7.3 MAX7219 Matrix (SPI)

The MAX7219 driver (`max7219_matrix.py`) writes rows directly via SPI with no
bit reversal — its wiring matches the bitmap encoding directly.

### 7.4 Brightness

The WS2812B applies brightness via a gamma-corrected scale table:
```python
gamma = 2.2
gamma_table[x] = int(pow(x / 255.0, gamma) * 255.0 + 1.0)
```
Effective brightness = `(brightness + 1) / (max_brightness + 1)` where
`max_brightness = 15`. So brightness 0 gives `1/16 ≈ 6%`, brightness 15 gives
`16/16 = 100%`.

The HT16K33 accepts a 4-bit brightness value (0–15) written directly via the
`0xE0` command register. The MAX7219 accepts 0–15 via the `INTENSITY` register.

---

## 8. Shared Letter Conflicts — Decision Reference

This table documents every case where two different words share a physical
faceplate letter. Since only one hour is ever displayed at a time, none of
these are runtime conflicts — but they are important for any future feature
that adds per-pixel overlays.

| Row | Col | Letter | Used by |
|---|---|---|---|
| 0 | 0 | H | HALF (m_30) |
| 0 | 1 | A | HALF (m_30) |
| 0 | 2 | T | TWENTY (m_20, m_25) |
| 0 | 3 | W | TWENTY (m_20, m_25) |
| 0 | 4 | E | TWENTY (m_20, m_25) |
| 0 | 5 | N | TWENTY (m_20, m_25) |
| 0 | 6 | T | TWENTY (m_20, m_25) |
| 0 | 7 | Y | TWENTY (m_20, m_25) |
| 2 | 0 | L | HALF (m_30) |
| 2 | 1 | F | HALF (m_30) |
| 2 | 6 | T | PAST (m_5–m_25), TO (m_35–m_55) |
| 3 | 3 | E | NINE (h_9), EIGHT (h_8) — different hours |
| 3 | 7 | T | EIGHT (h_8), TEN (h_10) — different hours |
| 4 | 7 | E | THREE (h_3), TEN (h_10) — different hours |
| 5 | 0 | T | TWO (h_2), TWELVE (h_12/h_0) — different hours |
| 5 | 1 | W | TWO (h_2), TWELVE (h_12/h_0) — different hours |
| 5 | 2 | E | TWELVE (h_12/h_0), ELEVEN (h_11) — different hours |
| 5 | 3 | L | TWELVE (h_12/h_0), ELEVEN (h_11) — different hours |
| 5 | 5 | V | TWELVE (h_12/h_0), ELEVEN (h_11) — different hours |
| 5 | 6 | E | TWELVE (h_12/h_0), ELEVEN (h_11) — different hours |
| 5 | 7 | N | ELEVEN (h_11), TEN (h_10) — different hours |
| 6 | 1 | O | TWO (h_2), FOUR (h_4) — different hours |
| 7 | 0–7 | all | SIX (h_6) uses C0-C2, SEVEN (h_7) uses C3-C7 |

The R2C6 (T) conflict between PAST and TO is the only **same-pixel, different
time** conflict within the connector words — but PAST and TO are mutually
exclusive by definition (past = minutes ≤ 30, to = minutes > 30).

---

## 9. `clockFont` Dictionary Quick Reference

```python
clockFont = {
    # Connectors
    'past': [0x00, 0x00, 0x1e, 0x00, 0x00, 0x00, 0x00, 0x00],  # R2 C3-C6
    'to':   [0x00, 0x00, 0x03, 0x00, 0x00, 0x00, 0x00, 0x00],  # R2 C6-C7

    # Hours
    'h_1':  [0x00, 0x00, 0x00, 0x00, 0xe0, 0x00, 0x00, 0x00],  # R4 C0-C2   ONE
    'h_2':  [0x00, 0x00, 0x00, 0x00, 0x00, 0xc0, 0x40, 0x00],  # R5C0-1 R6C1 TWO
    'h_3':  [0x00, 0x00, 0x00, 0x00, 0x1f, 0x00, 0x00, 0x00],  # R4 C3-C7   THREE
    'h_4':  [0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xf0, 0x00],  # R6 C0-C3   FOUR
    'h_5':  [0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x0f, 0x00],  # R6 C4-C7   FIVE
    'h_6':  [0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xe0],  # R7 C0-C2   SIX
    'h_7':  [0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1f],  # R7 C3-C7   SEVEN
    'h_8':  [0x00, 0x00, 0x00, 0x1f, 0x00, 0x00, 0x00, 0x00],  # R3 C3-C7   EIGHT
    'h_9':  [0x00, 0x00, 0x00, 0xf0, 0x00, 0x00, 0x00, 0x00],  # R3 C0-C3   NINE
    'h_10': [0x00, 0x00, 0x00, 0x01, 0x01, 0x01, 0x00, 0x00],  # R3-R5 C7   TEN (vertical)
    'h_11': [0x00, 0x00, 0x00, 0x00, 0x00, 0x3f, 0x00, 0x00],  # R5 C2-C7   ELEVEN
    'h_12': [0x00, 0x00, 0x00, 0x00, 0x00, 0xf6, 0x00, 0x00],  # R5 C0-3,5-6 TWELVE
    'h_0':  [0x00, 0x00, 0x00, 0x00, 0x00, 0xf6, 0x00, 0x00],  # same as h_12

    # Minutes
    'm_5':  [0x00, 0xd4, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00],  # R1 C0,1,3,5    FIVE
    'm_10': [0x00, 0x0d, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00],  # R1 C4,5,7      TEN
    'm_15': [0x00, 0xef, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00],  # R1 C0-2,C4-7   FIFTEEN
    'm_20': [0x3f, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00],  # R0 C2-C7       TWENTY
    'm_25': [0x3f, 0xd4, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00],  # R0 C2-7 + FIVE TWENTY FIVE
    'm_30': [0xc0, 0x00, 0xc0, 0x00, 0x00, 0x00, 0x00, 0x00],  # R0C0-1 R2C0-1  HALF
}
```

---

*Generated from firmware v1.1.1 source.
