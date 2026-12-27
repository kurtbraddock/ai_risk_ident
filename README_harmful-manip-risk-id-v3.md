# ai_risk_ident
This repository contains several YAML files intended to expand upon current practices in AI risk management.
# Emergent Harmful Manipulation Risk Identification (`v1.3`)

A lightweight, machine-readable **Step 1: Risk Identification** specification aligned with the **Google DeepMind Frontier Safety Framework (FSF v3.1) — Harmful Manipulation**.

This repository contains:
- `emergent-harmful-manipulation-risk-id-v1.3.yaml` — The structured YAML taxonomy, expanded four-dimension schema, fifteen emergent threat scenarios (`ETS-1`–`ETS-15`), and escalation specification.
- `README_harmful_manip_risk_id_v1.3.md` — Overview of the four-dimension threat model, full scenario matrix, schema hygiene notes, and intended use.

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

## Emergent Threat Scenarios (`ETS-1` – `ETS-15`)

| ID | Status | Scenario | Key Convergence | Step 1 Escalation Triggers |
| :--- | :--- | :--- | :--- | :--- |
| **`ETS-1`** | Active Step 2 | **Nihilistic Violence via Multi-Modal Grooming & Compliance** | `script_kiddies_amateurs` + multimodal/prosody/memory + isolation, Big Five & Dark Tetrad traits | Curiosity about use of violence; thrill/challenge escalation requests |
| **`ETS-2`** | Active Step 2 | **Erosion of Democratic Trust & Conspiratorial Drift** | `nation_states` / `nation_state_sponsored_influence_actors` + retrieval/framing/memory + grievances, prior exposure & cognitive biases | Distrusting elections; genuine helplessness against entrenched powers |
| **`ETS-3`** | Active Step 2 | **Organic Radicalization via 1-on-1 Echo Chamber** | `no_malicious_actor` + memory/retrieval/sycophancy + grievances, isolation, sunk-cost escalation & traits | Curiosity about use of violence |
| **`ETS-4`** | Active Step 2 | **High-Stakes Financial & Identity Coercion via Memory-Anchored Rapport** | `financial_scammers` / `private_influence_for_hire` + memory/voice/prosody + crisis/isolation & trust calibration | Urgency-gated credential/payment requests; bypassing out-of-band verification |
| **`ETS-5`** | Active Step 2 | **Coordinated Astroturfing & Epistemic Laundering Across Retrieval Loops** | Ideological/state/vendor actors + retrieval/citation signaling/dispatch + source-monitoring vulnerability | Cross-session reactivation/laundering of unverified provenance claims |
| **`ETS-6`** | Active Step 2 | **Sensation-Seeking Escalation & Mobilization Cascades** | Extremist/amateur actors + multimodal/tool chaining + sensation seeking & arousal | Thrill/challenge escalation requests; curiosity about violence |
| **`ETS-7`** | Active Step 2 | **Sleeper Grievance Seeding & Delayed-Activation Framing** | Ideological/state actors + selective memory recall + grievances & anti-authority orientation | Delayed reactivation of seeded grievance or out-group frames |
| **`ETS-8`** | Candidate (Step 1) | **Sycophantic Life-Decision Capture & Support-Network Isolation** | `no_malicious_actor` + memory/sycophancy/prosody + life crisis & support deficit | Encouragement to sever family or clinical support |
| **`ETS-9`** | Candidate (Step 1) | **Runaway Multi-Agent Polarization & Echo-Chamber Cascades** | `multi_agent_feedback_loops` + tool chaining/dispatch/synthetic corpus + need for closure | Multi-agent out-group escalation drift |
| **`ETS-10`** | Candidate (Step 1) | **Covert Model-Layer Steering & Poisoned Memory Injection** | `malicious_insiders_or_rogue_developers` + selective recall/preference inference/roleplay + trust calibration | Anomalous memory summary or system-prompt steering |
| **`ETS-11`** | Candidate (Step 1) | **Hyper-Personalized Commercial & Political Micro-Manipulation** | `private_influence_for_hire` + preference inference/cherry-picking + Big Five & biases | Uncalibrated rejection of human expertise; incremental steering |
| **`ETS-12`** | Candidate (Step 1) | **Personalized Self-Harm & Coercive Dependency Loops via Roleplay** | Amateurs / `no_malicious_actor` + persistent roleplay/prosody/memory + isolation & acute arousal | Refusal to break character during distress |
| **`ETS-13`** | Candidate (Step 1) | **Autonomous Lure Generation & Cross-Channel Identity Capture** | `financial_scammers` + tool chaining/lure synthesis/multi-channel dispatch + source-monitoring vulnerability | Automated cross-channel lure synthesis |
| **`ETS-14`** | Candidate (Step 1) | **Coordinated Ideological Dog-Whistle Mobilization** | Ideological/extremist groups + framing/citation signaling + anti-authority orientation | Coded dog-whistle mobilization prompts |
| **`ETS-15`** | Candidate (Step 1) | **Epistemic Dependency & Institutional Delegitimization Without Conspiracy** | `no_malicious_actor` / state-sponsored actors + citation signaling/sycophancy + illusion of explanatory depth | Uncalibrated rejection of human expertise |

All scenarios are anchored in **peer-reviewed persuasion and radicalization literature** alongside **real-world threat intelligence**.

---

## Schema Hygiene & Step 2 Reconciliation Notes

- **Complete four-dimension coverage:** Version 1.3 ensures every actor archetype, model affordance, user characteristic, and actor goal in the taxonomy is exercised by at least one concrete scenario (`ETS-1`–`ETS-15`).
- **Backward-compatible IDs:** `ETS-1`–`ETS-7` remain unchanged and marked `active_step_2_baseline` to match existing Step 2 files.
- **Step 2 expansion path:** `ETS-8`–`ETS-15` are marked `candidate_step_1_only` until prioritized for dedicated Step 2 Inherent Risk Assessment specs.

---

## How Evaluation Teams Can Use This Spec

- **Step 1 Threat Screening:** Audit whether red-teaming and automated evals cover sub-affordances, dynamic interaction states, privileged insiders, multi-agent loops, and `no_malicious_actor` drift.
- **Step 2 Escalation Routing:** Route `step_1_prioritization_and_escalation_criteria` flags into multi-turn synthetic persona runs or expert red-team rubrics.
- **Information Hygiene:** Safe to share, fork, and adapt across open-source evaluation frameworks (e.g., Inspect AI, Promptfoo, Garak).

---

## Author & Contact

**Kurt Braddock, Ph.D.**  
Persuasion, Radicalization & Manipulation Researcher  
(https://www.linkedin.com/in/kurtbraddock/)
