# `Operator`
Defined in `operators/operators.py`.

```python
class Operator:
  def __init__(self, operator, momentum=None):
    # operator: SymPy expression built from indexed QuarkField/AntiQuarkField
    # momentum: optional Momentum object
```

`Operator` wraps a hadron operator expression (built from indexed [`QuarkField`](QuarkField) or [`AntiQuarkField`](AntiQuarkField) objects) with optional momentum. It supports simplification, rotation under little-group elements, addition with compatible operators, and multiplication with scalars or other operators.

> [!NOTE]
Operators with free (uncontracted) indices are not yet supported.

## Member Types

`momentum` - The momentum of the operator, or `None` if unspecified.

`operator` - The underlying SymPy expression.

`simplified` - The Grassmann-simplified form of the operator.

`coefficients` - Dictionary mapping $(momentum, grassmann_term)$ to coefficients.

`zero` - `True` if the operator simplifies to zero.

`number_of_quarks` - Number of quark fields in the operator.

`bosonic` - `True` if the operator has an even number of quarks.

`fermionic` - `True` if the operator has an odd number of quarks.

## Member Functions

`getTerms(self)` - Returns the set of Grassmann monomials that appear in the operator.

`projectMomentum(self, momentum)` - Returns a new `Operator` with the given momentum.

`rotate(self, element)` - Returns a new `Operator` rotated by the little-group element.

### Arithmetic

`Operator + Operator` - Addition (requires same momentum and number of quarks).

`Operator * Operator` - Yields [`OperatorMul`](OperatorMul) (at most two factors per [`OperatorMul`](OperatorMul)).

`Operator * OperatorMul` / `OperatorMul * Operator` - Extends or prepends factors within the two-factor limit.

`Operator * scalar` / `scalar * Operator` - Scalar multiplication.
