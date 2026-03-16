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

`OperatorRepresentation` wraps a set of basis operators and computes how they transform under the little group of the total momentum. It builds an [`OperatorBasis`](OperatorBasis) and uses it to obtain representation matrices, character decompositions, and projection matrices.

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

`getDiracPauliIrrepMatrices(self)` - Returns Dirac-Pauli spinorial irrep matrices (currently `G1g` and `G1u`) keyed as `{irrep: {element: Matrix}}`, built from `SpinorRepresentation` with `GammaRep.DIRAC_PAULI`.

`getProjectionMatrix(self, irrep, row=1, irrep_matrices=None, use_generators=True)` - Returns the projector matrix for irrep `irrep` and row `row` using 
```math
P_{ij}^{(\Lambda,\lambda)} = \frac{d_\Lambda}{g}\sum_R \Gamma^{(\Lambda)}_{\lambda\lambda}(R)^*\,W_{ji}(R).
```
`irrep_matrices` can be `None` (only for 1D irreps), a callable `(irrep, element) -> Matrix`, or a dictionary `{irrep: {element: Matrix}}`.

`getProjectionMatrices(self, irrep_matrices=None, use_generators=True)` - Returns projectors for all little-group irreps. For 1D irreps, values are matrices; for higher-dimensional irreps, values are dictionaries `{row: projector}`.
