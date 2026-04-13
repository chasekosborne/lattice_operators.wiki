# `CubicRotation`
Defined in `operators/cubic_rotations.py`.

```python
class CubicRotation:
  def __init__(self, rotation_angle, rotation_axis=Axis.Z, parity=False):
    self._rotation_angle = rotation_angle
    self._parity = parity
```

`CubicRotation` represents a single element of the cubic point group (including parity). It stores angle/axis labels, lazily builds the corresponding 3x3 matrix, supports composition with other rotations, and can act directly on [`Momentum`](Momentum) vectors.

## Member Types

`angle` - Rotation angle label as an [`Angle`](Angle) enum value.

`axis` - Rotation axis label as an [`Axis`](Axis) enum value.

`parity` - `True` when the element includes inversion.

`matrix` - The SymPy rotation matrix associated with the element.

## Member Functions

`inverse(self)` - Returns the inverse group element as another `CubicRotation`, or `None` if the inverse matrix does not correspond to any tabulated element.

`__mul__(self, other)` - Group multiplication with another `CubicRotation` (returns `None` if the product is not in the tabulated set), or action on a [`Momentum`](Momentum) (returns a new `Momentum` with the 3×3 matrix applied).

`__str__(self)` - Returns a human-readable group-element label.

`__repr__(self)` - Returns a stable representation string used for comparisons and hashing.

