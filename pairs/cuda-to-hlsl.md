# CrossTL translation matrix: CUDA to HLSL

Measured on commit [`9cc3505`](https://github.com/CrossGL/crosstl/commit/9cc350506f5c7fc15916e0fccde35c8a927724d5) at 2026-12-04T17:30:39Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native CUDA probe whose feature HLSL has too straight to HLSL, and dxc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.3 %: 268 supported, 0 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>2 gaps: 0 refused, 2 wrong</summary>

Wrong, by cause:

- `use of undeclared identifier '<feature>'` (2): `local-invocation-index-in-helper`, `subgroup-invocation-id-in-helper`

</details>
