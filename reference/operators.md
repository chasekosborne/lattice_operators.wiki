# `operators/operators.py`

This module defines hadron operators built from indexed [`QuarkField`](QuarkField) and [`AntiQuarkField`](AntiQuarkField) instances, wrapped as [`Operator`](Operator) objects. [`OperatorBasis`](OperatorBasis) collects a compatible set of operators (same total [`Momentum`](Momentum) and bosonic/fermionic type) and supplies Grassmann coordinate vectors and a basis matrix for little-group actions. [`OperatorRepresentation`](OperatorRepresentation) is the main entry point for character methods, representation matrices \(W(R)\), and Dirac–Pauli–based projection (row projectors, row-mixing / partner-row maps for multi-row fermionic irreps, and formatted dumps of projected combinations) using tabulated spinor irreps from [`cubic_rotations.py`](cubic_rotations).

[`OperatorMul`](OperatorMul) and [`OperatorAdd`](OperatorAdd) extend arithmetic to products and sums. [`OperatorMul`](OperatorMul) is limited to at most two [`Operator`](Operator) factors; its `coefficients` implementation assumes a **two-baryon** pairing and orders distinct-baryon terms with a fermionic sign convention. A block named `GrassmannProductBasis` still appears in the source file but is wrapped in a string literal (triple-quoted) and is **not** an active class.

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

