# Package architecture

The `operators` package is organized in **layers**, not as a flat list of hadronic states. Physics channels (Nπ, H-dibaryon, Tcc, …) are thin recipes on top of reusable single-hadron builders and product engines.

## Layer diagram

```mermaid
flowchart TB
  subgraph core [operators.core]
    Q[QuarkField / Operator / OperatorRepresentation]
    R[cubic rotations + spinor/bosonic irreps]
    H5[hdf5_output MH/SS]
    Mom[momentum shells / prune / write_h5]
  end

  subgraph single [operators.single]
    B[baryon: N, Λ, Ξ, …]
    M[meson: π, ρ structures, …]
  end

  subgraph products [operators.products]
    TH[two_hadron]
    Dib[dibaryon]
    Tri[tribaryon]
    Tet[tetraquark compact + MM]
  end

  subgraph channels [operators.channels]
    NP[nucleon_pion I=1/2]
  end

  B --> TH
  M --> TH
  B --> Dib
  B --> Tri
  M --> Tet
  TH --> NP
  core --> single
  core --> products
  products --> channels
```

## Directory map

| Layer | Path | Responsibility |
|-------|------|----------------|
| Core | `operators/core/` | Fields, `Operator*`, little-group projection, irrep tables, momentum shells, HDF5 |
| Single hadrons | `operators/single/` | Baryon and meson interpolating fields / row builders only |
| Product engines | `operators/products/` | How operators are combined (shells, products, compact multiquark) |
| Channels | `operators/channels/` | CG weights, default shells/irreps, which builders to use |

Canonical modules of interest:

- `operators/core/momentum.py` — `momentum_shell`, `momentum_shell_pairs`, `prune_to_independent_basis`, `write_h5`
- `operators/single/baryon.py` — `baryon_field`, nucleon spinors, Dirac / LG rows
- `operators/single/meson.py` — `meson_field`, pion builders, `MESON_GAMMAS`
- `operators/products/two_hadron.py` — generic \(O_A(p_A)\,O_B(p_B)\) engine
- `operators/channels/nucleon_pion.py` — Nπ \(I=\tfrac12\), \(I_3=+\tfrac12\)

## Imports

Use the layered paths:

```python
from operators.core.operators import Operator, QuarkField
from operators.core.cubic_rotations import P0
from operators.core.hdf5_output import write_projected_operators_h5
from operators.single.meson import meson_field, pion_fields
from operators.single.baryon import baryon_field, nucleon_p_spinor
from operators.products.two_hadron import TwoHadronProduct
from operators.products.dibaryon import Dibaryon
from operators.channels.nucleon_pion import NucleonPion
```

## How to add another two-hadron channel (e.g. ππ)

1. Build or reuse single-hadron builders in `operators.single` (`momentum → list[Operator]`).
2. Supply CG / flavor channel weights as
   `(weight, builder_A, builder_B, label)`.
3. Pass them into `TwoHadronProduct` (or `two_hadron_product_basis`) with total `P` and momentum shells.
4. Optionally add a thin wrapper under `operators/channels/` for defaults and documentation.

No channel-specific Wick or contraction logic belongs in the product engine.

## What stays as sibling engines

Not everything is forced through `two_hadron`:

- **Spin-coupled dibaryon** (`Dibaryon`) — Dirac spin structures on BB products
- **Tribaryon** — three-baryon spin / shell engine
- **Compact tetraquark** — diquark–antidiquark single-site operators
- **Meson–meson** (`MesonMeson`) — already a two-meson product; can later wrap `TwoHadronProduct` if desired

Shared helpers (shells, prune, HDF5 bridge) live in `operators.core.momentum`.

## Related guides

- [Multi-baryon operators](multi_baryon_operators)
- [Tetraquark operators](tetraquark_operators)
- [Writing operators to HDF5](hdf5_output)
- Examples: `examples/multi-hadron/nucleon_pion_rest.py`, `nucleon_pion_moving.py`
