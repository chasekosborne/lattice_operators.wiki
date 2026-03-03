# `OperatorBasis`
Defined in `operators/operators.py`.

```python
class OperatorBasis:
  def __init__(self, *in_operators, grassmann_basis=None):
    if not in_operators:
      raise ValueError("Must provide at least one basis operator")
    # ... all operators must have same momentum and particle type
    self._basis = OperatorBasis(*operators, grassmann_basis=...)
```

`OperatorBasis` represents a set of operators that share the same total momentum and particle type (bosonic/fermionic). It builds a Grassmann basis from the operators' terms and exposes coordinate vectors and a matrix representation for projecting onto little-group irreps.

## Member Types

`momentum` - Total momentum common to all operators.

`operators` - The list of basis operators.

`bosonic` - `True` if the operators are bosonic.

`fermionic` - `True` if the operators are fermionic.

`grassmann_basis` - The set of Grassmann monomials spanned by the operators.

`dimension` - Number of basis operators.

## Member Functions

`vector(self, operator)` - Returns the coordinate vector of `operator` in this Grassmann basis.

`rotate(self, lg_element)` - Returns a new `OperatorBasis` with each operator rotated by the little-group element.
