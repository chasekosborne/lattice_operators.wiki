# Single-Site Baryons at Rest

One common method of lattice QCD is hadron-spectroscopy. To be brief, hadron spectroscopy is the method ofdetermining finite-volume stationary-state energies of QCD from matrices of temporal correlations

$$
    C_{ij}(t_F-t_0)=\langle{}0|TO_{i}(t_F)\bar{O}_{j}(t_0)|0\rangle{}.
$$

Here $T$ is a time-ordering operator, $O_i$, and $\bar{O}_{j}$ are sink and source operators respectively. The entire focus of this package is construcing the proper source and sink operators.

The intention of this guide is to walk you through how single-site zero-momentum baryon operators (the simplest type of operator to construct) can be constructed, alongside references to the respective classes and methods used to do so.

## Introduction
The first step to constructing baryon operators on the lattice is to compile a list of *indpendent* baryon operators $B^{\Lambda\lambda{}F}_{j}$, which is defined as a linear superposition of gauge-invariant elemental three quark operators $\Phi$ of the form

$$
    \Phi{}^{ABC}_{\alpha{}\beta{}\gamma{}}(t)=\varepsilon{}_{abc} q^{A}_{a\alpha{}}(t)q^{B}_{b\beta{}}(t)q^{C}_{c\gamma{}}(t)
$$

$$
    \bar{\Phi{}}^{ABC}_{\alpha{}\beta{}\gamma{}}(t)=\varepsilon{}_{abc}q^{C}_{c\gamma{}}(t)q^{B}_{b\beta{}}(t)q^{A}_{a\alpha{}}(t)
$$

where $t$ is time, $\mathbf{p}$ is the momentum, $\mathbf{x}$ is the position at a given lattice site, $q_{a\alpha}$ are the quark fields (denoted by color $a$ and dirac index $\alpha$), and $\varepsilon_{ijk}$ is the Levi-Civita symbol. Since we are dealing with stationary baryons for now, our elemental operators can be simplified to $\Phi^{ABC}_{\alpha\beta\gamma}(t)$. In some cases, these elemental operators are writeen as $B^F_i$.

Constituent quark fields $q_{a\alpha}$ can be created using the constructor `QuarkField.create()`, which we pass any string to denote the flavor. Since the [`QuarkField`](QuarkField) class is just a handle, we need to explicitly define the color $a$ using the [`ColorIdx`](ColorIdx) constructor and the dirac index $\alpha$ using the [`DiracIdx`](DiracIdx) constructor.

Thus, a generic construction of an elemental operator might look something like:
```python
q = QuarkField.create('q')

a = ColorIdx('a')
b = ColorIdx('b')
c = ColorIdx('c')

i = DiracIdx('i')
j = DiracIdx('j')
k = DiracIdx('k')


Baryon = Eijk(a,b,c) * q[a,i] * q[b,j] * q[c,k]
```
Once we have our elemental operator defined, we need to create an independent set of these operators. This process is more involved and usually starts by enforcing flavor symmetry constraints, Fermi statistics, and removing linear dependencies.

By hand, one common workflow is:

1. choose a flavor structure (for example $uuu$ for $\Delta^{++}$ or $uud$ for nucleon),
2. enumerate candidate spin-index triples $(\alpha,\beta,\gamma)$,
3. apply symmetry/antisymmetry relations to drop redundant combinations,
4. keep a maximal linearly independent set.

The package does not guess physics constraints for you, but once a basis list is supplied it automates the heavy algebra exactly.

## Constructing matrix representations $W_{ij}(R)$
With our list of $M_B$ elemental operators, we now need to project these operators onto the different irreducible representations of $O_h$, known as the octehedral group. The octehedral group contains a total of 48 elements (known as the *order* of said group). Because baryons are fermions, we need to work with the double cover of this group $O^{D}_{h}$, which contains 96 elements.

