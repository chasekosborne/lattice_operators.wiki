# `operators/dibaryon.py`

Pipeline for two-baryon (dibaryon) operator construction: single-baryon field templates, Dirac spin coupling, isospin channel combinations, momentum-shell enumeration, basis pruning, and little-group projection helpers. See [Multi-Baryon Operators](multi_baryon_operators) for the mathematics and [The H-Dibaryon at Rest](h_dibaryon_rest) for a worked example.

## Constants

- `DIBARYON_SPIN_DIRAC_STRUCTURES` — length-4 tuple of SymPy `Array`s: $(C\gamma_5 P_+)$ then $(C\gamma_k P_+)$ for $k=1,2,3$.
- `SPIN_SINGLET` — `(0,)`.
- `SPIN_TRIPLET` — `(1, 2, 3)`.
- `SPIN_ALL` — `(0, 1, 2, 3)`.

## Functions

### `baryon_field(q1, q2, q3, alpha)`

Color-singlet three-quark field with open Dirac index `alpha`, using the singlet Dirac structure on the diquark pair `(q2, q3)` and free quark `q1`.

### `two_baryon_spin_components(baryon_a_alpha, baryon_b_alpha, alpha)`

Returns a length-4 list of spin-coupled products $[B^A B^B]_\mu$ as [`OperatorMul`](OperatorMul) / [`OperatorAdd`](OperatorAdd) expressions (momentum not yet assigned).

### `isospin_combinations(channel_components, channel_isospin, target_total_isospin)`

Filters and combines flavor channels to a target $(I,I_3)$. Single matching channels pass through; two $I_3=0$ channels are combined symmetrically ($I=1$) or antisymmetrically ($I=0$). Generic multi-channel Clebsch–Gordan reduction is not yet implemented.

### `momentum_shell(n)` / `momentum_shell_pairs(n_a, n_b, total_momentum)`

Enumerate lattice momenta with $\mathbf{p}^2=n$, or pairs with $\mathbf{p}_a^2=n_a$, $\mathbf{p}_b^2=n_b$, $\mathbf{p}_a+\mathbf{p}_b=\mathbf{P}_{\mathrm{tot}}$.

### `dibaryon_basis(spin_components, total_momentum, momentum_shells, spin_indices)`

Build the raw product basis by projecting each selected spin component onto every allowed momentum pair.

### `single_baryon_dirac_rows(baryon_alpha, alpha, momentum, n_rows=2)`

Upper Dirac components as operators at `momentum` (default positive-parity spin-$1/2$ block).

### `single_baryon_irrep_ops(baryon_alpha, alpha, momentum, irrep, ...)`

Little-group project a free-Dirac baryon onto one irrep at `momentum`; returns one operator per irrep row.

### `irrep_product_basis(...)`

Build a dibaryon basis as products of single-baryon LG-irrep (or Dirac-row) operators, matching external $(\mathbf{p}_1,\Lambda_1)\otimes(\mathbf{p}_2,\Lambda_2)$ tables.

### Flavor helpers

`lambda_like_spinor`, `nucleon_p_spinor`, `nucleon_n_spinor`, `cascade_0_spinor`, `cascade_minus_spinor` — convenience wrappers around `baryon_field`.

## Classes

### `Dibaryon`

High-level container: builds/prunes the spin×shell basis, wraps an [`OperatorRepresentation`](OperatorRepresentation), and exposes projection helpers.

```python
Dibaryon(
    spin_components,
    total_momentum,
    momentum_shells,
    spin_indices=SPIN_SINGLET,
    channel_label="dibaryon",
    prune_redundant=True,
)
```

| Member / method | Role |
| --- | --- |
| `basis`, `basis_labels` | Pruned operators and printable labels |
| `representation` | Underlying `OperatorRepresentation` |
| `little_group`, `total_momentum` | Kinematics / LG |
| `little_group_contents(...)` | Irrep multiplicities |
| `get_irrep_accessor()` | Bosonic $\Gamma^{(\Lambda)}$ accessor |
| `get_projection_matrix(...)` | $P^{(\Lambda,\lambda)}$ |
| `get_projected_operators(...)` | Independent projected ops |
| `print_projected_operators(...)` | Formatted dump with labels |
| `write_h5(irreps, filename, ...)` | Write all rows of the projected operators to HDF5 ([guide](hdf5_output)) |

### `IrrepProductDibaryon`

Same projection surface as `Dibaryon` (including `write_h5`), but the basis is built from single-baryon irrep-row products via `irrep_product_basis`. Prefer this when comparing against BB coefficient tables written in that factorization.

## See also

- [`operators/tribaryon.py`](tribaryon)
- [Multi-Baryon Operators](multi_baryon_operators)
- [`OperatorMul`](OperatorMul)
- [`OperatorRepresentation`](OperatorRepresentation)
