# `OperatorRepresentation`
Defined in `operators/operators.py`.

```python
class OperatorRepresentation:
  def __init__(self, *operators):
    if not operators:
      raise ValueError("Must provide at least one basis operator")
    self._basis = OperatorBasis(*operators)
    self._little_group = LittleGroup(self.basis.bosonic, self.basis.momentum)
```

`OperatorRepresentation` wraps a set of basis operators and computes how they transform under the little group of the total momentum. It builds an [`OperatorBasis`](OperatorBasis) and uses it to obtain representation matrices, character decompositions, and Little-group projection matrices using tabulated irrep matrices (see [`get_spinor_irrep_matrices`](cubic_rotations) / [`get_spinor_irrep_matrix`](cubic_rotations) in `cubic_rotations.py` for Dirac–Pauli spinor factors at rest).

## Member Types

`momentum` - Total momentum of the basis operators.

`bosonic` - `True` if the operators are bosonic (even number of quarks).

`fermionic` - `True` if the operators are fermionic (odd number of quarks).

`dimension` - Number of basis operators.

`basis` - The underlying [`OperatorBasis`](OperatorBasis).

`little_group` - The little group for the given momentum and particle type.

## Member Functions

`littleGroupContents(self, nice=False, use_generators=True)` - Returns the decomposition of the basis into little-group irreps. If `nice=True`, returns a human-readable string (e.g. `"6 G1 + 4 G2"`).

`getCharacter(self, lg_element, use_generators=True)` - Returns the character (trace) of the representation matrix for the given little-group element.

`getRepresentationMatrix(self, lg_element, use_generators=True)` - Returns the representation matrix for the given little-group element.

`printlg(self)` - Debug helper that prints cached representation matrices.

`irreducible(self, use_generators=True)` - Returns `True` if the representation is irreducible.

`getDiracPauliIrrepMatrices(self, include_odd_parity=False)` - Returns Dirac–Pauli fermionic spinor irrep matrices for this representation’s little group, keyed as `{irrep: {element: Matrix}}`, filtered to irreps in [`little_group.irreps`](LittleGroup). Delegates to [`get_spinor_irrep_matrices`](cubic_rotations); pass `include_odd_parity=True` to include `G1u`, `G2u`, and `Hu`.

`getDiracPauliIrrepAccessor(self, include_odd_parity=False)` - Returns a callable `(irrep, element) -> Matrix` suitable as `irrep_matrices` in projection methods. Implemented only when the little group is `Oh` at rest; uses [`get_spinor_irrep_matrix`](cubic_rotations) under the hood.

`getProjectionMatrix(self, irrep, row=1, irrep_matrices=None, use_generators=True)` - Returns the projector for irrep row `row` (1-based), using

```math
P_{ij}^{(\Lambda,\lambda)} = \frac{d_\Lambda}{g}\sum_R \Gamma^{(\Lambda)}_{\lambda\lambda}(R^{-1})\,W_{ji}(R).
```

For unitary tables $\Gamma(R^{-1})=\Gamma(R)^\dagger$, which gives the familiar $\Gamma^{(\Lambda)}_{\lambda\lambda}(R)^*$. The tabulated $E_g$, $T_{2g}$, $G_2$ and $C_{3v}$ $E$ matrices are not unitary, so the code always uses the exact inverse $\Gamma(R)^{-1}$, cached per irrep and element.
> [!WARNING]
> `irrep_matrices` is required, pass `getDiracPauliIrrepMatrices()`, `getDiracPauliIrrepAccessor()`, or a dict or callable `(irrep, element) -> Matrix`.

For multi-row irreps (`d_\Lambda > 2`), the implementation may apply `complex=True` expansion so SymPy simplifies Wigner-matrix phases to rationals in the operator basis.

`getRowMixingProjectionMatrix(self, irrep, target_row, source_row=1, irrep_matrices=None, use_generators=True)` - Row-mixing projector (partner-row / step (e) transport)

```math
P^{(\Lambda,\mu\leftarrow\nu)}_{ij}=\frac{d_\Lambda}{g}\sum_R \Gamma^{(\Lambda)}_{\nu\mu}(R^{-1})\,W_{ji}(R),
```

so the resulting multiplet transforms exactly with the tabulated $\Gamma^{(\Lambda)}(R)$. The spin-1/2 doublet tables (`G1g`, `G1u`, and the moving-frame `G1` and `G`, listed in `TRANSPOSED_IRREP_TABLES`) are composed in the opposite order, so for them the indices are swapped and the multiplet transforms with $\Gamma^{(\Lambda)}(R)^T$.

`getProjectionMatrices(self, irrep_matrices=None, use_generators=True)` - Returns projectors for all little-group irreps. For 1D irreps, values are matrices; for higher-dimensional irreps, values are `{row: projector}`.

`getLinearlyIndependentProjectedOperators(self, irrep, row=1, irrep_matrices=None, use_generators=True)` - Applies `getProjectionMatrix` and extracts a set of linearly independent projected [`Operator`](Operator) instances from independent rows of the projector.

`getLinearlyIndependentProjectedCoefficientRows(self, irrep, row=1, irrep_matrices=None, use_generators=True)` - Same as above but returns coefficient rows (basis coefficients) as matrices.

`getPartnerRowCoefficientRows(self, irrep, source_rows, target_row, source_row=1, irrep_matrices=None, use_generators=True)` - Maps coefficient rows from `source_row` to `target_row` using the row-mixing projector from `getRowMixingProjectionMatrix`.

`print_projected_operators_raw(self, irreps, irrep_matrices, operator_labels=None, use_generators=True)` - Prints a formatted table of projected operator combinations for the listed irreps (raw coefficient normalization).
