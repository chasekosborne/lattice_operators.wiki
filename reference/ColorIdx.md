# `ColorIdx`
Defined in `operators/operators.py`.

```python
class ColorIdx(Idx):
  def __new__(cls, *args):
    try:
      return super().__new__(cls, args[0], 3)
    except IndexError:
      raise TypeError("ColorIdx requires a label")
```

`ColorIdx` is a thin wrapper around SymPy's `Idx` type used to represent the color index of a quark field. It fixes the index range to 3, corresponding to the three color components of SU(3) gauge theory.

A label must be provided when constructing a `ColorIdx`; a `TypeError` is raised if no label is given.

## Inherited Members

Inherits all member types and functions from SymPy's `Idx` class.
