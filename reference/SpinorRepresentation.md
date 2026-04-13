# `SpinorRepresentation`
Defined in `operators/cubic_rotations.py`.

```python
class SpinorRepresentation:
  def __init__(self, gamma_rep=GammaRep.DIRAC_PAULI):
    self._gamma = Gamma(gamma_rep)
    self._setup_rotations()
```

`SpinorRepresentation` constructs 4x4 spinor representation matrices for cubic-group elements in a chosen gamma-matrix basis. It supports both standard and conjugate actions, parity insertion, and optional double-valued sign flips.

## Member Types

`gamma` - The current `Gamma` object for the chosen representation.

`gammaRep` - The active gamma representation label; changing it rebuilds rotation tables.

`rotations` - Nested dictionary of spinor rotation matrices keyed by angle and axis.

`conj_rotations` - Nested dictionary of conjugate spinor rotation matrices.

## Member Functions

`rotation(self, cubic_rotation, conjugate, double_element=False)` - Returns the spinor matrix for the requested `CubicRotation` and action type.

The module singleton `spinor_representation = SpinorRepresentation()` is used when building tabulated fermionic spinor irreps; see [`get_spinor_irrep_matrix`](cubic_rotations) and [`get_spinor_irrep_matrices`](cubic_rotations) in [`cubic_rotations.py`](cubic_rotations).

