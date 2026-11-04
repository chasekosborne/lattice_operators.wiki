# Multi-Baryon Operators

This guide covers the construction of two- and three-baryon operators of definite total momentum, and how those constructions map onto the `lattice_operators` API. Worked examples follow the same pattern used for single-site baryons: math first, then a concrete script.

Much of the group-theory setup is the same as in [Single-Site Baryons at Rest](ss_baryons_at_rest) and [Single-Site Baryons with Definite Momentum](ss_baryons_definite_momentum). The new ingredients are (i) Dirac spin couplings between baryons, (ii) momentum shells that partition relative momenta at fixed $\mathbf{P}_{\mathrm{tot}}$, and (iii) projection with *bosonic* little-group irreps (dibaryons) or *fermionic* ones (tribaryons).

## Motivation

Hadron spectroscopy correlators are still of the form

$$
C_{ij}(t_F-t_0)=\langle 0|T\,O_i(t_F)\bar{O}_j(t_0)|0\rangle,
$$

but for multi-hadron states the source/sink operators $O_i$ are products of single-hadron interpolators with a definite total momentum $\mathbf{P}_{\mathrm{tot}}$ and a definite little-group irrep $\Lambda$. The package builds those products, assigns momenta from lattice shells, and projects the resulting basis onto $\Lambda$.

## Two-baryon operators

### Spin coupling

Start from two free-Dirac baryon fields $B^A_\alpha$ and $B^B_\beta$ (each a three-quark color singlet with open Dirac index). The four bosonic Dirac couplings used here are

```math
(C\Gamma)^{(0)}=C\gamma_5 P_+,\qquad
(C\Gamma)^{(k)}=C\gamma_k P_+,\quad k=1,2,3,
```

with $C$ the charge-conjugation matrix and $P_+=(1+\gamma_4)/2$. Index $0$ is the spin singlet; indices $1,2,3$ form the spin triplet. The spin-coupled two-baryon operator at fixed Dirac structure $\mu$ is

```math
[B^A B^B]_{\mu}
=\sum_{\alpha,\beta=0}^{3}
(C\Gamma)^{(\mu)}_{\alpha\beta}\,
B^A_{\alpha}\,B^B_{\beta}.
```

In code this is `two_baryon_spin_components(...)`, which returns a length-4 list of [`OperatorMul`](OperatorMul) objects (one per $\mu$).

### Momentum shells

At fixed total momentum $\mathbf{P}_{\mathrm{tot}}$, relative motion is organized by integer shells $(n_a,n_b)$ with

```math
\mathbf{p}_a^2=n_a,\qquad
\mathbf{p}_b^2=n_b,\qquad
\mathbf{p}_a+\mathbf{p}_b=\mathbf{P}_{\mathrm{tot}}.
```

The helpers `momentum_shell(n)` and `momentum_shell_pairs(n_a, n_b, P_tot)` enumerate the lattice vectors that satisfy these constraints. The dibaryon basis is then

```math
\mathcal{B}
=\bigl\{\,
[B^A B^B]_{\mu}(\mathbf{p}_a,\mathbf{p}_b)
\;\big|\;
(n_a,n_b)\in\mathcal{S},\;
\mathbf{p}_a+\mathbf{p}_b=\mathbf{P}_{\mathrm{tot}},\;
\mu\in\mathcal{M}
\,\bigr\},
```

where $\mathcal{S}$ is the list of requested shells and $\mathcal{M}$ is the chosen spin subset (`SPIN_SINGLET`, `SPIN_TRIPLET`, or `SPIN_ALL`).

Identical-particle redundancy is removed by pruning linearly dependent products before projection.

### Projection (bosonic little group)

A dibaryon has an even number of quarks, so it transforms under the ordinary (non-double) little group of $\mathbf{P}_{\mathrm{tot}}$. At rest that is $O_h$ with irreps $A_{1g},E_g,T_{1g},\ldots$; at nonzero $\mathbf{P}$ it is the corresponding little group ($C_{4v}$, $C_{2v}$, $C_{3v}$, …) with labels such as $A_1,E,\ldots$.

Given a basis that closes under little-group rotations, the projection formula is the same as for single hadrons,

```math
P_{ij}^{(\Lambda,\lambda)}
=\frac{d_\Lambda}{g_G}
\sum_{R\in G}
\Gamma^{(\Lambda)}_{\lambda\lambda}(R)^{*}\,
W_{ji}(R),
```

except that $\Gamma^{(\Lambda)}(R)$ are *bosonic* irrep matrices (supplied by `getBosonicIrrepAccessor()`), not Dirac–Pauli spinor irreps.

### Alternative: irrep-product basis

External BB tables often factor operators as products of already-projected single-baryon little-group rows,

```math
B_{\Lambda_a,r_a}(\mathbf{p}_a)\,
B_{\Lambda_b,r_b}(\mathbf{p}_b),
\qquad
\mathbf{p}_a+\mathbf{p}_b=\mathbf{P}_{\mathrm{tot}}.
```

