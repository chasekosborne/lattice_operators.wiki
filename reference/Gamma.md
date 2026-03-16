# `Gamma`
Defined in `operators/tensors.py`.

```python
class Gamma:
  def __init__(self, rep=GammaRep.DIRAC_PAULI):
    if rep == GammaRep.DIRAC_PAULI:
      self._gamma = _gamma_dp
```

`Gamma` provides access to a chosen set of Euclidean gamma matrices and common derived projectors/operators used in spinor constructions.

## Member Types

`rep` - Active gamma representation label (`GammaRep`).

`one` - First gamma matrix (`gamma1`).

`two` - Second gamma matrix (`gamma2`).

`three` - Third gamma matrix (`gamma3`).

`four` - Fourth gamma matrix (`gamma4`).

`five` - Fifth gamma matrix (`gamma5`).

`chargeConj` - Charge-conjugation matrix defined as `gamma4 * gamma2`.

`parityPlus` - Positive-parity projector `(I + gamma4)/2`.

`parityMinus` - Negative-parity projector `(I - gamma4)/2`.

