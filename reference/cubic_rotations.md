# `operators/cubic_rotations.py`

This module defines cubic-group rotations, momentum vectors, little groups, and spinor representation machinery used by operator construction and projection routines. It also provides cached Dirac–Pauli fermionic spinor irrep matrices for \(O_h^D\) at rest (labels `G1g`, `G2g`, `Hg`, and optionally odd-parity partners `G1u`, `G2u`, `Hu`). Construction uses the global [`SpinorRepresentation`](SpinorRepresentation) for `G1` blocks, SymPy `wigner_d` for spin \(3/2\) (`Hg`/`Hu`), and projection from a reducible spin-\(5/2\) representation for `G2g`/`G2u`. Even-parity (`g`) and full (`g`+`u`) tables are cached separately so callers can avoid building odd irreps unless `include_odd_parity=True`.

Little-group data include momentum patterns such as \((0,1,2)\) and \((1,1,2)\), mapped to the `CS` little group (see [`LittleGroup`](LittleGroup)). Module aliases: `P` is an alias for [`Momentum`](Momentum), and `P0 = P([0,0,0])` denotes momentum at rest.

## Classes

- [Angle](Angle)
- [Axis](Axis)
- [CubicRotation](CubicRotation)
- [Momentum](Momentum)
- [LittleGroup](LittleGroup)
- [SpinorRepresentation](SpinorRepresentation)

## Functions

- `get_spinor_irrep_matrix(irrep, rotation, include_odd_parity=False)` — Returns the tabulated Dirac–Pauli spinor irrep matrix for a single fermionic irrep label and a `CubicRotation` in the fixed \(O_h\) point group. `rotation` must be an element of the tabulated `_POINT_GROUP`. Uses bulk caches when present; otherwise builds `G1` blocks from [`SpinorRepresentation`](SpinorRepresentation), `Hg`/`Hu` from Wigner \(j=3/2\), and `G2g`/`G2u` by projecting the spin-\(5/2\) representation. Odd-parity irreps (`G1u`, `G2u`, `Hu`) require `include_odd_parity=True` or a `ValueError` is raised.

- `get_spinor_irrep_matrices(include_odd_parity=False)` — Returns a dictionary keyed by `(little_group_name, irrep_label)` (e.g. `("Oh", "G1g")`) mapping each group element to its matrix. By default only even-parity (`g`) fermionic irreps are built and cached; pass `include_odd_parity=True` to include `u` irreps.

- `conjugate_spin_irrep_accessor(accessor, U, conjugated_irreps=("Hg", "Hu"))` — Returns a new `(irrep, rotation) -> Matrix` callable. For irreps in `conjugated_irreps` (default spin-\(3/2\) `Hg`/`Hu`), applies $\Gamma'(R) = U^\dagger \Gamma(R) U$ with square `U` (expected unitary in applications). Other irreps pass through unchanged. Use as `irrep_matrices` with [`OperatorRepresentation.getProjectionMatrix`](OperatorRepresentation) / [`getPartnerRowCoefficientRows`](OperatorRepresentation). `accessor` is typically from [`OperatorRepresentation.getDiracPauliIrrepAccessor`](OperatorRepresentation).

