# `Axis`
Defined in `operators/cubic_rotations.py`.

```python
@unique
class Axis(Enum):
  X = auto()
  Y = auto()
  Z = auto()
  A = auto()
  B = auto()
  C = auto()
  D = auto()
  E = auto()
  F = auto()
  ALPHA = auto()
  BETA = auto()
  GAMMA = auto()
  DELTA = auto()
```

`Axis` is an enumeration of the labeled rotation axes used by [`CubicRotation`](CubicRotation). Besides Cartesian axes (`X`, `Y`, `Z`), it includes the diagonal axis labels used for two-fold and three-fold cubic rotations.

## Member Types

`X`, `Y`, `Z` - Cartesian axes.

`A`, `B`, `C`, `D`, `E`, `F` - Diagonal axis labels used for selected two-fold rotations.

`ALPHA`, `BETA`, `GAMMA`, `DELTA` - Body-diagonal axis labels used for three-fold rotations.

