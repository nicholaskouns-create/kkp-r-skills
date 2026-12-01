# App architecture for spectral surfaces

> **Author:** Nicholas Shane Kouns
> **Institution:** AIMS Research Institute (aims.healthcare)
> **License:** CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/ — Copyright (c) 2025–2026 Nicholas Shane Kouns, AIMS Research Institute. Reuse requires attribution to the author, AIMS, this license, and the citation.
> **Citation:** Kouns, Nick. "Kouns–Killion Spectral Collapse Theorem." *AIMS Journal*, 17 March 2026. https://www.aims.healthcare/journal/kouns-killion-spectral-collapse-theorem
> **Provenance:** Locked KKP-R kernel \(K=(C-6I)(C-30I)\), \(\dim H=125\), \(\ker K=E_{47}\) (\(\dim 47\)), \(\Omega_c=47/125\). Origin is the cited monograph. This file is a lineage derivative in the account skill pack, not an xAI work. Downstream copies stay in the same lineage. No deletion of this file or any descendant without lineage-aware review (Data Lifetime policy, 2026-08-23). Attribution written 2026-10-13.

Build apps as a thin surface over an existing engine. Four layers only.

```
INPUT I
  Reflection R(I)          user request, mode, seed, layout
  Spectral contraction     engine step (I − εK) until kernel
  Projection P             P47 / lock L / gated field
  Return invariant state   HUD reads state, never mutates K
```

## Layer 1 — Engine

Pick one or compose:

- `SpectralEngine` — algebraic spectrum, validate(), table(), report()
- `TomographicVisualizer` — phantom → Radon → ART → P47 gate → metrics
- `EidolonEngine` — 7-sector ODE, L, m_eff, thrust, trajectory

Construction:

```python
import sys
sys.path.insert(0, "/home/workdir/.grok/skills/tomographic-visualizer/scripts")
sys.path.insert(0, "/home/workdir/.grok/skills/eidolon-propulsion/scripts")
from spectral_engine import SpectralEngine
from fidelity_lock import check
spec = SpectralEngine()
check(spec)
```

## Layer 2 — State

Read-only snapshot for the surface:

- spectral: dim_H, dim_E47, omega_c, kappa, rho, sector table, P_on_spectrum
- tomo: truth, recon, gated, sino, slices, rel_l2, mass_ratio
- eidolon: n[7], L, R, omega, m_eff, thrust, phase, history

Do not store a second copy of μ² in the UI module.

## Layer 3 — Surface

Allowed surfaces:

- matplotlib HUD (Density / Eidolon pattern)
- static HTML console that embeds lock numbers from the engine JSON
- PNG lock card + panel grid written to artifacts

Required chrome:

1. Title / app id
2. Lock strip (`[LOCK] PASS ...`)
3. Engine readout (sectors or L/Ω or recon metrics)
4. One primary view (field, trajectory, table)
5. Footer with `Ω_c = 47/125` and `K = (C-6I)(C-30I)`

## Layer 4 — Artifact

Default layout:

```
/home/workdir/artifacts/<app-name>/
  engine_bridge.py
  index.html            # if HTML
  <app-name>.png        # if matplotlib
  lock.json
  lock.txt
```

## Fidelity gate

Before savefig / write HTML:

```python
from fidelity_lock import check, write_lock
rep = check()
write_lock(out_dir)
```

FAIL means do not render.

## Composition rules

- Density-class app = SpectralEngine + TomographicVisualizer
- Eidolon-class app = EidolonEngine (ODE is the engine; do not dress a weight equation)
- Combined console = both engines, one lock strip, two viewports
- New app = scaffold_app.py then edit the surface only

## Forbidden

- New Casimir tables that disagree with SpectralEngine
- HUD-computed thrust that bypasses EidolonEngine.thrust_of
- Silent drop of the P47 gate when recon amplitude is below Ω_c
- Targeting / payload chrome on Eidolon
- A wrapper that claims to certify or govern other skills
