# `OperatorAdd`
Defined in `operators/operators.py`.

```python
class OperatorAdd:
  def __init__(self, *operators):
    # Operators must have same momentum and particle type (bosonic/fermionic)
```

`OperatorAdd` represents a linear combination of operators with the same total momentum and particle type. It is produced when adding [`Operator`](Operator) or [`OperatorMul`](OperatorMul) objects. Fermionic and bosonic operators cannot be mixed.

If given a single operator, `OperatorAdd(*ops)` returns that operator; if given none, it returns `S.Zero`.

## Properties

`operators` - The set of operators in the sum.

`momentum` - Total momentum (same for all terms).

`bosonic` - `True` if all operators are bosonic.

`fermionic` - `True` if all operators are fermionic.

`coefficients` - Dictionary mapping Grassmann terms to their total coefficients.

## Member Functions

`getTerms(self)` - Returns the union of Grassmann monomials from all operators.

`projectMomentum(self, *momenta)` - Returns a new `OperatorAdd` with each operator projected onto the given momenta.

`rotate(self, element)` - Returns a new `OperatorAdd` with each operator rotated by the little-group element.

### Arithmetic

`OperatorAdd + Operator`, `OperatorAdd + OperatorAdd`, `OperatorAdd + OperatorMul` - Union of terms when total momentum and particle type (bosonic vs fermionic) match.

`OperatorAdd * scalar` / `scalar * OperatorAdd` - Distributes over the sum.

`OperatorAdd * Operator` / `Operator * OperatorAdd` - Distributes multiplication across terms (delegates to each summand).
