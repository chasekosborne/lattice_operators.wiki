# `Momentum`
Defined in `operators/cubic_rotations.py`.

```python
class Momentum(Array):
  def __init__(self, momentum=[0,0,0]):
    self._p_x = momentum[0]
    self._p_y = momentum[1]
    self._p_z = momentum[2]
```

`Momentum` is a 3-component lattice momentum vector type used throughout the operator and little-group machinery. It provides convenience properties for components and norms, reduced/reference forms, and vector arithmetic.

## Member Types

`x`, `y`, `z` - Cartesian momentum components.

`psq` - Squared norm, `x**2 + y**2 + z**2`.

`pref` - Sorted absolute-value momentum pattern used for little-group lookup.

`reduced_pref` - Normalized pattern (by common factor) of `pref`.

`reduced` - Momentum reduced by a common integer factor.

## Member Functions

`__neg__(self)` - Returns `-p`.

`__add__(self, other)` - Vector addition.

`__sub__(self, other)` - Vector subtraction.

`__mul__(self, other)` - Cross product when `other` is another `Momentum`; scalar multiplication when `other` is a scalar (`self * k`).

`__truediv__(self, other)` - Component-wise integer division `self // other` per component.

`__rtruediv__(self, other)` - Component-wise division helper (see `operators/cubic_rotations.py`).

