# ZSA Voyager / Kinesis Adv360 Layout Convergence

Comparison of the two keyboard layouts to track convergence progress
and identify remaining inconsistencies.

## Physical Layout Differences

| | Voyager | Advantage 360 |
|---|---------|---------------|
| Keys | 52 (4x6 + 2 thumb) | ~76 (5x7 + inner cols + 6 thumb) |
| Rows | 4 | 5 (extra bottom row) |
| Inner columns | None | 2 per side (arrows, DEL, etc.) |
| Thumb keys | 2 per side | 6 per side |
| Firmware | QMK | ZMK |

The Adv360 has an entire extra bottom row (row 4: mo2, grave, tog4, Home, End,
..., PgDn, PgUp, [, ], mo2), inner columns between the halves, and a much larger
thumb cluster. The convergence strategy uses the Voyager's 52-key footprint as
the common core.

## Layer Mapping

| Purpose | Voyager | Adv360 |
|---------|---------|--------|
| Base (QWERTY + homerow mods) | Layer 0 | Layer 0 (default) |
| Fn + nav + brackets | Layer 1 | Layer 2 (fn) |
| Media + nav + RGB | Layer 2 | Split across fn (2) and mod (3) |
| Numeric keypad | - | Layer 1 (keypad) |
| Hardware/BT/RGB controls | Part of layer 2 | Layer 3 (mod) |
| Training mode | - | Layer 4 (restricted) |

## Consistent Elements (the common core)

These are aligned between both keyboards:

- **QWERTY base** with identical alpha positions
- **Homerow mods** in GACS order: GUI/A, ALT/S, SFT/D, CTL/F | CTL/J, SFT/K, ALT/L, GUI/;
- **Top-left corner**: mod-tap ESC (hold) / = (tap) on both
- **Left thumb core**: BSPC + LT(fn, TAB) on both
- **Right thumb core**: ENTER + SPACE on both
- **Row 1**: TAB left, BSLH right
- **Row 2 right**: SQT (single quote)
- **Fn layer F-keys**: F1-F5 on left number row, F6-F10 on right, F11 top-right, F12 far-right row 1
- **Fn layer nav cluster** on right side: arrows (inverted-T at HJKL) with PgUp/PgDn flanking
  - Both: PgUp at Y, UP at U, LEFT/DOWN/RIGHT at H/J/K, PgDn at N
- **Fn layer brackets**: stacked on right cols 4-5 across three rows
  - Row 1: ( )
  - Row 2: { }
  - Row 3: \[ \]

## Inconsistencies

### 1. Grave/backtick position
- **Voyager**: Row 2, col 0 (left of homerow A, where ESC usually sits)
- **Adv360**: Row 4, col 1 (bottom row, Adv360-only key)
- Adv360 uses row 2 col 0 for a separate ESC key instead

### 2. Dedicated ESC key
- **Voyager**: No separate ESC -- only the mod-tap on = at top-left
- **Adv360**: Has both mod-tap ESC/= (top-left) AND a dedicated ESC at row 2 col 0
- The Adv360 ESC at row 2 col 0 is redundant with the mod-tap and uses a position
  that could match the Voyager's grave

### 3. Dedicated shift keys
- **Voyager**: Row 3 col 0 left is transparent (no dedicated LSHFT), row 3 right last
  is TT(2) -- relies entirely on homerow mods for shift
- **Adv360**: Has LSHFT (row 3 col 0) and RSHFT (row 3 last col) as dedicated keys
- These are Adv360-extra keys that don't need to match, but worth noting
  the Voyager is more committed to homerow-only modifiers

### 4. DEL key
- **Voyager**: Left thumb in fn layer (replaces BSPC position)
- **Adv360**: Base layer center column (row 2, inner col)
- Both have DEL accessible but through different mechanisms

### 5. Caps Word vs Tap Dance
- **Voyager**: DANCE_0 on fn layer D position -- single-tap = shift, double-tap = Caps Lock
- **Adv360**: caps_word on base layer center column
- Different features (Caps Lock vs caps_word) in different locations

### 6. Media controls
- **Voyager**: Dedicated layer 2 left side -- PREV/NEXT/STOP/PLAY on homerow,
  VOL_DOWN/VOL_UP/MUTE above
