# Tetraquark Operators

This guide covers the construction of tetraquark ($qq\bar{q}\bar{q}$) operators of definite total momentum, and how those constructions map onto the `lattice_operators` API. Worked examples follow the same pattern used for single-site and multi-baryon operators: math first, then a concrete script.

The group-theory setup is the same as in [Single-Site Baryons at Rest](ss_baryons_at_rest) and [Multi-Baryon Operators](multi_baryon_operators). The new ingredients are (i) antiquark fields, (ii) two competing color structures (compact diquark–antidiquark and meson–meson), and (iii) the fact that meson blocks *commute* with one another, unlike baryon blocks.

## Motivation

Correlators are still of the form

$$
C_{ij}(t_F-t_0)=\langle 0|T\,O_i(t_F)\bar{O}_j(t_0)|0\rangle .
$$

For a channel such as the doubly charmed $T_{cc}^+$ ($cc\bar{u}\bar{d}$, $I=0$, $J^P=1^+$), a realistic operator basis contains both *compact* operators, in which all four quarks sit at one site, and *meson–meson* scattering operators such as $D D^*$ with relative momentum. Both are built here at a fixed $\mathbf{P}_{\mathrm{tot}}$ and projected onto the same little-group irreps, so they can be combined into a single correlator matrix.

## Antiquark fields

Antiquark fields $\bar{q}$ are created with [`AntiQuarkField`](AntiQuarkField):

```python
c = QuarkField.create("c")
ubar = AntiQuarkField.create("u")
dbar = AntiQuarkField.create("d")
```

Under $O_h^D$ the quark and antiquark fields transform as

```math
U_R\,q_{a\alpha}\,U_R^\dagger=S^{-1}_{\alpha\beta}(R)\,q_{a\beta},\qquad
U_R\,\bar{q}_{a\alpha}\,U_R^\dagger=\bar{q}_{a\beta}\,S_{\beta\alpha}(R),
```

so a bilinear $\bar{q}\Gamma q$ transforms with $S(R)\,\Gamma\,S^{-1}(R)$. The package handles this automatically; you only choose the Dirac structures.

## Meson bilinears

A color-singlet meson field with Dirac structure $\Gamma$ is

```math
M^{\Gamma}_{AB}(\mathbf{p})
=\sum_{\mathbf{x}}e^{-i\mathbf{p}\cdot\mathbf{x}}\,
\delta_{ab}\,\bar{q}^{A}_{a\alpha}(\mathbf{x})\,\Gamma_{\alpha\beta}\,q^{B}_{b\beta}(\mathbf{x}),
```

implemented as `meson_field(qbar, q, gamma)`, where `gamma` is a name from `MESON_GAMMAS` or an explicit $4\times4$ matrix. At rest the standard structures fall into the following $O_h$ irreps (Dirac–Pauli basis):

| Structure | Name(s) in `MESON_GAMMAS` | $J^P$ | $O_h$ irrep |
| --- | --- | --- | --- |
| $1$, $\gamma_4$ | `"1"`, `"g4"` | $0^+$ | $A_{1g}$ |
| $\gamma_5$, $\gamma_4\gamma_5$ | `"g5"`, `"g4g5"` | $0^-$ | $A_{1u}$ |
| $\gamma_i$, $\gamma_4\gamma_i$ | `"g1"`…`"g3"`, `"g4g1"`…`"g4g3"` | $1^-$ | $T_{1u}$ |
| $\gamma_5\gamma_i$ | `"g5g1"`…`"g5g3"` | $1^+$ | $T_{1g}$ |

The tuples `MESON_SCALAR`, `MESON_PSEUDOSCALAR`, `MESON_VECTOR`, and `MESON_AXIAL_VECTOR` collect the corresponding names.

## Compact diquark–antidiquark operators

### Color structure

A diquark in the color $\bar{3}$ and an antidiquark in the color $3$ are

```math
D^{\Gamma}_{a}=\varepsilon_{abc}\,q^{A}_{b\alpha}\,(C\Gamma)_{\alpha\beta}\,q^{B}_{c\beta},
\qquad
\bar{D}^{\Gamma'}_{a}=\varepsilon_{ade}\,\bar{q}^{C}_{d\gamma}\,(\Gamma'C)_{\gamma\delta}\,\bar{q}^{D}_{e\delta},
```

