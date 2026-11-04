# Writing Operators to HDF5

Projected operators from every construction in the package (single baryons, mesons, compact tetraquarks, dibaryons, tribaryons and meson–meson operators, at rest or in flight) can be written to HDF5 files in the layout used by the OpPy / OperatorConst code (`construct_baryon_ops.py`). Single baryons are written in *exactly* the OpPy format, so files from both codes can be compared operator by operator.

This guide covers the file layout, the conventions behind the numbers, and how to write and read files.

## Quick start

Every high-level container has a `write_h5` method:

```python
dib = Dibaryon(spin_components=H, total_momentum=P0, momentum_shells=[(0, 0), (1, 1)],
               spin_indices=SPIN_SINGLET, channel_label="H_LL")
dib.write_h5(("A1g", "Eg"), "h_dibaryon.h5", mode="w", use_generators=True)
```

and any [`OperatorRepresentation`](OperatorRepresentation) can be written directly:

```python
from operators.hdf5_output import write_projected_operators_h5

op_rep = OperatorRepresentation(*ops)
write_projected_operators_h5(op_rep, ("G1g", "G1u", "Hg", "Hu"), "delta.h5", mode="w")
```

Both return the HDF5 paths of the written operators. The default `mode="a"` appends to an existing file and numbers new operators after those already present.

## File layout

```
/<root>/<channel>/<irrep>_<row>/<prefix>_<n>/
    OperatorInfo : string
    ivals        : int64   [n_terms, n_ints, <n_ints integers per term> ...]
    dvals        : float64 [Re c_0, Im c_0, Re c_1, Im c_1, ...]
```

