# `operators/operators.py`

This module contains operator-related classes built from quark and Grassmann fields. [`OperatorRepresentation`](OperatorRepresentation) is the entry point for little-group character methods, representation matrices, and Dirac–Pauli–based projection (including row projectors, row-mixing / partner-row maps for multi-row fermionic irreps, and formatted dumps of projected combinations) using tabulated spinor irreps from [`cubic_rotations.py`](cubic_rotations).

A commented-out `GrassmannProductBasis` block remains in the source for a possible future two-baryon product basis; it is not an active class.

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

