# `LittleGroup`
Defined in `operators/cubic_rotations.py`.

```python
class LittleGroup:
  def __init__(self, bosonic, momentum=P0):
    self._momentum = momentum
    self._bosonic = bosonic
```

`LittleGroup` builds and queries the subgroup of cubic rotations that leaves a given [`Momentum`](Momentum) invariant. It provides access to group elements, irreps, conjugacy classes, and character values used in representation analysis.

## Member Types

`order` - Number of elements in the little group.

`momentum` - Momentum defining the stabilizer subgroup.

`bosonic` - `True` for bosonic little-group labels/irreps.

`fermionic` - `True` for fermionic little-group labels/irreps.

`elements` - Set of `CubicRotation` elements that stabilize the momentum.

`irreps` - Allowed irrep labels for this momentum/type.

`little_group` - Short key used by character tables and irrep labels, e.g. `"Oh"`, `"C4v"`, `"C2v"`, `"C3v"`, `"CS"` (the latter for reduced momenta \((0,1,2)\) and \((1,1,2)\)).

## Member Functions

`getCharacter(self, irrep, element)` - Returns the character value for an irrep and group element.

`getConjugacyClass(self, element)` - Returns the conjugacy class containing `element`.

`reference_element(self, element)` - Returns the mapped reference element used for canonical table lookup.

`__str__(self)` - Pretty name of the little group from the internal tables (e.g. `O_h` / `O_h^D` style strings), using [`momentum.reduced_pref`](Momentum) to select bosonic vs fermionic labels.

