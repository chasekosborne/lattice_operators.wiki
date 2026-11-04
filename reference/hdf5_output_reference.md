# `operators/hdf5_output.py`

Writes projected operators of any construction to HDF5 in the OpPy (OperatorConst) layout, and reads them back. See [Writing Operators to HDF5](hdf5_output) for the file format and conventions.

## Writing

### `write_projected_operators_h5(op_rep, irreps, filename, irrep_matrices=None, flavors=None, root=None, channel=None, mode="a", convention="oppy", use_generators=False)`

Projects [`op_rep`](OperatorRepresentation) onto each irrep in `irreps`, builds all partner rows, normalizes each multiplet, verifies and writes every operator. Returns the list of written HDF5 paths.

| Argument | Meaning |
| --- | --- |
| `irrep_matrices` | irrep accessor; defaults to `op_rep.getIrrepAccessor(include_odd_parity=True)` |
| `flavors` | slot flavors for a single-hadron basis, e.g. `"uud"` (default: `slot_order` of the content) |
| `root`, `channel` | override the top two group names |
| `mode` | h5py file mode; `"a"` appends and continues the numbering |
| `convention` | `"oppy"` (OpPy operator choice for single baryons and OpPy $H$ row phases) or `"native"` |

The containers `Dibaryon`, `IrrepProductDibaryon`, `TriBaryon`, `TetraquarkOperators`, `DiquarkAntidiquark` and `MesonMeson` expose this as `write_h5(irreps, filename, irrep_matrices=None, mode="a", use_generators=False, **kwargs)`, passing their `channel_label` as `channel`.

### `operator_elementals(coefficients, flavors=None, check=True)`

Converts the `.coefficients` of an [`Operator`](Operator), [`OperatorAdd`](OperatorAdd) or [`OperatorMul`](OperatorMul) to `{((momentum, slots, spins), ...): coefficient}`, one `(momentum, slots, spins)` per hadron block. With `check=True` the operator is rebuilt from the elementals and a `ValueError` is raised on any mismatch.

### `elemental_coefficients(coefficients, flavors=None)`

Single-hadron shortcut returning `(slot flavors, {spins: coefficient})`.

### `projected_operator_rows(op_rep, irrep, irrep_matrices, use_generators=False, convention="oppy")`

Coefficient rows `{row: [multiple_0, multiple_1, ...]}` in the basis of `op_rep`: row 1 projected, rows $\mu>1$ its partners.

### `normalize_multiplet(rows)`

OpPy's `prettify_basis` normalization applied to one multiplet (a list of `operator_elementals` dictionaries, one per row).

### `write_elemental_operator(group, info, entries, attrs=None)`

Low-level writer for one operator group (`OperatorInfo`, `ivals`, `dvals`, `layout` and extra attributes).

## Reading

### `read_operator_group(group)`

`{(integers of one term): coefficient}` — the same as OpPy's `op_gr2dict`.

### `read_operator(group)`

`[(coefficient, [hadron, ...]), ...]` with each hadron a dict of `momentum`, `flavors`, `spins` and `displacements`. Works for single- and multi-hadron groups, and for files written by OpPy.

## Helpers

- `slot_order(flavors)` — slot order of one hadron (quarks then antiquarks; antiquark first for mesons).
- `default_flavor_order(flavors)` — repeated flavors first, then $u,d,s,c,b,t$.
- `flavor_class(flavors)` — OpPy class of a three-quark slot assignment (`S3+`, `Sigma1+`, `Sigma2+`, `Sigma3+`, `E`).
- `readable_flavor(name)` — internal antiquark name `"u+"` to `"ubar"`.
- `OPPY_ROW_PHASES` — row phases mapping this package's $H_g$/$H_u$ basis to OpPy's.

## See also

- [Writing Operators to HDF5](hdf5_output)
- [`OperatorRepresentation`](OperatorRepresentation)