| Level | Meaning |
| --- | --- |
| `<root>` | `baryon_operators` (as in OpPy), `meson_operators`, `tetraquark_operators`, `dibaryon_operators`, `tribaryon_operators`, `meson_meson_operators`, or `multi_hadron_operators`, chosen from the operator content |
| `<channel>` | OpPy flavor class for single baryons (`S3+`, `Sigma1+`, `Sigma2+`, `Sigma3+`, `E`); otherwise the `channel_label` of the construction, or the slot flavors such as `ccubardbar` or `ubarc_dbarc` |
| `<irrep>_<row>` | Little-group irrep and 1-based row, e.g. `Hg_3`, `G1_2`, `T1g_1` |
| `<prefix>_<n>` | `SS_n` for single-hadron operators (OpPy's single-site class), `MH_n` for multi-hadron operators; `n` labels the multiplet |

The same `n` in `<irrep>_1`, `<irrep>_2`, … is one irrep multiplet: row $\mu>1$ is the partner of row 1, so the operators transform among themselves with the tabulated irrep matrices exactly.

Both `root` and `channel` can be overridden with keyword arguments.

## Elementals

Each term of an operator is a product of *color-contracted hadron elementals*. The quark slots of each hadron type, their order, and their color tensor are

| Hadron | Slots | Color tensor |
| --- | --- | --- |
| Baryon | $q_1\,q_2\,q_3$ | $\varepsilon_{abc}\,q_1^a q_2^b q_3^c$ |
| Meson | $\bar{q}_1\,q_2$ (antiquark first) | $\delta_{ab}\,\bar{q}_1^a q_2^b$ |
| Compact tetraquark | $q_1\,q_2\,\bar{q}_3\,\bar{q}_4$ | $\varepsilon_{abc}\varepsilon_{ade}\,q_1^b q_2^c \bar{q}_3^d \bar{q}_4^e$ |

Within quarks (and within antiquarks), slots are ordered with repeated flavors first and then $u,d,s,c,b,t$, giving e.g. `uuu`, `uud`, `uus`, `uds`, `ccubardbar`. Each slot carries a 1-based Dirac–Pauli index $s$ and a displacement $d$ (0, or $\pm1,\pm2,\pm3$ for $\pm x,\pm y,\pm z$; always 0 for the single-site constructions in this package).

Coefficients are *summed over the slot permutations that leave the flavors unchanged*, exactly as OpPy's symmetrized output does. For a $\Delta^{++}$ ($uuu$) term this means all orderings of the Dirac indices appear with the same coefficient, e.g. for $G_{1g}$ row 1

```
(1, 3, 4), (1, 4, 3), (3, 1, 4), (3, 4, 1), (4, 1, 3), (4, 3, 1) : 1
(2, 3, 3), (3, 2, 3), (3, 3, 2)                                  : -2
```

which is $\Delta_{134}-\Delta_{233}$.

## Single-hadron operators (`SS`)

```
ivals = [n_terms, 2k,  s_1 ... s_k  d_1 ... d_k,  s_1 ... s_k  d_1 ... d_k, ...]
```

with $k$ the number of quark fields (3 for baryons, 2 for mesons, 4 for tetraquarks). For baryons this is OpPy's `n_int_vals = 6` format, and `OperatorInfo` is OpPy's string, e.g.

```
Hg 1, A1g 0, 0; E, S3+;S3+, 0
```

For other hadrons `OperatorInfo` is `"<irrep> <multiple>; <channel>"`.

## Multi-hadron operators (`MH`)

Isospin combinations such as $D^0D^{*+}-D^+D^{*0}$ change the flavor of each hadron from term to term, so every hadron block of a term carries its own momentum and flavors:

```
ivals = [n_terms, n_ints,
         px py pz  f_1..f_k  s_1..s_k  d_1..d_k   (hadron 1)
         px py pz  f_1..f_k  s_1..s_k  d_1..d_k   (hadron 2)
         ...                                       (next term) ]
```

where each $f$ indexes the `flavor_table` attribute of the operator group, e.g. `["c", "ubar", "dbar"]`. Hadrons appear in the package's canonical block order. Swapping two blocks with $n_i$ and $n_j$ quark fields gives $(-1)^{n_i n_j}$, so baryons anticommute and mesons commute.

## Attributes

| Attribute | On | Content |
| --- | --- | --- |
| `layout` | every operator | the integers of one term spelled out, e.g. `s1 s2 s3 d1 d2 d3` or `p1x p1y p1z f1_1 f1_2 s1_1 s1_2 d1_1 d1_2 \| p2x ...` |
| `momentum` | every operator | total momentum $\mathbf{P}_{\mathrm{tot}}$ |
| `little_group` | every operator | `Oh`, `C4v`, `C2v`, or `C3v` |
| `slots`, `flavors` | single-hadron operators | slot flavors, e.g. `["dbar", "u"]` and `"dbaru"` |
| `flavor_table` | multi-hadron operators | flavor names indexed by the `f` integers |

OpPy's own readers only look at `OperatorInfo`, `ivals` and `dvals`, so the attributes do not interfere with them.

## Conventions and normalization

- **Normalization.** Each multiplet (all rows together) is rescaled as in OpPy's `prettify_basis`: coefficients are expanded in basis elementals (one per orbit of Dirac indices under the flavor symmetry), and the multiplet is scaled so that their squared real and imaginary parts are coprime integers.
- **`convention="oppy"`** (default) reproduces OpPy's choice of operators within an irrep for single baryons (projections of the basis operators in rising Dirac order) and uses OpPy's row phases for $H_g$/$H_u$ (rows 2 and 4 negated relative to `spinor_irreps`). For all 124 single-site OpPy operators of the $uuu$, $uud$ and $uds$ classes the files are identical.
- **`convention="native"`** keeps this package's sparse operator selection and irrep matrices unchanged.

## Verification

Before anything is written, every operator is rebuilt from its elementals and compared term by term with the original Grassmann expansion. If they differ — for example for an operator that is not a color singlet of the form above, or a compact tetraquark containing the $6\otimes\bar{6}$ color structure — `write_projected_operators_h5` raises a `ValueError` instead of writing a wrong file. Operators mixing single- and multi-hadron terms raise `NotImplementedError`; write such bases one sector at a time (see the $T_{cc}^+$ example below).

## Examples

### Moving baryon

```python
op_rep = OperatorRepresentation(*ops)          # Delta++ basis at P = (0,0,1)
write_projected_operators_h5(op_rep, ("G1", "G2"), "delta_p001.h5", mode="w")
# -> /baryon_operators/S3+/G1_1/SS_0, ..., OperatorInfo "G1 0, A1 0, 0; E, S3+;S3+, 0"
```

### Mesons

```python
rho = OperatorRepresentation(*[Operator(meson_field(dbar, u, g), P0) for g in MESON_VECTOR])
write_projected_operators_h5(rho, ("T1u",), "rho.h5", mode="w")
# -> /meson_operators/dbaru/T1u_1/SS_0, T1u_2/SS_0, T1u_3/SS_0
```

### $T_{cc}^+$: compact and $DD^*$

Compact and meson–meson operators live in different groups, so write the two containers into the same file:

```python
compact.write_h5(("T1g",), "tcc_rest_operators.h5", mode="w", use_generators=True)
DDstar.write_h5(("T1g",), "tcc_rest_operators.h5", use_generators=True)
# -> /tetraquark_operators/Tcc/T1g_<row>/SS_0
# -> /meson_meson_operators/DDs/T1g_<row>/MH_0, MH_1, MH_2
```

### Dibaryons

```python
dib.write_h5(("A1g", "Eg"), "h_dibaryon_rest_operators.h5", mode="w", use_generators=True)
# shells (0,0)+(1,1): /dibaryon_operators/H_LL/A1g_1/MH_0, MH_1 and /dibaryon_operators/H_LL/Eg_<row>/MH_0
```

`IrrepProductDibaryon` and `TriBaryon` have the same `write_h5` method.

> [!NOTE]
> Operators at different total momenta share the same `<root>/<channel>` groups. Write each $\mathbf{P}_{\mathrm{tot}}$ to its own file, or pass a distinct `channel=` per momentum.

## Reading files

```python
import h5py
from operators.hdf5_output import read_operator, read_operator_group

with h5py.File("tcc_rest_operators.h5") as h5:
    op = h5["meson_meson_operators/DDs/T1g_1/MH_0"]
    read_operator_group(op)   # {(integers of one term): coefficient}, like OpPy's op_gr2dict
    read_operator(op)         # [(coefficient, [hadron, ...]), ...]
```

`read_operator` decodes each term into hadrons:

```python
(1j, [{'momentum': (0, 0, 0), 'flavors': ('ubar', 'c'), 'spins': (4, 2), 'displacements': (0, 0)},
      {'momentum': (0, 0, 0), 'flavors': ('dbar', 'c'), 'spins': (4, 1), 'displacements': (0, 0)}])
```

It also reads files written by OpPy (single baryons); there the momentum and flavors are `None` because OpPy does not store them.

## See also

- [`operators/hdf5_output.py`](hdf5_output_reference)
- [Single-Site Baryons at Rest](ss_baryons_at_rest)
- [Multi-Baryon Operators](multi_baryon_operators)
- [Tetraquark Operators](tetraquark_operators)
