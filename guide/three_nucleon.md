# Three-Nucleon (ppn) Operators

This example builds three-baryon $ppn$ operators at rest and at nonzero total momentum, following [Multi-Baryon Operators](multi_baryon_operators).

Full scripts:

- `lattice_operators/examples/multi-baryon/three_nucleon_rest.py`
- `lattice_operators/examples/multi-baryon/three_nucleon_moving.py`

## Spin coupling for three baryons

Given three free-Dirac nucleon fields $B^{(p_1)}$, $B^{(p_2)}$, $B^{(n)}$ sharing a common Dirac index symbol $\alpha$, the tribaryon spin components are

```math
[ppn]_{\mu,k}
=\sum_{\alpha,\beta}
(C\Gamma)^{(\mu)}_{\alpha\beta}\,
B^{(p_1)}_{\alpha}\,
B^{(p_2)}_{\beta}\,
B^{(n)}_{k},
```

with $\mu=0,\ldots,3$ and $k=0,\ldots,3$. In the API the flat index is `spin_idx = 4*mu + k` (`TRIBARYON_SINGLET_AB` keeps $\mu=0$ and all $k$, i.e. indices `0..3`).

### Imports and nucleon spinors

```python
from operators.operators import QuarkField
from operators.cubic_rotations import P0, P
from operators.tribaryon import (
    TRIBARYON_SINGLET_AB,
    TriBaryon,
    nucleon_p_spinor,
    nucleon_n_spinor,
    three_baryon_spin_components,
)

u = QuarkField.create("u")
d = QuarkField.create("d")

p1_field, alpha_p1 = nucleon_p_spinor(u, d, label="p1")
p2_field, alpha_p2 = nucleon_p_spinor(u, d, label="p2")
n_field,  alpha_n  = nucleon_n_spinor(u, d, label="n")
```

> [!NOTE]
> `nucleon_p_spinor` / `nucleon_n_spinor` in `tribaryon.py` accept an optional `label=` so the three fields remain distinct Grassmann objects. Unify the open Dirac indices before coupling:

```python
p2_unified = p2_field.subs(alpha_p2, alpha_p1)
n_unified  = n_field.subs(alpha_n,  alpha_p1)

spin_components = three_baryon_spin_components(
    p1_field, p2_unified, n_unified, alpha_p1
)
```

## Rest frame $\mathbf{P}=(0,0,0)$

At rest the double cover $O_h^D$ applies. A minimal basis uses the zero shell only:

```python
tri_rest = TriBaryon(
    spin_components=spin_components,
    total_momentum=P0,
    momentum_shells=[(0, 0, 0)],
    spin_indices=TRIBARYON_SINGLET_AB,
    channel_label="ppn",
)
acc = tri_rest.get_irrep_accessor()

print(tri_rest.little_group_contents(nice=True, use_generators=True))

fermionic_irreps_pos = ("G1g", "G2g", "Hg")
fermionic_irreps_neg = ("G1u", "G2u", "Hu")
tri_rest.print_projected_operators(
    fermionic_irreps_pos, acc, use_generators=True
)
tri_rest.print_projected_operators(
    fermionic_irreps_neg, acc, use_generators=True
)
```

Additional rest-frame shells such as $(1,1,2)$ and permutations enlarge the basis while keeping $\mathbf{P}_{\mathrm{tot}}=\mathbf{0}$:

```python
tri_rest_multi = TriBaryon(
    spin_components=spin_components,
    total_momentum=P0,
    momentum_shells=[(0, 0, 0), (1, 1, 2), (1, 2, 1), (2, 1, 1)],
    spin_indices=TRIBARYON_SINGLET_AB,
    channel_label="ppn",
)
```

## Moving frame

Momentum triples $(n_a,n_b,n_c)$ must satisfy $\mathbf{p}_a+\mathbf{p}_b+\mathbf{p}_c=\mathbf{P}_{\mathrm{tot}}$. Example for $\mathbf{P}=(0,0,1)$:

```python
P001 = P([0, 0, 1])
tri001 = TriBaryon(
    spin_components=spin_components,
    total_momentum=P001,
    momentum_shells=[(0, 0, 1), (0, 1, 2), (1, 1, 1)],
    spin_indices=TRIBARYON_SINGLET_AB,
    channel_label="ppn",
)
acc001 = tri001.get_irrep_accessor()
print(tri001.little_group_contents(nice=True, use_generators=True))
tri001.print_projected_operators(
    tri001.little_group.irreps, acc001, use_generators=True
)
```

Analogous constructions for $\mathbf{P}=(0,1,1)$ and $\mathbf{P}=(1,1,1)$ appear in `three_nucleon_moving.py`.

> [!NOTE]
> Tribaryons are fermionic: `get_irrep_accessor()` returns a Dirac–Pauli little-group accessor, not the bosonic one used for dibaryons.

## See also

- [Multi-Baryon Operators](multi_baryon_operators)
- [The H-Dibaryon at Rest](h_dibaryon_rest)
- [`operators/tribaryon.py`](tribaryon)