That construction is available as `IrrepProductDibaryon` / `irrep_product_basis`. By default the upper Dirac components (rows of the positive-parity spin-$1/2$ block) are used as the $\Lambda$ rows, which keeps an $O_h$ orbit of products closed under cubic rotations. Prefer this path when comparing against coefficient tables written in the $(\mathbf{p}_1,\Lambda_1)\otimes(\mathbf{p}_2,\Lambda_2)$ factorization.

## Three-baryon operators

Three-baryon operators reuse the same Dirac structures on the first pair and leave the third baryon’s Dirac index free:

```math
[B^A B^B B^C]_{\mu,k}
=\sum_{\alpha,\beta}
(C\Gamma)^{(\mu)}_{\alpha\beta}\,
B^A_{\alpha}\,B^B_{\beta}\,B^C_{k}.
```

This yields up to $4\times 4=16$ spin components, indexed as `4*spin_ab + k_c`. Momentum shells become triples $(n_a,n_b,n_c)$ with

```math
\mathbf{p}_a+\mathbf{p}_b+\mathbf{p}_c=\mathbf{P}_{\mathrm{tot}},
\qquad
\mathbf{p}_a^2=n_a,\;\mathbf{p}_b^2=n_b,\;\mathbf{p}_c^2=n_c.
```

Because the total quark count is odd, tribaryons are fermionic: projection uses the double little group and Dirac–Pauli / fermionic irrep accessors (`G1g`, `Hg`, moving-frame `G1`, …), not the bosonic tables.

## Mapping to `lattice_operators`

| Step | Mathematics | API |
| --- | --- | --- |
| Single-baryon field | $B_\alpha=\varepsilon_{abc}(\cdots)q_\alpha$ | `baryon_field(...)` / `nucleon_p_spinor(...)` |
| Spin coupling (BB) | $[BB]_\mu=\sum(C\Gamma)^{(\mu)}B B$ | `two_baryon_spin_components(...)` |
| Spin coupling (BBB) | $[BBB]_{\mu k}$ | `three_baryon_spin_components(...)` |
| Flavor / isospin | CG combinations of channels | `isospin_combinations(...)` |
| Momentum shells | $(\mathbf{p}_a,\mathbf{p}_b)$ with fixed $n_a,n_b$ | `momentum_shell` / `momentum_shell_pairs` / `momentum_shell_triples` |
| Build + prune basis | $\mathcal{B}$ at $\mathbf{P}_{\mathrm{tot}}$ | `Dibaryon(...)` / `TriBaryon(...)` |
| Irrep-product basis | $B_{\Lambda_a}\otimes B_{\Lambda_b}$ | `IrrepProductDibaryon(...)` |
| Bosonic $\Gamma^{(\Lambda)}$ | dibaryon projection | `get_irrep_accessor()` → `getBosonicIrrepAccessor()` |
| Fermionic $\Gamma^{(\Lambda)}$ | tribaryon projection | `getDiracPauliIrrepAccessor(...)` via the representation |
| Project / print | independent rows of $P^{(\Lambda,\lambda)}$ | `print_projected_operators(...)` |

### Practical notes

- Use `use_generators=True` for large multi-hadron bases; representation matrices for non-generators are built from the little-group generators.
- Hardcoded little-group tables are stored for a *reference* ray (e.g. $\mathbf{P}=(0,0,1)$ for $C_{4v}$). Accessors remap each element through `reference_element` so non-reference momenta such as $(1,0,0)$ work.
- `OperatorMul` accepts three or more factors and applies the permutation sign $(-1)^{n_i n_j}$ when canonicalizing Grassmann coefficients (baryon blocks anticommute; see [Tetraquark Operators](tetraquark_operators) for commuting meson blocks).
- Sums of projected Dirac components that cannot be merged as a single SymPy expression are kept as [`OperatorAdd`](OperatorAdd).

## Summary

1. **Build flavor spinors** for each constituent baryon.
2. **Couple Dirac indices** with $(C\Gamma)^{(\mu)}$ (and a free index on the third baryon for BBB).
3. **Choose $\mathbf{P}_{\mathrm{tot}}$ and momentum shells**; enumerate pairs/triples with $\sum\mathbf{p}_i=\mathbf{P}_{\mathrm{tot}}$.
4. **Instantiate** `Dibaryon` / `TriBaryon` / `IrrepProductDibaryon` (redundant products are pruned by default).
5. **Project** with the appropriate irrep accessor and extract independent operators.

## Worked examples

- [The H-Dibaryon at Rest](h_dibaryon_rest)
- [The H-Dibaryon with Definite Momentum](h_dibaryon_moving)
- [Three-Nucleon (ppn) Operators](three_nucleon)

## See also

- [Single-Site Baryons at Rest](ss_baryons_at_rest)
- [Single-Site Baryons with Definite Momentum](ss_baryons_definite_momentum)
- [`operators/dibaryon.py`](dibaryon)
- [`operators/tribaryon.py`](tribaryon)