with $C=\gamma_4\gamma_2$ the charge-conjugation matrix. The color singlet is $T=D_a\bar{D}_a$, and the color sum uses

```math
\varepsilon_{abc}\,\varepsilon_{ade}=\delta_{bd}\,\delta_{ce}-\delta_{be}\,\delta_{cd}.
```

In code this is `diquark_antidiquark_field(q1, q2, qbar3, qbar4, diquark_gamma, antidiquark_gamma)`.

### Spin structures

| Diquark | Name | $J^P$ | Antidiquark | Name | $J^P$ |
| --- | --- | --- | --- | --- | --- |
| $C\gamma_5$ ("good") | `"Cg5"` | $0^+$ | $\gamma_5 C$ | `"g5C"` | $0^+$ |
| $C\gamma_i$ | `"Cg1"`…`"Cg3"` | $1^+$ | $\gamma_i C$ | `"g1C"`…`"g3C"` | $1^+$ |

The tuples `DIQUARK_SCALAR`, `DIQUARK_AXIAL`, `ANTIDIQUARK_SCALAR`, and `ANTIDIQUARK_AXIAL` collect these names. Coupling them at rest gives

```math
0^+\otimes0^+=A_{1g},\qquad
1^+\otimes0^+=T_{1g},\qquad
1^+\otimes1^+=A_{1g}\oplus E_g\oplus T_{1g}\oplus T_{2g}.
```

### Identical quarks

Exchanging the two quarks of a single-site diquark gives a factor $-1$ from the Grassmann fields, $-1$ from $\varepsilon_{abc}$, and the transpose of $C\Gamma$. Since $C\gamma_5$ is antisymmetric and $C\gamma_i$ is symmetric,

```math
\varepsilon_{abc}\,c_b\,C\gamma_5\,c_c=0,
```

so a $cc$ diquark can only be an axial vector. You do not have to impose this by hand: vanishing operators are detected and pruned, and `DiquarkAntidiquark` raises an error if nothing survives.

## Meson–meson operators

### Momentum shells

Two-meson operators are products of momentum-projected mesons,

```math
M^{\Gamma_a}_{a}(\mathbf{p}_a)\,M^{\Gamma_b}_{b}(\mathbf{p}_b),
\qquad
\mathbf{p}_a+\mathbf{p}_b=\mathbf{P}_{\mathrm{tot}},\quad
\mathbf{p}_a^2=n_a,\;\mathbf{p}_b^2=n_b,
```

with the shells $(n_a,n_b)$ enumerated exactly as for dibaryons (`momentum_shell_pairs`).

### Flavor channels

A flavor or isospin combination is passed as a list of weighted channels `(weight, (qbar_a, q_a), (qbar_b, q_b))`. For example, the $I=0$ $DD^*$ combination

```math
D^0 D^{*+}-D^+ D^{*0},\qquad
D^0=\bar{u}\gamma_5 c,\;D^+=\bar{d}\gamma_5 c,\;
D^{*+}=\bar{d}\gamma_i c,\;D^{*0}=\bar{u}\gamma_i c,
```

is

```python
DDstar_I0 = [
    (1, (ubar, c), (dbar, c)),
    (-1, (dbar, c), (ubar, c)),
]
```

### Bosonic statistics

Each meson contains two Grassmann fields, so meson blocks commute:

```math
M_a(\mathbf{p})\,M_b(\mathbf{q})=+\,M_b(\mathbf{q})\,M_a(\mathbf{p}).
```

In general, swapping two hadron blocks with $n_i$ and $n_j$ quark fields gives $(-1)^{n_i n_j}$: baryons anticommute and mesons commute. [`OperatorMul`](OperatorMul) applies this sign when canonicalizing products. As a consequence, two identical pseudoscalars back to back only appear in even partial waves; for $\pi^+\pi^+$ on the shell $(1,1)$ the code finds $A_{1g}\oplus E_g$ and no $T_{1u}$.

## Projection (bosonic little group)

