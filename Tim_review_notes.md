# Review Notes — UH iGEM 2026 COBRA Tutorial
Reviewer: Timothy Windham  
Date: 2026-03-24  

---

## Overall Impression
This is a strong and well-structured notebook that goes beyond a basic COBRApy tutorial and already functions as a preliminary computational design framework for α-ketoglutarate (α-KG) overproduction in *E. coli* Nissle 1917.

Particularly strong aspects:
- Clear linkage between modeling and biological use case (NGM plate context)
- Good awareness of modeling artifacts and limitations
- Thoughtful staged workflow from WT characterization → design → validation

---

## High-Priority Comments

### 1. Oxygen Baseline Consistency
- Stage 0: ~21.97 mmol/gDW/hr (FBA)
- Stage 1: ~19.81 mmol/gDW/hr (pFBA)

**Recommendation:**
Define a single global oxygen baseline (e.g., `O2_BASELINE`) and use it consistently across all stages.

**Rationale:**
Different baselines may select different alternate optima, making downstream comparisons harder to interpret.

---

### 2. Reaction-Level vs Gene-Level Knockout Mapping
The notebook correctly identifies this issue, but it should be elevated to a central implementation warning.

Key examples:
- `PTAr` (OR-rule GPR)
- `AKGDH` vs `AKGDH2`

**Recommendation:**
For each proposed knockout tier, explicitly map:
- Reaction → Gene(s)
- Logical relationships (AND/OR)

**Rationale:**
Wet lab implementation depends on gene-level edits, not reaction-level abstractions.

---

### 3. α-KG Secretion Interpretation (Critical)
Stage 8 shows secretion depends on reverse flux through transport (AKGt2rpp / KgtP), which is biologically characterized as uptake.

When constrained to import-only:
- α-KG secretion disappears
- Growth remains unchanged

**Recommendation:**
All pre–Stage 8 results should be explicitly labeled:

> “Modeled secretion potential under current transport assumptions”

**Rationale:**
Prevents overinterpretation of secretion flux as confirmed biological export.

---

### 4. Redox / Low-Oxygen Artifacts
Identified in Stage 5:
- Reductive L_LACD4 as NADH sink
- PFL activity at non-zero oxygen

**Recommendation:**
Add a constrained analysis branch:
- Block reductive L_LACD4
- Restrict PFL above defined oxygen threshold

**Goal:**
Test whether the ~50% O₂ optimum persists under more biologically realistic constraints.

---

### 5. Reframing the Core Design Insight
Current results suggest:

- Tier 1 ≈ minimal improvement
- Tier 2 = major shift
- Tier 2.5 = incremental gain
- Optimal regime ≈ microaerobic (~50% O₂)

**Recommendation:**
Emphasize:

> The phenotype emerges from interaction of oxygen limitation + overflow blocking + reduced α-KG consumption

Rather than focusing primarily on any single knockout (e.g., AKGDH).

---

### 6. Lack of Growth Coupling
FVA results show:
- α-KG secretion is not required for optimal growth (fva_min = 0)

**Implication:**
Production is not inherently stable and may be lost evolutionarily.

**Recommendation:**
Keep this limitation explicit in final conclusions and wet-lab guidance.

---

## Suggested Next Questions

1. What export mechanism is biologically plausible for α-KG in this system?
2. Should a “biologically constrained” model be used as the primary result?
3. What is the minimal, testable strain design for first wet-lab iteration?
4. How should flux predictions be translated into expected plate-level concentrations?

---

## Summary
The modeling framework is strong and biologically aware. The main risks are:
- Transport assumptions (export)
- Reaction → gene translation
- Redox artifacts at low oxygen

Addressing these will significantly strengthen confidence before wet-lab implementation.
