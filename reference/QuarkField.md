# `QuarkField`
Defined in `operators/operators.py`.

```python
class QuarkField(GrassmannField):

    @classmethod
    def create(cls, name):
        return super().__new__(cls, shape=(3,4), name=name)
```
The `QuarkField` class is a child of [`GrassmanField`](GrassmanField.md) and is used to create quark fields $q$ of flavor `name`; as of now this implementation treats quarks as agnostic of flavor.

A class method is used to create quark fields because the parent of [`GrassmanField`](GrassmanField.md) is `sympy`'s `ImmutableDenseNDimArray`, and children of immutable types must be constructed when the instance is created.

## Member Functions
`rotate(self, element)` - Rotates the quark field with respect to a matrix element of $O_h^D$.

`colorRotate(self, matrix)` - Responsible for mixing the color components of the quark fields 


