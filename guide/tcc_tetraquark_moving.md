# The $T_{cc}^+$ Tetraquark with Definite Momentum

This example continues [The $T_{cc}^+$ Tetraquark at Rest](tcc_tetraquark_rest) for nonzero total momentum. Operators are classified by irreps of the little group of $\mathbf{P}_{\mathrm{tot}}$, using bosonic irrep matrices.

The full script lives at:

- `lattice_operators/examples/tetraquark/tcc_tetraquark_moving.py`

## Shared fields

```python
from sympy import *
from operators.operators import *
from operators.cubic_rotations import *
from operators.tetraquark import (
    ANTIDIQUARK_SCALAR,
    DIQUARK_AXIAL,
    MESON_PSEUDOSCALAR,
    MESON_VECTOR,
    DiquarkAntidiquark,
    MesonMeson,
    TetraquarkOperators,
)

c = QuarkField.create("c")
ubar = AntiQuarkField.create("u")
dbar = AntiQuarkField.create("d")
```

## On-axis momentum $\mathbf{P}=(0,0,1)$

The little group is $C_{4v}$. The rest-frame $T_{1g}$ subduces as

```math
T_{1g}\;\downarrow\;C_{4v}=A_2\oplus E,
```

where $A_2$ is the polarization along $\mathbf{P}$ and $E$ the two transverse polarizations.

### Compact operators

A single-site operator carries the full momentum $\mathbf{P}_{\mathrm{tot}}$:

```python
P001 = Momentum([0, 0, 1])

compact = DiquarkAntidiquark(
    c, c, ubar, dbar,
    total_momentum=P001,
    diquark_gammas=DIQUARK_AXIAL,
    antidiquark_gammas=ANTIDIQUARK_SCALAR,
    channel_label="Tcc",
)
print(compact.little_group.little_group)  # -> C4v
print(compact.little_group_contents(nice=True, use_generators=True))  # -> A2 + E
```

### $DD^*$ operators

The lowest shells with $\mathbf{p}_D+\mathbf{p}_{D^*}=(0,0,1)$ put one meson at rest and the other moving along $z$, $(n_D,n_{D^*})\in\{(0,1),(1,0)\}$:

```python
DDstar = MesonMeson(
    channels=[(1, (ubar, c), (dbar, c)), (-1, (dbar, c), (ubar, c))],
    gammas_a=MESON_PSEUDOSCALAR,
    gammas_b=MESON_VECTOR,
    total_momentum=P001,
    momentum_shells=[(0, 1), (1, 0)],
    channel_label="DDs",
)
print(DDstar.little_group_contents(nice=True, use_generators=True))  # -> 2 A2 + 2 E
```

### Combined projection

```python
combined = TetraquarkOperators(
    compact.basis + DDstar.basis,
    {**compact.basis_labels, **DDstar.basis_labels},
)
print(combined.little_group_contents(nice=True, use_generators=True))  # -> 3 A2 + 3 E

acc = combined.get_irrep_accessor()
combined.print_projected_operators(("A2", "E"), acc, use_generators=True)
```

```
A2
 Row  Mult  Combination
   1     1  Tcc_[Cg3]x[g5C](0,0,1)
   1     2  DDs_[g5](0,0,0)x[g3](0,0,1)
   1     3  DDs_[g5](0,0,1)x[g3](0,0,0)

E
 Row  Mult  Combination
   1     1  Tcc_[Cg1]x[g5C](0,0,1) + (-I)*Tcc_[Cg2]x[g5C](0,0,1)
   1     2  DDs_[g5](0,0,0)x[g1](0,0,1) + (-I)*DDs_[g5](0,0,0)x[g2](0,0,1)
   1     3  DDs_[g5](0,0,1)x[g1](0,0,0) + (-I)*DDs_[g5](0,0,1)x[g2](0,0,0)
   2     1  Tcc_[Cg1]x[g5C](0,0,1) + (I)*Tcc_[Cg2]x[g5C](0,0,1)
   ...
```

For nonzero $\mathbf{P}$ parity is not a good quantum number, so the labels are little-group irreps rather than `g`/`u` pairs.

## Other momentum rays

The same code works for any $\mathbf{P}_{\mathrm{tot}}$; only the momentum, the shells, and the irrep names change. For $\mathbf{P}=(0,1,1)$ the little group is $C_{2v}$, and for $\mathbf{P}=(1,1,1)$ it is $C_{3v}$. Use `little_group.irreps` to list the irreps:

```python
P011 = Momentum([0, 1, 1])
compact011 = DiquarkAntidiquark(c, c, ubar, dbar, total_momentum=P011, channel_label="Tcc")
print(list(compact011.little_group.irreps))  # -> ['A1', 'A2', 'B1', 'B2']
print(compact011.little_group_contents(nice=True, use_generators=True))  # -> A2 + B1 + B2
```

Irrep tables are stored for a reference orientation of each little group. `get_irrep_accessor()` maps every element to its reference-ray conjugate, so rotated copies such as $(1,0,0)$ instead of $(0,0,1)$ need no extra work.

## Writing to HDF5

```python
compact.write_h5(("A2", "E"), "tcc_p001_operators.h5", mode="w", use_generators=True)
DDstar.write_h5(("A2", "E"), "tcc_p001_operators.h5", use_generators=True)
```

Each operator group records `momentum = (0, 0, 1)` and `little_group = "C4v"` as attributes. Use a separate file (or `channel=`) for each $\mathbf{P}_{\mathrm{tot}}$; see [Writing Operators to HDF5](hdf5_output).

## See also

- [Tetraquark Operators](tetraquark_operators)
- [The $T_{cc}^+$ Tetraquark at Rest](tcc_tetraquark_rest)
- [Single-Site Baryons with Definite Momentum](ss_baryons_definite_momentum)