A tetraquark has an even number of quarks, so it transforms under the ordinary (non-double) little group of $\mathbf{P}_{\mathrm{tot}}$: $O_h$ at rest ($A_{1g}, E_g, T_{1g},\ldots$) and $C_{4v}$, $C_{2v}$, $C_{3v}$ on moving rays ($A_1, A_2, E, \ldots$). The projection formula is unchanged,

```math
P_{ij}^{(\Lambda,\lambda)}
=\frac{d_\Lambda}{g_G}
\sum_{R\in G}
\Gamma^{(\Lambda)}_{\lambda\lambda}(R)^{*}\,
W_{ji}(R),
```

with bosonic irrep matrices from `get_irrep_accessor()` (which calls `getBosonicIrrepAccessor()`).

## Combining compact and meson–meson operators

Compact operators and meson–meson products at the same $\mathbf{P}_{\mathrm{tot}}$ live in the same representation space, so their bases can simply be concatenated:

```python
combined = TetraquarkOperators(
    compact.basis + DDstar.basis,
    {**compact.basis_labels, **DDstar.basis_labels},
)
```

The projected operators of `combined` are exactly those of the two constituent bases, labelled consistently, which is what a variational analysis of the $T_{cc}^+$ channel needs.

## Mapping to `lattice_operators`

| Step | Mathematics | API |
| --- | --- | --- |
| Antiquark field | $\bar{q}_{a\alpha}$ | `AntiQuarkField.create(...)` |
| Meson bilinear | $\delta_{ab}\,\bar{q}_a\Gamma q_b$ | `meson_field(qbar, q, gamma)` |
| Diquark–antidiquark | $D_a^{\Gamma}\bar{D}_a^{\Gamma'}$ | `diquark_antidiquark_field(...)` |
| Compact basis | all $(\Gamma,\Gamma')$ pairs at $\mathbf{P}_{\mathrm{tot}}$ | `diquark_antidiquark_basis(...)` / `DiquarkAntidiquark(...)` |
| Momentum shells | $(\mathbf{p}_a,\mathbf{p}_b)$ with fixed $n_a,n_b$ | `momentum_shell_pairs` (from `operators/dibaryon.py`) |
| Meson–meson basis | $\sum_\text{ch} w\,M_a(\mathbf{p}_a)M_b(\mathbf{p}_b)$ | `meson_meson_basis(...)` / `MesonMeson(...)` |
| Combined basis + pruning | union of bases | `TetraquarkOperators(operators, labels)` |
| Bosonic $\Gamma^{(\Lambda)}$ | projection | `get_irrep_accessor()` |
| Project / print | independent rows of $P^{(\Lambda,\lambda)}$ | `print_projected_operators(...)` |

### Practical notes

- Use `use_generators=True` for larger bases; representation matrices for non-generators are then built from the little-group generators.
- Vanishing and linearly dependent operators (for example identical-meson products listed in both orders) are pruned by default (`prune_redundant=True`).
- Basis labels show the flavor-channel label you pass (`channel_label`), the Dirac structures, and the momenta, e.g. `DDs_[g5](0,0,0)x[g1](0,0,0)`.
- Projected operators can be written to HDF5 with `write_h5(...)`; see [Writing Operators to HDF5](hdf5_output).

## Summary

1. **Create quark and antiquark fields** for the flavor content.
2. **Choose the color structure**: compact $[qq][\bar{q}\bar{q}]$ with diquark/antidiquark Dirac structures, and/or meson–meson products with meson Dirac structures and flavor channels.
3. **Choose $\mathbf{P}_{\mathrm{tot}}$** and, for meson–meson operators, momentum shells $(n_a,n_b)$.
4. **Instantiate** `DiquarkAntidiquark`, `MesonMeson`, or a combined `TetraquarkOperators` (redundant operators are pruned by default).
5. **Project** with the bosonic irrep accessor and extract independent operators.

## Worked examples

- [The $T_{cc}^+$ Tetraquark at Rest](tcc_tetraquark_rest)
- [The $T_{cc}^+$ Tetraquark with Definite Momentum](tcc_tetraquark_moving)

## See also

- [Multi-Baryon Operators](multi_baryon_operators)
- [`operators/tetraquark.py`](tetraquark)
- [`AntiQuarkField`](AntiQuarkField)
- [`OperatorMul`](OperatorMul)
