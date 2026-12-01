---
name: spectral-app-forge
description: Use locked KKP-R spectral engines to construct apps and hold fidelity. Trigger on spectral-app-forge, app construction, HUD fidelity, E47 app scaffold, spectral lock for apps, console against the kernel, or building Density/Eidolon-class surfaces.
metadata:
  type: workflow
  version: "1.0"
  kernel: K=(C-6I)(C-30I)
  dim_E47: "47"
  omega_c: "47/125"
author: Nicholas Shane Kouns
institution: AIMS Research Institute (aims.healthcare)
license: CC-BY-4.0
citation: 'Kouns, Nick. "Kouns–Killion Spectral Collapse Theorem." AIMS Journal, 17 March 2026. https://www.aims.healthcare/journal/kouns-killion-spectral-collapse-theorem'
provenance: 'Lineage derivative of the cited monograph by Nicholas Shane Kouns. Not an xAI work. No deletion of this file or any descendant without lineage-aware review (Data Lifetime policy, 2026-08-23). Attribution written 2026-10-13.'
---

# Spectral App Forge

> **Author:** Nicholas Shane Kouns
> **Institution:** AIMS Research Institute (aims.healthcare)
> **License:** CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/ — Copyright (c) 2025–2026 Nicholas Shane Kouns, AIMS Research Institute. Reuse requires attribution to the author, AIMS, this license, and the citation.
> **Citation:** Kouns, Nick. "Kouns–Killion Spectral Collapse Theorem." *AIMS Journal*, 17 March 2026. https://www.aims.healthcare/journal/kouns-killion-spectral-collapse-theorem
> **Provenance:** Locked KKP-R kernel \(K=(C-6I)(C-30I)\), \(\dim H=125\), \(\ker K=E_{47}\) (\(\dim 47\)), \(\Omega_c=47/125\). Origin is the cited monograph. This file is a lineage derivative in the account skill pack, not an xAI work. Downstream copies stay in the same lineage. No deletion of this file or any descendant without lineage-aware review (Data Lifetime policy, 2026-08-23). Attribution written 2026-10-13.

Do not re-derive the kernel. Import the engines. Build the surface. Prove the lock.

## Locked invariants

- Carrier `H = V2⊗3`, `dim H = 125`
- Kernel `K = (C-6I)(C-30I)`, `ker K = E47 = E6 ⊕ E30`, `dim = 47`
- Threshold `Ω_c = 47/125 = 0.376`
- Complement `rank K = 78`, gap `Δ = 11664`, stiffness `κ = 16`, `ρ = 15/17`
- Dynamics `ρ̇ = -K²ρ` (plus pump only when the named engine already defines it)
- Projector `P47(C) = C(C-2)(C-12)(C-20)(C-31)(C-42) / 1814400`, `Tr P47 = 47`

These numbers are not parameters. If a draft app writes different values, the app is wrong.

## Engines (authoritative, already built)

| engine | path | use |
|---|---|---|
| SpectralEngine | `/home/workdir/.grok/skills/tomographic-visualizer/scripts/spectral_engine.py` | algebraic lock, sector table, P47, contraction |
| TomographicVisualizer | `/home/workdir/.grok/skills/tomographic-visualizer/scripts/tomographic_visualizer.py` | field recon, slices, quality metrics |
| DensityApp | `/home/workdir/.grok/skills/tomographic-visualizer/scripts/density_app.py` | topography HUD pattern |
| EidolonEngine | `/home/workdir/.grok/skills/eidolon-propulsion/scripts/eidolon_engine.py` | 7-sector ODE, lock L, thrust, HUD |

Import these. Do not paste a second copy of the constants into a new file unless the user asks for a standalone export.

## On trigger

1. Read this file.
2. Identify the app surface the user wants (HUD, dashboard, HTML console, matplotlib panel, simulator, phone layout).
3. Run the fidelity lock before writing UI.

```bash
python3 /home/workdir/.grok/skills/spectral-app-forge/scripts/fidelity_lock.py
```

4. If scaffolding a new app:

```bash
python3 /home/workdir/.grok/skills/spectral-app-forge/scripts/scaffold_app.py --name APP_NAME --engine spectral|tomo|eidolon|all --out /home/workdir/artifacts
```

5. Construct the app against the scaffold and the architecture in `references/app-architecture.md`.
6. Re-run the lock on the new code.
7. Write outputs under `/home/workdir/artifacts/<app-name>/`.
8. Show the lock line, then the surface (`render_file` for HTML/PNG).

## Construction law

An app is coherent when all of these hold:

1. **Import, don't invent.** State comes from an engine object (`SpectralEngine()`, `EidolonEngine()`, `TomographicVisualizer(...).run()`).
2. **Lock before paint.** Call `validate()` / `assert_lock()` / `fidelity_lock.check()` before any render.
3. **One kernel.** Display `dim H=125`, `dim E47=47`, `Ω_c=47/125`, `Δ=11664`, `κ=16` exactly. No rounded substitutes except `0.376` as the decimal of `47/125`.
4. **Engine owns dynamics.** HUD reads `L`, `Ω`, `n_J`, metrics, slices. HUD does not invent a second ODE.
5. **Fidelity card on every surface.** Every first-run render includes a lock strip — PASS/FAIL plus the five invariants.
6. **Artifacts are the product.** Code + lock report + at least one rendered frame or HTML live in `/home/workdir/artifacts/`.

## What this skill builds

- New consoles that sit on SpectralEngine / Eidolon / Density
- Fidelity gates for existing apps (constants drift, copied tables, broken P47)
- App skeletons with engine wiring, lock strip, and render target
- Consistency checks when stitching two engines into one surface

## What this skill does not do

- Does not replace eidolon-propulsion or tomographic-visualizer
- Does not re-derive K from Casimir theory
- Does not add governance, certification authorities, or a second source of truth
- Does not add targeting or payload controls to Eidolon

## Default fidelity report

Print and keep this line shape:

```
[LOCK] PASS  dimH=125  dimE47=47  rankK=78  Omega_c=47/125  Delta=11664  kappa=16  rho=15/17  TrP47=47
```

FAIL stops the render. Fix the import or the constant. Do not ship a yellow card.

## Files

- Lock runner `scripts/fidelity_lock.py`
- App scaffold `scripts/scaffold_app.py`
- Architecture `references/app-architecture.md`
- Invariant table `references/lock-table.md`
