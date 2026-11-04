# The H-Dibaryon at Rest

This example constructs spin-singlet $\Lambda\Lambda$ (H-dibaryon) operators at $\mathbf{P}_{\mathrm{tot}}=(0,0,0)$ and projects them onto bosonic irreps of $O_h$. It follows [Multi-Baryon Operators](multi_baryon_operators).

The full script lives at:

- `lattice_operators/examples/multi-baryon/h_dibaryon_rest.py`

## Constructing the $\Lambda\Lambda$ channel

### Imports

```python
from sympy import *
from operators.operators import *
from operators.cubic_rotations import *
from operators.dibaryon import (
    SPIN_SINGLET,
    Dibaryon,
    baryon_field,
    isospin_combinations,
    two_baryon_spin_components,
)
```

### Quark fields and $\Lambda$-like spinors

Each $\Lambda$-like field is the color-singlet three-quark operator with open Dirac index $\alpha$,

```math
B^{(\Lambda)}_{\alpha}
=\varepsilon_{abc}\,
(u^{a}C\gamma_5 P_+ d^{b})\,
s^{c}_{\alpha},
```

implemented as `baryon_field(s, u, d, alpha)`:

```python
u = QuarkField.create("u")
d = QuarkField.create("d")
s = QuarkField.create("s")
alpha = DiracIdx("alpha_lambda")
lam_a = baryon_field(s, u, d, alpha)
lam_b = baryon_field(s, u, d, alpha)
```

### Spin coupling

Contract the two open Dirac indices with the four Dirac structures $(C\Gamma)^{(\mu)}$:

```math
[\Lambda\Lambda]_{\mu}
=\sum_{\alpha,\beta}
(C\Gamma)^{(\mu)}_{\alpha\beta}\,
B^{(\Lambda)}_{\alpha}\,B^{(\Lambda)}_{\beta}.
```

```python
LL = two_baryon_spin_components(lam_a, lam_b, alpha)
```

For a single flavor channel with $(I,I_3)=(0,0)$, `isospin_combinations` passes the components through unchanged:

```python
H = isospin_combinations(
    channel_components={"LL": LL},
    channel_isospin={"LL": (0, 0, 0, 0)},
    target_total_isospin=(0, 0),
)
```

## Rest-frame shell $(0,0)$ only

At rest with both baryons at zero momentum, the only pair is $(\mathbf{p}_a,\mathbf{p}_b)=(\mathbf{0},\mathbf{0})$. Restricting to the spin singlet $\mu=0$:

```python
dib0 = Dibaryon(
    spin_components=H,
    total_momentum=P0,
    momentum_shells=[(0, 0)],
    spin_indices=SPIN_SINGLET,
    channel_label="H_LL",
)
acc = dib0.get_irrep_accessor()
```

Expected little-group content for this basis is a single copy of $A_{1g}$:

```python
print(dib0.little_group_contents(nice=True, use_generators=True))
# -> A1g (multiplicity 1)
```

Inspect the projection matrix and print the projected operator:

```python
P0_A1g = dib0.get_projection_matrix(
    "A1g", row=1, irrep_matrices=acc, use_generators=True
)
pprint(P0_A1g)
dib0.print_projected_operators(("A1g",), acc, use_generators=True)
```

## Adding back-to-back shells

Larger bases include relative-momentum shells with $n_a=n_b$ and $\mathbf{p}_a=-\mathbf{p}_b$, for example

```math
\mathcal{S}=\{(0,0),(1,1),(2,2),(3,3)\}.
```

```python
dib = Dibaryon(
    spin_components=H,
    total_momentum=P0,
    momentum_shells=[(0, 0), (1, 1), (2, 2), (3, 3)],
    spin_indices=SPIN_SINGLET,
    channel_label="H_LL",
)
acc = dib.get_irrep_accessor()
dib.print_projected_operators(("A1g",), acc, use_generators=True)
```

For the truncated shell set $\{(0,0),(1,1)\}$ the spin-singlet channel decomposes as

```math
2\,A_{1g}\oplus E_g.
```

The two independent $A_{1g}$ operators correspond (up to normalization) to (i) the rest-frame $\Lambda\Lambda$ product and (ii) the symmetric sum over the three back-to-back unit-momentum directions — the same structures obtained by hand in the legacy dibaryon tests.

> [!NOTE]
> `Dibaryon` prunes linearly dependent products by default (`prune_redundant=True`) so the representation matrices stay full rank.

## Writing to HDF5

```python
dib.write_h5(("A1g", "Eg"), "h_dibaryon_rest_operators.h5", irrep_matrices=acc,
             mode="w", use_generators=True)
```

Operators are written under `/dibaryon_operators/H_LL/<irrep>_<row>/MH_<n>`, with each term listing both $\Lambda$ elementals and their momenta. See [Writing Operators to HDF5](hdf5_output).

## See also

- [Multi-Baryon Operators](multi_baryon_operators)
- [Writing Operators to HDF5](hdf5_output)
- [The H-Dibaryon with Definite Momentum](h_dibaryon_moving)
- [`operators/dibaryon.py`](dibaryon)
