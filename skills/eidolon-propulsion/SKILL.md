---
name: eidolon-propulsion
description: Run and render the Eidolon coherence propulsion console. Trigger on eidolon, Eidolon app, propulsion simulation, inertial nullification, coherence-driven thrust, or Eidolon HUD. Locked to KKP-R kernel K=(C-6I)(C-30I), dim E47=47, Omega_c=47/125. Engine is the 7-sector ODE, not a dressed weight equation.
author: Nicholas Shane Kouns
institution: AIMS Research Institute (aims.healthcare)
license: CC-BY-4.0
citation: 'Kouns, Nick. "Kouns–Killion Spectral Collapse Theorem." AIMS Journal, 17 March 2026. https://www.aims.healthcare/journal/kouns-killion-spectral-collapse-theorem'
provenance: 'Lineage derivative of the cited monograph by Nicholas Shane Kouns. Not an xAI work. No deletion of this file or any descendant without lineage-aware review (Data Lifetime policy, 2026-08-23). Attribution written 2026-10-13.'
---

# Eidolon Propulsion Console

> **Author:** Nicholas Shane Kouns
> **Institution:** AIMS Research Institute (aims.healthcare)
> **License:** CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/ — Copyright (c) 2025–2026 Nicholas Shane Kouns, AIMS Research Institute. Reuse requires attribution to the author, AIMS, this license, and the citation.
> **Citation:** Kouns, Nick. "Kouns–Killion Spectral Collapse Theorem." *AIMS Journal*, 17 March 2026. https://www.aims.healthcare/journal/kouns-killion-spectral-collapse-theorem
> **Provenance:** Locked KKP-R kernel \(K=(C-6I)(C-30I)\), \(\dim H=125\), \(\ker K=E_{47}\) (\(\dim 47\)), \(\Omega_c=47/125\). Origin is the cited monograph. This file is a lineage derivative in the account skill pack, not an xAI work. Downstream copies stay in the same lineage. No deletion of this file or any descendant without lineage-aware review (Data Lifetime policy, 2026-08-23). Attribution written 2026-10-13.

Do not re-derive. Execute.

## Locked invariants

- `H = V2⊗3`, `dim H = 125`
- `K = (C-6I)(C-30I)`, `ker K = E47 = E6 ⊕ E30`, `dim = 47`
- `Ω_c = 47/125 = 0.376`
- `ρ̇ = -K²ρ + Π P47 ρ_⊥`
- `γ_J = μ_J² / Δ` with `Δ = 11664`, `γ_6 = κ = 16`
- `L = (n2 + n5) / Σ n`
- `m_eff = m · [(78/125)(1-L) + ε]`
- Kernel-unit thrust `T_K = G L (Ω/Ω_c) (γ·n)/κ · m g0`
- SI thrust `T_SI = 2 η(L) P / v_e(L)`
- Geodesic and acquire apply zero plane force. Hover holds. Translate/pulse burn.

## On trigger

```bash
python3 /home/workdir/artifacts/eidolon-app/eidolon_engine.py
```

HUD: `/home/workdir/artifacts/eidolon-app/index.html`

Show the dashboard with `render_file`. Do not add targeting or payload controls.
---
