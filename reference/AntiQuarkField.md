# `AntiQuarkField`
Defined in `operators/operators.py`.

```python
class AntiQuarkField(GrassmannField):

  @classmethod
  def create(cls, name):
    return super().__new__(cls, shape=(3,4), name="{}+".format(name))

  def rotate(self, element):
    return self.transformLeft(spinor_representation.rotation(element, True), 1)

  def colorRotate(self, matrix):
    return self.transformLeft(matrix, 0)
```

The `AntiQuarkField` class is a child of [`GrassmanField`](GrassmanField) and represents antiquark fields $\bar{q}$. It uses `transformLeft` for rotations (unlike [`QuarkField`](QuarkField), which uses `transformRight`), reflecting the conjugate transformation of antiquarks under $O_h^D$.

A class method `create` is used to construct anti-quark fields; the `name` is suffixed with `+` to distinguish from quark fields.

## Member Functions

`rotate(self, element)` - Rotates the antiquark field with respect to a matrix element of $O_h^D$ using the conjugate (barred) spinor representation.

`colorRotate(self, matrix)` - Mixes the color components of the antiquark field via left multiplication by `matrix`.

## See also

- [Tetraquark Operators](tetraquark_operators) — meson bilinears and $qq\bar{q}\bar{q}$ operators built from antiquark fields.
