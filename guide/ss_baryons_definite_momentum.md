# Single-Site Baryons with Definite Momentum

This page presents the moving-frame construction at the level of the underlying group theory and then maps each mathematical step to the `lattice_operators` API. For a concrete implementation, see the worked example [Delta Baryon at Momentum (0,0,1)](delta_baryon_p001).

The discussion follows the construction summarized in Section 6.2 of your spectroscopy notes (`spectroscopy.pdf`), especially Eqs. (6.47), (6.51), (6.52), and (6.53).

## Motivation and setup

For moving hadrons, operators are classified by irreps of the little group of a chosen reference momentum direction $\mathbf{p}_{\mathrm{ref}}$, not by the full rest-frame $O_h^D$ labels.

For single-site baryons, the elemental three-quark operator with definite momentum is

```math
\Phi^{ABC}_{\alpha\beta\gamma}(\mathbf{p}, t)
=\sum_{\mathbf{x}} e^{-i\mathbf{p}\cdot\mathbf{x}}
\varepsilon_{abc}\,
q^A_{a\alpha}(\mathbf{x},t)\,
q^B_{b\beta}(\mathbf{x},t)\,
q^C_{c\gamma}(\mathbf{x},t),
```

matching Eq. (6.47) in `spectroscopy.pdf`.

## Reference momentum and little group

For each momentum class (on-axis, planar-diagonal, cubic-diagonal), choose a representative $\mathbf{p}_{\mathrm{ref}}$. Then:

1. build operators that transform irreducibly under the little group of $\mathbf{p}_{\mathrm{ref}}$;
2. use reference rotations to obtain operators for other momentum directions in the same class.

This follows the reference-momentum strategy described around Table 6.1 and Eqs. (6.52)-(6.53) in `spectroscopy.pdf`.

## Projection formula in the little group

Given a basis of elemental operators $\{\Phi_i\}$ that closes under little-group transformations, projected operators are obtained by

```math
\mathcal{O}^{\Lambda\lambda}_i(t)
=\frac{d_\Lambda}{g_{G^D}}
\sum_{R\in G^D}
\Gamma^{(\Lambda)}_{\lambda\lambda}(R)^*\,
U_R\,\Phi_i(t)\,U_R^\dagger,
```

which is Eq. (6.51) in `spectroscopy.pdf`. Here:

- $G^D$ is the double little group for $\mathbf{p}_{\mathrm{ref}}$;
- $g_{G^D}$ is its order;
- $\Gamma^{(\Lambda)}(R)$ are the irrep matrices;
- $d_\Lambda$ is the irrep dimension.

## Mapping to `lattice_operators`

The implementation mirrors the same steps:

1. **Fix momentum in each elemental operator** with `Operator(op_expr, P_ref)`.
2. **Build representation matrices** with `OperatorRepresentation(*ops)`.
3. **Supply little-group spinor irreps** via `getDiracPauliIrrepAccessor(...)` or `getDiracPauliIrrepMatrices(...)`.
4. **Project onto irrep rows** using `getProjectionMatrix(irrep, row=..., irrep_matrices=...)`.
5. **Extract/print independent projected combinations** via `print_projected_operators_raw(...)` or the corresponding linear-independence helpers.

## Practical notes for moving baryons

- For nonzero momentum, parity flips $\mathbf{p}\to-\mathbf{p}$, so parity is not a good quantum number at fixed $\mathbf{p}$ (as noted in Section 6.2 of `spectroscopy.pdf`).
- In practice this is why moving-frame labels are little-group labels like `G1`, `G2`, etc., rather than rest-frame `g/u` parity pairs.
- `getDiracPauliIrrepAccessor(...)` is usually the better default for large moving-frame scans because it computes irrep data lazily.

## Worked example

- [Delta Baryon at Momentum (0,0,1)](delta_baryon_p001)

## See also

- [Single-Site Baryons at Rest](ss_baryons_at_rest)
- [The Delta++ Baryon](delta_baryon)
