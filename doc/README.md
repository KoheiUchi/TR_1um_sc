# Cell Documentation (TR_1um_sc)

Detailed description of the standard cells included in this repository.
All cells target the **TR-1um** (1 µm) process and are layout-compatible with
the TR-1um PDK standard cells.

Common device sizing:

- Channel length: `l = 1u`
- PMOS width: `w = 10.2u`
- NMOS width: `w = 3.4u`

Power pins are `VDD` and `GND` on every cell.

---

## DFFQU1 — Positive-edge-triggered D flip-flop

A single-rail D flip-flop that samples the data input `D` on the **rising edge**
of the clock `CK` and presents it on the non-inverting output `Q`. There is no
set or reset. The cell derives the internal complementary/buffered clocks
(`CKB`, `CKP`) from `CK` on-chip, so only `CK` needs to be routed.

Internally it is a classic master–slave structure: a clocked (tri-state)
inverter input stage feeds a master latch, a transmission gate passes the
master value to the slave latch on the opposite clock phase, and an output
inverter drives `Q`.

### Pins

| Pin   | Direction | Description                          |
|-------|-----------|--------------------------------------|
| `CK`  | input     | Clock; data is captured on the rising edge |
| `D`   | input     | Data input                           |
| `Q`   | output    | Latched data output (non-inverting)  |
| `VDD` | power     | Positive supply                      |
| `GND` | power     | Ground                               |

### Function

| `CK`      | `D` | `Q` (next)      |
|-----------|-----|-----------------|
| ↑ (rising)| 0   | 0               |
| ↑ (rising)| 1   | 1               |
| 0 / 1 / ↓ | x   | `Q` (held)      |

---

## FA1D1 — 1-bit full adder

A 1-bit full adder. It adds the two operand bits `A` and `B` together with the
carry-in `CI`, producing the sum `S` and the carry-out `CO`.

- `S  = A ⊕ B ⊕ CI`
- `CO = A·B + B·CI + A·CI` (majority of `A`, `B`, `CI`)

The implementation is a CMOS mirror-adder: the carry-out is generated first
(internally as `COB`, then inverted to `CO`), and the sum path reuses `COB` to
form `S` (internally `SB`, then inverted to `S`).

### Pins

| Pin   | Direction | Description        |
|-------|-----------|--------------------|
| `A`   | input     | Operand bit A      |
| `B`   | input     | Operand bit B      |
| `CI`  | input     | Carry input        |
| `S`   | output    | Sum output         |
| `CO`  | output    | Carry output       |
| `VDD` | power     | Positive supply    |
| `GND` | power     | Ground             |

### Truth table

| `A` | `B` | `CI` | `CO` | `S` |
|-----|-----|------|------|-----|
| 0   | 0   | 0    | 0    | 0   |
| 0   | 0   | 1    | 0    | 1   |
| 0   | 1   | 0    | 0    | 1   |
| 0   | 1   | 1    | 1    | 0   |
| 1   | 0   | 0    | 0    | 1   |
| 1   | 0   | 1    | 1    | 0   |
| 1   | 1   | 0    | 1    | 0   |
| 1   | 1   | 1    | 1    | 1   |

---

## HA1S — 1-bit half adder

A 1-bit half adder. It adds the two input bits `A` and `B`, producing the sum
`S` and the carry-out `CO`.

- `S  = A ⊕ B`
- `CO = A·B`

The carry is formed with a NAND stage (`NDOUT`) followed by an inverter to give
`CO`, and the sum is formed as the XOR of `A` and `B`.

### Pins

| Pin   | Direction | Description        |
|-------|-----------|--------------------|
| `A`   | input     | Operand bit A      |
| `B`   | input     | Operand bit B      |
| `S`   | output    | Sum output         |
| `CO`  | output    | Carry output       |
| `VDD` | power     | Positive supply    |
| `GND` | power     | Ground             |

### Truth table

| `A` | `B` | `CO` | `S` |
|-----|-----|------|-----|
| 0   | 0   | 0    | 0   |
| 0   | 1   | 0    | 1   |
| 1   | 0   | 0    | 1   |
| 1   | 1   | 1    | 0   |
