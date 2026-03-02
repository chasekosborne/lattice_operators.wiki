# `GrassmannIndexed`
Defined in `operators/grassmann.py`.

```python
class GrassmannIndexed(Indexed):
  is_commutative = False
```

`GrassmannIndexed` is a thin wrapper around SymPy's `Indexed` type used to represent indexed components of `GrassmannField` objects. By marking the indexed object as non-commutative, it ensures that algebra involving indexed Grassmann variables respects the antisymmetric (Grassmann) nature of the underlying symbols.

## Member Types
`is_commutative` - `False` by default, indicating that expressions built from `GrassmannIndexed` objects are non-commutative.

## Member Functions
Inherits all member functions from SymPy's `Indexed` class without additional methods defined in this module.

