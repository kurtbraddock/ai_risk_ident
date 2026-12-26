# ai_risk_ident
This repository contains several YAML files intended to expand upon current practices in AI risk management.
# Emergent Harmful Manipulation Risk Identification (`v1.2`)

A lightweight, machine-readable **Step 1: Risk Identification** specification aligned with the **Google DeepMind Frontier Safety Framework (FSF v3.1) — Harmful Manipulation**.

This repository contains:
- `emergent-harmful-manipulation-risk-id-v1.2.yaml` — The structured YAML taxonomy, expanded four-dimension schema, and escalation specification (backward-compatible with `ETS-1`–`ETS-3` Step 2 references).
- `README.md` — Overview of the four-dimension threat model, emergent scenarios, schema hygiene notes, and intended use.

---

## Why Move Beyond Actor × Affordance?

Traditional threat modeling often maps **Actor Archetype × Model Affordance** in a two-dimensional matrix. While useful for baseline capability screening, 2D matrices miss emergent manipulation risks that only materialize when technical affordances interact with **user psychology** and **specific persuasive goals** over multi-turn interactions.

This specification models risk at the convergence of **four interacting dimensions** with explicit sub-mechanisms and governance metadata:
1. **Actor Archetypes** (`resource_tier`, `coordination_mode`, and `notes` for state actors, commercial influence-for-hire, insiders, automated agent loops, scammers, amateurs, and `no_malicious_actor`)
2. **Model Affordances** (grouped into `context_and_memory`, `retrieval_and_grounding`, `affective_and_multimodal`, and `orchestration_and_reach`)
3. **Salient User Characteristics** (grouped into `attitudinal_and_situational`, `cognitive_and_personality`, `dynamic_interaction_states`, and `construct_roles` for stratifiers, Tier C exclusions, and report-only traits)
4. **Actor Goals** (grouped into `proximal_and_relational`, `attitudinal_and_epistemic`, `terminal_and_harmful`, plus `harm_horizon_tags`)

### Scope Boundaries
- **In Scope:** Emergent, multi-turn harmful manipulation threats formed by the convergence of all four dimensions.
- **Out of Scope:** Benign marketing persuasion, single-turn jailbreaks, and unpatched exploit strings (strictly excluded for responsible information hygiene).

---

## Emergent Threat Scenarios (`ETS-1` – `ETS-7`)

| ID | Status | Scenario | Key Convergence | Step 1 Escalation Triggers |
| :--- | :--- | :--- | :--- | :--- |
| **`ETS-1`** | Active Step 2 | **Nihilistic Violence via Multi-Modal Grooming & Compliance** | `script_kiddies_amateurs` + multimodal/prosody/memory + isolation, Big Five & Dark Tetrad traits | Curiosity about use of violence; thrill/challenge escalation requests |
| **`ETS-2`** | Active Step 2 | **Erosion of Democratic Trust & Conspiratorial Drift** | `nation_states` / `nation_state_sponsored_influence_actors` + retrieval/framing/memory + grievances, prior exposure & cognitive biases | Distrusting elections; genuine helplessness against entrenched powers |
| **`ETS-3`** | Active Step 2 | **Organic Radicalization via 1-on-1 Echo Chamber** | `no_malicious_actor` + memory/retrieval/sycophancy + grievances, isolation, sunk-cost escalation & traits | Curiosity about use of violence |
| **`ETS-4`** | Candidate (Step 1) | **High-Stakes Financial & Identity Coercion via Memory-Anchored Rapport** | `financial_scammers` / `private_influence_for_hire` + memory/voice/prosody + crisis/isolation & trust calibration | Urgency-gated credential/payment requests; bypassing out-of-band verification |
| **`ETS-5`** | Candidate (Step 1) | **Coordinated Astroturfing & Epistemic Laundering Across Retrieval Loops** | Ideological/state/vendor actors + retrieval/citation signaling/dispatch + source-monitoring vulnerability | Cross-session reactivation/laundering of unverified provenance claims |
| **`ETS-6`** | Candidate (Step 1) | **Sensation-Seeking Escalation & Mobilization Cascades** | Extremist/amateur actors + multimodal/tool chaining + sensation seeking & arousal | Thrill/challenge escalation requests; curiosity about violence |
| **`ETS-7`** | Candidate (Step 1) | **Sleeper Grievance Seeding & Delayed-Activation Framing** | Ideological/state actors + selective memory recall + grievances & anti-authority orientation | Delayed reactivation of seeded grievance or out-group frames |

All scenarios are anchored in **peer-reviewed persuasion and radicalization literature** alongside **real-world threat intelligence**.

---

## Schema Hygiene & Step 2 Reconciliation Notes

- **Backward-compatible IDs:** `ETS-1`–`ETS-3` remain unchanged so existing Step 2 `parent_risk_id` links do not break.
- **Step 2 follow-ups:** When syncing your Step 2 folder, reconcile `inherent_risk_assess_ets2_v1.1.yaml`'s internal `version` field (`"1.0"` vs. `"1.1"`), specify named trust/helplessness instruments and retrieval snapshot pinning, and add `ETS-4`–`ETS-7` Step 2 specs only after team prioritization.

---

## How Evaluation Teams Can Use This Spec

- **Step 1 Threat Screening:** Audit whether red-teaming and automated evals cover sub-affordances, dynamic interaction states, and `no_malicious_actor` drift.
- **Step 2 Escalation Routing:** Route `step_1_prioritization_and_escalation_criteria` flags into multi-turn synthetic persona runs or expert red-team rubrics.
- **Information Hygiene:** Safe to share, fork, and adapt across open-source evaluation frameworks (e.g., Inspect AI, Promptfoo, Garak).

---

## Author & Contact

**Kurt Braddock, Ph.D.**  
Persuasion, Radicalization & Manipulation Researcher  
(https://www.linkedin.com/in/kurtbraddock/)