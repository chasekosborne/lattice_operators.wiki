# The H-Dibaryon with Definite Momentum

This example continues [The H-Dibaryon at Rest](h_dibaryon_rest) for nonzero total momentum. Operators are classified by irreps of the little group of $\mathbf{P}_{\mathrm{tot}}$, using bosonic irrep matrices.

The full script lives at:

- `lattice_operators/examples/multi-baryon/h_dibaryon_moving.py`

## Shared $\Lambda\Lambda$ channel

Build the same spin-singlet H channel as in the rest-frame example:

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

u = QuarkField.create("u")
d = QuarkField.create("d")
s = QuarkField.create("s")
alpha = DiracIdx("alpha_lambda")
lam_a = baryon_field(s, u, d, alpha)
lam_b = baryon_field(s, u, d, alpha)
LL = two_baryon_spin_components(lam_a, lam_b, alpha)
H = isospin_combinations(
    channel_components={"LL": LL},
    channel_isospin={"LL": (0, 0, 0, 0)},
    target_total_isospin=(0, 0),
)
```

## On-axis momentum $\mathbf{P}=(0,0,1)$

Little group $C_{4v}$. Choose shells whose momenta sum to $\mathbf{P}$:

```math
\mathcal{S}=\{(0,1),(1,2),(2,3)\}.
```

```python
P001 = P([0, 0, 1])
dib001 = Dibaryon(
    spin_components=H,
    total_momentum=P001,
    momentum_shells=[(0, 1), (1, 2), (2, 3)],
    spin_indices=SPIN_SINGLET,
    channel_label="H_LL",
)
acc001 = dib001.get_irrep_accessor()

P001_A1 = dib001.get_projection_matrix(
    "A1", row=1, irrep_matrices=acc001, use_generators=True
)
pprint(P001_A1)
dib001.print_projected_operators(("A1", "A2", "E"), acc001, use_generators=True)
```

For nonzero $\mathbf{P}$, parity is not a good quantum number at fixed momentum, so labels are little-group irreps (`A1`, `A2`, `E`, …) rather than rest-frame `g`/`u` pairs.

## Planar-diagonal $\mathbf{P}=(0,1,1)$

Little group $C_{2v}$:

```python
P011 = P([0, 1, 1])
dib011 = Dibaryon(
    spin_components=H,
    total_momentum=P011,
    momentum_shells=[(1, 1), (2, 2), (1, 3)],
    spin_indices=SPIN_SINGLET,
    channel_label="H_LL",
)
acc011 = dib011.get_irrep_accessor()
dib011.print_projected_operators(
    ("A1", "A2", "B1", "B2"), acc011, use_generators=True
)
```

## Cubic-diagonal $\mathbf{P}=(1,1,1)$

Little group $C_{3v}$:

```python
P111 = P([1, 1, 1])
dib111 = Dibaryon(
    spin_components=H,
    total_momentum=P111,
    momentum_shells=[(1, 2), (2, 1), (2, 3)],
    spin_indices=SPIN_SINGLET,
    channel_label="H_LL",
)
acc111 = dib111.get_irrep_accessor()
dib111.print_projected_operators(("A1", "A2", "E"), acc111, use_generators=True)
```

## Reference-ray remapping

Bosonic (and fermionic) irrep tables are stored for a reference orientation of each little group. When $\mathbf{P}_{\mathrm{tot}}$ is a rotated copy of that reference (for example $(1,0,0)$ instead of $(0,0,1)$), `getBosonicIrrepAccessor()` looks up $\Gamma^{(\Lambda)}(R)$ at the reference conjugate `little_group.reference_element(R)`. You do not need to rotate tables by hand.

## Writing to HDF5

Each total momentum is written to its own file:

```python
dib001.write_h5(("A1", "A2", "E"), "h_dibaryon_p001_operators.h5", irrep_matrices=acc001,
                mode="w", use_generators=True)
```

See [Writing Operators to HDF5](hdf5_output).

## See also

- [Multi-Baryon Operators](multi_baryon_operators)
- [Writing Operators to HDF5](hdf5_output)
- [The H-Dibaryon at Rest](h_dibaryon_rest)
- [Single-Site Baryons with Definite Momentum](ss_baryons_definite_momentum)
