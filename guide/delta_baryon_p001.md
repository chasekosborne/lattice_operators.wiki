This example follows [Single-Site Baryons with Definite Momentum](ss_baryons_definite_momentum) and implements a $\Delta$-like single-site baryon basis at reference momentum $\mathbf{P}_{\mathrm{ref}}=(0,0,1)$.

## Example script

The full script is available as:

- `lattice_operators/examples/single-site-moving/delta_baryon_p001.py`

Below is the same workflow, step by step.

### 1) Build the momentum-fixed elemental basis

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

### 2) Build the operator representation

```python
op_rep = OperatorRepresentation(*ops)
```

Optional sanity check:

```python
op_rep.littleGroupContents(True, False)
```

### 3) Project onto moving-frame irreps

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

For nonzero momentum, the labels are little-group irreps (`G1`, `G2`, ...) rather than rest-frame parity-labeled irreps.

### 4) Print projected operators

```python
op_rep.print_projected_operators_raw(
    ("G1", "G2"),
    irrep_accessor,
    operator_labels=op_labels,
    use_generators=USE_GENERATORS,
)
```

## Writing to HDF5

```python
from operators.hdf5_output import write_projected_operators_h5

write_projected_operators_h5(op_rep, ("G1", "G2"), "delta_baryon_p001_operators.h5",
                             irrep_matrices=irrep_accessor, mode="w")
```

The operators land under `/baryon_operators/S3+/<irrep>_<row>/SS_<n>`, with `momentum = (0, 0, 1)` and `little_group = "C4v"` stored as attributes. See [Writing Operators to HDF5](hdf5_output).

## See also

- [Single-Site Baryons with Definite Momentum](ss_baryons_definite_momentum)
- [Single-Site Baryons at Rest](ss_baryons_at_rest)
