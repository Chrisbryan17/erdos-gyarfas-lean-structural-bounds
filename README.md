# Erdős–Gyárfás structural bounds, Lean v0.8

Historical July 2026 formalization recovered from Christopher Bryan's exact, unmerged draft branch (commit `88d1d2a5b9b54f9180398e597eda27babad3dd05`). This is a source-available evaluation archive, **not a proof or disproof of the Erdős–Gyárfás conjecture, and not a novelty or current best-bound claim**.

## Formalized statements

- `ErdosGyarfas.carr_two_thirds`: under the explicit finite-graph assumptions in `CarrStructure` (minimum degree three, each vertex has a cubic neighbor, and the noncubic vertices are independent), at least two thirds of the vertices have degree exactly three.
- `ErdosGyarfas.four_regular_noFourCycle_card_ge_fifteen_direct`: a finite, nonempty, four-regular, C4-free simple graph has at least 15 vertices.
- `ErdosGyarfas.EqualityIncidence.equality_case_forty_five_direct`: under the explicitly supplied incidence assumptions, nonempty right class and cardinality equality, the total order is at least 45. The incidence hypotheses are not automatically derived here from every minimal counterexample.

The underlying structural hypotheses depend on published work, not a formalization of the entire minimal-counterexample argument. Later literature includes Andrew Bisch's July 25, 2026 [two-thirds result and Lean verification](https://ajbisch.github.io/papers/erdos-gyarfas.html) and Ducoffe and Dumitru's September 2026 [strictly stronger cubic-fraction bound](https://arxiv.org/abs/2609.28594). The May 2026 antecedent is Avery Carr's [predominantly cubic result](https://arxiv.org/abs/2605.22844). These links provide scholarly context; this release makes no priority claim.

## Reproduction

The exact original fourteen-file package is preserved under `lean-bridge/`. Use Lean 4.29.0 and mathlib v4.29.0:

```sh
cd lean-bridge
lake update
lake exe cache get
lake build
lake env lean BridgeTest.lean
lake env lean EqualityTest.lean
lake env lean Verify.lean
```

**Fresh verification, December 29, 2026:** all eight original Lean modules compiled with the pinned toolchain, both contract files passed, and all nine audited declarations depend only on the standard axioms `propext`, `Classical.choice` and/or `Quot.sound` (no `sorryAx`). See `EVIDENCE/`. The added dependency lock records the exact checked Mathlib and transitive revisions.

The historical [GitHub Actions run](https://github.com/Chrisbryan17/hello-world/actions/runs/29929589662) passed both verification and packaging at the source commit. `SOURCE-MANIFEST.json` records exact original Git blob and SHA-256 values. No generated proof objects, private repositories, or unrelated source history are distributed.

## License

Evaluation-only source-available license. See `LICENSE` and `NOTICE.md`; the Lean and Mathlib dependencies retain their own licenses.