- **Adv360**: Fn layer (2) inner columns -- C_PREV/C_NEXT on inner left,
  C_VOL_UP/C_VOL_DOWN on inner right, C_PLAY_PAUSE and K_MUTE on bottom row
- Same keys available but very different ergonomic positions

### 7. Home/End
- **Voyager**: Layer 2 right side (HOME/END on row 1 cols 1/3)
- **Adv360**: Base layer row 4 (extra Adv360 keys)
- PgUp/PgDn are now aligned in the fn layer nav cluster (see Consistent Elements),
  but Home/End remain Voyager-layer-2-only vs Adv360-base-row-4-only

### 8. Tab switching (Ctrl+Tab / Ctrl+Shift+Tab)
- **Voyager**: Layer 2, row 3 right side
- **Adv360**: Not present anywhere

### 9. Fn layer left homerow mods
- **Voyager**: Explicit GUI/ALT/DANCE_0/CTL on fn layer left homerow (layer 1 row 2)
- **Adv360**: Transparent -- inherits homerow mods from base layer
- Functionally equivalent since transparent passes through, but the Voyager
  is explicit (possibly because QMK handles layer transparency differently)

### 10. Right pinky bottom row
- **Voyager**: TT(2) -- tap-toggle for media/nav layer
- **Adv360**: RSHFT
- This is the Voyager's only way to reach its layer 2; Adv360 doesn't need it

### 11. Layer activation model
- **Voyager**: LT(1,TAB) left thumb for fn, TT(2) right pinky for media/nav
- **Adv360**: lt(2,TAB) left thumb for fn, mo2 on many positions, tog1 for keypad,
  mo3 for mod, tog4 for training

## Possible Next Steps

### High-value convergence changes

1. **Move grave to row 2 col 0 on Adv360** (replacing the redundant ESC).
   This matches the Voyager and eliminates a key that duplicates the mod-tap.

2. **Add Ctrl+Tab / Ctrl+Shift+Tab to Adv360 fn layer**. The Voyager has these
   for browser/editor tab switching. Could go on the fn layer right side where
   there are currently transparent keys.

3. **Unify media key positions**. The Voyager's left-homerow arrangement
   (PREV/NEXT/STOP/PLAY) is arguably more ergonomic than the Adv360's inner
   columns. Consider moving media controls to the fn layer left homerow on Adv360.

### Lower priority

4. **Add Home/End to Adv360 fn layer** mirroring Voyager layer 2 positions.
   PgUp/PgDn are already aligned in the fn nav cluster.

5. **Evaluate caps_word vs Caps Lock**. The Voyager uses a tap-dance for Caps Lock;
   the Adv360 uses ZMK's caps_word (auto-deactivates after a word). Consider whether
   to align on one behavior.

## Known Issues and Bugs

1. **Adv360 `make` fails**: The Makefile uses `docker run -it` which fails in
   non-TTY contexts (CI, editor terminals). The `-it` flag should be `-i` or
   removed.

2. **Voyager DUAL_FUNC_0 complexity**: Defined as `LT(15, KC_P)` but entirely
   overridden by `process_record_user` to behave as tap=EQUAL, hold=ESC. Layer 15
   doesn't exist. This is a ZSA/Oryx code generation artifact -- works but is
   misleading if reading the source.

3. **Voyager layer 2 activation**: Only accessible via TT(2) on right pinky
   bottom row. If the Adv360 equivalent of this key (RSHFT) is kept, there's no
   matching way to reach a media/nav layer on the Adv360 from the common key set.

4. **Homerow mod timing**: The Voyager uses QMK defaults for MT() hold-tap timing.
   The Adv360 has explicit tuning (200ms tapping-term, 175ms quick-tap, tap-preferred).
   These may feel different despite the same key layout. The QMK config.h doesn't
   set TAPPING_TERM so it defaults to 200ms, but the flavor/quick-tap differences
   could cause feel discrepancies.

5. **`gqt` behavior unused**: The Adv360 defines a `gqt` (global-quick-tap)
   hold-tap behavior but it's not referenced anywhere in the keymap. Dead code.