To compute this projection, we first need to determine the representation matrices $W_{ij}$ for each transformation $R\in{}O_{h}^{D}$
```math
U_RB^F_i(t)U^\dagger{}_R=\sum^{M_B}_{j=1}B_j^F(t)W_{ij}(R)
```
where $U_R$ is a unitary operator acting on the baryon state $B_j^F$. Because these baryons are considered fermions and these quark fields are dependent only on time, our unitary operators reduce $U_R$ to spinor transofrmations $S(R)$ by the relations:
```math
U_Rq_{a\alpha{}j}^{A}(t)U^{\dagger}_R=S^{-1}_{\alpha\beta}(R)q^A_{\alpha\beta{}j}(t)
```
```math
U_R\bar{q}_{a\alpha{}j}^{A}(t)U^{\dagger}_R=\bar{q}^A_{\alpha\beta{}j}(t)S_{\beta\alpha}(R).
```
Thus, under the assumption that these tranformations act on each individual quark $q$, we get the following relation
```math
\begin{align*}
U_RB^F_i(t)U^\dagger{}_R & = U_R\Phi^{ABC}_{\alpha\beta\gamma}(t)U_R^\dagger \\
&\Rightarrow\varepsilon_{abc}(U_Rq^{A}_{a\alpha}U_{R}^{\dagger})(U_Rq^{B}_{b\beta}U_R^{\dagger})(U_Rq^{B}_{c\gamma}U_R^{\dagger}) \\
&= \varepsilon_{abc}[S(R)q^{A}_{a\alpha}][S(R)q^{B}_{b\beta}][S(R)q^{C}_{c\gamma}].
\end{align*}
```
Note that $S(R)$ is also commonly denoted as $\Gamma(R)$, and are $4\times4$ matrices with respect to each group element of $O_h^D$.

Obtaining this representation matrix can be a very lengthy process for even comparatively small sets of elemental operators. The `OperatorRepresentation` class handles the generation of these representation matrices for each group element under the method `getRepresentationMatrix()`, fortunately all representation matrices can be found sufficient multiplication from representations of the generators: $C_{4y}$, $C_{4z}$, and $I_s$.
```python
op_rep = OperatorRepresentation(*ops)
```
From here this will generate a set of representation matrices for all elements of $O^D_h$. From sufficient matrix multiplication of the representation matrices for these generators, all other representation matrices can be found.

> [!NOTE]
> By default, only the representation matrices for the generators are saved, while all other matrices are created using matrix multiplication, this can be disabled, and can be generated manually, see [OperatorRepresentation](OperatorRepresentation) for more details.

## Projecting onto the irreps $O^{D}_{h}$
Once we've obtained our representation matrices $W_{ij}(R)$, we can project onto irreps of $O_h^D$ using
```math
P_{ij}^{(\Lambda,\lambda)} = \frac{d_\Lambda}{g_{O^D_h}}\sum_{R\in{}O_h^D}
\Gamma^{(\Lambda)}_{\lambda\lambda}(R)^{*}\,W_{ji}(R).
```
Here, $\lambda$ is the row of a given irrep $\Lambda$ (e.g. $\Lambda{}=G_{1g},G_{2g},H_g,...$), $d_{\Lambda{}}$ is the dimension of the matrix for that given irrep, $g_{O_h^D}$ is the order (or size) of the $O^D_h$ group, $\Gamma{}^{(\Lambda)}_{\lambda{}\lambda{}}(R)$ is the $\lambda{}$ diagonal element of the irreducible representation matrix $\Gamma{}$.
 
To start, we must generate these irreps using the [`getDiracPauliIrrepMatrices()`](OperatorRepresentation) method.

```python
irrep_mats = op_rep.getDiracPauliIrrepMatrices(include_odd_parity=True)
P_G1g_row1 = op_rep.getProjectionMatrix("G1g", row=1, irrep_matrices=irrep_mats)
```

### From projection matrix to projected operators

