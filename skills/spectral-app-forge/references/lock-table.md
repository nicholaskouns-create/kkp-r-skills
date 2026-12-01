# KKP-R lock table used by Spectral App Forge

> **Author:** Nicholas Shane Kouns
> **Institution:** AIMS Research Institute (aims.healthcare)
> **License:** CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/ — Copyright (c) 2025–2026 Nicholas Shane Kouns, AIMS Research Institute. Reuse requires attribution to the author, AIMS, this license, and the citation.
> **Citation:** Kouns, Nick. "Kouns–Killion Spectral Collapse Theorem." *AIMS Journal*, 17 March 2026. https://www.aims.healthcare/journal/kouns-killion-spectral-collapse-theorem
> **Provenance:** Locked KKP-R kernel \(K=(C-6I)(C-30I)\), \(\dim H=125\), \(\ker K=E_{47}\) (\(\dim 47\)), \(\Omega_c=47/125\). The monograph is the origin of these invariants. `SpectralEngine.validate()` is a computational check of that monograph, not a replacement author and not a second source of truth. This file is a lineage derivative in the account skill pack, not an xAI work. No deletion of this file or any descendant without lineage-aware review (Data Lifetime policy, 2026-08-23). Attribution written 2026-10-13.

This table is the display contract for app surfaces. It does not replace the monograph.

## Carrier

- Primitive spin `j = 2`, `d = 5`
- `H = V2 ⊗ V2 ⊗ V2`, `dim H = 125`

## Isotypic sectors

| J | m_J | 2J+1 | dim | λ=J(J+1) | μ=(λ-6)(λ-30) | μ² | P47 | sector |
|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 0 | 180 | 32400 | 0 | perp |
| 1 | 3 | 3 | 9 | 2 | 112 | 12544 | 0 | perp |
| 2 | 5 | 5 | 25 | 6 | 0 | 0 | 1 | KER E47 |
| 3 | 4 | 7 | 28 | 12 | -108 | 11664 | 0 | perp (gap) |
| 4 | 3 | 9 | 27 | 20 | -140 | 19600 | 0 | perp |
| 5 | 2 | 11 | 22 | 30 | 0 | 0 | 1 | KER E47 |
| 6 | 1 | 13 | 13 | 42 | 432 | 186624 | 0 | perp (stiff) |

## Closed numbers

- `ker K = E47 = E6 ⊕ E30` (J=2 and J=5), dim = 25+22 = 47
- `rank K = 78`
- `Ω_c = 47/125 = 0.376`
- `r = 78/47`
- `Δ = 11664` (J=3)
- `Λ_max = 186624` (J=6)
- `κ = 16`
- `ρ = 15/17`
- `P47_NORMALIZER = 1814400`
- `Tr P47 = 47`

## Operators

```
K = (C - 6I)(C - 30I)
P47(C) = C(C-2)(C-12)(C-20)(C-31)(C-42) / 1814400
ρ̇ = -K² ρ
γ_J = μ_J² / Δ
L = (n2 + n5) / Σ n
```

## Display rule

Surfaces may show `0.376` next to `47/125`. Surfaces may not show `0.38`, `47/126`, `dim=48`, or a free-tuned gap.
