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

`OperatorRepresentation` wraps a set of basis operators and computes how they transform under the little group of the total momentum. It builds an [`OperatorBasis`](OperatorBasis) and uses it to obtain representation matrices and character decompositions.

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

`irreducible(self, use_generators=True)` - Returns `True` if the representation is irreducible.
