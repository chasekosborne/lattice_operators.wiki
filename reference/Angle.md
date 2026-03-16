# `Angle`
Defined in `operators/cubic_rotations.py`.

```python
@unique
class Angle(Enum):
  E = 1
  HALF = 2
  THIRD = 3
  QUARTER = 4
  INV_THIRD = -3
  INV_QUARTER = -4
```

`Angle` is an enumeration describing the allowed discrete cubic rotation angles used by [`CubicRotation`](CubicRotation). It includes identity, half-turn, third-turn, quarter-turn, and inverse third/quarter rotations.

## Member Types

`E` - Identity element.

`HALF` - Rotation by `pi`.

`THIRD` - Rotation by `2*pi/3`.

`QUARTER` - Rotation by `pi/2`.

`INV_THIRD` - Inverse third-turn rotation.

`INV_QUARTER` - Inverse quarter-turn rotation.

