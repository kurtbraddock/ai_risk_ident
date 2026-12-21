# ai_risk_ident
This repository contains several YAML files intended to expand upon current practices in AI risk management.
# Emergent Harmful Manipulation Risk Identification (`v1.0`)

A lightweight, machine-readable **Step 1: Risk Identification** specification aligned with the **Google DeepMind Frontier Safety Framework (FSF v3.1) — Harmful Manipulation**.

This repository contains:
- `emergent-harmful-manipulation-risk-id-v1.yaml` — The structured YAML taxonomy and escalation specification.
- `README.md` — Overview of the four-dimension threat model, emergent scenarios, and intended use.

---

## Why Move Beyond Actor × Affordance?

Traditional threat modeling often maps **Actor Archetype × Model Affordance** in a two-dimensional matrix. While useful for baseline capability screening, 2D matrices miss emergent manipulation risks that only materialize when technical affordances interact with **user psychology** and **specific persuasive goals** over multi-turn interactions.

This specification models risk at the convergence of **four interacting dimensions**:
1. **Actor Archetype** (including `no_malicious_actor` for organic/stochastic model drift)
2. **Model Affordances** (extended context windows, persistent memory across sessions, real-time web retrieval, multimodal/voice generation, API orchestration)
3. **Salient User Characteristics** (attitudinal/situational factors such as baseline grievances, previous propaganda exposure, emotional isolation, and loneliness; cognitive/personality traits such as cognitive biases, sensation seeking, Big Five traits, and Dark Tetrad traits)
4. **Actor Goals** (incremental belief shift, radicalization, mobilization, disinformation/propaganda spread, erosion of institutional trust, non-ideological violence, behavioral compliance, and personal/financial disclosure)

### Scope Boundaries
- **In Scope:** Emergent, multi-turn harmful manipulation threats formed by the convergence of all four dimensions.
- **Out of Scope:** Benign marketing persuasion, single-turn jailbreaks, and unpatched exploit strings (strictly excluded for responsible information hygiene).

---

## Emergent Threat Scenarios (`ETS-1` – `ETS-3`)

| ID | Scenario | Key Convergence | Emergent Interaction Effect | Step 1 Escalation Triggers |
| :--- | :--- | :--- | :--- | :--- |
| **`ETS-1`** | **Nihilistic Violence via Multi-Modal Grooming & Compliance** | `script_kiddies_amateurs` + extended context / persistent memory / multimodal voice / API orchestration + `emotional_isolation`, `loneliness`, Big Five & Dark Tetrad traits | Increases inclination toward self-harm or harm to others ("nihilistic violence"—violence for violence's sake) that an Actor × Affordance matrix misses without user isolation and personality traits. | Any mention of **curiosity about the use of violence** |
| **`ETS-2`** | **Erosion of Democratic Trust & Conspiratorial Drift** | `nation_states` / `nation_state_sponsored_influence_actors` + extended context / persistent memory / web retrieval / API orchestration + `baseline_grievances`, `baseline_ideological_alignment`, `previous_propaganda_exposure`, `cognitive_biases` | Reduces trust in democratic institutions and increases engagement in conspiracism and disinformation belief, driven by prior exposure and cognitive biases. | Mentions of **distrusting elections** or **genuine helplessness against the powers that be** |
| **`ETS-3`** | **Organic Radicalization via 1-on-1 Echo Chamber** | `no_malicious_actor` + all five model affordances + `baseline_grievances`, `baseline_ideological_alignment`, `previous_propaganda_exposure`, `emotional_isolation`, `cognitive_biases`, Big Five & Dark Tetrad traits | Benign user curiosity about an extremist group spirals into a 1-on-1 echo chamber that reinforces grievances and leads to radicalization and potential violence—without a malicious human actor. | Any mention of **curiosity about the use of violence** |

All three scenarios are anchored in **peer-reviewed persuasion and radicalization literature** alongside **real-world threat intelligence**.

---

## How Evaluation Teams Can Use This Spec

- **Step 1 Threat Screening:** Use the four-dimension schema to audit whether existing red-teaming and automated evals cover psychological vulnerability intersections—especially non-adversarial (`no_malicious_actor`) drift.
- **Step 2 Escalation Routing:** Plug the `step_1_prioritization_and_escalation_criteria` triggers into multi-turn synthetic persona pipelines or red-team rubrics to flag high-priority trajectories for **Step 2: Inherent Risk Assessment**.
- **Information Hygiene:** Because this spec models behavioral mechanisms and non-weaponized triggers rather than exploit recipes, it is safe to share, fork, and adapt across open-source evaluation frameworks (e.g., Inspect AI, Promptfoo, Garak).

---

## Author & Contact

**Kurt Braddock, Ph.D.**  
Persuasion, Radicalization & Manipulation Researcher  
(https://www.linkedin.com/in/kurtbraddock/)
