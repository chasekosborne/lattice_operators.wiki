# `operators/tetraquark.py`

Pipeline for tetraquark ($qq\bar{q}\bar{q}$) operator construction: meson bilinears, compact diquark–antidiquark fields, meson–meson products over momentum shells, basis pruning, and bosonic little-group projection. See [Tetraquark Operators](tetraquark_operators) for the mathematics and [The $T_{cc}^+$ Tetraquark at Rest](tcc_tetraquark_rest) for a worked example.

## Constants

- `MESON_GAMMAS` — dict of meson Dirac structures $\Gamma$ (Dirac–Pauli): `"1"`, `"g4"`, `"g5"`, `"g4g5"`, `"g1"`…`"g3"`, `"g4g1"`…`"g4g3"`, `"g5g1"`…`"g5g3"`.
- `MESON_SCALAR` — `("1",)`; `MESON_PSEUDOSCALAR` — `("g5",)`; `MESON_VECTOR` — `("g1", "g2", "g3")`; `MESON_AXIAL_VECTOR` — `("g5g1", "g5g2", "g5g3")`.
- `DIQUARK_GAMMAS` — dict of diquark structures $C\Gamma$: `"Cg5"`, `"Cg1"`…`"Cg3"`.
- `ANTIDIQUARK_GAMMAS` — dict of antidiquark structures $\Gamma C$: `"g5C"`, `"g1C"`…`"g3C"`.
- `DIQUARK_SCALAR` — `("Cg5",)`; `DIQUARK_AXIAL` — `("Cg1", "Cg2", "Cg3")`.
- `ANTIDIQUARK_SCALAR` — `("g5C",)`; `ANTIDIQUARK_AXIAL` — `("g1C", "g2C", "g3C")`.

Any function taking a Dirac structure also accepts an explicit $4\times4$ SymPy matrix.

## Functions

### `meson_field(qbar, q, gamma)`

Color-singlet bilinear $\sum_c \bar{q}_{c\alpha}\,\Gamma_{\alpha\beta}\,q_{c\beta}$ for an [`AntiQuarkField`](AntiQuarkField) `qbar` and a [`QuarkField`](QuarkField) `q`. Returns a SymPy expression; wrap it in [`Operator`](Operator) with a momentum.

### `diquark_antidiquark_field(q1, q2, qbar3, qbar4, diquark_gamma, antidiquark_gamma)`

Compact single-site tetraquark $\varepsilon_{abc}\varepsilon_{ade}\,(q_{1,b}\,C\Gamma\,q_{2,c})(\bar{q}_{3,d}\,\Gamma'C\,\bar{q}_{4,e})$. Returns a SymPy expression.

### `diquark_antidiquark_basis(q1, q2, qbar3, qbar4, total_momentum=P0, diquark_gammas=DIQUARK_AXIAL, antidiquark_gammas=ANTIDIQUARK_SCALAR, channel_label="DDbar")`

One [`Operator`](Operator) per (diquark, antidiquark) structure pair at `total_momentum`. Returns `(operators, labels)` with `labels[repr(op)]` a printable name such as `Tcc_[Cg1]x[g5C](0,0,0)`.

### `meson_meson_basis(channels, gammas_a, gammas_b, total_momentum, momentum_shells, channel_label="MM")`

Two-meson products $\sum_\text{ch} w\,M_a^{\Gamma_a}(\mathbf{p}_a)\,M_b^{\Gamma_b}(\mathbf{p}_b)$ for every momentum pair in the shells `(n_a, n_b)` and every `(Γ_a, Γ_b)`. Each channel is `(weight, (qbar_a, q_a), (qbar_b, q_b))`. Returns `(operators, labels)` of [`OperatorMul`](OperatorMul) / [`OperatorAdd`](OperatorAdd) objects.

## Classes

### `TetraquarkOperators`

Projection container for any tetraquark basis at one $\mathbf{P}_{\mathrm{tot}}$: compact, meson–meson, or a concatenation of both.

```python
TetraquarkOperators(operators, labels=None, prune_redundant=True, channel_label=None)
```

`channel_label` names the HDF5 group used by `write_h5`; if it is `None`, compact and meson–meson operators fall back to their slot flavors.

| Member / method | Role |
| --- | --- |
| `basis`, `basis_labels` | Pruned operators and printable labels |
| `representation` | Underlying [`OperatorRepresentation`](OperatorRepresentation) |
| `little_group`, `total_momentum` | Kinematics / LG |
| `little_group_contents(...)` | Irrep multiplicities |
| `get_irrep_accessor()` | Bosonic $\Gamma^{(\Lambda)}$ accessor |
| `get_projection_matrix(...)` | $P^{(\Lambda,\lambda)}$ |
| `get_projected_operators(...)` | Independent projected ops |
| `projected_coefficient_rows(...)` | Independent coefficient rows in the basis |
| `print_projected_operators(...)` | Formatted dump with labels |
| `write_h5(irreps, filename, ...)` | Write all rows of the projected operators to HDF5 ([guide](hdf5_output)) |

Vanishing and linearly dependent operators are dropped when `prune_redundant=True`; a `ValueError` is raised if no operator survives.

### `DiquarkAntidiquark`

```python
DiquarkAntidiquark(
    q1, q2, qbar3, qbar4,
    total_momentum=P0,
    diquark_gammas=DIQUARK_AXIAL,
    antidiquark_gammas=ANTIDIQUARK_SCALAR,
    channel_label="DDbar",
    prune_redundant=True,
)
```

`TetraquarkOperators` built from `diquark_antidiquark_basis`.

### `MesonMeson`

```python
MesonMeson(
    channels, gammas_a, gammas_b,
    total_momentum, momentum_shells,
    channel_label="MM",
    prune_redundant=True,
)
```

`TetraquarkOperators` built from `meson_meson_basis`. Raises `ValueError` if no momentum pair satisfies the requested shells.

## See also

- [`operators/dibaryon.py`](dibaryon)
- [Tetraquark Operators](tetraquark_operators)
- [`AntiQuarkField`](AntiQuarkField)
- [`OperatorMul`](OperatorMul)
