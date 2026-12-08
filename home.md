# lattice_operators

This package handles the construction of hadron and multi-hadron operators of definite momentum. Much of the lattice operators package is code adapted from the [following paper](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.88.014511) by Colin Morningstar et al. in hopes to make operator construction simple and straightforward.

This page contains links to comprehensive guides on getting started, alongisde dictionary-style references to classes and their properties.

## Architecture
- [Package architecture](package_architecture) — layered layout (`core` / `single` / `products` / `channels`)

## Guides
- [Constructing Single-Site Baryons at Rest](ss_baryons_at_rest)
  - [The Delta++ Baryon](delta_baryon)
  - [The Nucleon](nucleon_baryon)
- [Constructing Single-Site Baryons with Definite Momentum](ss_baryons_definite_momentum)
  - [The Delta++ Baryon at Momentum (0,0,1)](delta_baryon_p001)
- [Constructing Multi-Baryon Operators](multi_baryon_operators)
  - [The H-Dibaryon at Rest](h_dibaryon_rest)
  - [The H-Dibaryon with Definite Momentum](h_dibaryon_moving)
  - [Three-Nucleon (ppn) Operators](three_nucleon)
- [Constructing Tetraquark Operators](tetraquark_operators)
  - [The Tcc+ Tetraquark at Rest](tcc_tetraquark_rest)
  - [The Tcc+ Tetraquark with Definite Momentum](tcc_tetraquark_moving)
- [Writing Operators to HDF5](hdf5_output)

## Reference
#### Modules
See [Package architecture](package_architecture) for the layered layout.

- [`operators/core/grassmann.py`](grassmann)
  - [GrassmannField](GrassmanField)
  - [GrassmannSymbol](GrassmannSymbol)
  - [GrassmannIndexed](GrassmannIndexed)
- [`operators/core/operators.py`](operators)
  - [QuarkField](QuarkField)
  - [AntiQuarkField](AntiQuarkField)
  - [ColorIdx](ColorIdx)
  - [DiracIdx](DiracIdx)
  - [OperatorRepresentation](OperatorRepresentation)
  - [OperatorBasis](OperatorBasis)
  - [Operator](Operator)
  - [OperatorMul](OperatorMul)
  - [OperatorAdd](OperatorAdd)
- [`operators/products/dibaryon.py`](dibaryon)
- [`operators/products/tribaryon.py`](tribaryon)
- [`operators/products/tetraquark.py`](tetraquark)
- [`operators/core/hdf5_output.py`](hdf5_output_reference)
- [`operators/core/cubic_rotations.py`](cubic_rotations)
  - [Angle](Angle)
  - [Axis](Axis)
  - [CubicRotation](CubicRotation)
  - [Momentum](Momentum)
  - [LittleGroup](LittleGroup)
  - [SpinorRepresentation](SpinorRepresentation)
- [`operators/core/tensors.py`](tensors)
  - [GammaRep](GammaRep)
  - [Gamma](Gamma)
