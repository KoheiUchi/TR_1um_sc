# TR_1um_sc — Standard Cells for the TR-1um Process

A collection of custom standard cells for the **TR-1um** (1 µm) process.
Every cell in this repository is **layout-compatible** with the standard cells
included in the TR-1um PDK: the cell height, power/ground rail pitch, well
geometry and routing grid all match the PDK standard-cell library, so these
cells can be placed in a TR-1um place-and-route row alongside the native PDK
cells.

All transistors use a drawn channel length of `l = 1u`, with `PMOS w = 10.2u`
and `NMOS w = 3.4u`.

## Included cells

| Cell     | Function                             | Inputs         | Outputs   |
|----------|--------------------------------------|----------------|-----------|
| `DFFQU1` | Positive-edge-triggered D flip-flop  | `CK`, `D`      | `Q`       |
| `FA1D1`  | 1-bit full adder                     | `A`, `B`, `CI` | `S`, `CO` |
| `HA1S`   | 1-bit half adder                     | `A`, `B`       | `S`, `CO` |

See [`doc/README.md`](doc/README.md) (English) and
[`doc/README_jp.md`](doc/README_jp.md) (Japanese) for detailed per-cell
descriptions, pin tables and truth tables.

## Directory layout

| Directory    | Contents                                                                 |
|--------------|--------------------------------------------------------------------------|
| `gds2/`      | Layout in GDSII format (`*.gds`).                                        |
| `sch/`       | [xschem](https://xschem.sourceforge.io/) schematics (`*.sch`).           |
| `sim_spice/` | SPICE netlists for simulation (`*.spi`), using subcircuit (`X…`) devices. |
| `lvs_spice/` | SPICE netlists for LVS (`*.spice`), using primitive (`M…`) devices.       |
| `doc/`       | Per-cell documentation (English / Japanese).                             |

The two SPICE views are provided for different purposes:

- `lvs_spice/*.spice` instantiate the MOSFETs directly (`MXxxx … PMOS/NMOS`)
  and are intended to be compared against the extracted `gds2/` layout in LVS.
- `sim_spice/*.spi` instantiate the devices as subcircuits (`Xxxx … PMOS/NMOS`)
  so that they resolve against the TR-1um device models during simulation.

## Using the xschem schematics

The schematics in `sch/` reference their component symbols
(`IP62LIB/…`, `devices/…`, `systemlib/…`). They are written on the assumption
that the three symbol libraries **`IP62LIB`, `devices` and `systemlib` are
symbolically linked into the same directory as the schematics** (i.e. into
`sch/`).

Before opening a schematic, create the symbolic links inside `sch/`:

```sh
cd sch
ln -s /path/to/IP62LIB   IP62LIB
ln -s /path/to/devices   devices
ln -s /path/to/systemlib systemlib
```

(This is also noted in `sch/readme_link.txt`.)

If your xschem symbols are located somewhere else and cannot be linked with
these names, edit the symbol paths inside the `sch/*.sch` files (the
`C {…/xxx.sym}` lines) so that they point to the correct locations.
