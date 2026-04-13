# `OperatorMul`
Defined in `operators/operators.py`.

```python
class OperatorMul:
  def __init__(self, *operators):
    # 1 or 2 Operator instances; 3+ particle operators not supported
```

`OperatorMul` represents the product of two hadron operators, e.g. a two-baryon operator. It is produced when multiplying two [`Operator`](Operator) objects. Products of three or more operators are not currently supported.

If given a single operator, `OperatorMul(*ops)` returns that operator; if given none, it returns `S.Zero`.

## Member Types

`operators` - The tuple of `Operator` factors.

`momenta` - Tuple of momenta for each factor.

`momentum` - Total momentum (sum of factor momenta).

`number_of_operators` - Number of factors (1 or 2).

`number_of_quarks` - Total number of quarks across all factors.

`bosonic` - `True` if the total quark count is even.

`fermionic` - `True` if the total quark count is odd.

`raw_terms` - Cartesian product of per-factor `getTerms()` sets (before combining into effective coefficients).

`coefficients` - Dictionary of Grassmann-term coefficients for the two-baryon case (skips identical single-site terms; applies ordering/sign for distinct baryons).

## Member Functions

`getTerms(self)` - Returns the set of Grassmann monomials in the product (keys of `coefficients`).

`projectMomentum(self, *momenta)` - Returns a new `OperatorMul` with the given momenta assigned to each factor.

`rotate(self, element)` - Returns a new `OperatorMul` with each factor rotated by the little-group element.