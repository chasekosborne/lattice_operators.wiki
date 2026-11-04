# The $T_{cc}^+$ Tetraquark at Rest

This example constructs $I=0$, $J^P=1^+$ operators for the doubly charmed tetraquark $T_{cc}^+$ ($cc\bar{u}\bar{d}$) at $\mathbf{P}_{\mathrm{tot}}=(0,0,0)$. It builds a compact diquark–antidiquark basis and a $DD^*$ meson–meson basis, then combines them and projects onto $T_{1g}$. It follows [Tetraquark Operators](tetraquark_operators).

The full script lives at:

- `lattice_operators/examples/tetraquark/tcc_tetraquark_rest.py`

## Imports and fields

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

## Compact $[cc][\bar{u}\bar{d}]$ operators

The two charm quarks are identical, so the scalar diquark $\varepsilon_{abc}\,c_b\,C\gamma_5\,c_c$ vanishes at a single site and the $cc$ diquark must be the axial vector $C\gamma_i$. Pairing it with the "good" scalar antidiquark $\bar{u}\,\gamma_5 C\,\bar{d}$ gives

```math
T^{(i)}=\varepsilon_{abc}\,\varepsilon_{ade}\,
\bigl(c_b\,C\gamma_i\,c_c\bigr)\,
\bigl(\bar{u}_d\,\gamma_5 C\,\bar{d}_e\bigr),
\qquad i=1,2,3,
```

with $J^P=1^+\otimes0^+=1^+$:

```python
compact = DiquarkAntidiquark(
    c, c, ubar, dbar,
    total_momentum=P0,
    diquark_gammas=DIQUARK_AXIAL,
    antidiquark_gammas=ANTIDIQUARK_SCALAR,
    channel_label="Tcc",
)
print(len(compact.basis))  # -> 3
print(compact.little_group_contents(nice=True, use_generators=True))  # -> T1g
```

> [!NOTE]
> Asking for `DIQUARK_SCALAR` with two identical quarks raises `ValueError: All tetraquark operators vanish`; the Fermi-statistics constraint does not need to be imposed by hand.

Project onto the three rows of $T_{1g}$:

```python
acc = compact.get_irrep_accessor()
compact.print_projected_operators(("T1g",), acc, use_generators=True)
```

```
 Row  Mult  Combination
----------------------------------------------------------------
   1     1  Tcc_[Cg1]x[g5C](0,0,0) + (-I)*Tcc_[Cg2]x[g5C](0,0,0)
   2     1  Tcc_[Cg3]x[g5C](0,0,0)
   3     1  Tcc_[Cg1]x[g5C](0,0,0) + (I)*Tcc_[Cg2]x[g5C](0,0,0)
```

The rows are the spherical components $x\mp iy$ and $z$ of the axial diquark polarization, in the row convention of the package's $T_1$ irrep tables.

## $I=0$ $DD^*$ meson–meson operators

The isospin-zero combination is $D^0D^{*+}-D^+D^{*0}$, with $D=\bar{q}\gamma_5 c$ (pseudoscalar) and $D^*=\bar{q}\gamma_i c$ (vector):

```python
DDstar_I0 = [
    (1, (ubar, c), (dbar, c)),   # D^0 D*^+
    (-1, (dbar, c), (ubar, c)),  # D^+ D*^0
]
DDstar = MesonMeson(
    channels=DDstar_I0,
    gammas_a=MESON_PSEUDOSCALAR,
    gammas_b=MESON_VECTOR,
    total_momentum=P0,
    momentum_shells=[(0, 0), (1, 1)],
    channel_label="DDs",
)
print(len(DDstar.basis))  # -> 21
print(DDstar.little_group_contents(nice=True, use_generators=True))
# -> 3 T1g + T2g + A1u + Eu + T1u + T2u
```

This decomposition can be checked by hand. On the shell $(0,0)$ the $S$-wave product has $A_{1u}\otimes T_{1u}=T_{1g}$. On the shell $(1,1)$ the six back-to-back directions span $A_{1g}\oplus E_g\oplus T_{1u}$, and coupling them to the $T_{1g}$ spin–parity of $DD^*$ gives

```math
(A_{1g}\oplus E_g\oplus T_{1u})\otimes T_{1g}
=2T_{1g}\oplus T_{2g}\oplus A_{1u}\oplus E_u\oplus T_{1u}\oplus T_{2u}.
```

Together that makes three $T_{1g}$ copies: one $S$-wave operator at rest, plus an $S$-wave and a $D$-wave combination on the $(1,1)$ shell.

## Combined basis

Concatenate the compact and meson–meson operators and project once:

```python
combined = TetraquarkOperators(
    compact.basis + DDstar.basis,
    {**compact.basis_labels, **DDstar.basis_labels},
)
print(combined.little_group_contents(nice=True, use_generators=True))
# -> 4 T1g + T2g + A1u + Eu + T1u + T2u

acc = combined.get_irrep_accessor()
combined.print_projected_operators(("T1g",), acc, use_generators=True)
```

Row 2 ($z$ polarization) of the output reads

```
 Row  Mult  Combination
   2     1  Tcc_[Cg3]x[g5C](0,0,0)
   2     2  DDs_[g5](0,0,0)x[g3](0,0,0)
   2     3  DDs_[g5](0,0,-1)x[g3](0,0,1) + DDs_[g5](0,0,1)x[g3](0,0,-1)
   2     4  DDs_[g5](-1,0,0)x[g3](1,0,0) + DDs_[g5](0,-1,0)x[g3](0,1,0) + DDs_[g5](0,1,0)x[g3](0,-1,0) + DDs_[g5](1,0,0)x[g3](-1,0,0)
```

i.e. the compact operator, the $DD^*$ pair at rest, and two independent combinations of back-to-back unit momenta. The $S$-wave operator is the sum of multiples 3 and 4; the difference $2\times(3)-(4)$ is the $D$-wave.

> [!NOTE]
> The labels show the first flavor channel's Dirac structures and momenta; the full flavor combination is the one passed in `channels` and is named by `channel_label`.

## Writing to HDF5

The compact and $DD^*$ operators go into different groups of one file:

```python
compact.write_h5(("T1g",), "tcc_rest_operators.h5", mode="w", use_generators=True)
DDstar.write_h5(("T1g",), "tcc_rest_operators.h5", use_generators=True)
```

```
/tetraquark_operators/Tcc/T1g_{1,2,3}/SS_0
/meson_meson_operators/DDs/T1g_{1,2,3}/MH_{0,1,2}
```

See [Writing Operators to HDF5](hdf5_output) for the format.

## See also

- [Tetraquark Operators](tetraquark_operators)
- [The $T_{cc}^+$ Tetraquark with Definite Momentum](tcc_tetraquark_moving)
- [Writing Operators to HDF5](hdf5_output)
- [`operators/tetraquark.py`](tetraquark)
