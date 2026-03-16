# `GammaRep`
Defined in `operators/tensors.py`.

```python
class GammaRep(Enum):
  DIRAC_PAULI = auto()
  WEYL_CHIRAL = auto()
  DEGRAND_ROSSI = auto()
```

`GammaRep` is an enumeration of supported gamma-matrix conventions used to initialize [`Gamma`](Gamma). These values choose which explicit 4x4 matrix set is used in spinor calculations.

## Member Types

`DIRAC_PAULI` - Selects the Dirac-Pauli gamma representation.

`WEYL_CHIRAL` - Selects the Weyl-chiral gamma representation.

`DEGRAND_ROSSI` - Selects the DeGrand-Rossi gamma representation.

