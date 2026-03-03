# `GrassmannField`
Defined in `operators/grassmann.py`.

```python
def __new__(cls, iterable=None, shape=None, name=None):
    if name is not None: # create new object

      # @ADH - Fix this - I admit this is a strangeway to make this (i.e. making a numpy array that we then
      # use to make a Sympy array. But, I wasn't quite sure how else to do it, and this was
      # simple enough.

      grassmann_vars = np.empty(shape=shape, dtype=object)
      it = np.nditer(grassmann_vars, flags=["refs_ok", "multi_index"], op_flags=["writeonly"])
      itnext = not it.finished
      while itnext:
        multi_index = list(str(x) for x in it.multi_index)
        var_name = "{name}_{{{indices}}}".format(name=name, indices=','.join(multi_index))
        it[0] = GrassmannSymbol(var_name)
        itnext = it.iternext()

      return super().__new__(cls, grassmann_vars)
    #else
    return super().__new__(cls, iterable, shape)
```
The Grassmann field is a child of the `Sympy` `ImmutableDenseNDimArray` such that a given component $a$ of the tensor obeys the property
$a^2=0$,
or for two components $a$ and $b$
$$ab=-ba.$$
This *anticommutation* is what defines these *Grassmann* numbers. When defined at every point in spacetime yields the 'field' name.

Note that a `name` and `shape` must be provided to construct a Grassmann tensor/field.

## Member Types
`is_commutative` - `False` by default, forces anticommutativity, subject to be removed in subsequent updates.

## Member Functions
`_check_symbolic_index_(self, index)`  - Checks if the indices of the field are of type `Sympy` `Symbol` and returns an object of type [`GrassmannIndexed`](GrassmannIndexed) if `True`.

`transformRight(self, matrix, index=0)` - Transforms field with respect to `matrix` at the chosen index/axis (defined by 'index') via matrix-vector multiplication

`transformLeft(self, matrix, index=0)` - Transforms field with respect to the transpose of `matrix` at the chosen index/axis (defined by 'index') via matrix-vector multiplication

`transform(self, matrix, index=0)` - Generic low-level matrix transformation code, responsible for transforming the matrix and returning the matrix as a `GrassmannField` type. Both `transformLeft` and `transformRight` call this function.
