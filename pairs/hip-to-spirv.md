# CrossTL translation matrix: HIP to SPIR-V

Measured on commit [`9cc3505`](https://github.com/CrossGL/crosstl/commit/9cc350506f5c7fc15916e0fccde35c8a927724d5) at 2026-12-04T17:30:39Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HIP probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.7 %: 291 supported, 7 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>7 gaps: 7 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.vulkan-builtin-unsupported: SPIRVBuiltinLoweringError: Cannot lower call to '<feature>' to SPIR-V: <feature> requires N-bit floating-point scalar or vector operand` (6): `ceil`, `floor`, `rint`, `rsqrt`, `sqrt`, `trunc`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: function call 'deposit' requires f32* storage buffer type for argument outp passed to parameter outp: got f32[] (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `buffer-in-helper`

</details>
