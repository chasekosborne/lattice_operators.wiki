# `GrassmannSymbol`
Defined in `operators/grassmann.py`.

```python
class GrassmannSymbol(Symbol):
  def __new__(cls, *args, **kwargs):
    return super().__new__(cls, *args, **kwargs, commutative=False)

  def __mul__(self, other):
    if isinstance(other, GrassmannSymbol):
      if other == self:
        return S.Zero
      elif other.name < self.name:
        return -Symbol.__mul__(other,self)

    return super().__mul__(other)

  def __pow__(self, exponent):
    if exponent == 0:
      return S.One
    elif exponent == 1:
      return self
    else:
      return S.Zero
```

`GrassmannSymbol` is a child of the `Sympy` `Symbol` class that represents a single Grassmann variable. It is constructed as a non-commutative symbol with nilpotent properties, so that higher powers and repeated factors behave as expected for Grassmann numbers.

In particular, multiplication of two `GrassmannSymbol` objects is antisymmetric, and any product of a symbol with itself is identically zero.

## Member Types
Inherits all member types from `Sympy`'s `Symbol` with the modification

`commutative` - Set to `False` by default, ensuring antisymmetric multiplication with other `GrassmannSymbol` instances.

## Member Functions
`__new__(cls, *args, **kwargs)` - Constructs a new `GrassmannSymbol` instance and forces it to be non-commutative via the `commutative=False` keyword.

`__mul__(self, other)` - Overrides multiplication so that products with other `GrassmannSymbol` instances are antisymmetric, returning zero when multiplied by itself and introducing a minus sign when reordering factors into a canonical order.

`__pow__(self, exponent)` - Implements nilpotency for the symbol: returns `1` for exponent `0`, the symbol itself for exponent `1`, and `0` for all higher integer exponents.

