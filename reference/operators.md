# `operators/operators.py`

This module defines hadron operators built from indexed [`QuarkField`](QuarkField) and [`AntiQuarkField`](AntiQuarkField) instances, wrapped as [`Operator`](Operator) objects. [`OperatorBasis`](OperatorBasis) collects a compatible set of operators (same total [`Momentum`](Momentum) and bosonic/fermionic type) and supplies Grassmann coordinate vectors and a basis matrix for little-group actions. [`OperatorRepresentation`](OperatorRepresentation) is the main entry point for character methods, representation matrices \(W(R)\), and Dirac–Pauli–based projection (row projectors, row-mixing / partner-row maps for multi-row fermionic irreps, and formatted dumps of projected combinations) using tabulated spinor irreps from [`cubic_rotations.py`](cubic_rotations).

[`OperatorMul`](OperatorMul) and [`OperatorAdd`](OperatorAdd) extend arithmetic to products and sums. [`OperatorMul`](OperatorMul) accepts two or more [`Operator`](Operator) factors (dibaryon and tribaryon products); its `coefficients` implementation applies Grassmann nilpotency and a fermionic permutation sign when canonicalizing distinct baryon blocks. A block named `GrassmannProductBasis` still appears in the source file but is wrapped in a string literal (triple-quoted) and is **not** an active class.

## Classes

- [QuarkField](QuarkField)
- [AntiQuarkField](AntiQuarkField)
- [ColorIdx](ColorIdx)
- [DiracIdx](DiracIdx)
- [OperatorRepresentation](OperatorRepresentation)
- [OperatorBasis](OperatorBasis)
- [Operator](Operator)
- [OperatorMul](OperatorMul)
- [OperatorAdd](OperatorAdd)

## Functions

- None (this module does not define standalone top-level functions outside its classes).

