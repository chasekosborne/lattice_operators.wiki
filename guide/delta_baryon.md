To help get started, let us go over a simple example that constructs a set of Single-Site Delta-like Baryon operators with momentum $\mathbf{P} = (0, 0, 0)$.


## Constructing a list of baryon operators

### Constructing initial operator list
We start by first importing the `operator` module, `cubic_rotations` module, and the sympy package:

```python
from sympy import *
from operators.operators import *
from operators.cubic_rotations import *
```

Next, we need to construct some quark fields that will be used to construct the operator. Since our Delta operator will be constructed from quark fields of flavor 'u', we construct these as:

```python
u = QuarkField.create('u')
```

> [!NOTE]
> The operator knows nothing of quark flavor, and the 'u' passed to `create` is just a name.

Next, we need to create some indices:

```python
a = ColorIdx('a')
b = ColorIdx('b')
c = ColorIdx('c')

i = DiracIdx('i')
j = DiracIdx('j')
k = DiracIdx('k')
```

Then, we will construct a set of Delta operators (one for each spin index) as follows:

```python
Delta = Eijk(a,b,c) * u[a,i] * u[b,j] * u[c,k]
```

Note that the color index comes before the Dirac spin index in a quark field.

Finally, we can begin with

```python
ops = list()
for i_int in range(4):
    for j_int in range(i_int, 4):
        for k_int in range(j_int, 4):
            op = Delta.subs({i: i_int, j: j_int, k: k_int})
            ops.append(Operator(op, Momentum([0, 0, 1])))
```
### Constructing representation matrices
Then, the list of operators represents a possible operator basis, which we pass into the class `OperatorRepresentation`:

```python
op_rep = OperatorRepresentation(*ops)
```
To view a specific operator representation $W_{ij}(R)$ for a given little group element $R\in{}O^{D}_h$, we can use the [`getRepresentationMatrix()`](OperatorRepresentation) function to return a SymPy matrix corresponding to that little group element.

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
This prints the representation matrices for the generators of the little group $C_{4y}$, $C_{4z}$, and $I_s$.

### Projecting onto the irreps of $O^D_h$
Once we've obtained a set of representation matrices, we can then begin to project them onto the irreducible representations (or irreps for short) of $O^D_h$. We can do this one of two ways: 
```python
irrep_accessor = op_rep.getDiracPauliIrrepAccessor(include_odd_parity = True)
```
or
```python
irrep_accessor = op_rep.getDiracPauliIrrepMatrices(include_odd_parity = True)
```
for the case of the baryon, only four irreps ($G1_g, G1_u, H_g, H_u$) are needed, the function `getDiracPauliIrrepAccessor()` is responsible for retrieving these irreps as needed. The method `getDiracPauliIrrepMatrices()` does the same exact thing, except build all irrep matrices on first call.

Now that we have a way to obtain these irreducible representations we can create projection matrices for a selected irrep and row. Below is an example of the creation of the projection matrices for $G1_g$ row 1, and $H_g$ row 1:

```python
P_G1g_row1 = op_rep.getProjectionMatrix("G1g", row=1, irrep_matrices=irrep_accessor)
P_Hg_row1 = op_rep.getProjectionMatrix("Hg", row=1, irrep_matrices=irrep_accessor)
```

> [!NOTE]
> This step is not required, projection matrices are a sanity check, those interested in only the resulting operators can avoid the above code

Finally, we may obtain our projected operators via. the function `getLinearlyIndependentProjectedOperators()`

```python
op_rep.getLinearlyIndependentProjectedOperators(("G1g", "G1u", "Hg", "Hu"), irrep_accessor, operator_labels=op_labels)
```

Here, raw operators can be formatted and output into console using `print_projected_operators_raw()` with the same parameters as above.

## Writing to HDF5

The projected operators, with all partner rows, can be written in the OpPy layout used by the rest of the group:

```python
from operators.hdf5_output import write_projected_operators_h5

write_projected_operators_h5(op_rep, ("G1g", "G1u", "Hg", "Hu"), "delta_baryon_operators.h5",
                             irrep_matrices=irrep_accessor, mode="w")
```

The $\Delta^{++}$ ($uuu$) operators land under `/baryon_operators/S3+/<irrep>_<row>/SS_<n>`, identical to OpPy's output. See [Writing Operators to HDF5](hdf5_output).

## See also

- [The Nucleon Baryon](nucleon_baryon)