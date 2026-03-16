# `operators/grassmann.py`

This module defines Grassmann-valued tensor types used throughout the package.

## Classes

- [GrassmannField](GrassmanField)
- [GrassmannSymbol](GrassmannSymbol)
- [GrassmannIndexed](GrassmannIndexed)

## Functions

- `grassmann_simplify(expr, contract=True)` - Simplifies Grassmann expressions, optionally performing tensor-index contractions first. For free-index expressions, returns an `Array` of simplified components.
- `perform_contractions(expr)` - Expands and evaluates Einstein-style indexed contractions using SymPy summations.
- `_grassmann_simplify(expr)` - Recursive internal simplifier that applies Grassmann-aware product simplification through expression trees.
- `_simplify_product(product)` - Internal helper that repeatedly rewrites adjacent multiplicative factors until the product is stable under Grassmann multiplication rules.
- `coefficients(expr)` - Collects coefficients of Grassmann monomials into a dictionary mapping term to combined numeric/symbolic coefficient.

