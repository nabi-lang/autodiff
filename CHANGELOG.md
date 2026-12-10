# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.1 (2026-11-22)

- The package docs start with a tutorial: one variable, one function in
  every mode, Jacobians, Taylor coefficients, a Newton fit, the `∂` /
  `∇` notation. Its examples run as doc tests.

## 0.1.0 (2026-11-21)

First release.

- Forward mode: `Dual` (one direction) and `Duals<N>` (`N` directions per
  evaluation).
- `HyperDual` for exact Hessians, `Jet` for derivatives of any order.
- Reverse mode: `Var` on a `Tape`, gradients of many inputs in one backward
  sweep.
- `Smooth`: write a function once and run it in every mode.
- `grad`, `value_grad`, `jacobian`, `value_jacobian`, `hessian`, `jvp`, `vjp`
  and `derivative` / `derivatives`, on any `linalg::AsVector` point.
- The `ops` feature (default): the `ε` suffix and the `∂` / `∇` operators,
  extensible through the `Derive` and `Gradient` traits.
- f64, pure Nabi, every target including wasm. Needs Nabi 0.1 or later;
  depends on `linalg`.
