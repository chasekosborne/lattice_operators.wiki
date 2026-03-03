# `DiracIdx`
Defined in `operators/operators.py`.

```python
class DiracIdx(Idx):
  def __new__(cls, *args):
    try:
      return super().__new__(cls, args[0], 4)
    except IndexError:
      raise TypeError("DiracIdx requires a label")
```

`DiracIdx` is a thin wrapper around SymPy's `Idx` type used to represent the Dirac spin index of a quark field. It fixes the index range to 4, corresponding to the four components of a Dirac spinor.

A label must be provided when constructing a `DiracIdx`; a `TypeError` is raised if no label is given.

## Inherited Members

Inherits all member types and functions from SymPy's `Idx` class.
