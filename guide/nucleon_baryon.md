# The Nucleon

This example constructs a set of single-site nucleon-like baryon operators at rest, with momentum $\mathbf{P}=(0,0,0)$, and projects them onto irreducible representations of $O_h^D$.

## Constructing a list of nucleon operators

### Imports
Start by importing SymPy and the operator/rotation modules:

```python
from sympy import *
from operators.operators import *
from operators.cubic_rotations import *
```

### Quark fields and indices
For a nucleon operator we use both up and down quark fields:

```python
u = QuarkField.create('u')
d = QuarkField.create('d')

a = ColorIdx('a')
b = ColorIdx('b')
c = ColorIdx('c')
i = DiracIdx('i')
j = DiracIdx('j')
k = DiracIdx('k')
```

### Nucleon operator template
Define the baryon operator:

```python
nucleon = Eijk(a,b,c) * (u[a,i]*u[b,j]*d[c,k] - d[a,i]*u[b,j]*u[c,k])
```

Then build the basis tuples `(alpha, beta, gamma)` and instantiate operators:

```python
nucleon_basis = []
for alpha in range(1, 4):
  if alpha == 1:
    for beta in range(2):
      nucleon_basis.append((alpha, beta, 0))
  elif alpha == 2:
    for gamma in range(2):
      for beta in range(3):
        nucleon_basis.append((alpha, beta, gamma))
  else:
    for gamma in range(3):
      for beta in range(3):
        nucleon_basis.append((alpha, beta, gamma))
    for gamma in range(3):
      nucleon_basis.append((alpha, 3, gamma))

ops = []
op_labels = {}
for alpha, beta, gamma in nucleon_basis:
  op = nucleon.subs({i: alpha, j: beta, k: gamma})
  op_obj = Operator(op, Momentum([0,0,0]))
  ops.append(op_obj)
  op_labels[repr(op_obj)] = f"N_{{{alpha+1}{beta+1}{gamma+1}}}"
```

## Constructing representation matrices

Create the representation object:

```python
op_rep = OperatorRepresentation(*ops)
```

You can inspect representation matrices for little-group generators:

```python
c4y_mat = op_rep.getRepresentationMatrix(C4y)
c4z_mat = op_rep.getRepresentationMatrix(C4z)
i2_mat = op_rep.getRepresentationMatrix(Is)

print("C4y:")
pprint(c4y_mat)
print("C4z:")
pprint(c4z_mat)
print("I2:")
pprint(i2_mat)
```

## Projecting onto irreps of $O_h^D$

For rest-frame baryons, use Dirac-Pauli tabulated irrep matrices with odd parity included:

```python
irrep_accessor = op_rep.getDiracPauliIrrepAccessor(include_odd_parity=True)
```

You can optionally inspect a projection matrix:

```python
P_G1g_row1 = op_rep.getProjectionMatrix("G1g", row=1, irrep_matrices=irrep_accessor)
print("P_G1g_row1:")
pprint(P_G1g_row1)
```

To print projected operators for all needed nucleon irreps:

```python
op_rep.print_projected_operators_raw(
    ("G1g", "G1u", "Hg", "Hu"),
    irrep_accessor,
    operator_labels=op_labels,
)
```

## Minimal-terms projection selection

When selecting independent projected operators from a projection row, the code prefers combinations with fewer nonzero terms.

Concretely, it:

1. starts from nonzero rows of the projection matrix $P^{(\Lambda,\mu)}$,
2. augments candidates with pairwise row differences when that difference is strictly simpler (fewer nonzero coefficients),
3. sorts candidates by simplicity (real first, then minimal support),
4. greedily selects linearly independent rows until the projection rank is reached.

This is why nucleon outputs favor compact expressions such as two-term differences (for example in $G1_u$) instead of longer equivalent three-term forms.

### Concrete worked example: $G1_u$ (row 1)

For this nucleon basis, the nonzero rows of the projection matrix $P^{(G1_u,1)}$ in the
subspace spanned by $\{N_{321},N_{312},N_{411},N_{433}\}$ are:

```math
r_1=\left(\tfrac{2}{3},-\tfrac{1}{3},-\tfrac{1}{3},0\right),\quad
r_2=\left(-\tfrac{1}{3},\tfrac{2}{3},-\tfrac{1}{3},0\right),\quad
r_3=\left(-\tfrac{1}{3},-\tfrac{1}{3},\tfrac{2}{3},0\right),\quad
r_4=(0,0,0,1).
```

Equivalently, these correspond to
```math
\tfrac{1}{3}(2N_{321}-N_{312}-N_{411}),\quad
\tfrac{1}{3}(-N_{321}+2N_{312}-N_{411}),\quad
\tfrac{1}{3}(-N_{321}-N_{312}+2N_{411}),\quad
N_{433}.
```

The rank is $3$, so we need 3 independent coefficient rows. One is immediately the
single-term row $N_{433}$. For the remaining two, minimal-term selection compares
pairwise differences:

$$
r_1-r_2=(1,-1,0,0)\;\Rightarrow\;N_{321}-N_{312},
$$
$$
r_2-r_3=(0,1,-1,0)\;\Rightarrow\;N_{312}-N_{411},
$$
$$
r_1-r_3=(1,0,-1,0)\;\Rightarrow\;N_{321}-N_{411}.
$$

All three are valid two-term candidates. After sorting by simplicity and taking the first
independent rows, the code picks:

$$
N_{433},\qquad N_{321}-N_{312},\qquad N_{312}-N_{411},
$$

which is the compact $G1_u$ output shown by `print_projected_operators_raw(...)`.

If you want to inspect these raw rows directly, a quick debugging pattern is:

```python
P = op_rep.getProjectionMatrix("G1u", row=1, irrep_matrices=irrep_accessor)
for i in range(P.rows):
    row = [simplify(x) for x in P.row(i)]
    if any(x != 0 for x in row):
        print(i, row)
```

> [!NOTE]
> `getModifiedInnerProductMatrix()` is still available as a diagnostic utility for the representation, but it is not used by the projection-selection routine.

## Writing to HDF5

```python
from operators.hdf5_output import write_projected_operators_h5

write_projected_operators_h5(op_rep, ("G1g", "G1u", "Hg", "Hu"), "nucleon_baryon_operators.h5",
                             irrep_matrices=irrep_accessor, mode="w")
```

The nucleon ($uud$) operators land under OpPy's `Sigma1+` class, `/baryon_operators/Sigma1+/<irrep>_<row>/SS_<n>`. See [Writing Operators to HDF5](hdf5_output).

## See also

- [The Delta++ Baryon](delta_baryon)
