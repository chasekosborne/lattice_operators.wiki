# `OperatorMul`
Defined in `operators/operators.py`.

```python
class OperatorMul:
  def __init__(self, *operators):
    # one or more Operator instances (two- and multi-baryon products)
```

`OperatorMul` represents the product of hadron operators, e.g. a two-baryon, three-baryon, or meson–meson interpolator. It is produced when multiplying [`Operator`](Operator) objects, or constructed directly as `OperatorMul(op_a, op_b, op_c, ...)`.

If given a single operator, `OperatorMul(*ops)` returns that operator; if given none, it returns `S.Zero`.

## Member Types

`operators` - The tuple of `Operator` factors.

`momenta` - Tuple of momenta for each factor.

`momentum` - Total momentum (sum of factor momenta).

`number_of_operators` - Number of factors.

`number_of_quarks` - Total number of quarks across all factors.

`bosonic` - `True` if the total quark count is even.

`fermionic` - `True` if the total quark count is odd.

`raw_terms` - Cartesian product of per-factor `getTerms()` sets (before combining into effective coefficients).

`coefficients` - Dictionary of Grassmann-term coefficients for the product. Blocks are sorted into a canonical order, and swapping two blocks with $n_i$ and $n_j$ Grassmann fields contributes $(-1)^{n_i n_j}$: baryon blocks (3 quarks) anticommute and meson blocks (2 quarks) commute. A repeated fermionic block vanishes (Grassmann nilpotency); a repeated bosonic block is kept.

## Member Functions

`getTerms(self)` - Returns the set of Grassmann monomials in the product (keys of `coefficients`).

`projectMomentum(self, *momenta)` - Returns a new `OperatorMul` with the given momenta assigned to each factor (one momentum per factor).

`rotate(self, element)` - Returns a new `OperatorMul` with each factor rotated by the little-group element.

## See also

- [Multi-Baryon Operators](multi_baryon_operators)
- [Tetraquark Operators](tetraquark_operators)
- [`Operator`](Operator)
- [`OperatorAdd`](OperatorAdd)