For each irrep row $(\Lambda,\lambda)$, every nonzero row of $P^{(\Lambda,\lambda)}$ is a candidate coefficient vector
```math
\vec{c}^{(m)}=(c_1^{(m)},\dots,c_{M_B}^{(m)}),
```
which defines a projected operator
```math
\mathcal{O}^{(\Lambda,\lambda,m)}=\sum_{i=1}^{M_B} c_i^{(m)}\,B_i.
```
The number of independent operators for that $(\Lambda,\lambda)$ equals $\mathrm{rank}\,P^{(\Lambda,\lambda)}$.

### Minimal-terms selection

Linear algebra does not give a unique basis for the projected subspace. By hand, one usually prefers compact expressions (fewest elemental terms), because they are easier to inspect and compare with tables in the literature.

The code follows the same principle:

1. collect nonzero rows of $P$,
2. add pairwise row differences when they are strictly simpler (fewer nonzero coefficients),
3. sort candidates by simplicity,
4. greedily pick independent rows until the rank is saturated.

For a concrete worked example where this occurs, see [The Nucleon Baryon](nucleon_baryon).

## Summary

1. **Choose an independent elemental basis** $\{B_j^F(t)\}_{j=1}^{M_B}$ transforming among itself under $O_h^D$.

2. **Build representation matrices** $W(R)$ from
```math
   U_R\,B_i^F(t)\,U_R^\dagger=\sum_{j=1}^{M_B} B_j^F(t)\,W_{ji}(R).
```

3. **Project row $\lambda=1$ for each irrep $\Lambda$** using
```math
   P_{ij}^{(\Lambda,1)}=
   \frac{d_\Lambda}{g_{O_h^D}}
   \sum_{R\in O_h^D}
   \Gamma^{(\Lambda)}_{11}(R)^{*}\,W_{ji}(R).
```

4. **Extract $r=\mathrm{rank}(P^{(\Lambda,1)})$ independent operators**:
   if $\lambda_{ij}^{(\Lambda,1)}$ are chosen independent coefficient rows of $P^{(\Lambda,1)}$, then

```math
   B_i^{\Lambda F}(t)=\sum_{j=1}^{M_B}\lambda_{ij}^{(\Lambda,1)}\,B_j^F(t),
   \qquad i=1,\dots,r.
```

5. **Generate partner rows $\mu>1$** from row-1 coefficients:
```math
   \lambda_{ik}^{(\Lambda,\mu)}=
   \sum_{j=1}^{M_B}\lambda_{ij}^{(\Lambda,1)}
   \frac{d_\Lambda}{g_{O_h^D}}
   \sum_{R\in O_h^D}\Gamma^{(\Lambda)}_{\mu 1}(R)^{*}\,W_{kj}(R),
   \qquad \mu>1.
```

> [!NOTE]
> For unitary irrep tables $\Gamma_{\mu1}(R)^{*}=\Gamma_{1\mu}(R^{-1})$. The code uses the inverse form, which stays correct for the non-unitary $E_g$, $T_{2g}$ and $G_2$ tables. See [`getRowMixingProjectionMatrix`](OperatorRepresentation).

6. **(Optional parity relation step)** obtain odd-parity partners from even-parity operators with the convention used in the chosen irrep tables.

### The `lattice_operators` pipeline

- `OperatorRepresentation(*ops)`: builds and manages the basis and transformation bookkeeping.
- `getRepresentationMatrix(R)`: computes/caches $W(R)$.
- `getDiracPauliIrrepAccessor(...)` or `getDiracPauliIrrepMatrices(...)`: supplies $\Gamma^{(\Lambda)}(R)$.
- `getLinearlyIndependentProjectedCoefficientRows(...)` / `print_projected_operators_raw(...)`:  performs the full projection sum and returns compact independent projected combinations.

So the physics/group-theory steps stay the same as a manual derivation; the code removes repetitive symbolic algebra and makes the construction reproducible.

## Worked examples

- [The Delta++ Baryon](delta_baryon)
- [The Nucleon Baryon](nucleon_baryon)


