# Single-Site Baryons with Definite Momentum

This guide shows how to construct single-site baryon operators at nonzero momentum, using `examples/single-site-moving/delta_baryon_p001.py` as a worked example.

The main change from the rest-frame workflow is that the operator basis is built at a reference momentum $\mathbf{P}_{\mathrm{ref}} \neq 0$, and projections are performed onto irreps of the corresponding little group of that momentum.

## Worked example: $\Delta$-like operators at $\mathbf{P}_{\mathrm{ref}}=(0,0,1)$

### 1) Build a momentum-fixed elemental basis

```python
from sympy import *
from operators.operators import *
from operators.cubic_rotations import *

P_ref = Momentum([0, 0, 1])
u = QuarkField.create('u')

a = ColorIdx('a')
b = ColorIdx('b')
c = ColorIdx('c')
i = DiracIdx('i')
j = DiracIdx('j')
k = DiracIdx('k')

delta = Eijk(a, b, c) * u[a, i] * u[b, j] * u[c, k]

ops = list()
op_labels = dict()
for i_int in range(4):
  for j_int in range(i_int, 4):
    for k_int in range(j_int, 4):
      op = delta.subs({i: i_int, j: j_int, k: k_int})
      op_obj = Operator(op, P_ref)
      ops.append(op_obj)
      op_labels[repr(op_obj)] = f"Delta_{{{i_int+1}{j_int+1}{k_int+1}}}"
```

Key point: every basis element is wrapped as `Operator(op, P_ref)`, so the representation and projection steps are done at definite momentum.

### 2) Build the representation object

```python
op_rep = OperatorRepresentation(*ops)
```

You can inspect little-group content before projecting:

```python
op_rep.littleGroupContents(True, False)
```

### 3) Choose irrep matrices and project

```python
USE_GENERATORS = False

irrep_accessor = op_rep.getDiracPauliIrrepAccessor(include_odd_parity=True)

P_G1_row1 = op_rep.getProjectionMatrix(
    "G1", row=1, irrep_matrices=irrep_accessor, use_generators=USE_GENERATORS
)
P_G2_row1 = op_rep.getProjectionMatrix(
    "G2", row=1, irrep_matrices=irrep_accessor, use_generators=USE_GENERATORS
)
```

At nonzero momentum, the relevant irreps are little-group labels such as `G1`, `G2` (without the rest-frame `g/u` suffix convention).

### 4) Print projected operator combinations

```python
op_rep.print_projected_operators_raw(
    ("G1", "G2"),
    irrep_accessor,
    operator_labels=op_labels,
    use_generators=USE_GENERATORS,
)
```

This reports linearly independent projected combinations in each requested irrep channel.

## Notes for practical runs

- `getDiracPauliIrrepAccessor(...)` is usually preferred for moving-frame workflows because it computes irrep matrices on demand.
- `getDiracPauliIrrepMatrices(...)` can still be useful, but it may have high up-front symbolic cost when many channels are needed.
- `use_generators=True` may reduce repeated matrix construction work by rebuilding from generator data when available.

## See also

- [Single-Site Baryons at Rest](ss_baryons_at_rest)
- [The Delta++ Baryon](delta_baryon)
