# `operators/tribaryon.py`

Pipeline for three-baryon operator construction. Reuses Dirac structures and momentum-shell helpers from [`dibaryon.py`](dibaryon), extends products to three [`Operator`](Operator) factors via [`OperatorMul`](OperatorMul), and projects with *fermionic* little-group irreps.

See [Multi-Baryon Operators](multi_baryon_operators) and [Three-Nucleon (ppn) Operators](three_nucleon).

## Constants

- `TRIBARYON_SPIN_ALL` — `0..15` (flat index `4*spin_ab + k_c`).
- `TRIBARYON_SINGLET_AB` — `0..3` (AB spin singlet, all Dirac components of the third baryon).
- `TRIBARYON_K0` — indices with $k_c=0$ for each AB spin structure.

## Functions

### `three_baryon_spin_components(baryon_a, baryon_b, baryon_c, alpha)`

Builds up to 16 spin-coupled products

```math
[B^A B^B B^C]_{\mu,k}
=\sum_{\alpha,\beta}
(C\Gamma)^{(\mu)}_{\alpha\beta}\,
B^A_{\alpha}\,B^B_{\beta}\,B^C_{k}
```

as `OperatorMul` of three factors (zero structures are omitted).

### `momentum_shell_triples(n_a, n_b, n_c, total_momentum)`

Enumerate $(\mathbf{p}_a,\mathbf{p}_b,\mathbf{p}_c)$ with $\mathbf{p}_i^2=n_i$ and $\sum\mathbf{p}_i=\mathbf{P}_{\mathrm{tot}}$.

### `tribaryon_basis(spin_components, total_momentum, momentum_shells, spin_indices)`

Raw basis: each selected spin component projected onto every allowed momentum triple.

### Flavor helpers

`nucleon_p_spinor`, `nucleon_n_spinor`, `lambda_spinor`, `sigma_plus_spinor`, `cascade_0_spinor`, `cascade_minus_spinor` — each takes an optional `label=` so multiple copies remain distinct Grassmann fields (different `DiracIdx` names).

## Classes

### `TriBaryon`

```python
TriBaryon(
    spin_components,
    total_momentum,
    momentum_shells,
    spin_indices=None,  # default: all available components
    channel_label="tribaryon",
    prune_redundant=True,
)
```

API mirrors [`Dibaryon`](dibaryon): `basis`, `basis_labels`, `representation`, `little_group`, `little_group_contents`, `get_projection_matrix`, `get_projected_operators`, `print_projected_operators`, `write_h5` (see [Writing Operators to HDF5](hdf5_output)).

**Important difference:** `get_irrep_accessor()` returns `getDiracPauliIrrepAccessor()` (fermionic / double little group), not the bosonic accessor used for dibaryons.

## See also

- [`operators/dibaryon.py`](dibaryon)
- [Three-Nucleon (ppn) Operators](three_nucleon)
- [Multi-Baryon Operators](multi_baryon_operators)
