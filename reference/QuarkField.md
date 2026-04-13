# `QuarkField`
Defined in `operators/operators.py`.

```python
class QuarkField(GrassmannField):

  @classmethod
  def create(cls, name):
    return super().__new__(cls, shape=(3,4), name=name)

  def rotate(self, element):
    return self.transformRight(spinor_representation.rotation(element, False), 1)

  def colorRotate(self, matrix):
    return self.transformRight(matrix, 0)
```

The `QuarkField` class is a child of [`GrassmanField`](GrassmanField) and is used to create quark fields $q$ of flavor `name`; this implementation treats quarks as flavor-agnostic at the type level.

Use `QuarkField.create(name)` to construct instances: the parent [`GrassmanField`](GrassmanField) inherits from SymPy’s immutable array type, so construction goes through `__new__` with fixed shape `(3, 4)` (color × Dirac).

## Member Functions

`rotate(self, element)` - Applies a [`CubicRotation`](CubicRotation) element via `transformRight` with the spinor representation on the Dirac index (index `1`).

`colorRotate(self, matrix)` - Right-multiplies the color index (index `0`) by `matrix`.


