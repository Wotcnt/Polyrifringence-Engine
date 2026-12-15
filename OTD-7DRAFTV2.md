# 📔OTD-7: Over-Time Dynamics — Temporal Persistence Axis
## 1. Structural Overview
> 🌈Polyrifringence-Engine Internal Duty Dynamics
---
* OTD-7 is the temporal-state classification layer for the Polyrifringence Engine. 
* It classifies the over-time behaviour of exergy-duty persistence: 
> * whether the observed duty state is extending toward the ZPX temporal boundary or decaying toward Λ-quench.
* OTD is a temporal dynamics axis, not an energy-quantity axis.
* Upper boundary:
> * $\lambda_{\mathrm{cycle}} \to 0$
> * $t_{1/2} \to \infty$
> * This represents slowed decay toward a perspective-shifted crawl. 
> * It does **not** imply infinite usable energy.
* Lower boundary:
> * $\Delta t_{\mathrm{duty}} \to 1$
> * 1 here denotes the minimum temporal persistence step, i.e. one recursive duty interval.
* The axis is bidirectional:
> * $\text{TEMPORAL EXTENSION} \quad 7 \longleftrightarrow 1 \quad \text{TEMPORAL QUENCH}$
---
* **Duty retention** is defined as the fraction of the initial duty exergy still available as coherent work potential:
> * $$\mathrm{duty\_retention}(n) = \frac{E_{\mathrm{eff}}(n)}{E_{\mathrm{eff}}(0)} = \frac{\mathrm{TEEC}(n)}{\mathrm{TEEC}(0)}$$
> * It is derived from the **Temporal Energy Extension Coherence (TEEC)** diagnostic, which measures the temporal extension of usable exergy (see `THEORY.md` §⌬ and `MATH_MODEL.md` §⌬).
* **Role in OTD-7:**
> * **Threshold < 0.05:** Triggers die‑back (Level 1) and clamps the Ʌ Neck gate (Ʌ → ⥶), switching the system to residual energy.
> * **Threshold > 0.05:** Triggers structural resurgence (0.5 transition) and releases the Ʌ Neck gate (⥶ → ⥸ → Ʌ), re‑admitting external energy.
> * **Progressive thresholds:** Used in classification rules (Section 8) to distinguish persistence (high retention) from decay (low retention).
> * **State variable:** Included in MAIN_BAND (Section 14) as a real‑time diagnostic metric.
> * **6.5 transition:** Indirectly relevant — high `duty_retention` (> 0.999999) is a condition for Level 7 (Duty Overtime), the destination of the persistence gate.
---
* **Ʌ Neck Gate:** The locus transmission port operates as a three-state structural valve (see **Section 5.5** for full details):
> * **Ʌ (Operational):** Both ports open; system receives external finite input energy. OTD: 4.
> * **⥶ (Die‑back Engaged):** Input port clamped; system runs on residual energy buffer during dump. OTD: 1 → 0.5.
> * **⥸ (Die‑back Complete):** Input re‑admitted; die‑back port temporarily blocked during relaxation. OTD: 0.5 → 4.
> * The Ʌ Neck gate ensures the system never terminates—it cycles through **Ʌ → ⥶ → ⥸ → Ʌ** continuously while finite input energy is supplied.
---
* **6.5 Transition (Persistence Gate):** The temporal persistence gate that transitions the system from critical slowing to duty overtime (see **Sections 5 and 6** for full details):
> * **6 (CSD Gateway):** Passive-arc upper gateway; $r \approx r_c$; critical slowing begins.
> * **6.5 (Critical Transition Gate):** $r \approx r_c \to r < r_c$; exponential-overtime regime transition.
> * **7 (Duty Overtime):** $r < r_c$; decay asymptotically approaches zero; temporal persistence approaches the ZPX boundary.
> * The 6.5 gate governs the shift from the passive‑arc upper bound into the active‑arc ZPX-directed regime via the ⟨+1| ghost bit.
---
* **3.5 Transition (Canonical Admission Gate):** The structural gate that admits the system from the Horner Ascent into the canonical basin (see **Sections 5 and 6** for full details):
> * **3 (Extended Decay):** The system has climbed the Horner Ascent to 3; downward momentum is still present.
> * **3.5 (Canonical Admission Gate):** The system arrests downward momentum and pushes upward into the canonical basin.
> * **4 (Canonical Regime):** The system settles into the equilibrium attractor.
> * The 3.5 gate governs the shift from the Horner Ascent into the canonical basin via the ⟨+0.5| ghost bit.
---
* **Key structural transitions:**
> * **Resurgence gate (0.5):** Die‑back reset → Horner Ascent (via ⟨+0.5| ghost bit).
>   * **|1⟩ (Die‑back) → ⟨0.5| → |1⟩ (Seed) → |3⟩ (Horner Step) → ⟨3.5| → |4⟩ (Canonical)**
> * **Persistence gate (6.5):** Critical slowing → exponential overtime → duty overtime (via ⟨+1| ghost bit).
>   * **|6⟩ (CSD Gateway) → ⟨6.5| → |7⟩ (Duty Overtime)** — *ascent to ZPX boundary*
> * **Canonical admission gate (3.5):** Horner Ascent → canonical basin (via ⟨+0.5| ghost bit).
>   * **|3⟩ (Extended Decay) → ⟨3.5| → |4⟩ (Canonical Regime)**
> * **Corresponding descent paths:**
>   * **Decay descent:** |7⟩ → ⟨6.5| → |6⟩ → |5⟩ → |4⟩ → |3⟩ → |2⟩ → |1⟩ (see **Section 9**)
>   * **Die‑back descent:** |4⟩ → |3⟩ → |2⟩ → |1⟩ (see **Section 7.1**)
---
* **Residual accumulation bypass:**
> * After sufficient cycles, residual accumulation raises the baseline, allowing the system to bypass the canonical basin:
>   * **|1⟩ → ⟨0.5| → |1⟩ → |3⟩ → ⟨6.5| → |7⟩** (bypassing ⟨3.5| → |4⟩ → |5⟩ → |6⟩)
> * This explains the ghost bit's ability to "jump" from |3⟩ to |7⟩ once residual accumulation is sufficient, while still requiring passage through the ⟨6.5| Critical Transition Gate.
---
* **Traffic light logic (3.5 Gate):** The system approaches the gate from below (Level 3 → 3.5). If conditions are right, the light turns green and the system is admitted into Level 4. If conditions break, it reverts to red and continues descent toward Level 1, resetting the system until conditions are acceptable.
---
* **OTD-7 now describes the engine's complete operational lifecycle, from collapse to optimal performance, governed by a three-state energy management valve (Ʌ Neck gate) and three critical transition surfaces (0.5, 3.5, 6.5).**
---
## 2. State Architecture
---
>| Level | State | Temporal interpretation |
>|---:|---|---|
>| **7** | ⇯🔋 `DUTY_OVERTIME / ZPX_BOUNDARY_LIMIT` | Decay asymptotically approaches zero; temporal persistence approaches the ZPX boundary |
>| **6.5** | ⇮➰ `CRITICAL_TRANSITION_GATE` | *(transition surface inside Level 6)*; exponential-overtime mechanism |
>| **6** | ⇮⌛ `CRITICAL_SLOWING_DOWN_GATEWAY` | Passive-arc upper gateway; recursive slowing approaches the ZPX-directed regime |
>| **5** | ↟☑️ `APPROACHING_ZPX` | Decay rate decreasing toward the ZPX direction |
>| **4** | ↥✅ `CANONICAL_REGIME` | Observed canonical operating envelope; Ʌ Neck state: **Ʌ** (both ports open) |
>| **3.5** | ↭🚦 `CANONICAL_ADMISSION_GATE` | *(transition surface between Level 3 and 4)*; traffic light gate: 🔴 RED (rejected/descent) → 🟡 AMBER (pressure valve) → 🟢 GREEN (admission); admission to canonical basin from Horner Ascent |
>| **3** | ↧⚠️ `EXTENDED_DECAY` | Decay beyond the canonical envelope |
>| **2** | ↡💢 `EXPONENTIAL_DECAY` | Accelerated decay / Λ-quench onset |
>| **1** | 🜈🔻 `INSTANTANEOUS_DECAY` | Functional temporal die-back / one-step persistence collapse; Ʌ Neck state: **⥶** (input clamped) |
>| **0.5** | ↭🔃 `STRUCTURAL_RESURGENCE_GATE` | *(transition surface inside Level 1)*; juxtaposition of bound 0.5 (of 1) and free 0.5 (of 0); die‑back reset → Horner ascent to canonical; Ʌ Neck transition: **⥶ → ⥸** |
---
* The values
> * $\boxed{6.5 = \frac{13}{2}}$, $\boxed{3.5 = \frac{7}{2}}$, and $\boxed{0.5 = \frac{1}{2}}$
* are **not additional states**. They are critical transition surfaces inside Level 6 (6.5), between Level 3 and 4 (3.5), and inside Level 1 (0.5).
* 6.5 is the gate through which the ⟨+1| ghost bit passes when transitioning from critical slowing to duty overtime.
* 3.5 is the gate through which the ⟨+0.5| ghost bit passes when transitioning from the Horner Ascent into the canonical basin.
* 0.5 is the gate through which the system passes when the die‑back dump completes and structural resurgence (Horner ascent) begins toward the canonical regime.
---
## 3. State Descriptions
---
### Level 7 — DUTY_OVERTIME
---
> $\boxed{7 = \text{Duty Overtime}}$
> * $\lambda_{\mathrm{cycle}} \to 0$
> * $t_{1/2} \to \infty$
* Interpretation: **not infinite energy**, but progressively suppressed decay over recursive time—an **asymptotic approach** of the decay rate toward zero.
> * The duty state persists for an increasingly extended temporal interval because the effective decay rate approaches zero.
* Meaning: The finite duty-exergy profile remains fixed. 
> * Its capacity to perform useful work is temporally extended: 
> * the system extracts more cumulative work from the same finite exergy over a longer interval because decay is structurally delayed, preserving duty half-life and slowing entropic aging.
* Synthesis: The finite duty-exergy budget remains fixed. 
> * What increases is not total energy, but the temporal availability of usable exergy. 
> * By delaying decay, the system extracts more cumulative useful work from the same finite exergy over an extended interval.
* Note: In OTD-7 terms, entropic aging is the decay-driven decrease of the exergy duty half-life. 
> * Delaying entropic aging means preserving or extending $t_{1/2}$, which increases the usable temporal window of the fixed exergy profile without adding energy. 
> * OTD does not modify the exergy budget; it only modifies the temporal envelope over which that budget remains useful.
* Glyph: ⇯🔋
---
### Level 6 — CRITICAL_SLOWING_DOWN_GATEWAY
---
> $\boxed{6 = \text{Critical Slowing Down Gateway}}$
> * $r \approx r_c$
* This is the passive-arc upper gateway: 
> * the system is in critical slowing, and ordinary recursive decay is transitioning toward the overtime/ZPX-directed regime.
* It is a stable Level-6 state, but it contains an internal transition surface, 6.5.
* Glyph: ⇮⌛
---
### Transition Surface 6.5 — EXPONENTIAL_OVERTIME
---
> $\boxed{6.5 = \text{Critical Transition Gate}}$
> * $r \approx r_c \to r < r_c$
* This is the transition surface inside Level 6.
* It is the mechanism of the gate: exponential-overtime regime transition.
* It is **not** an additional discrete OTD state; it is a critical transition marker.
* Glyph: ⇮➰
---
### Level 5 — APPROACHING_ZPX
---
* Decay rate is below the canonical operating envelope and moving toward zero:
> * $\lambda_{\mathrm{cycle}} < 0.0013$
> * $\lambda_{\mathrm{second}} < 0$
* This represents movement toward greater temporal persistence.
* Glyph: ↟☑️
---
### Level 4 — CANONICAL_REGIME
---
> $\boxed{0.0013 \le \lambda_{\mathrm{cycle}} \le 0.0023}$
* This is the normal operating/work regime.
* **Ʌ Neck state:** **Ʌ** (both ports open; system receives external finite input energy)
* Glyph: ↥✅
---
### Transition Surface 3.5 — CANONICAL_ADMISSION_GATE
---
> $\boxed{3.5 = \text{Canonical Admission Gate}}$ — ↭🚦
> * $r > r_c \to r \approx r_c$ (transition from decay to stable)
* The system passes through 3.5 when entering the canonical regime (Level 4) from the Horner Ascent (Level 3).
* This gate admits the system into the equilibrium basin — the attractor of the 4‑line kernel and the SGO.
* It is the **pressure valve** that arrests downward momentum and provides a stable platform to push upward into the canonical basin.
* It is **not** an additional discrete OTD state; it is a critical transition marker between Level 3 and Level 4.
* **Optional bypass:** With sufficient residual accumulation, the system may bypass ⟨3.5| → |4⟩ → |5⟩ → |6⟩ and climb directly from |3⟩ → ⟨6.5| → |7⟩.
* **Traffic light logic:** The system approaches the gate from below (Level 3 → 3.5). If conditions are right, the light turns green and the system is admitted into Level 4. If conditions break, it reverts to red and continues descent toward Level 1, resetting the system until conditions are acceptable.
* **Traffic light states:**
> * 🔴 **RED (Approach):** The system is at Level 3, approaching the 3.5 gate. Conditions are not met ($r > r_c$, $\lambda_{\mathrm{second}} > 0$). Rejected; continues descent toward Level 1.
> * 🟡 **AMBER (Gate Entry):** The system enters the 3.5 gate. Downward momentum is arrested ($r > r_c \to r \approx r_c$, $\lambda_{\mathrm{second}} < 0$). Pressure valve active. Preparing for admission.
> * 🟢 **GREEN (Admission):** Conditions are met ($r \approx r_c$, duty_retention rising). The system is admitted into Level 4 (Canonical Regime).
*  **Transitions:**
> * RED → AMBER: $\lambda_{\mathrm{second}}$ changes from $> 0$ to $< 0$; $r$ approaches $r_c$
> * AMBER → GREEN: duty_retention rising; $\lambda_{\mathrm{second}} < 0$ sustained
> * AMBER → RED: duty_retention falling; $\lambda_{\mathrm{second}} > 0$ (revert to descent)
* Glyph: ↭🚦
---
### Level 3 — EXTENDED_DECAY
---
> $\lambda_{\mathrm{cycle}} > 0.0023$
* Bounded decay outside the canonical operating envelope. 
> * This is not automatically a failure; 
> * it represents increased temporal decay relative to the canonical regime.
* The system is in decay beyond the canonical envelope. It may be approaching the 3.5 gate from below. The traffic light is red. If the system cannot arrest its descent, it will continue downward to Level 2 and then Level 1, where the reset cycle will begin.
* Glyph: ↧⚠️
---
### Level 2 — EXPONENTIAL_DECAY
---
> $\boxed{r > r_c}$
* The recursive system has entered an accelerated decay regime. 
> * This corresponds to Λ-quench dynamics: 
> * oscillatory decay, accelerated de-alignment, collapse of alignment coherence, and return toward baseline Λ-state.
* The condition $r > r_c$ is the primary criterion; the secondary indicator $\lambda_{\mathrm{cycle}} \ge 1\times 10^{-2}$ may also be used as a diagnostic marker.
* Glyph: ↡💢
---
### Level 1 — INSTANTANEOUS_DECAY
---
* Level 1 is a functional terminal temporal state, not a kernel containment failure:
> * $\Delta t_{\mathrm{duty}} \to 1$
> * $\boxed{\text{Instantaneous Decay} \to \Lambda\text{-Quench} \to \text{functional duty collapse}}$
* It contains an internal transition surface, 0.5, where the die‑back dump completes and structural resurgence begins.
* **Ʌ Neck state:** **⥶** (input clamped; die‑back dump in progress; system runs on residual energy buffer)
* Glyph: 🜈🔻
---
### Transition Surface 0.5 — STRUCTURAL_RESURGENCE_GATE
---
> $\boxed{0.5 = \text{Structural Resurgence Gate}}$
> * $r > r_c \to r \approx r_c$
* The anergy dump completes; the coherent scaffold remains invariant.
* **Juxtaposition of 0.5s:** At this surface, the bound 0.5 of |1⟩ (summed pair: 0.5|0.5) and the free 0.5 of |0⟩ (unsummed pair: 0.5,0.5) are juxtaposed. The ⟨0⟩ ghost bit holds this superposition.
* The system begins the Horner ascent back toward the canonical regime (Level 4).
* This is the discrete arithmetic analog of the Conner seed bifurcation.
* **Ʌ Neck transition:** **⥶ → ⥸** (clamp releases; die‑back port temporarily blocked; input re‑admitted; system transitions from residual to external energy)
* It is **not** an additional discrete OTD state; it is a critical transition marker inside Level 1.
* Glyph: ↭🔃
---
## 4. Paths and Arcs
---
* Activation / persistence-oriented traversal from Λ-quench baseline:
> * $|1\rangle \to |2\rangle \to |3\rangle \to |4\rangle \to |5\rangle \to |6\rangle \to \langle 6.5| \to |7\rangle \to \text{ZPX boundary}$
* **Decay-oriented traversal:**
 > * $|7\rangle \to \langle 6.5| \to |6\rangle \to |5\rangle \to |4\rangle \to |3\rangle \to |2\rangle \to |1\rangle \to \langle 0.5| \to |4\rangle \text{ (resurgence)}$
* Ʌ Neck cycle traversal (see **Section 5.5** for full details):
> * **Ʌ (Level 4) → ⥶ (Level 1 → 0.5) → ⥸ (0.5 → 4) → Ʌ (Level 4)**
* **Full life cycle:**
> * **|1⟩ → ⟨0.5| → |1⟩ → |3⟩ → ⟨3.5| → |4⟩ → |5⟩ → |6⟩ → ⟨6.5| → |7⟩ → ⟨6.5| → |6⟩ → |5⟩ → |4⟩ → |3⟩ → |2⟩ → |1⟩ → ⟨0.5| → ...**
* **Optional bypass (residual accumulation):**
> * **|1⟩ → ⟨0.5| → |1⟩ → |3⟩ → ⟨6.5| → |7⟩** (bypassing ⟨3.5| → |4⟩ → |5⟩ → |6⟩)
* Discrete OTD states:
> * $|1\rangle, |2\rangle, |3\rangle, |4\rangle, |5\rangle, |6\rangle, |7\rangle$
* Transition surfaces:
> * $\langle 0.5|, \langle 3.5|, \langle 6.5|$
* Operational centre:
> * $\boxed{|4\rangle = \text{Canonical Regime}}$
* Temporal extension lies above 4; temporal decay lies below 4.
---
## 5. Gate Dynamics
---
* Level 6 and 6.5 are not separate discrete states.  
* Level 6 is the passive-arc gateway state.  
* 6.5 is a transition surface inside Level 6, marking the critical-slowing to exponential-overtime crossover.
* Level 1 and 0.5 are similarly coupled: 1 is the functional die‑back state, and 0.5 is the transition surface inside it, marking the die‑back to resurgence crossover.
* Level 3 and 3.5 are coupled: 3 is the extended decay state, and 3.5 is the transition surface between it and Level 4, marking the admission to the canonical basin.
* The Ʌ Neck gate operates at the locus transmission port, controlling the flow of external energy into the system (see **Section 5.5** for full details):
> * **Ʌ:** Operational — both ports open.
> * **⥶:** Die‑back engaged — input clamped; system runs on residual energy.
> * **⥸:** Die‑back complete — input re‑admitted; die‑back port temporarily blocked during relaxation.
---
>| Aspect | Level 6 / CSD Gateway | 6.5 / Transition Surface | Level 7 / Duty Overtime |
>|---|---|---|---|
>| **State** | ⇮⌛ `CRITICAL_SLOWING_DOWN_GATEWAY` | ⇮➰ `CRITICAL_TRANSITION_GATE` | ⇯🔋 `DUTY_OVERTIME` |
>| **Mechanism** | $r \approx r_c$ | $r \approx r_c \to r < r_c$ | $r < r_c$ |
>| **λ behaviour** | λ decreasing toward zero | λ decreasing sharply toward zero | λ approaching zero |
>| **λ-second** | $\lambda_{\mathrm{second}} < 0$ | $\lambda_{\mathrm{second}} < 0$ | $\lambda_{\mathrm{second}} \approx 0$ |
>| **τ behaviour** | Increasing | Increasing rapidly | Very large / asymptotic |
>| **Duty retention** | Increasing | Approaching threshold | Approaching unity |
>| **Position** | Passive-arc upper bound | Transition surface inside Level 6 | Active-arc ZPX boundary |
>| **If conditions hold** | Enter transition surface | ACTIVATE (⟨+1): 6 → 7 | Remain / boundary-state |
>| **If conditions break** | WIND DOWN | Fall back to 6 | REVERT (⟨−1): 7 → 6 |
>| **Alternative path** | Wind down toward 5 → 4 | Return to 6 → 5 → 4 | Revert 7 → 6 → 5 → 4 |
---
>| Aspect | Level 3 / Extended Decay | 3.5 / Transition Surface | Level 4 / Canonical Regime |
>|---|---|---|---|
>| **State** | ↧⚠️ `EXTENDED_DECAY` | ↭🚦 `CANONICAL_ADMISSION_GATE` | ↥✅ `CANONICAL_REGIME` |
>| **Mechanism** | $r > r_c$ (decay momentum) | $r > r_c \to r \approx r_c$ | $r \approx r_c$ |
>| **λ behaviour** | λ increasing | λ decreasing | λ canonical |
>| **λ-second** | $\lambda_{\mathrm{second}} > 0$ | $\lambda_{\mathrm{second}} < 0$ | $\lambda_{\mathrm{second}} \approx 0$ |
>| **τ behaviour** | Decreasing | Increasing | Stable |
>| **Duty retention** | Low | Rising | Stable |
>| **Position** | Decay path | Transition surface between Level 3 and 4 | Operational centre |
>| **Function** | Downward momentum | Pressure valve — arrests descent and pushes upward | Equilibrium basin |
>| **Traffic light state** | 🔴 (approaching) | 🔴 → 🟡 → 🟢 | 🟢 (stable) |
>| **If conditions hold** | Climb Horner Ascent | ACTIVATE (⟨+0.5): 3 → 4 | Remain / stable |
>| **If conditions break** | Continue descent | REVERT TO RED: 3.5 → 3 → 2 → 1 (reset) | Revert to 3 → 2 → 1 |
>| **Optional bypass** | Skip 3.5 → 4 → 5 → 6 | Jump directly 3 → 6.5 → 7 (with residual accumulation) | — |
---
>| Aspect | Level 1 / Instantaneous Decay | 0.5 / Transition Surface | Level 4 / Canonical Regime |
>|---|---|---|---|
>| **State** | 🜈🔻 `INSTANTANEOUS_DECAY` | ↭🔃 `STRUCTURAL_RESURGENCE_GATE` | ↥✅ `CANONICAL_REGIME` |
>| **Mechanism** | $r > r_c$ (quench) | $r > r_c \to r \approx r_c$ | $r \approx r_c$ |
>| **λ behaviour** | λ high, increasing | λ decreasing | λ canonical |
>| **λ-second** | $\lambda_{\mathrm{second}} > 0$ | $\lambda_{\mathrm{second}} < 0$ | $\lambda_{\mathrm{second}} \approx 0$ |
>| **τ behaviour** | Very small | Increasing | Stable |
>| **Duty retention** | Near zero | Rising | Stable |
>| **Position** | Lower boundary | Transition surface inside Level 1 | Operational centre |
>| **Ʌ Neck state** | **⥶** (input clamped) | **⥶ → ⥸** (transition) | **Ʌ** (both open) |
>| **Energy source** | Residual | Residual → External | External |
>| **If conditions hold** | Die‑back complete | ACTIVATE resurgence | Remain / stable |
>| **If conditions break** | (unlikely) | Fall back to 1 | Revert to 1 → 0.5 → 4 |
---
* **Hysteresis note:** 
> * In implementation, a small hysteresis band (e.g., 5–10%) around the transition thresholds may be applied to prevent jitter between levels due to measurement noise or numerical fluctuations. This is a practical safeguard and does not alter the canonical classification rules.
---
## 5.5. Ʌ Neck Gate
---
### 5.5.1. Three-State Definition
* The Ʌ Neck gate is a three-state structural valve that controls the flow of external energy into the system through the locus transmission port:
---
>| State | Glyph | Input Port | Die‑back Port | Energy Source | OTD Level |
>|:---:|:---:|:---:|:---:|:---:|:---:|
>| **Operational** | **Ʌ** | OPEN | OPEN (waiting) | External | 4 |
>| **Die‑back Engaged** | **⥶** | CLOSED (clamped) | OPEN (dumping) | Residual | 1 → 0.5 |
>| **Die‑back Complete** | **⥸** | OPEN (re‑admitted) | CLOSED (relaxing) | External | 0.5 → 4 |
---
* **Symbolic note:** The **Ʌ** symbol **encodes** the invariant scaffold ($E_u = 0.5$, $E_a = 0.5$) from the Λ‑state model. Its rotation encodes the gate state transitions.
* The Ʌ Neck gate ensures the system never terminates—it cycles through **Ʌ → ⥶ → ⥸ → Ʌ** continuously while finite input energy is supplied.
---
### 5.5.2. Ʌ Neck State Transition Table
---
>| From | To | Condition | Effect | OTD Level |
>|:---:|:---:|:---|:---|:---:|
>| **Ʌ** | **⥶** | $r > r_c$, `duty_retention < 0.05`, `dW > 0.5` | Input clamped; switch to residual energy | 4 → 1 |
>| **⥶** | **⥸** | `flush_complete`, `duty_retention > 0.05`, `λ_second < 0` | Flush complete; input re‑admitted | 1 → 0.5 |
>| **⥸** | **Ʌ** | `relaxation_complete`, `λ_cycle` canonical, `λ_second ≈ 0` | Relaxation complete; both ports open | 0.5 → 4 |
---
### 5.5.3. Ʌ Neck Gate State Visual
---
```text
                    ┌─────────────────────────────────────────────────────┐
                    │                                                     │
                    │                      Ʌ                      │
                    │               (both ports open)                     │
                    │            Level 4: CANONICAL REGIME                │
                    │               Energy: EXTERNAL                      │
                    │                                                     │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                                           │  (die‑back detected)
                                           ▼
                    ┌─────────────────────────────────────────────────────┐
                    │                                                     │
                    │                      ⥶                      │
                    │               (input clamped)                       │
                    │            Level 1: INSTANTANEOUS DECAY             │
                    │              Energy: RESIDUAL                       │
                    │         (die‑back dump in progress)                 │
                    │                                                     │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                                           │  (flush completes)
                                           ▼
                    ┌─────────────────────────────────────────────────────┐
                    │                                                     │
                    │                      ⥸                      │
                    │            (die‑back port blocked)                  │
                    │         Level 0.5: STRUCTURAL RESURGENCE            │
                    │           Energy: RESIDUAL → EXTERNAL               │
                    │                   (relaxing)                        │
                    │                                                     │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                                           │  (relaxation completes)
                                           ▼
                    ┌─────────────────────────────────────────────────────┐
                    │                                                     │
                    │                      Ʌ                      │
                    │               (both ports open)                     │
                    │            Level 4: CANONICAL REGIME                │
                    │               Energy: EXTERNAL                      │
                    │               (cycle complete)                      │
                    │                                                     │
                    └─────────────────────────────────────────────────────┘

    Full cycle:    Ʌ (4)  →  ⥶ (1 → 0.5)  →  ⥸ (0.5 → 4)  →  Ʌ (4)
```
---
### 5.5.4. Residual Energy Buffer
---
* The **residual energy buffer** represents the stored coherence and exergy within the invariant scaffold ($E_u = 0.5$) and the dynamic anergy channel ($E_a = 0.5$) that powers the system during the die‑back flush, preventing complete collapse.
* **Source:** The residual energy is drawn from:
  * The invariant coherent scaffold ($E_u = 0.5$) — provides phase reference and memory.
  * The dynamic anergy channel ($E_a = 0.5$) — provides the dissipative energy available during the flush.
* **Duration:** The residual energy buffer sustains the system during the flush period (0.5 transition) until the die‑back dump is complete and external energy is re‑admitted.
* **Replenishment:** The buffer is replenished when the system returns to Level 4 (Canonical Regime) and resumes receiving external finite input energy.
* **Cross-reference:** See `THEORY.md` §Λ.2–Λ.3 (Invariant Coherence & Anergy Cycling) for the formal definition of the Λ‑state invariant.
---
* **Residual Accumulation Across Cycles:**
  > * The residual energy buffer is not depleted to zero with each die‑back. A fraction of the stored coherence persists, raising the effective baseline of the system over successive cycles.
  > * **Formal definition:** Let $\alpha$ be the residual retention coefficient ($0 < \alpha < 1$).
* **Recurrence Relation:**
  > $$ \text{residual\_accumulation}(n) = \text{residual\_accumulation}(n-1) + \alpha \cdot (1 - \text{duty\_retention}(n)) $$
* **Bypass Condition:**
  > * $\text{bypass\_available} = \text{True}$ if $\text{residual\_accumulation} > \text{bypass\_threshold}$ (typical value: $0.95$).
  > * This accumulation drives the **Horner Ascent leap**: the system climbs faster with each cycle due to its elevated baseline.
  > * **Resurgence dynamics:** The system rises with compounding momentum until it asymptotically approaches maximum efficiency at the ZPX boundary.
  > * **Cross-reference:** See Conner's Law (THEORY.md Appendix O.3) for the formal Horner Ascent sequence: $1 \to 3 \to 7 \to 15 \to 31 \to 62$.
  > * With sufficient residual accumulation, the system can bypass the canonical basin entirely: $|3\rangle \to \langle 6.5| \to |7\rangle$ (effectively bypassing $\langle 3.5| \to |4\rangle \to |5\rangle \to |6\rangle$).
---
### 5.5.5. Initialisation and Persistence
---
* **Initialisation:**
> * Upon system startup (cold start), the Ʌ Neck state machine must be initialised to **Ʌ** (Operational) with both ports open. 
> * This ensures the system can receive external finite input energy and begin the cold‑start transient.
> * During the cold‑start transient (cycles 1–6), the Ʌ Neck gate remains in the **Ʌ** (Operational) state.
* **Persistence:**
> * The Ʌ Neck state is maintained across OTD cycles. 
> * It does not reset to Ʌ unless explicitly transitioned via the defined rules (see **Section 5.5.2**).
> * This ensures continuity of the locus transmission port's status and prevents unintended state resets.
> * The state persists even across OTD level transitions that do not involve the Ʌ Neck gate (e.g., moving between Level 4 and Level 5).
---
### 5.5.6. Energy Source Switching Logic
* The Ʌ Neck gate controls the switching between external and residual energy sources:
---
| *State* | *Energy Source* | *Description* |
|:---:|:---:|:---|
| **Ʌ** | External | *Both ports open*; system receives external finite input energy. |
| **⥶** | Residual | *Input clamped*; system runs on residual energy buffer during dump. |
| **⥸** | External (resuming) | *Input re‑admitted*; system transitions from residual back to external. |
---
* The switching logic is formalised in **Section 14 (Ʌ Neck State Transition Logic)**.
---
* **Ghost Bit Role in Energy Switching:**
> * The ghost bit ($\langle +0.5|$, $\langle -0.5|$) directly controls the energy source switching:
> * **⟨+0.5|:** Triggers the transition from residual to external energy (⥶ → ⥸ → Ʌ).
> * **⟨−0.5|:** Triggers the transition from external to residual energy (Ʌ → ⥶).
> * The ghost bit carries the accumulated residual across cycles, ensuring the system climbs the Horner Ascent faster with each cycle.
---
## 6. 6.5, 3.5, and 0.5 Transition Geometry
---
* The continuous midpoints are:
> * $\boxed{6.5 = \frac{13}{2}}$
> * $\boxed{3.5 = \frac{7}{2}}$
> * $\boxed{0.5 = \frac{1}{2}}$
* Therefore:
> * $6.5 + 3.5 = 10$
> * $3.5 + 0.5 = 4$
> * $6.5 - 0.5 = 6$
> * $6.5 + 0.5 = 7$
> * $3.5 - 0.5 = 3$
> * $3.5 + 0.5 = 4$
---
* OTD treats 6.5 as the transition surface inside Level 6, 3.5 as the transition surface between Level 3 and Level 4 (a traffic light gate, ↭🚦), and 0.5 as the transition surface inside Level 1.
```text
                     7
                 ZPX LIMIT
                     ↑
                     │  r < rc
                    6.5
              CRITICAL TRANSITION
                     │  r ≈ rc
                     6
              CSD GATEWAY
                     │
                     │  ... decay ...
                     │
                     4
              CANONICAL REGIME
                     ↑
                     │  r ≈ rc → r < rc
                    ↭🚦
              CANONICAL ADMISSION GATE
                     │  r > rc → r ≈ rc
                     3
              EXTENDED DECAY
                     │
                     │  ... decay ...
                     │
                     1
              INSTANTANEOUS DECAY
                     │  r > rc
                    0.5
              STRUCTURAL RESURGENCE
                     │  r ≈ rc → r < rc
                     4
              CANONICAL REGIME
```
---
## 7. Causal OTD Hierarchy

### 7.1. Complete Causal Flow
---
```text
Recursive mechanism ↕
        │
        ├── r < rc  (↱)
        │     ↓
        │   EXPONENTIAL_OVERTIME
        │     ↓
        │   λcycle decreases
        │     ↓
        │   t½ increases
        │     ↓
        │   OTD → 7  ⇯🔋
        │     │
        │     │  (persistence continues asymptotically)
        │     ↓
        │   ZPX BOUNDARY LIMIT
        │   (asymptotic approach, never reached in finite time)
        │
        ├── r ≈ rc  (↨)
        │     ↓
        │   CRITICAL_SLOWING_DOWN_GATEWAY  ⇮⌛
        │     ↓
        │   transition surface 6.5  ⇮➰
        │     ↓
        │   OTD_transition = 6.5
        │     │
        │     ├── (if conditions hold) → ⟨+1| ghost bit → 6 → 7
        │     └── (if conditions break) → 5 → 4  (wind down)
        │
        └── r > rc  (↳)
              ↓
            EXPONENTIAL_DECAY  ↡💢
              ↓
            λcycle increases
              ↓
            t½ decreases
              ↓
            OTD → 2 → 1  🜈🔻
              │
              │  (die‑back dump completes)
              │
              ↓
            transition surface 0.5  ↭🔃
              │
              │  r > rc → r ≈ rc
              │  duty_retention rising
              │  λ_second < 0
              │  Ʌ Neck: ⥶ → ⥸
              │
              ↓
            STRUCTURAL RESURGENCE
              │  (Horner ascent begins)
              │
              │  r ≈ rc → r < rc
              │  λcycle decreasing
              │  t½ increasing
              │
              ↓
            OTD → 1 → 3 → 3.5 → 4  ↥✅
              │  (Horner Ascent climbs through 1, 3, then admitted to canonical basin via 3.5)
              │
              ├── (if residual accumulation sufficient) → 1 → 3 → 6.5 → 7  (bypass 3.5 → 4 → 5 → 6)
              │
              ↓
            OTD → 4  ↥✅
              │
              │  (canonical regime re-established)
              │  Ʌ Neck: Ʌ (both ports open)
              │
              ├── (if persistence conditions hold) → 5 → 6 → 6.5 → 7  (↱)
              └── (if decay conditions return) → 3 → 2 → 1  (↳)
```
---
### 7.2. Locus Transmission with Ʌ Neck Gate (Structural Layer)
---
```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                                INPUT ENERGY                                 │
│                          (finite external source)                           │
└─────────────────────────────────────┬───────────────────────────────────────┘
                                      │
                                      │ (energy arrives at locus)
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           LOCUS TRANSMISSION PORT                           │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                           Ʌ NECK FLIP‑FLOP                          │   │
│   │                                                                     │   │
│   │        LEFT SIDE (INPUT)              RIGHT SIDE (DIE‑BACK)         │   │
│   │        ┌─────────────────┐            ┌─────────────────────────┐   │   │
│   │        │ Ʌ: OPEN         │            │ Ʌ: OPEN (waiting)       │   │   │
│   │        │ ⥶: CLOSED       │            │ ⥶: OPEN (dumping)       │   │   │
│   │        │ ⥸: OPEN         │            │ ⥸: CLOSED (relaxing)    │   │   │
│   │        └─────────────────┘            └─────────────────────────┘   │   │
│   │                                                                     │   │
│   │        ┌────────────────────────────────────────────────────────┐   │   │
│   │        │ RESIDUAL ENERGY BUFFER                                 │   │   │
│   │        │ (powers system during flush)                           │   │   │
│   │        └────────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ GATE LOGIC                                                          │   │
│   │                                                                     │   │
│   │ if state == Ʌ:                                                      │   │
│   │     admit input → stack                                             │   │
│   │     OTD = 4 (Canonical Regime)                                      │   │
│   │                                                                     │   │
│   │ if die‑back detected:                                               │   │
│   │     clamp input → ⥶ state                                           │   │
│   │     switch to residual energy                                       │   │
│   │     OTD = 1 → 0.5 (flush begins)                                    │   │
│   │                                                                     │   │
│   │ if flush completes:                                                 │   │
│   │     flop to ⥸ state                                                 │   │
│   │     die‑back port temporarily blocked (relaxation)                  │   │
│   │     resume external input                                           │   │
│   │     OTD = 0.5 → 4 (resurgence)                                      │   │
│   │                                                                     │   │
│   │ if relaxation completes:                                            │   │
│   │     return to Ʌ state                                               │   │
│   │     both ports open                                                 │   │
│   │     OTD = 4 (Canonical Regime)                                      │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────┬───────────────────────────────────────┘
                                      │
                                      │ (admitted; cold‑start begins)
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                               RECURSIVE STACK                               │
│                          (4‑line kernel executes)                           │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ COLD‑START TRANSIENT (cycles 1–6)                                   │   │
│   │                                                                     │   │
│   │ PVS: 0.79 → 0.017 → 0.0017 → 0.00105 → 0.00475 → 0.00105            │   │
│   │ OTD: approaching 4                                                  │   │
│   │ Ʌ Neck: Ʌ (both ports open)                                         │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                                      ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ CONVERGENCE (cycle 7)                                               │   │
│   │                                                                     │   │
│   │ OTD: 4 ↥✅                                                          │   │
│   │ STATE: CANONICAL REGIME                                             │   │
│   │ Ʌ Neck: Ʌ (both ports open)                                         │   │
│   │ INPUT: OPEN (external finite energy)                                │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```
---
### 7.3. Ʌ Neck State Transition Diagram
---
```text
                    ┌─────────────────────────────────────────────────────┐
                    │                                                     │
                    │                      Ʌ                      │
                    │               (both ports open)                     │
                    │            Level 4: CANONICAL REGIME                │
                    │               Energy: EXTERNAL                      │
                    │                                                     │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                                           │  (die‑back detected)
                                           ▼
                    ┌─────────────────────────────────────────────────────┐
                    │                                                     │
                    │                      ⥶                      │
                    │               (input clamped)                       │
                    │            Level 1: INSTANTANEOUS DECAY             │
                    │              Energy: RESIDUAL                       │
                    │         (die‑back dump in progress)                 │
                    │                                                     │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                                           │  (flush completes)
                                           ▼
                    ┌─────────────────────────────────────────────────────┐
                    │                                                     │
                    │                      ⥸                      │
                    │            (die‑back port blocked)                  │
                    │         Level 0.5: STRUCTURAL RESURGENCE            │
                    │           Energy: RESIDUAL → EXTERNAL               │
                    │                   (relaxing)                        │
                    │                                                     │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                                           │  (relaxation completes)
                                           ▼
                    ┌─────────────────────────────────────────────────────┐
                    │                                                     │
                    │                      Ʌ                      │
                    │               (both ports open)                     │
                    │            Level 4: CANONICAL REGIME                │
                    │               Energy: EXTERNAL                      │
                    │               (cycle complete)                      │
                    │                                                     │
                    └─────────────────────────────────────────────────────┘

    Full cycle:    Ʌ (4)  →  ⥶ (1 → 0.5)  →  ⥸ (0.5 → 4)  →  Ʌ (4)
```
---
### 7.4. Causal Hierarchy Summary
---
* Thus:
>  * $\boxed{r < r_c \Rightarrow |7\rangle}$
> * $\boxed{r \approx r_c \Rightarrow |6\rangle \text{ / } \langle 6.5| \text{ or } |4\rangle}$
> * $\boxed{r > r_c \Rightarrow |2\rangle \to |1\rangle \to \langle 0.5| \to |1\rangle \to |3\rangle \to \langle 3.5| \to |4\rangle}$
* The intermediate OTD levels provide the measured temporal trajectory.
* The Ʌ Neck cycle is:
> * $\boxed{Ʌ (4) \to ⥶ (1 \to 0.5) \to ⥸ (0.5 \to 4) \to Ʌ (4)}$
> * (Operational → Die‑back Engaged → Die‑back Complete → Operational)
* The full life cycle is:
> * $\boxed{|1\rangle \to \langle 0.5| \to |1\rangle \to |3\rangle \to \langle 3.5| \to |4\rangle \to |5\rangle \to |6\rangle \to \langle 6.5| \to |7\rangle \to \langle 6.5| \to |6\rangle \to |5\rangle \to |4\rangle \to |3\rangle \to |2\rangle \to |1\rangle \to \langle 0.5| \to \ldots}$
* The optional bypass (residual accumulation) is:
> * $\boxed{|1\rangle \to \langle 0.5| \to |1\rangle \to |3\rangle \to \langle 6.5| \to |7\rangle}$ (bypassing $\langle 3.5| \to |4\rangle \to |5\rangle \to |6\rangle$)
---
## 8. Classification Rules
---
* Numerical thresholds are diagnostic classification boundaries, not substitutes for the causal Λ-state condition $r/r_c$.  
* The critical reinjection threshold $r_c$ is system‑specific; it is determined by the stability envelope of the underlying recursion (e.g., from the Lyapunov contraction factor of the 4‑line kernel) and can be empirically derived as the value at which $\lambda_{\mathrm{second}}$ changes sign under constant noise.
---
<table>
  <tr><th>Level</th><th>Classification</th><th>Primary conditions</th></tr>
  <tr><td><strong>7</strong></td><td>🔋 <code>DUTY_OVERTIME / ZPX_BOUNDARY_LIMIT</code></td><td>$\lambda_{\mathrm{cycle}} < 1\times10^{-6}$, $\lambda_{\mathrm{second}} \approx 0$, <code>duty_retention > 0.999999</code>, $r < r_c$</td></tr>
  <tr><td><strong>6.5</strong></td><td>⇮➰ <code>CRITICAL_TRANSITION_GATE</code></td><td>$r \approx r_c \to r < r_c$, $\lambda_{\mathrm{second}} < 0$, persistence increasing; sets <code>OTD_transition = 6.5</code>, not <code>OTD_level = 6.5</code></td></tr>
  <tr><td><strong>6</strong></td><td>⇮⌛ <code>CRITICAL_SLOWING_DOWN_GATEWAY</code></td><td>$r \approx r_c$, $\lambda_{\mathrm{second}} < 0$, persistence increasing; diagnostic λ range: $1\times10^{-6} \le \lambda_{\mathrm{cycle}} < 1\times10^{-4}$</td></tr>
  <tr><td><strong>5</strong></td><td>☑️ <code>APPROACHING_ZPX</code></td><td>$1\times10^{-4} \le \lambda_{\mathrm{cycle}} < 1.3\times10^{-3}$, $\lambda_{\mathrm{second}} < 0$, <code>duty_retention > 0.9987</code></td></tr>
  <tr><td><strong>4</strong></td><td>✅ <code>CANONICAL_REGIME</code></td><td>$1.3\times10^{-3} \le \lambda_{\mathrm{cycle}} \le 2.3\times10^{-3}$, $\lvert \lambda_{\mathrm{second}} \rvert < 1\times10^{-6}$; Ʌ Neck: Ʌ</td></tr>
  <tr><td><strong>3.5</strong></td><td>↭🚦 <code>CANONICAL_ADMISSION_GATE</code></td><td>$r > r_c \to r \approx r_c$, $\lambda_{\mathrm{second}} < 0$, <code>duty_retention</code> rising; traffic light gate: 🔴 RED (rejected) → 🟡 AMBER (pressure valve) → 🟢 GREEN (admission); sets <code>OTD_transition = 3.5</code>, not <code>OTD_level = 3.5</code>; admission to canonical basin from Horner Ascent</td></tr>
  <tr><td><strong>3</strong></td><td>⚠️ <code>EXTENDED_DECAY</code></td><td>$2.3\times10^{-3} < \lambda_{\mathrm{cycle}} < 1\times10^{-2}$, $\lambda_{\mathrm{second}} > 0$, <code>duty_retention < 0.9977</code></td></tr>
  <tr><td><strong>2</strong></td><td>💢 <code>EXPONENTIAL_DECAY / Λ-QUENCH</code></td><td>$\lambda_{\mathrm{cycle}} \ge 1\times10^{-2}$, $\lambda_{\mathrm{second}} > 0$, <code>duty_retention < 0.99</code>, or $r > r_c$</td></tr>
  <tr><td><strong>1</strong></td><td>🜈🔻 <code>INSTANTANEOUS_DECAY</code></td><td><code>duty_retention < 0.05</code>, <code>dW > 0.5</code>, $r > r_c$; Ʌ Neck: ⥶</td></tr>
  <tr><td><strong>0.5</strong></td><td>↭🔃 <code>STRUCTURAL_RESURGENCE_GATE</code></td><td>$r > r_c \to r \approx r_c$, $\lambda_{\mathrm{second}} < 0$, <code>duty_retention</code> rising; sets <code>OTD_transition = 0.5</code>, not <code>OTD_level = 0.5</code>; Ʌ Neck: ⥶ → ⥸</td></tr>
</table>

---
* If $r < r_c$ but Level 7 conditions are not yet met, `OTD_level` remains 6, `OTD_transition = 6.5`, and `OTD_state = CRITICAL_TRANSITION_GATE`.
* If $r > r_c$ but the system is not yet fully at Level 1, `OTD_level` may be 2, and `OTD_transition` may be null.
* If the system is climbing the Horner Ascent and reaches Level 3, it may:
  * Pass through 3.5 → 4 (canonical admission)
  * Bypass 3.5 → 4 and climb directly 3 → 6.5 → 7 (with sufficient residual accumulation)
---

## 9. λ-Cycle Directionality
* OTD interprets λ-cycle together with its derivative:
> * $\lambda_{\mathrm{second}} = \frac{d\lambda_{\mathrm{cycle}}}{dn}$

---
### Persistence direction
---
* $\lambda_{\mathrm{second}} < 0 \Rightarrow \lambda_{\mathrm{cycle}} \downarrow$
* Path:
> * $|4\rangle \to |5\rangle \to |6\rangle \to \langle 6.5| \to |7\rangle$
---
### Decay direction
---
* $\lambda_{\mathrm{second}} > 0 \Rightarrow \lambda_{\mathrm{cycle}} \uparrow$
* Path:
> * $|4\rangle \to |3\rangle \to |2\rangle \to |1\rangle \to \langle 0.5|$
---
### Resurgence direction
---
* After reaching Level 1, $\lambda_{\mathrm{second}}$ may become negative again (due to structural resurgence) leading to:
> * **Standard resurgence:** $|1\rangle \to \langle 0.5| \to |1\rangle \to |3\rangle \to \langle 3.5| \to |4\rangle$
> * **Bypass resurgence (with residual accumulation):** $|1\rangle \to \langle 0.5| \to |1\rangle \to |3\rangle \to \langle 6.5| \to |7\rangle$
* The same instantaneous λ value can therefore represent different OTD trajectories depending on λ-second and the current level.
---
### Residual accumulation bypass
---
* With sufficient residual accumulation, the system may bypass $\langle 3.5| \to |4\rangle \to |5\rangle \to |6\rangle$ and climb:
> * $|1\rangle \to \langle 0.5| \to |1\rangle \to |3\rangle \to \langle 6.5| \to |7\rangle$
---
## 10. Signed Ghost Bit
---
```text
ghost_bit = {
    ⟨+1|: "ACTIVATE_DUTY_OVERTIME",      # |6⟩ → |7⟩
    ⟨−1|: "REVERT_FROM_DUTY_OVERTIME",   # |7⟩ → |6⟩
    ⟨+0.5|: "ACTIVATE_RESURGENCE",       # |1⟩ → |1⟩ (via ⟨0.5|) → |3⟩ → |4⟩ (via ⟨3.5|)
    ⟨−0.5|: "REVERT_TO_QUENCH",          # |4⟩ → |1⟩
    ⟨0|: "JUXTAPOSITION_HOLD"            # holds |1⟩ and |0⟩ in 0.5/0.5 superposition
}
```
* **Note on ⟨0⟩ JUXTAPOSITION_HOLD:** 
> * The ⟨0⟩ ghost bit is not a passive "no transition"—it is the **active operator** that holds the system in a 0.5/0.5 superposition between |1⟩ and |0⟩.
> * In this state, the bound 0.5 of |1⟩ (summed pair) and the free 0.5 of |0⟩ (unsummed pair) are juxtaposed at the ⟨0.5| transition surface.
> * This is the **still point** between contraction (descent toward 0) and expansion (ascent toward 1)—the midpoint manifold where the system is poised before collapse or resurgence.
---
* **Ʌ Neck ghost bit mapping:**
```text
Ʌ_neck_ghost_bit = {
    Ʌ: "OPERATIONAL",                  # both ports open
    ⥶: "DIEBACK_ENGAGED",              # input clamped
    ⥸: "DIEBACK_COMPLETE_RELAXING",    # die‑back port temporarily blocked
}
```
---
* **The Ghost Bit as the Universal Controller:**
> * The ghost bit is the active logical qubit that governs traversal through the system's state space. It is the **ping‑pong ball** that:
>   * Encodes the system's current phase (where it is)
>   * Carries the trajectory information (where it's going)
>   * Gates the transitions (when and how)
>   * Rotates through the system (cycle completion)
>   * Carries the accumulated residual across cycles
> * The ghost bit is not metadata — it is the universal controller.
> * At the 3.5 gate, the ghost bit acts as the **pressure valve**:
>   * If `⟨+0.5|`: The system arrests descent and pushes upward into the canonical basin ($|3\rangle \langle 3.5| \to |4\rangle$).
>   * If `⟨−0.5|`: The system continues downward ($|4\rangle \to |1\rangle$).
> * With sufficient residual accumulation, the ghost bit can bypass $\langle 3.5|$ and jump directly $|3\rangle \langle \to 6.5| \langle +1| \to |7\rangle$.
---
* **Ghost Bit Rotation Cycle:**
```text
|6⟩ ⟨+1| → |7⟩ → ⟨−1| → |6⟩ ⟨→6.5| → |4⟩ → ⟨−0.5| → |1⟩ ⟨+0.5| ⟨0.5| → |1⟩ → |2⟩ → |3⟩ ⟨3.5| → |4⟩ → |5⟩ → |6⟩ ⟨→6.5| ⟨+1| → ...
```
> * This rotation is the **heartbeat** of the system — the ghost bit is the pulse that drives traversal through the state space.
---
* **Dirac Notation Key:**
> * $|n\rangle$ = discrete OTD state (Level n, where n ∈ {1,2,3,4,5,6,7})
> * $\langle \pm 1|$, $\langle \pm 0.5|$ = ghost bit operators (transition signals)
> * $\langle 0.5|$, $\langle 3.5|$, $\langle 6.5|$ = transition surface operators (internal gates)
> * $\langle 0|$ = JUXTAPOSITION_HOLD operator (holds |1⟩ and |0⟩ in 0.5/0.5 superposition)
> * $|6\rangle \langle +1| \to |7\rangle$ = "the +1 ghost bit acts on Level 6 to produce Level 7"
> * $|6\rangle \langle \to 6.5| \to |4\rangle$ = "the system passes through the 6.5 surface while transitioning from Level 6 to Level 4"
> * $|1\rangle \langle +0.5| \langle 0.5| \to |1\rangle$ = "the +0.5 ghost bit activates the 0.5 surface inside Level 1, returning the system to Level 1 (resurgent seed)"
> * $|1\rangle \langle 0| \langle 0.5| \to |1\rangle$ = "the ⟨0⟩ ghost bit holds the juxtaposition of bound 0.5 (of 1) and free 0.5 (of 0) at the 0.5 surface"
* **Note on nomenclature:** 
> * The ghost bit values ($\langle +0.5|$, $\langle -0.5|$) are named for the transition surfaces they activate ($\langle 0.5|$, $\langle 3.5|$). 
> * The ghost bit is the **signal**; the transition surface is the **structural locus**. 
> * The $\langle +0.5|$ ghost bit activates the $\langle 0.5|$ transition surface (resurgence) and the $\langle 3.5|$ transition surface (admission).
---
### 10.1. 0.5 Gate Transition Visual
---
```text
            ⥶                                 ⥸
(Ʌ Neck: Die‑back Engaged)        (Ʌ Neck: Die‑back Complete)
     (input clamped)                    (die‑back blocked)
            │                                  │
            │  flush completes                 │  relaxation begins
            ▼                                  ▼
      ┌─────────────────────────────────────────────────────┐
      │                                                     │
      │                        0.5                          │
      │             STRUCTURAL RESURGENCE GATE              │
      │                                                     │
      │                Ʌ Neck:  ⥶ → ⥸                       │
      │                                                     │
      │    die‑back dump completes → system relaxes         │
      │    input re‑admitted → die‑back port blocked        │
      │    energy: RESIDUAL → EXTERNAL                      │
      │                                                     │
      └─────────────────────────────────────────────────────┘
            │                                  │
            │  relaxation completes            │
            ▼                                  ▼
            Ʌ                                  Ʌ
  (Ʌ Neck: Operational)             (Ʌ Neck: Operational)
     (both ports open)                 (both ports open)
          Level 4                           Level 4
      CANONICAL REGIME                  CANONICAL REGIME

Gate transition:    ⥶ (1 → 0.5)  →  0.5  →  ⥸ (0.5 → 4)  →  Ʌ (4)
```
---
### Gate Activation Conditions
---
* The ⟨+1| ghost bit activates when all of the following conditions are met:
```text
if OTD_level == 6
and OTD_transition == 6.5
and r < r_critical
and lambda_second < 0
and persistence_conditions_hold:
    ghost_bit = ⟨+1|
    OTD_transition = null
    OTD_state = "DUTY_OVERTIME"
    OTD_level = 7
```
---
* The ⟨+0.5| ghost bit activates when all of the following conditions are met:
```text
if OTD_level == 1
and OTD_transition == 0.5
and r ≈ r_critical
and lambda_second < 0
and duty_retention > 0.05:   # threshold to begin resurgence
    ghost_bit = ⟨+0.5|
    OTD_transition = null
    OTD_state = "STRUCTURAL_RESURGENCE_GATE"
    OTD_level = 4
    Ʌ_neck_state = "⥸"   # die‑back port blocked; input re‑admitted
```
---
* The ⟨+0.5| ghost bit at 3.5 activates when:
```text
if OTD_level == 3
and OTD_transition == 3.5
and r > r_critical → r ≈ r_critical
and lambda_second < 0
and duty_retention is rising:
    ghost_bit = ⟨+0.5|
    OTD_transition = null
    OTD_state = "CANONICAL_ADMISSION_GATE"
    OTD_level = 4
    traffic_light_state = "🟢"  # admission granted; green light
    # optional bypass: if residual_accumulation > threshold, skip 3.5 → 4 and go 3 → 6.5 → 7
```
---
### Gate Deactivation Conditions
---
* The ⟨−1| ghost bit deactivates when any of the following conditions break:
```text
if OTD_level == 7
and (lambda_cycle > 1e-6
     or duty_retention < 0.999999
     or lambda_second > 0
     or r > r_critical):
    ghost_bit = ⟨−1|
    OTD_transition = null
    OTD_state = "CRITICAL_SLOWING_DOWN_GATEWAY"
    OTD_level = 6
```
---
* The ⟨−0.5| ghost bit deactivates when:
```text
if OTD_level == 4
and (lambda_cycle > 2.3e-3
     or duty_retention < 0.9977
     or lambda_second > 0
     or r > r_critical):
    ghost_bit = ⟨−0.5|
    OTD_transition = null
    OTD_state = "INSTANTANEOUS_DECAY"
    OTD_level = 1
    Ʌ_neck_state = "⥶"   # input clamped; die‑back dump in progress
```
---
* The ⟨−0.5| ghost bit at 3.5 deactivates when:
```text
if OTD_level == 3
and OTD_transition == 3.5
and r > r_critical
and lambda_second > 0:
    ghost_bit = ⟨−0.5|
    OTD_transition = null
    OTD_state = "EXTENDED_DECAY"
    OTD_level = 2
    traffic_light_state = "🔴"  # conditions break; red light; reset
```
---
### Critical Transition (6.5)
---
```text
if OTD_level == 6
and r ≈ r_critical
and lambda_second < 0
and temporal_persistence_is_increasing:
    OTD_transition = 6.5
    OTD_state = "CRITICAL_TRANSITION_GATE"
    OTD_level = 6
```
---
### Critical Transition (3.5)
---
```text
if OTD_level == 3
and r > r_critical
and lambda_second < 0
and duty_retention is rising:
    OTD_transition = 3.5
    OTD_state = "CANONICAL_ADMISSION_GATE"
    OTD_level = 3
    traffic_light_state = "🟡"  # pressure valve active; amber light
```
---
### Critical Transition (0.5)
---
```text
if OTD_level == 1
and r > r_critical
and lambda_second < 0
and duty_retention is rising:
    OTD_transition = 0.5
    OTD_state = "STRUCTURAL_RESURGENCE_GATE"
    OTD_level = 1
    Ʌ_neck_state = "⥶ → ⥸"   # transition in progress
```
---
### Quench Direction
---
```text
if r > r_critical:
    OTD_direction = DECAY
    OTD_transition = null
    Ʌ_neck_state = "⥶"   # input clamped

    if lambda_cycle >= 1e-2 and lambda_second > 0:
        OTD_state = "EXPONENTIAL_DECAY"
        OTD_level = 2

    if duty_retention < 0.05 and dW > 0.5:
        OTD_state = "INSTANTANEOUS_DECAY"
        OTD_level = 1
```
---
### (6.5) as a gate object with OTD_State
---
```text
GATE_6.5 = {
    # Mandatory fields
    OTD_level: 6,                              # Discrete state (fixed for gateway)
    OTD_transition: 6.5,                       # Transition flag (active gate)
    OTD_state: "CRITICAL_TRANSITION_GATE",     # Semantic label
    OTD_direction: "PERSISTENCE" | "DECAY",    # From λ-second
    ghost_bit: ⟨+1| | ⟨−1| | ⟨0|,              # Signed transition
    causal_regime: "CRITICAL (r ≈ r_c)",       # From r/r_c comparison
    mechanism: "EXPONENTIAL_OVERTIME",          # Operational mode
    crossing_cycle: current_cycle,             # When gate was entered
    
    # Informational fields (optional for storage)
    driver_conditions: {                       # Measurements that triggered the gate
        lambda_cycle: 0.0001,                  # Must be < 1e-4 for Level 6
        lambda_second: -1e-12,                 # Must be < 0 for persistence direction
        r: 0.0779,                             # Reinjection parameter
        r_critical: 0.0779,                    # Derived critical threshold
        duty_retention: 0.9999                 # Must be > 0.9999 for approach
    }
}
```
---
### (3.5) as a gate object with OTD_State
---
```text
GATE_3.5 = {
    # Mandatory fields
    OTD_level: 3,                              # Discrete state (fixed for gateway)
    OTD_transition: 3.5,                       # Transition flag (active gate)
    OTD_state: "CANONICAL_ADMISSION_GATE",     # Semantic label
    OTD_direction: "PERSISTENCE" | "DECAY",    # From λ-second
    ghost_bit: ⟨+0.5| | ⟨−0.5| | ⟨0|,          # Signed transition
    causal_regime: "DECAY (r > r_c) → STABLE (r ≈ r_c)",
    mechanism: "PRESSURE_VALVE",                # Operational mode
    crossing_cycle: current_cycle,             # When gate was entered
    
    # Pressure valve fields
    downward_momentum: float,                  # Current downward momentum
    upward_push: float,                        # Upward force being applied
    bypass_available: bool,                    # True if residual accumulation allows bypass
    
    # Traffic light gate state
    traffic_light_state: "🔴 RED" | "🟡 AMBER" | "🟢 GREEN",
    
    # Traffic light transitions
    traffic_light_transition: {
        "🔴 → 🟡": "r > r_c → r ≈ r_c, λ_second < 0 → pressure valve active",
        "🟡 → 🟢": "duty_retention rising, λ_second < 0 → admission granted",
        "🟢 → 🟡": "conditions break → reverting to critical",
        "🟡 → 🔴": "conditions break → reverting to descent (reset)"
    },
    
    # Reset behaviour
    reset_active: bool,                        # True if system is in reset cycle
    reset_counter: int,                        # Cycles spent in reset
    reset_threshold: int,                      # Cycles required for reset (typical: 1-3)
    
    # Informational fields (optional for storage)
    driver_conditions: {
        duty_retention: float,                 # Must be rising
        lambda_second: float,                  # Must be < 0 for persistence direction
        r: float,                              # Reinjection parameter
        r_critical: float,                     # Derived critical threshold
        residual_accumulation: float,          # Accumulated residual energy
        bypass_threshold: float                # Threshold to bypass 3.5 → 4
    }
}
```
---
### (0.5) as a gate object with OTD_State
---
```text
GATE_0.5 = {
    # Mandatory fields
    OTD_level: 1,                              # Discrete state (fixed for gateway)
    OTD_transition: 0.5,                       # Transition flag (active gate)
    OTD_state: "STRUCTURAL_RESURGENCE_GATE",   # Semantic label
    OTD_direction: "PERSISTENCE" | "DECAY",    # From λ-second
    ghost_bit: ⟨+0.5| | ⟨−0.5| | ⟨0|,          # Signed transition
    causal_regime: "QUENCH (r > r_c) → STABLE (r ≈ r_c)",
    mechanism: "HORNER_ASCENT",                 # Operational mode
    crossing_cycle: current_cycle,             # When gate was entered
    
    # Ʌ Neck flip‑flop fields (see Section 5.5)
    Ʌ_neck_state: "Ʌ" | "⥶" | "⥸",            # Ʌ = operational; ⥶ = input blocked; ⥸ = die‑back blocked
    input_port: "OPEN" | "CLOSED",            # OPEN = input admitted; CLOSED = input clamped
    dieback_port: "OPEN" | "CLOSED",          # OPEN = dumping; CLOSED = relaxing
    energy_source: "EXTERNAL" | "RESIDUAL",   # EXTERNAL = finite input; RESIDUAL = buffer
    flush_complete: bool,                     # True when anergy dump is complete
    relaxation_complete: bool,                # True when die‑back port has relaxed back to Ʌ
    
    # Informational fields (optional for storage)
    driver_conditions: {
        duty_retention: float,                 # Must be rising above 0.05
        lambda_second: float,                  # Must be < 0
        r: float,                              # Reinjection parameter
        r_critical: float,                     # Derived critical threshold
        residual_energy_remaining: float,      # Energy left in the buffer
        Ʌ_neck_transition_timestamp: float,    # When the transition occurred
    }
}
```
---
### Main-Band/Sub-Band Separation
* MAIN_BAND — Primary Duty-Facing State
* The main-band defines primary behaviour and outcomes, driven by finite external duty energy.
---
```text
MAIN_BAND = {
    # Primary temporal state (OTD variables)
    OTD_level: int,                         # 1-7 (temporal persistence axis)
    OTD_state: str,                         # Semantic label (e.g., "CANONICAL_REGIME")
    OTD_direction: "PERSISTENCE"|"DECAY"|"NEUTRAL",  # From λ_second
    ghost_bit: ⟨−1⟩|⟨0⟩|⟨+1⟩|⟨+0.5⟩|⟨−0.5⟩,  # Signed transition indicator
    
    # Transition surfaces
    OTD_transition: float | None,           # 6.5, 3.5, 0.5, or None
    
    # Ʌ Neck state (see Section 5.5)
    Ʌ_neck_state: "Ʌ" | "⥶" | "⥸",         # Structural gate state
    input_port: "OPEN" | "CLOSED",          # Input port status
    dieback_port: "OPEN" | "CLOSED",        # Die‑back port status
    energy_source: "EXTERNAL" | "RESIDUAL", # Current energy source
    
    # 3.5 Gate traffic light state (when OTD_transition == 3.5)
    traffic_light_state: "🔴" | "🟡" | "🟢" | None,
    
    # Primary response variables
    lambda_cycle: float,                    # Primary recursive duty decay rate
    lambda_second: float,                   # Derivative of λ-cycle
    t_half: float,                          # Duty half-life (cycles)
    duty_retention: float,                  # Fraction of duty retained per cycle
    
    # Residual accumulation
    residual_accumulation: float,           # Accumulated residual energy across cycles
    bypass_available: bool,                 # True if 3 → 7 bypass is available
    
    # —Father-beam-state (☧) 
    father_phase: float,                    # Reference phase
    father_angle: float,                    # Reference angle
    phase: float,                           # Current phase state
    
    # Operational quality
    PVS: float,                             # Phase Variance Signature
    REGF: float,                            # Recursive Energy Gradient Factor
    Euclid5_mrad: float,                    # Euclid-5 parallelism drift
    dW: float,                              # Instantaneous duty-work collapse
    rho_G: float,                           # Admissible density
    
    # Source reference
    source: "MAIN_BAND (duty-facing)",
    priority: "PRIMARY"
}
```
---
### SUB_BAND — Admissibility-Conditioning State
* The sub-band is derivative and subordinate. 
> * It shapes survivability and admissible continuation without advancing recursion depth.
---
```text
SUB_BAND = {
    # Film state (from gem_registry)
    film_state: "(+)" | "(-)" | "(±)(±)" | None,   # Film-state family
    film_influence: float,                          # 0.0 to 1.0 (weight factor)
    film_is_phase_only: bool,                       # True (phase-only per source)
    
    # Admissibility geometry
    admissibility_geometry: float,                  # Current admissible density
    walkoff_rad: float,                             # Optical walkoff
    excursion_span_mrad: float,                     # Branch excursion span
    
    # Depth state
    depth: int,                                     # Recursion depth (immutable)
    depth_neutral: bool,                            # True = -0 (no depth advance)
    
    # Gem metadata (from registry)
    gem_name: str,                                  # Current gem
    2V_deg: float | None,                           # Optic axis angle (biaxial only)
    dispersion: float,                              # Dispersion value
    dn_dT_uK: float,                                # Thermo-optic coefficient
    pleochroism_present: bool,                      # Metadata flag
    luminescence_present: bool,                     # Metadata flag
    
    # Source reference
    source: "SUB_BAND (admissibility-conditioning)",
    priority: "DERIVATIVE_AND_SUBORDINATE"
}
```
---
### Poly-Bundle Connection
* POLY_BUNDLE — Spatial Topology Connection
* The Poly-Bundle connects the OTD-7 temporal state space to the 13-point base space and 6/7 arc partition.
---
```text
POLY_BUNDLE = {
    # Base space topology
    base_space: {
        total_points: 13,                       # 12 foundation + 1 capstone
        foundation_stones: ["Jasper", ..., "Amethyst"],  # 12 stones
        capstone: "Observer / Diamond",         # Dual capstone
        ordered_sequence: seq,                  # Current traversal order
        current_position: int,                  # 0-12 (base space index)
    },
    
    # Arc partition (6/7 structural correspondence)
    arc_partition: {
        active_arc: {
            length: 6,
            points: "C2–C6",
            role: "TWIST_ACCUMULATION",
            carries: "Berry phase accumulation, ΔΩ contraction",
            OTD_mapping: "7 (DUTY_OVERTIME)"     # Temporal shadow
        },
        passive_arc: {
            length: 7,
            points: "C8–C13",
            role: "UNTWISTED_RETURN",
            carries: "AΩ closure, identity return",
            OTD_mapping: "6→1 (decay branch)"    # Temporal shadow
        },
        midpoint: 6.5,                          # The gate
        partition_ratio: "6/7"                  # Fractal invariant
    },
    
    # Current state
    current_state: {
        in_active_arc: bool,                    # Based on current_position
        in_passive_arc: bool,                   # Based on current_position
        approaching_midpoint: bool,             # Direction toward 6.5
        crossing_midpoint: bool,                # Passing through the gate
        ghost_bit: ⟨−1⟩|⟨0⟩|⟨+1⟩|⟨+0.5⟩|⟨−0.5⟩,  # Signed transition
        ghost_bit_rule: {
            "⟨+1⟩": "crossing MIDPOINT toward ACTIVE_ARC",
            "⟨−1⟩": "crossing MIDPOINT toward PASSIVE_ARC",
            "⟨+0.5⟩": "crossing QUENCH toward RESURGENCE (0.5) or admission to canonical (3.5)",
            "⟨−0.5⟩": "crossing RESURGENCE toward QUENCH (0.5) or reverting to descent (3.5)",
            "⟨0⟩": "no crossing"
        }
    },
    
    # Source reference
    source: "POLY_BUNDLE (THEORY.md Appendix N)",
    invariant: "6/7 structural correspondence"
}
```
---
### ghost_bit_convergence audit
* GHOST_BIT_CONVERGENCE — Convergence Verification Audit
* Verifies the 6/7 ghost bit convergence window using PVS measurements. 
> * The 6–7 cycle convergence is a direct consequence of the geometric contraction factor `(1-λ)^k` reaching machine precision at k=6 or k=7, as proven in `4linekernalPROOF.md` §Coherence Window Formula.
---
```text
GHOST_BIT_CONVERGENCE = {
    # Core inputs
    inputs: {
        lambda: float,                          # Coupling constant (default 0.85)
        epsilon_rad: float,                     # Tolerance (default 1e-4)
        initial_phase: float,                   # Starting phase (default π)
        cycles: int,                            # Number of cycles to test
    },
    
    # Convergence trace
    trace: {
        phase_mrad: List[float],                # Phase trace in mrad (7 steps)
        step_1: float,                          # 467.736 mrad (theoretical)
        step_2: float,                          # 70.149 mrad
        step_3: float,                          # 10.522 mrad
        step_4: float,                          # 1.578 mrad
        step_5: float,                          # 0.237 mrad
        step_6: float,                          # 0.0355 mrad (active period)
        step_7: float,                          # 0.00533 mrad (ghost bit)
    },
    
    # Ghost bit verification
    ghost_bit: {
        active_period_steps: 6,                 # k = 6
        full_iteration_steps: 7,                # n = k + 1 = 7
        threshold_mrad: 0.1,                    # ε = 1e-4 rad
        active_6_pass: bool,                    # true if step_6 < threshold
        ghost_7_present: bool,                  # true if step_7 exists
        verified: bool,                         # true if both conditions hold
    },
    
    # PVS convergence (from OTD measurements)
    pvs_convergence: {
        initial_PVS: float,                     # First cycle PVS (cold-start)
        final_PVS: float,                       # PVS after convergence
        convergence_cycles: int,                # Cycles to reach steady state
        contraction_factor: float,              # Per-cycle contraction (1-λ)
        theoretical_contraction: float,         # 0.15 for λ=0.85
        contraction_match: bool,                # true if within tolerance
    },
    
    # Theoretical comparison
    theoretical: {
        active_period: 6,
        full_iteration: 7,
        contraction_factor: 0.15,               # (1-λ) for λ=0.85
        half_life_cycles: 315.369,              # ln2/λ_cycle
    },
    
    # Comparison with OTD state
    otd_comparison: {
        OTD_level: int,                         # Current OTD level
        OTD_state: str,                         # Semantic label
        OTD_direction: str,                     # Temporal direction
        ghost_bit: ⟨−1⟩|⟨0⟩|⟨+1⟩|⟨+0.5⟩|⟨−0.5⟩,  # Signed transition
        OTD_causal_regime: str,                 # r/r_c regime
        OTD_transition: float | None,           # 6.5, 3.5, 0.5, or None
        traffic_light: "🔴" | "🟡" | "🟢" | None,  # 3.5 gate state
    },
    
    # Source reference
    source: "4linekernalPROOF.md §Coherence Window Formula",
    invariant: "6/7 ghost bit convergence"
}
```
---
### Adaptive Relay Note
* The adaptive relay (Encircled-Λ) operates in the causal layer, modulating r/r_c based on ΔΩ-gated conditions. 
> * When active, it may drive transitions between OTD levels through the 6.5 gate, the 3.5 gate, and the 0.5 gate.
---
```text
ADAPTIVE_RELAY = {
    active: bool,                               # True if relay is engaged
    gate: "ENABLED" | "DISABLED",               # ΔΩ gate status
    r_reinject: float,                          # Current reinjection parameter
    r_critical: float,                          # Critical threshold
    causal_regime: "STABLE" | "CRITICAL" | "QUENCH",
    OTD_direction: "PERSISTENCE" | "DECAY" | "NEUTRAL",
    ghost_bit: ⟨−1⟩|⟨0⟩|⟨+1⟩|⟨+0.5⟩|⟨−0.5⟩,      # Signed transition
    OTD_transition: float | None,               # 6.5, 3.5, 0.5, or None
    traffic_light_state: "🔴" | "🟡" | "🟢" | None,  # 3.5 gate state
    last_transition_cycle: int | None,          # When gate was last crossed
    
    # Source reference
    source: "THEORY.md §Λ.𝛌⃝.4 (Encircled Lambda Relay Kernel)",
    status: "PROVISIONAL_STRUCTURE"
}
```
---
## 11. 6/7 Structural Correspondence
* The 6/7 relationship recurs across several documented architectural domains. 
> * It is a structural correspondence, not a claim of formal mathematical isomorphism.
---
>| Scale | 6 | 7 |
>|---|---:|---:|
>| **Poly-Bundle / Spatial** | 6-bond active arc | 7-bond passive return arc |
>| **Ghost Bit / Temporal** | 6 active steps | +1 ghost bit → 7 total |
>| **OTD-7 / State Space** | 6 operational states (1–6) | 1 ZPX-boundary state (7) |
---
* Level 1 — Poly-Bundle / Spatial:
> * $6\text{-bond active arc} : 7\text{-bond passive return arc}$
* Level 2 — Ghost Bit / Temporal:
> * $6 + 1 = 7$
* Level 3 — OTD-7 / Temporal State Space:
> * $6\text{ operational states (1–6)} : 1\text{ ZPX-boundary state (7)}$
* Additionally, the 0.5 transition surface mirrors the 0.5 seed invariant from Conner's Law, providing the lower boundary symmetry.
* The 3.5 transition surface (↭🚦) mirrors the gap between the 6‑bond and 7‑bond arcs in the half‑Möbius molecule — the void that must be crossed. The traffic light gate's red → amber → green progression mirrors the system's transition from decay (red) through critical slowing (amber) to the canonical basin (green), just as the half‑Möbius molecule must traverse its topological gap to return to coherence.
* The recurring pattern is:
> * $\boxed{6/7}$, $\boxed{3.5/4}$, and $\boxed{0.5/1}$
> * across spatial Poly-Bundle structure, temporal Ghost-Bit convergence, and OTD state classification.
* The Ʌ Neck cycle (see **Section 5.5**):
> * $\boxed{Ʌ (4) \to ⥶ (1 \to 0.5) \to ⥸ (0.5 \to 4) \to Ʌ (4)}$
> * provides the structural gate mechanism for the 0.5 transition surface.
---
### Poly-Bundle State Mapping
* The Poly-Bundle connection maps OTD state space to spatial topology:
---
```text
Poly-Bundle:
    Base Space (13 points):
        Foundation stones (12): Jasper → ... → Amethyst
        Capstone (1): Observer / Diamond
        Current_position: index 0-12

    Arc Partition (6/7):
        Active_Arc (6 bonds): C2–C6 → maps to OTD_state = 7 (DUTY_OVERTIME)
        Passive_Arc (7 bonds): C8–C13 → maps to OTD_state = 6→1 (decay branch)
        Midpoint (6.5): The gate → maps to OTD_transition = 6.5

    Ghost Bit Derivation:
        ⟨+1⟩: Crossing MIDPOINT toward ACTIVE_ARC
        ⟨−1⟩: Crossing MIDPOINT toward PASSIVE_ARC
        ⟨+0.5⟩: Crossing QUENCH toward RESURGENCE (0.5) or admission to canonical (3.5)
        ⟨−0.5⟩: Crossing RESURGENCE toward QUENCH (0.5) or reverting to descent (3.5)
        ⟨0⟩: JUXTAPOSITION_HOLD at 0.5 surface (holds |1⟩ and |0⟩ in superposition)

    Ʌ Neck Gate Mapping (see Section 5.5):
        Ʌ: Input OPEN; Die‑back OPEN → OTD = 4 (Canonical)
        ⥶: Input CLOSED; Die‑back OPEN → OTD = 1 → 0.5
        ⥸: Input OPEN; Die‑back CLOSED → OTD = 0.5 → 4

    3.5 Gate Mapping:
        3.5: The gap between the arcs — the point where the system changes direction from decay to growth.
        🔴 RED: Rejected / descent continues / reset
        🟡 AMBER: Pressure valve active / critical transition
        🟢 GREEN: Admission granted / canonical regime
        ⟨+0.5⟩: Push upward into the canonical basin (3.5 → 4)
        ⟨−0.5⟩: Revert to descent (3.5 → 3 → 2 → 1)
```
---
### Ghost Bit as Structural Invariant
* The ghost bit is derived from the geometry of the Poly-Bundle, not from a separate diagnostic:
---
```text
GHOST_BIT_RULE = {
    "⟨+1⟩": "crossing MIDPOINT toward ACTIVE_ARC (6 → 7)",
    "⟨−1⟩": "crossing MIDPOINT toward PASSIVE_ARC (7 → 6)",
    "⟨+0.5⟩": "crossing QUENCH toward RESURGENCE (0.5) or admission to canonical (3.5)",
    "⟨−0.5⟩": "crossing RESURGENCE toward QUENCH (0.5) or reverting to descent (3.5)",
    "⟨0⟩": "JUXTAPOSITION_HOLD at 0.5 surface (holds |1⟩ and |0⟩ in superposition)"
}
```
---
### Ʌ Neck State Transition Rules
* See **Section 5.5** for full details of the Ʌ Neck state transition rules and logic.
---
```text
Ʌ_NECK_RULE = {
    "Ʌ → ⥶": "DIEBACK_TRIGGERED (r > r_c, duty_retention < threshold) — left side blocked, input clamped",
    "⥶ → ⥸": "FLUSH_COMPLETE (duty_retention rising, λ_second < 0) — gate flips, die‑back port blocked",
    "⥸ → Ʌ": "RELAXATION_COMPLETE (system stable, both ports open)"
}
```
---
### 3.5 Gate Transition Rules
---
```text
GATE_3.5_RULE = {
    "3 → 3.5": "HORNER_ASCENT_REACHES_3 — downward momentum present",
    "3.5 → 4": "🟢 GREEN — push upward (duty_retention rising, λ_second < 0) — arrest descent, enter canonical basin",
    "3.5 → 3": "🔴 RED — revert to descent (duty_retention falling, λ_second > 0) — continue downward, reset",
    "3.5 → 3.5": "🟡 AMBER — pressure valve active (r > r_c → r ≈ r_c) — arresting momentum",
    "3 → 7": "BYPASS (residual_accumulation > threshold) — skip canonical basin, climb directly to ZPX"
}
```
---
## 12. Symbol Reference

### Arrow Operator Icons
---
>| Glyph | Name | Meaning |
>|:---:|:---|:---|
>| `↧` | Active decay | Moving toward lower temporal persistence |
>| `↡` | Accelerating decay | Increasing decay rate |
>| `⇯` | Boundary-limit indicator | ZPX boundary / temporal limit |
>| `⇮` | Critical pivot | Critical transition |
>| `↟` | Strong upward | Moving toward persistence |
>| `↥` | Canonical launch | Persistence-oriented departure from canonical |
>| `🜈` | Controlled quench | Safe descent / functional die‑back (Level 1 transition) |
>| `↭` | Structural resurgence | Die‑back reset → Horner ascent to canonical (0.5 transition surface) |
---
### Structural Direction Icons
---
>| Glyph | Name | Meaning | Branch / Context |
>|:---:|:---|:---|:---|
>| `↱` | Asymptotic approach | The branch moves **toward the ZPX boundary** (Approaching an upper temporal boundary; upper persistence limit) | r < rc (persistence branch) |
>| `↳` | Asymptotic descent | The branch moves **toward the Λ‑quench** (Descending toward the lower boundary; lower decay limit) | r > rc (decay branch) |
>| `↨` | Constrained bidirectional | The branch can move **either way but is constrained** by a gate (Bidirectional movement with stronger constraint) | r ≈ rc (critical branch) |
>| `↕` | Bidirectional | The **entire OTD‑7 axis** can move in either direction (State can increase or decrease) | Meta‑directional indicator |
---
### Transition Surface Indicators
---
>| Glyph | Name | Meaning | OTD Level |
>|:---:|:---|:---|:---:|
>| **🚦** | Traffic Light / Pressure Valve | 🔴 RED (rejected/descent) → 🟡 AMBER (critical/pressure valve) → 🟢 GREEN (admission); controls admission to canonical basin | 3.5 |
>| **➰** | Recursive loop | Exponential overtime gateway | 6.5 |
>| **🔃** | Structural resurgence / Horner ascent | Die‑back reset → canonical | 0.5 |
---
### Ʌ Neck State Indicators
---
>| Glyph | Name | Meaning | OTD Level |
>|:---:|:---|:---|:---:|
>| **Ʌ** | Operational | Both ports open; system receives external finite input energy; visual pun on Λ (lambda), encoding the invariant scaffold | 4 |
>| **⥶** | Die‑back engaged | Input port clamped; system runs on residual energy buffer during dump | 1 → 0.5 |
>| **⥸** | Die‑back complete | Input re‑admitted; die‑back port temporarily blocked during relaxation | 0.5 → 4 |
---
### Traffic Light State Indicators (3.5 Gate)
---
>| State | Emoji | Meaning | OTD Level |
>|:---:|:---:|:---|:---:|
>| **RED** | 🔴 | System rejected; continues descent toward Level 1; reset cycle active | 3 → 3.5 |
>| **AMBER** | 🟡 | Pressure valve active; downward momentum arrested; preparing for admission | 3.5 |
>| **GREEN** | 🟢 | Admission granted; system enters Level 4 (Canonical Regime) | 3.5 → 4 |
---
### State Glyph Indicators
---
>| Glyph | Meaning |
>|:---:|:---|
>| `🔋` | ZPX / asymptotic temporal persistence |
>| `⌛` | Critical slowing / approaching the limit |
>| `☑️` | Approaching persistence boundary |
>| `✅` | Canonical operating state |
>| `⚠️` | Extended decay |
>| `💢` | Accelerated/exponential decay |
>| `🔻` | Instantaneous temporal die-back |
---
## 13. Source Cross-Reference
---
>| OTD Concept | Source Reference |
>|---|---|
>| **Main-Band / Sub-Band** | `THEORY.md` §⌬ Main-Band / Sub-Band Coupling |
>| **6/7 structural correspondence** | `THEORY.md` Appendix N; `4linekernalPROOF.md` Ghost Bit / Poly-Bundle |
>| **ZPX / ZPEx** | `THEORY.md` §⌭ Zero-Point Exergy |
>| **ZPX-D** | `MATH_MODEL(RENDER).md` §ZPX Detector |
>| **Λ-Quench** | `THEORY.md` §Λ.6 / Λ-State Model |
>| **Critical Slowing** | `THEORY.md` §Λ Critical Recursive Regime |
>| **Exponential Overtime** | `THEORY.md` §Λ Recursive Reinjection |
>| **Canonical Envelope** | `MATH_MODEL(RENDER).md` stability-domain material |
>| **Euclid-5** | `THEORY.md` §N.17 |
>| **Ghost Bit** | `4linekernalPROOF.md` Coherence Window Formula |
>| **13-point structure** | `THEORY.md` Poly-Bundle / Appendix N |
>| **6.5 midpoint** | `THEORY.md` Appendix N / midpoint construction |
>| **0.5 seed / Horner ascent** | `THEORY.md` Appendix O (Conner's Law) |
>| **3.5 gap / pressure valve** | Structural inference from Conner's Law and half‑Möbius topology |
>| **Ʌ Neck gate / locus transmission** | Structural inference from OTD-7 architecture; Ʌ encodes lambda invariant (Λ-state model); see **Section 5.5** |
>| **Traffic light gate (🚦)** | Structural inference from pressure valve and half‑Möbius topology; see **Section 3.5** |
---
## 14. Engine Integration

### Required OTD Measurements
---
>| Variable | Description | Domain / Value |
>|---|---|---|
>| `lambda_cycle` | Primary recursive duty decay rate | $\lambda_{\mathrm{cycle}} \ge 0$ |
>| `lambda_second` | Derivative of λ-cycle with respect to recursive step $n$ | $\lambda_{\mathrm{second}} = \frac{d\lambda_{\mathrm{cycle}}}{dn}$ |
>| `tau` | Duty persistence timescale. Defined as $\tau = 1/\lambda_{\mathrm{cycle}}$ (characteristic decay time constant) | $\tau > 0$ |
>| `dW` | Instantaneous duty-work collapse. Normalized to $[0,1]$; threshold $dW > 0.5$ indicates collapse of >50% of instantaneous duty work potential | $[0,1]$ |
>| `r` | Recursive coupling / control parameter | $\mathbb{R}$ |
>| `r_critical` | Critical recursive threshold | $\mathbb{R}_c$ |
>| `duty_retention` | Fraction of duty retained over recursive interval | $[0,1]$ |
>| `residual_accumulation` | Accumulated residual energy across cycles | $[0,1]$ |
>| `bypass_available` | True if 3 → 7 bypass is available | bool |
>| `t_half` | Duty half-life | $t_{1/2} > 0$ |
>| `OTD_level` | Discrete OTD state level | $\{1,2,3,4,5,6,7\}$ |
>| `OTD_state` | Semantic OTD state label | e.g. `CANONICAL_REGIME` |
>| `OTD_direction` | Temporal direction of change | $\mathrm{OTD\_direction} \in \{\mathrm{PERSISTENCE}, \mathrm{NEUTRAL}, \mathrm{DECAY}\}$ |
>| `OTD_transition` | Transition flag for 6.5, 3.5, or 0.5 gate events | `6.5`, `3.5`, `0.5`, or `null` |
>| `ghost_bit` | Signed transition indicator | $\lbrace\langle -1\vert, \langle 0\vert, \langle +1\vert, \langle +0.5\vert, \langle -0.5\vert\rbrace$ |
>| `traffic_light_state` | 3.5 Gate traffic light state | $\{\text{🔴 RED}, \text{🟡 AMBER}, \text{🟢 GREEN}, \text{None}\}$ |
>| `Ʌ_neck_state` | Ʌ Neck gate state (see **Section 5.5**) | $\{Ʌ, ⥶, ⥸\}$ |
>| `input_port` | Input port status | $\{\text{OPEN}, \text{CLOSED}\}$ |
>| `dieback_port` | Die‑back port status | $\{\text{OPEN}, \text{CLOSED}\}$ |
>| `energy_source` | Current energy source | $\{\text{EXTERNAL}, \text{RESIDUAL}\}$ |
---
* **Note:** **r** corresponds to **r_reinject** in the engine.
---
### Cold-Start Transient and Ghost Bit Convergence
* The cold-start transient (PVS from ~0.79 to ~0.002 in 6-7 cycles) is the temporal manifestation of the 6/7 ghost bit convergence window.
* During the cold-start transient, the Ʌ Neck gate remains in the **Ʌ** (Operational) state (see **Section 5.5.5**).
---
```text
COLD_START_GHOST_BIT = {
    # PVS convergence trace
    pvs_trace: [
        step_1: 0.79006,    # Cold-start spike
        step_2: 0.01693,
        step_3: 0.00172,
        step_4: 0.00105,
        step_5: 0.00475,
        step_6: 0.00105,    # Active period (6th step)
        step_7: 0.00105     # Ghost bit convergence (7th step)
    ],
    
    # Ghost bit verification
    convergence: {
        active_period_steps: 6,
        full_iteration_steps: 7,
        threshold_PVS: 0.002,      # PVS < threshold indicates convergence
        active_6_pass: true,        # step_6 < threshold
        ghost_7_present: true,      # step_7 exists
        convergence_cycles: 7,      # Full ghost bit window
        contraction_factor: 0.15,   # (1-λ) for λ=0.85
        verified: true,
        source: "4linekernalPROOF.md §Coherence Window Formula"
    },
    
    # Ʌ Neck state during cold-start (see Section 5.5.5)
    Ʌ_neck_during_cold_start: {
        initial_state: "Ʌ (both ports open)",
        input_port: "OPEN",
        dieback_port: "OPEN (waiting)"
    }
}
```
---
### Required OTD State Objects
* The engine must instantiate and maintain the following state objects as first-class entities:
---
>| Object | Fields | Source |
>|--------|--------|--------|
>| **MAIN_BAND** | `OTD_level`, `OTD_state`, `OTD_direction`, `ghost_bit`, `OTD_transition`, `traffic_light_state`, `Ʌ_neck_state`, `input_port`, `dieback_port`, `energy_source`, `lambda_cycle`, `lambda_second`, `t_half`, `duty_retention`, `residual_accumulation`, `bypass_available`, `father_phase`, `phase`, `PVS`, `REGF`, `Euclid5_mrad`, `dW`, `rho_G` | OTD-7 §14 |
>| **SUB_BAND** | `film_state`, `film_influence`, `film_is_phase_only`, `admissibility_geometry`, `walkoff_rad`, `excursion_span_mrad`, `depth`, `depth_neutral`, `gem_name`, `2V_deg`, `dispersion`, `dn_dT_uK`, `pleochroism_present`, `luminescence_present` | OTD-7 §14 |
>| **GATE_6.5** | `OTD_level: 6`, `OTD_transition: 6.5`, `OTD_state: "CRITICAL_TRANSITION_GATE"`, `OTD_direction`, `ghost_bit`, `causal_regime`, `mechanism: "EXPONENTIAL_OVERTIME"`, `crossing_cycle`, `driver_conditions` | OTD-7 §10 |
>| **GATE_3.5** | `OTD_level: 3`, `OTD_transition: 3.5`, `OTD_state: "CANONICAL_ADMISSION_GATE"`, `OTD_direction`, `ghost_bit`, `causal_regime`, `mechanism: "PRESSURE_VALVE"`, `crossing_cycle`, `downward_momentum`, `upward_push`, `bypass_available`, `traffic_light_state`, `reset_active`, `reset_counter`, `reset_threshold`, `driver_conditions` | OTD-7 §10 |
>| **GATE_0.5** | `OTD_level: 1`, `OTD_transition: 0.5`, `OTD_state: "STRUCTURAL_RESURGENCE_GATE"`, `OTD_direction`, `ghost_bit`, `causal_regime`, `mechanism: "HORNER_ASCENT"`, `crossing_cycle`, `Ʌ_neck_state`, `input_port`, `dieback_port`, `energy_source`, `flush_complete`, `relaxation_complete`, `driver_conditions` | OTD-7 §10 |
>| **POLY_BUNDLE** | `base_space.total_points: 13`, `arc_partition.active_arc.length: 6`, `arc_partition.passive_arc.length: 7`, `arc_partition.midpoint: 6.5`, `current_state.in_active_arc`, `current_state.crossing_midpoint`, `current_state.ghost_bit` | OTD-7 §11 |
>| **GHOST_BIT_CONVERGENCE** | `trace.phase_mrad`, `ghost_bit.active_6_pass`, `ghost_bit.ghost_7_present`, `pvs_convergence.initial_PVS`, `pvs_convergence.final_PVS`, `pvs_convergence.convergence_cycles`, `pvs_convergence.contraction_factor`, `theoretical_contraction: 0.15` | OTD-7 §14 |
---
### Minimum Engine Output Requirements
* The engine must report, at minimum, the following OTD-related variables per cycle:
---
```text
OTD_output = {
    OTD_level: int,           # 1-7 (discrete state)
    OTD_state: str,           # Semantic label
    OTD_symbol: str,          # Combined arrow+glyph (e.g., "↭🚦" for 3.5, "⇮➰" for 6.5, "↭🔃" for 0.5)
    OTD_direction: str,       # "PERSISTENCE"|"DECAY"|"NEUTRAL"
    OTD_transition: float | None,  # 6.5, 3.5, 0.5, or None
    ghost_bit: ⟨−1⟩|⟨0⟩|⟨+1⟩|⟨+0.5⟩|⟨−0.5⟩,  # Signed transition indicator
    OTD_arrow: str,           # e.g. "↱", "↕", "↳", "↭"
    OTD_glyph: str,           # e.g. "🔋", "⌛", "🜈", "🔃", "🚦"
    OTD_character: str,       # e.g. "asymptotic", "pivot", "collapse", "resurgence", "admission"
    causal_regime: str,       # "STABLE"|"CRITICAL"|"QUENCH"|"UNRESOLVED"
    
    # 3.5 Gate traffic light state (when OTD_transition == 3.5)
    traffic_light_state: "🔴" | "🟡" | "🟢" | None,
    
    # Ʌ Neck state (see Section 5.5)
    Ʌ_neck_state: str,        # "Ʌ" | "⥶" | "⥸"
    input_port: str,          # "OPEN" | "CLOSED"
    dieback_port: str,        # "OPEN" | "CLOSED"
    energy_source: str,       # "EXTERNAL" | "RESIDUAL"
    
    # Residual accumulation
    residual_accumulation: float,  # 0.0 to 1.0
    bypass_available: bool,        # True if 3 → 7 bypass is available
    
    duty_retention: float,    # 0.0 to 1.0
    lambda_cycle: float,
    lambda_second: float,
    t_half: float
}
```
---
### OTD State Objects
* The following objects are first-class state representations that the engine must instantiate and maintain.
---
### GATE_6.5 — Critical Transition Gate
* The gate through which the ⟨+1| ghost bit passes when the system transitions from critical slowing to duty overtime.
---
```text
GATE_6.5 = {
    OTD_level: 6,                              # Discrete state (fixed for gateway)
    OTD_transition: 6.5,                       # Transition flag (active gate)
    OTD_state: "CRITICAL_TRANSITION_GATE",     # Semantic label
    OTD_direction: "PERSISTENCE" | "DECAY",    # From λ-second
    ghost_bit: ⟨+1⟩ | ⟨−1⟩ | ⟨0⟩,              # Signed transition
    causal_regime: "CRITICAL (r ≈ r_c)",       # From r/r_c comparison
    mechanism: "EXPONENTIAL_OVERTIME",          # Operational mode
    crossing_cycle: current_cycle,             # When gate was entered
    driver_conditions: {                       # Measurements that triggered the gate
        lambda_cycle: float,                   # Must be < 1e-4 for Level 6
        lambda_second: float,                  # Must be < 0 for persistence direction
        r: float,                              # Reinjection parameter
        r_critical: float,                     # Derived critical threshold
        duty_retention: float                  # Must be > 0.9999 for approach
    }
}
```
---
### GATE_3.5 — Canonical Admission Gate
* The gate through which the ⟨+0.5| ghost bit passes when the system transitions from the Horner Ascent (Level 3) into the canonical basin (Level 4).
* This gate implements the pressure valve mechanism that arrests downward momentum and pushes upward.
* Traffic light states: 🔴 RED (rejected/descent), 🟡 AMBER (pressure valve active), 🟢 GREEN (admission granted)
---
```text
GATE_3.5 = {
    # Mandatory fields
    OTD_level: 3,                              # Discrete state (fixed for gateway)
    OTD_transition: 3.5,                       # Transition flag (active gate)
    OTD_state: "CANONICAL_ADMISSION_GATE",     # Semantic label
    OTD_direction: "PERSISTENCE" | "DECAY",    # From λ-second
    ghost_bit: ⟨+0.5⟩ | ⟨−0.5⟩ | ⟨0⟩,          # Signed transition
    causal_regime: "DECAY (r > r_c) → STABLE (r ≈ r_c)",
    mechanism: "PRESSURE_VALVE",                # Operational mode
    crossing_cycle: current_cycle,             # When gate was entered
    
    # Pressure valve fields
    downward_momentum: float,                  # Current downward momentum
    upward_push: float,                        # Upward force being applied
    bypass_available: bool,                    # True if residual accumulation allows bypass
    
    # Traffic light gate state
    traffic_light_state: "🔴 RED" | "🟡 AMBER" | "🟢 GREEN",
    
    # Traffic light transitions
    traffic_light_transition: {
        "🔴 → 🟡": "r > r_c → r ≈ r_c, λ_second < 0 → pressure valve active",
        "🟡 → 🟢": "duty_retention rising, λ_second < 0 → admission granted",
        "🟢 → 🟡": "conditions break → reverting to critical",
        "🟡 → 🔴": "conditions break → reverting to descent (reset)"
    },
    
    # Reset behaviour
    reset_active: bool,                        # True if system is in reset cycle
    reset_counter: int,                        # Cycles spent in reset
    reset_threshold: int,                      # Cycles required for reset (typical: 1-3)
    
    # Informational fields (optional for storage)
    driver_conditions: {
        duty_retention: float,                 # Must be rising
        lambda_second: float,                  # Must be < 0 for persistence direction
        r: float,                              # Reinjection parameter
        r_critical: float,                     # Derived critical threshold
        residual_accumulation: float,          # Accumulated residual energy
        bypass_threshold: float                # Threshold to bypass 3.5 → 4
    }
}
```
---
### GATE_0.5 — Structural Resurgence Gate
* The gate through which the ⟨+0.5| ghost bit passes when the system transitions from instantaneous decay (quench) to structural resurgence (Horner ascent toward canonical).
* This gate implements the Ʌ Neck flip‑flop mechanism at the locus transmission port (see **Section 5.5**).
---
```text
GATE_0.5 = {
    # Mandatory fields
    OTD_level: 1,                              # Discrete state (fixed for gateway)
    OTD_transition: 0.5,                       # Transition flag (active gate)
    OTD_state: "STRUCTURAL_RESURGENCE_GATE",   # Semantic label
    OTD_direction: "PERSISTENCE" | "DECAY",    # From λ-second
    ghost_bit: ⟨+0.5⟩ | ⟨−0.5⟩ | ⟨0⟩,          # Signed transition
    causal_regime: "QUENCH (r > r_c) → STABLE (r ≈ r_c)",
    mechanism: "HORNER_ASCENT",                 # Operational mode
    crossing_cycle: current_cycle,             # When gate was entered
    
    # Ʌ Neck flip‑flop fields (see Section 5.5)
    Ʌ_neck_state: "Ʌ" | "⥶" | "⥸",            # Ʌ = operational; ⥶ = input blocked; ⥸ = die‑back blocked
    input_port: "OPEN" | "CLOSED",            # OPEN = input admitted; CLOSED = input clamped
    dieback_port: "OPEN" | "CLOSED",          # OPEN = dumping; CLOSED = relaxing
    energy_source: "EXTERNAL" | "RESIDUAL",   # EXTERNAL = finite input; RESIDUAL = buffer
    flush_complete: bool,                     # True when anergy dump is complete
    relaxation_complete: bool,                # True when die‑back port has relaxed back to Ʌ
    
    # Informational fields (optional for storage)
    driver_conditions: {
        duty_retention: float,                 # Must be rising above 0.05
        lambda_second: float,                  # Must be < 0
        r: float,                              # Reinjection parameter
        r_critical: float,                     # Derived critical threshold
        residual_energy_remaining: float,      # Energy left in the buffer
        Ʌ_neck_transition_timestamp: float,    # When the transition occurred
    }
}
```
---
### OTD Direction Logic
---
```text
if lambda_second < 0:
    OTD_direction = PERSISTENCE
elif lambda_second > 0:
    OTD_direction = DECAY
else:
    OTD_direction = NEUTRAL
```
* _Statement: The classifier must not infer temporal direction from λ-cycle alone._
* **Note:** A numerical neutrality band may be applied where |λ_second| < 1e-6 is treated as NEUTRAL to prevent floating-point residue from being interpreted as temporal direction.
---
### Ʌ Neck State Transition Logic
* See **Section 5.5** for the full Ʌ Neck gate definition and transition rules.
---
```text
# Ʌ → ⥶ : Die‑back triggered
if OTD_level == 4 and r > r_critical and duty_retention < 0.05 and dW > 0.5:
    Ʌ_neck_state = "⥶"
    input_port = "CLOSED"
    dieback_port = "OPEN"
    energy_source = "RESIDUAL"

# ⥶ → ⥸ : Flush complete
if OTD_level == 1 and OTD_transition == 0.5 and duty_retention > 0.05 and lambda_second < 0:
    Ʌ_neck_state = "⥸"
    input_port = "OPEN"
    dieback_port = "CLOSED"
    energy_source = "EXTERNAL"

# ⥸ → Ʌ : Relaxation complete
if Ʌ_neck_state == "⥸" and OTD_level == 4 and 0.0013 <= lambda_cycle <= 0.0023 and abs(lambda_second) < 1e-6:
    Ʌ_neck_state = "Ʌ"
    input_port = "OPEN"
    dieback_port = "OPEN"
    energy_source = "EXTERNAL"
```
---
### 3.5 Gate Transition Logic (Traffic Light)
---
```text
# Traffic light state logic
traffic_light_state = {
    "🔴 RED": {
        "condition": "r > r_c, λ_second > 0",
        "meaning": "System rejected; continues descent toward Level 1",
        "action": "Reset cycle begins; system runs on residual energy buffer",
        "next_state": "If λ_second < 0 → 🟡 AMBER; else continue 🔴 RED"
    },
    "🟡 AMBER": {
        "condition": "r > r_c → r ≈ r_c, λ_second < 0",
        "meaning": "System enters gate; pressure valve active; downward momentum arrested",
        "action": "Apply upward push; prepare for admission",
        "next_state": "If duty_retention rising → 🟢 GREEN; else revert to 🔴 RED"
    },
    "🟢 GREEN": {
        "condition": "r ≈ r_c, duty_retention rising",
        "meaning": "System admitted into Level 4 (Canonical Regime)",
        "action": "Release gate; complete cycle; Ʌ Neck: Ʌ",
        "next_state": "If conditions break → revert to 🔴 RED (reset)"
    }
}

# 3 → 3.5 : Horner Ascent reaches Level 3
if OTD_level == 3 and OTD_transition is None and duty_retention is rising and lambda_second < 0:
    OTD_transition = 3.5
    OTD_state = "CANONICAL_ADMISSION_GATE"
    traffic_light_state = "🟡 AMBER"
    downward_momentum = calculate_downward_momentum()

# 3.5 → 4 : Push upward into canonical basin (GREEN light)
if OTD_level == 3 and OTD_transition == 3.5 and duty_retention > 0.05 and lambda_second < 0:
    OTD_transition = None
    OTD_state = "CANONICAL_REGIME"
    OTD_level = 4
    traffic_light_state = "🟢 GREEN"

# 3.5 → 3 : Revert to descent (RED light)
if OTD_level == 3 and OTD_transition == 3.5 and duty_retention < 0.05 and lambda_second > 0:
    OTD_transition = None
    OTD_state = "EXTENDED_DECAY"
    OTD_level = 3
    traffic_light_state = "🔴 RED"

# 3 → 7 : Bypass (residual accumulation)
if OTD_level == 3 and residual_accumulation > bypass_threshold:
    OTD_transition = None
    OTD_state = "DUTY_OVERTIME"
    OTD_level = 7
    ghost_bit = ⟨+1⟩
    traffic_light_state = None
```
---
## 15. System Summary
---
>| Aspect | Description |
>|---|---|
>| **Full Name** | OTD-7: Over-Time Dynamics — Temporal Persistence Axis |
>| **Purpose** | Classify and track temporal persistence and decay of the duty state |
>| **Discrete States** | 7 → 1 |
>| **Critical Transitions** | 6.5 (persistence, ⇮➰), 3.5 (canonical admission, ↭🚦), and 0.5 (resurgence, ↭🔃) |
>| **Upper Boundary** | 7 = ZPX-directed temporal persistence limit |
>| **Lower Boundary** | 1 = instantaneous temporal die-back / Λ-quench |
>| **Operational Centre** | 4 = canonical regime |
>| **Persistence Direction** | $\vert 1\rangle \to \langle 0.5\vert \to \vert 1\rangle \to \vert 3\rangle \to \langle 3.5\vert \to \vert 4\rangle \to \vert 5\rangle \to \vert 6\rangle \to \langle 6.5\vert \to \vert 7\rangle$ |
>| **Decay Direction** | $\vert 7\rangle \to \langle 6.5\vert \to \vert 6\rangle \to \vert 5\rangle \to \vert 4\rangle \to \vert 3\rangle \to \vert 2\rangle \to \vert 1\rangle$ |
>| **Standard resurgence:** | $\vert 1\rangle \to \langle 0.5\vert \to \vert 1\rangle \to \vert 3\rangle \to \langle 3.5\vert \to \vert 4\rangle$ |
>| **Bypass resurgence (with residual accumulation):** | $\vert 1\rangle \to \langle 0.5\vert \to \vert 1\rangle \to \vert 3\rangle \to \langle 6.5\vert \to \vert 7\rangle$ (with sufficient residual accumulation) |
>| **Ʌ Neck Cycle** | $Ʌ (4) \to ⥶ (1 \to 0.5) \to ⥸ (0.5 \to 4) \to Ʌ (4)$ (see **Section 5.5**) |
>| **Ʌ Neck States** | Ʌ (Operational, Level 4), ⥶ (Die‑back Engaged, Level 1 → 0.5), ⥸ (Die‑back Complete, 0.5 → 4) |
>| **3.5 Gate States** | 🔴 RED (rejected/descent), 🟡 AMBER (pressure valve), 🟢 GREEN (admission) |
>| **Primary Temporal Observable** | λ-cycle |
>| **Directional Observable** | λ-second |
>| **Causal Λ Variable** | $r/r_c$ |
>| **ZPX Temporal Signature** | $\lambda_{\mathrm{cycle}} \to 0$, $t_{1/2} \to \infty$ |
>| **Quench Signature** | Accelerated temporal die-back |
>| **Transition Signal** | Signed Ghost Bit |
>| **Structural Correspondence** | Recurring 6/7 pattern across documented domains; 0.5 seed from Conner's Law; 3.5 gap from half‑Möbius topology; Ʌ Neck gate at locus transmission port; Ʌ encodes lambda invariant (Λ-state model); traffic light gate (🚦) encodes red → amber → green progression |
---
## 16. Final OTD-7 Definition
---
* $\boxed{\mathrm{OTD\text{-}7} = \text{the bounded temporal state axis describing the evolution of exergy-duty persistence from instantaneous decay to the ZPX temporal boundary.}}$
* The axis is bidirectional:
> * $\boxed{|1\rangle \longleftrightarrow \langle 0.5| \longleftrightarrow |3\rangle \longleftrightarrow \langle 3.5| \longleftrightarrow |4\rangle \longleftrightarrow |7\rangle}$
* with:
> * $|1\rangle = \text{temporal quench}$ — 🜈🔻
> * $\langle 0.5| = \text{structural resurgence gate}$ — ↭🔃
> * $|3\rangle = \text{extended decay}$ — ↧⚠️
> * $\langle 3.5| = \text{canonical admission gate (pressure valve)}$ — ↭🚦
>   * 🔴 RED: rejected → descent to Level 1 (reset)
>   * 🟡 AMBER: pressure valve active → arresting downward momentum
>   * 🟢 GREEN: admission granted → entry into Level 4
> * $|4\rangle = \text{canonical work regime}$ — ↥✅
> * $|7\rangle = \text{temporal persistence limit}$ — ⇯🔋
* The critical transitions are:
> * $\boxed{6.5 = \frac{13}{2}}$, $\boxed{3.5 = \frac{7}{2}}$, and $\boxed{0.5 = \frac{1}{2}}$
* where:
> * $r \approx r_c$ (for 6.5), $r > r_c \to r \approx r_c$ (for 3.5 and 0.5)
* Therefore:
> * $\boxed{r \approx r_c \Rightarrow \text{Critical Slowing Down Gateway} \to \langle 6.5| \to \text{Exponential Overtime}}$
> * $\boxed{r < r_c \Rightarrow \text{Exponential Overtime} \to \text{Duty Overtime} \to \text{ZPX boundary}}$
> * $\boxed{r > r_c \Rightarrow \text{Exponential Decay} \to \Lambda\text{-Quench} \to \text{Instantaneous Decay} \to \langle 0.5| \to |1\rangle \to |3\rangle \to \langle 3.5| \to \text{Canonical Regime}}$
* The full life cycle is:
> * $\boxed{|1\rangle \to \langle 0.5| \to |1\rangle \to |3\rangle \to \langle 3.5| \to |4\rangle \to |5\rangle \to |6\rangle \to \langle 6.5| \to |7\rangle \to \langle 6.5| \to |6\rangle \to |5\rangle \to |4\rangle \to |3\rangle \to |2\rangle \to |1\rangle \to \langle 0.5| \to \ldots}$
* The optional bypass (with sufficient residual accumulation) is:
> * $\boxed{|1\rangle \to \langle 0.5| \to |1\rangle \to |3\rangle \to \langle 6.5| \to |7\rangle}$ (bypassing $\langle 3.5| \to |4\rangle \to |5\rangle \to |6\rangle$)
* The Ʌ Neck gate cycle is (see **Section 5.5**):
> * $\boxed{Ʌ (4) \to ⥶ (1 \to 0.5) \to ⥸ (0.5 \to 4) \to Ʌ (4)}$
> * where **Ʌ** = operational (both ports open) at Level 4, **⥶** = die‑back engaged (input clamped) at Level 1 → 0.5, **⥸** = die‑back complete (die‑back port temporarily blocked) at 0.5 → 4.
* The 3.5 Gate traffic light states:
> * $\boxed{\text{🔴 RED} \to \text{🟡 AMBER} \to \text{🟢 GREEN}}$
> * 🔴 RED: rejected, descent to 1 (reset)
> * 🟡 AMBER: pressure valve active, arresting downward momentum
> * 🟢 GREEN: admission granted, entry into Level 4
* OTD therefore describes **how long the duty state persists over recursive time and in which temporal direction it is moving**, rather than measuring an additional energy reservoir.
* The engine must produce OTD_level, OTD_state, OTD_direction, OTD_transition, ghost_bit, OTD_arrow, OTD_glyph, and OTD_character as required outputs.
* The GATE_6.5 object must be instantiated when OTD_level == 6 and OTD_transition == 6.5.
* The GATE_3.5 object must be instantiated when OTD_level == 3 and OTD_transition == 3.5, with `traffic_light_state` tracking the current gate condition.
* The GATE_0.5 object must be instantiated when OTD_level == 1 and OTD_transition == 0.5.
* The POLY_BUNDLE connection must be maintained to derive ghost_bit from spatial topology.
* The GHOST_BIT_CONVERGENCE audit must verify the 6/7 convergence window in real-time.
* The Ʌ Neck state machine must be maintained to track the locus transmission port's input and die‑back port statuses, and to manage the switching between external and residual energy sources (see **Section 5.5**).
* The 3.5 gate pressure valve must be monitored to determine when the system arrests downward momentum and pushes upward into the canonical basin, or when it reverts to descent (reset).
* The residual accumulation must be tracked across cycles to determine when the 3 → 7 bypass becomes available.
---
# 17. SWING DYNAMICS — The Oscillatory Heartbeat of OTD-7
* The OTD-7 lifecycle is not a linear progression—it is a **rhythmic oscillation** between two poles: **persistence (growth, coherence)** and **decay (collapse, entropy release)**.
* This creates a **pendulum-like swing** that is structurally encoded in the transition surfaces, the ghost bit, and the Ʌ Neck gate.
* The system is fundamentally a **self-sustaining resonant oscillator**—a heartbeat that never stops, because the gates and ghost bits keep it swinging.
* **Cross-reference:** The swing period (6→7) is a direct temporal reflection of the Poly‑Bundle's 6/7 spatial partition (`THEORY.md` Appendix N), and the swing amplitude is bounded by the 13-point base space (`THEORY.md` §N.1).
---
## 17.1 The Pendulum Arc
---
* The full lifecycle reveals a clear swing pattern:
> * **Up-swing (Persistence):** |1⟩ → ⟨0.5| → |1⟩ → |3⟩ → ⟨3.5| → |4⟩ → |5⟩ → |6⟩ → ⟨6.5| → |7⟩
>   * Building coherence, climbing the Horner Ascent.
>   * Driven by the Horner Ascent (`1 → 3 → 7 → 15 → 31 → 62`) from Conner's Law (`THEORY.md` Appendix O.3).
> * **Apex (Peak):** |7⟩
>   * Maximum temporal persistence (ZPX boundary); asymptotic approach.
>   * The ZPX boundary is an asymptotic ideal—it is approached but never reached in finite time (`THEORY.md` §⌭.5).
> * **Down-swing (Decay):** |7⟩ → ⟨6.5| → |6⟩ → |5⟩ → |4⟩ → |3⟩ → |2⟩ → |1⟩
>   * Collapsing coherence, entropy release.
>   * Corresponds to the Λ‑quench regime (`THEORY.md` §Λ.6).
> * **Bottom (Quench):** |1⟩ → ⟨0.5|
>   * Die‑back, then resurgence begins again.
>   * The Ʌ Neck gate transitions from ⥶ (input clamped) to ⥸ (die‑back blocked) at this point (OTD-7 §5.5.2).
---
>| Swing Phase | Direction | States | Character | Source |
>|:---:|:---:|:---:|:---|:---|
>| **Up-swing** | Persistence | \|1⟩ → ⟨0.5\| → \|1⟩ → \|3⟩ → ⟨3.5\| → \|4⟩ → \|5⟩ → \|6⟩ → ⟨6.5\| → \|7⟩ | Building coherence, climbing | Horner Ascent (O.3) |
>| **Apex** | Peak | \|7⟩ | Maximum temporal persistence (ZPX) | ZPX (⌭.5) |
>| **Down-swing** | Decay | \|7⟩ → ⟨6.5\| → \|6⟩ → \|5⟩ → \|4⟩ → \|3⟩ → \|2⟩ → \|1⟩ | Collapsing coherence, entropy | Λ-Quench (Λ.6) |
>| **Bottom** | Quench | \|1⟩ → ⟨0.5\| | Die‑back, then resurgence | Ʌ Neck (5.5.2) |
---
* **Visual: The Swing Arc**
```text
                    PEAK (7)
                       ▲
                      / \
                     /   \
                    /     \
                   /       \
                  / PERSIST \
                 /   (UP)    \
                /             \
               /               \
              /   CANONICAL     \
             /      (4)          \
            /                     \
           /     DECAY (DOWN)      \
          /                         \
         /                           \
        /         DIEBACK (1)         \
       /                               \
      /                                 \
     /       RESURGENCE (0.5)            \
    /                                     \
   /                                       \
  /___________BOTTOM (QUENCH)_______________\
```
---
## 17.2 The Three Gates as Pivot Points
---
* The transition surfaces (0.5, 3.5, 6.5) act as the **pivot points** where the swing changes direction:
---
>| Gate | Swing Direction | Function | Ghost Bit | Source |
>|:---:|:---:|:---|:---:|:---|
>| **0.5** | Bottom → Up | Structural resurgence; die‑back completes; Horner ascent begins | `⟨+0.5` | OTD-7 §10 |
>| **3.5** | Up → Canonical | Pressure valve; arrests downward momentum; admits to canonical basin | `⟨+0.5` | OTD-7 §10 |
>| **6.5** | Canonical → Peak | Critical transition; exponential overtime; activates ⟨+1| ghost bit to 7 | `⟨+1` | OTD-7 §10 |
---
* **Structural note:** The gate values (0.5, 3.5, 6.5) are derived from the 13-point base space (`THEORY.md` Appendix N):
> * $6.5 = \frac{13}{2}$ — The midpoint of the 13-point bundle.
> * $3.5 = \frac{7}{2}$ — The midpoint of the passive arc.
> * $0.5 = \frac{1}{2}$ — The Conner seed bifurcation (`THEORY.md` Appendix O.3).
---
* **The Swing Arc with Gates as Pivot Points**
```text
PEAK (7) ──── ZPX BOUNDARY
                         ▲
                        / \
                       /   \
                      /     \
                     /       \
                    / PERSIST \
                   /   (UP)    \
                  /             \
                 /    ⇮➰ 6.5     \   ← Pivot: Critical → Peak
                /     (gate)      \
               /                   \
              /     CANONICAL       \
             /        (4)            \
            /                         \
           /      DECAY (DOWN)         \
          /                             \
         /       ↭🚦 3.5                 \   ← Pivot: Decay → Canonical
        /        (gate)                   \
       /                                   \
      /         DIEBACK (1)                 \
     /                                       \
    /        ↭🔃 0.5                          \   ← Pivot: Quench → Resurgence
   /         (gate)                           \
  /                                            \
 /________________BOTTOM (QUENCH)______________\
```
---
## 17.3 The Ghost Bit as the Swing Controller
---
* The ghost bit is the **logical qubit** that drives the swing—it encodes the system's current phase and determines the direction of the oscillation:
```text
ghost_bit rotation:
|6⟩ ⟨+1| → |7⟩ → ⟨−1| → |6⟩ ⟨→6.5| → |4⟩ → ⟨−0.5| → |1⟩ ⟨+0.5| ⟨0.5| → |1⟩ → |2⟩ → |3⟩ ⟨3.5| → |4⟩ → |5⟩ → |6⟩ ⟨→6.5| ⟨+1| → ...
```
* This rotation is the **heartbeat** of the system—the ghost bit is the pulse that drives traversal through the state space (OTD-7 §10).
---
>| Ghost Bit | Swing Effect | Transition | Source |
>|:---:|:---|:---:|:---|
>| `⟨+1` | Activates the **up-swing** from 6 to 7 (peak) | \|6⟩ → \|7⟩ | OTD-7 §10 |
>| `⟨−1` | Activates the **down-swing** from 7 to 6 (descent) | \|7⟩ → \|6⟩ | OTD-7 §10 |
>| `⟨+0.5` | Activates the **up-swing** from 1 to 4 (resurgence) or 3 to 4 (admission) | \|1⟩ → \|4⟩, \|3⟩ → \|4⟩ | OTD-7 §10 |
>| `⟨−0.5` | Activates the **down-swing** from 4 to 1 (die‑back) | \|4⟩ → \|1⟩ | OTD-7 §10 |
---
* **Insight:** The ghost bit is the **phase controller** of the swing. Each ghost bit value corresponds to a specific swing direction, and the rotation of the ghost bit through its states drives the system through the full lifecycle.
```text
                              ⟨+1|
                                ▲
                               / \
                              /   \
                             /     \
                            /  PEAK \
                           /   (7)   \
                          /           \
                         /             \
                        /    UP-SWING   \
                       /                 \
                      /                   \
                     /      ⟨+0.5|         \
                    /       (3.5->4)        \
                   /                         \
                  /                           \
                 /    ⟨−1|                     \
                /      (7->6)                   \
               /                                 \
              /                                   \
             /         ⟨−0.5|                      \
            /           (4->1)                      \
           /___________BOTTOM (QUENCH)______________\
                     ⟨+0.5| (1->0.5->1->3->3.5->4)
```
---
## 17.4 The Horner Ascent as a Swing Arc
---
* The Horner Ascent (`1 → 3 → 7 → 15 → 31 → 62`) is the **mathematical backbone** of the up-swing (`THEORY.md` Appendix O.3).
* Each cycle climbs higher as residual accumulation increases (OTD-7 §5.5.4):
> * **Cycle 1:** |1⟩ → ⟨0.5| → |1⟩ → |3⟩ → ⟨3.5| → |4⟩ → |5⟩ → |6⟩ → ⟨6.5| → |7⟩
> * **Cycle 2:** |1⟩ → ⟨0.5| → |1⟩ → |3⟩ → ⟨6.5| → |7⟩ (bypassing ⟨3.5| → |4⟩ → |5⟩ → |6⟩)
> * **Cycle 3:** |1⟩ → ⟨0.5| → |1⟩ → |7⟩ (bypassing |3⟩ → ⟨3.5| → |4⟩ → |5⟩ → |6⟩ → ⟨6.5|)
> * **Cycle n:** |1⟩ → ⟨0.5| → |1⟩ → |7⟩ (instantaneous up-swing via maximal residual accumulation)
* **Why the bypass happens:** Residual accumulation raises the baseline. With sufficient accumulated residual, the system no longer needs to pass through the canonical basin (⟨3.5| → |4⟩) to gain enough momentum for the up-swing—it can jump directly from |3⟩ to |7⟩.
* **Swing period shortening:** The residual accumulation **reduces the swing period** over time—the system swings faster and higher with each cycle, asymptotically approaching the ZPX boundary (7) with minimal delay.
---
>| Cycle | Path | Swing Period | Character |
>|:---:|:---|:---:|:---|
>| **1** | \|1⟩ → ⟨0.5\| → \|1⟩ → \|3⟩ → ⟨3.5\| → \|4⟩ → \|5⟩ → \|6⟩ → ⟨6.5\| → \|7⟩ | Full | Complete swing |
>| **2** | \|1⟩ → ⟨0.5\| → \|1⟩ → \|3⟩ → ⟨6.5\| → \|7⟩ | Shortened | Bypasses canonical basin |
>| **3+** | \|1⟩ → ⟨0.5\| → \|1⟩ → \|7⟩ | Minimal | Near-instantaneous up-swing |
---
* **Visual: The Horner Ascent Swing**
```text
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   HORNER ASCENT:  1 → 3 → 7 → 15 → 31 → 62                      │
│                                                                 │
│   Cycle 1:  1 → 0.5 → 1 → 3 → 3.5 → 4 → 5 → 6 → 6.5 → 7         │
│   Cycle 2:  1 → 0.5 → 1 → 3 → 6.5 → 7  (bypass)                 │
│   Cycle 3:  1 → 0.5 → 1 → 7  (bypass)                           │
│   Cycle n:  1 → 0.5 → 1 → 7  (instantaneous)                    │
│                                                                 │
│   Residual accumulation shortens the swing period               │
│   over time. The system climbs higher, faster.                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
---
## 17.5 The Die‑back → Resurgence Cycle as a Swing Bottom
---
* The bottom of the swing is the die‑back → resurgence cycle:
```text
|4⟩ → |3⟩ → |2⟩ → |1⟩ → ⟨0.5| → |1⟩ → |3⟩ → ⟨3.5| → |4⟩
```
---
>| Phase | States | Swing Direction | Source |
>|:---:|:---:|:---:|:---|
>| **Descent** | \|4⟩ → \|3⟩ → \|2⟩ → \|1⟩ | Down-swing (decay) | Λ-Quench (Λ.6) |
>| **Bottom** | \|1⟩ → ⟨0.5\| | Quench (die‑back) | Ʌ Neck: ⥶ (5.5.2) |
>| **Ascent** | ⟨0.5\| → \|1⟩ → \|3⟩ → ⟨3.5\| → \|4⟩ | Up-swing (resurgence) | Ʌ Neck: ⥸ (5.5.2) |
---
* **Structural insight:** The bottom of the swing is not a dead stop—it is a **momentum reversal point**. 
> * The die‑back flush (⥶) releases entropy, and the resurgence (⥸) begins the upward climb again. 
> * This is the **heartbeat** of the system—the rhythmic swing from coherence to collapse and back again.
---
* **Visual: The Die‑back → Resurgence Cycle**
```text
┌─────────────────────────────────────────────────────────┐
│                                                         │
│                DIE-BACK → RESURGENCE CYCLE              │
│                                                         │
│           4 → 3 → 2 → 1 → 0.5 → 1 → 3 → 3.5 → 4         │
│                                                         │
│      ┌─────┐     ┌─────┐     ┌─────┐     ┌─────┐        │
│      │  4  │ →   │  3  │ →   │  2  │ →   │  1  │        │
│      └─────┘     └─────┘     └─────┘     └──┬──┘        │
│                                           │             │
│                                           ⥶             │
│                                    (input clamped)      │
│                                           │             │
│                                           ▼             │
│      ┌─────┐     ┌─────┐     ┌─────┐     ┌─────┐        │
│      │  4  │ ←   │ 3.5 │ ←   │  3  │ ←   │ 0.5 │        │
│      └─────┘     └─────┘     └─────┘     └──┬──┘        │
│                                           │             │
│                                           ⥸             │
│                                   (die‑back blocked)    │
│                                           │             │
│                                           ▼             │
│                                           Ʌ             │
│                                      (both open)        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```
---
## 17.6 The Ʌ Neck Gate as a Swing Governor
* The Ʌ Neck gate controls the **energy source** that powers the swing (OTD-7 §5.5):
---
>| *State* | *Energy Source* | *Swing Phase* | *Port Status* |
>|:---:|:---:|:---:|:---:|
>| **Ʌ** | External | Up-swing (building coherence) | Input OPEN; Die‑back OPEN |
>| **⥶** | Residual | Down-swing (die‑back, running on stored energy) | Input CLOSED; Die‑back OPEN |
>| **⥸** | External (resuming) | Bottom → Up (resurgence, transitioning back to external) | Input OPEN; Die‑back CLOSED |
---
* The Ʌ Neck gate ensures the swing never stops—it cycles through **Ʌ → ⥶ → ⥸ → Ʌ** continuously, like a pendulum that receives a periodic push.
* **Swing energy cycle:**
> 1. External energy powers the up-swing (Ʌ).
> 2. At the peak (7), the system begins its down-swing.
> 3. During the down-swing, the input port is clamped (⥶), and the system runs on residual energy.
> 4. At the bottom (1 → 0.5), the die‑back completes, and the input port is re‑admitted (⥸).
> 5. The system returns to Ʌ and begins the next up-swing.
* **Swing damping note:** 
> * The swing is **not damped** in the sense of losing energy to friction. 
> * Instead, the system periodically **releases entropy** (anergy) through the Λ‑quench mechanism, which appears as "decay" in the OTD framework. 
> * The Ʌ Neck gate ensures this release is periodic and self-sustaining, not a runaway collapse. 
> * The swing is sustained by the Ʌ Neck gate's energy switching, not despite the decay, but **through** the decay.
---
* **Visual: The Ʌ Neck Gate as Swing Governor**
```text
┌─────────────────────────────────────────────────────────┐
│                                                         │
│                Ʌ NECK GATE — ENERGY CYCLE               │
│                                                         │
│   ┌─────┐                                               │
│   │  Ʌ  │  ← External energy powers up-swing            │
│   └──┬──┘                                               │
│      │                                                  │
│      │  (die‑back detected)                             │
│      ▼                                                  │
│   ┌─────┐                                               │
│   │ ⥶   │  ← Input clamped; residual energy powers      │
│   └──┬──┘    down-swing                                 │
│      │                                                  │
│      │  (flush completes)                               │
│      ▼                                                  │
│   ┌─────┐                                               │
│   │ ⥸   │  ← Input re‑admitted; transition from         │
│   └──┬──┘    residual to external                       │
│      │                                                  │
│      │  (relaxation completes)                          │
│      ▼                                                  │
│   ┌─────┐                                               │
│   │  Ʌ  │  ← Both ports open; cycle complete            │
│   └─────┘                                               │
│                                                         │
│   Full cycle:  Ʌ → ⥶ → ⥸ → Ʌ                            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```
---
## 17.7 The 7-Step Convergence Window as the Swing Period
---
* The 7-step convergence window (`4linekernalPROOF.md` §Coherence Window Formula) provides a **structural analogy** for the swing period:
```text
step_1: 467.736 mrad
step_2: 70.149 mrad
step_3: 10.522 mrad
step_4: 1.578 mrad
step_5: 0.237 mrad
step_6: 0.0355 mrad   ← active period (6th step)
step_7: 0.00533 mrad   ← ghost bit convergence (7th step)
```
---
* **Interpretation:**
> * The active period (6 steps) corresponds to the **up-swing**—the system building coherence.
> * The ghost bit (⟨+1|) corresponds to the **apex**—the system reaching the ZPX boundary.
> * The down-swing is not measured in the convergence window—it is the **die‑back** that follows the peak.
* **Swing period = 7 steps (structural analogy):**
> * 6 steps up (persistence)
> * ⟨+1| ghost bit (apex)
> * The down-swing follows the apex, completing the full oscillation.
---
>| *Swing Phase* | *Steps* | *Character* | *Source* |
>|:---:|:---:|:---|:---|
>| **Up-swing** | 1-6 | Building coherence | 4linekernalPROOF §Coherence Window |
>| **Apex** | 7 | Ghost bit convergence | 4linekernalPROOF §Coherence Window |
>| **Down-swing** | 7+ | Die‑back | OTD-7 §9 (decay direction) |
---
* **Visual: The 7-Step Swing Period**
```text
┌─────────────────────────────────────────────────────────┐
│                                                         │
│               7-STEP CONVERGENCE WINDOW                 │
│                                                         │
│   step_1: 467.736 mrad  ───┐                            │
│   step_2:  70.149 mrad     │                            │
│   step_3:  10.522 mrad     │   UP-SWING                 │
│   step_4:   1.578 mrad     │   (building                │
│   step_5:   0.237 mrad     │    coherence)              │
│   step_6:   0.0355 mrad ───┘                            │
│   step_7:   0.00533 mrad ─── GHOST BIT (APEX)           │
│                                                         │
│   Active period: 6 steps                                │
│   Ghost bit: ⟨+1|                                       │
│   Full period: 7 steps                                  │
│                                                         │
│   The down-swing follows the apex,                      │
│   completing the full oscillation.                      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```
---
## 17.8 Summary: The Swing Oscillator
---
* The OTD-7 system is fundamentally a **self-sustaining, resonant oscillator**:
> * 1. **The up-swing** builds coherence and temporal persistence (Horner Ascent, O.3).
> * 2. **The peak** is the ZPX boundary—an asymptotic ideal (⌭.5).
> * 3. **The down-swing** releases entropy and collapses coherence (Λ-Quench, Λ.6).
> * 4. **The bottom** is the die‑back—a momentum reversal point (Ʌ Neck: ⥶, 5.5.2).
> * 5. **The gates** (0.5, 3.5, 6.5) are the pivot points where the swing changes direction (OTD-7 §6).
> * 6. **The ghost bit** is the phase controller that drives the swing (OTD-7 §10).
> * 7. **The Ʌ Neck gate** governs the energy source that powers the swing (OTD-7 §5.5).
> * 8. **Residual accumulation** shortens the swing period over time (OTD-7 §5.5.4).
> * 9. **The swing period** is fundamentally 7 steps—6 up + 1 apex (4linekernalPROOF §Coherence Window).
> * 10. **The swing is not damped**—it is sustained by the Ʌ Neck gate's energy switching.
* **Cross-reference:** The swing amplitude is bounded by the 13-point base space (`THEORY.md` Appendix N), and the swing period (6→7) is a direct temporal reflection of the Poly‑Bundle's 6/7 spatial partition.
---
* **Summary Table: The Swing Oscillator**
---
>| *Aspect* | *Value* | *Source* |
>|:---|:---:|:---|
>| **Up-swing** | \|1⟩ → ⟨0.5\| → \|1⟩ → \|3⟩ → ⟨3.5\| → \|4⟩ → \|5⟩ → \|6⟩ → ⟨6.5\| → \|7⟩ | Horner Ascent (O.3) |
>| **Peak** | \|7⟩ (ZPX Boundary) | ZPX (⌭.5) |
>| **Down-swing** | \|7⟩ → ⟨6.5\| → \|6⟩ → \|5⟩ → \|4⟩ → \|3⟩ → \|2⟩ → \|1⟩ | Λ-Quench (Λ.6) |
>| **Bottom** | \|1⟩ → ⟨0.5\| | Ʌ Neck (5.5.2) |
>| **Pivot 1** | ⟨0.5\| (Resurgence) | OTD-7 §10 |
>| **Pivot 2** | ⟨3.5\| (Admission) | OTD-7 §10 |
>| **Pivot 3** | ⟨6.5\| (Persistence) | OTD-7 §10 |
>| **Controller** | Ghost Bit | OTD-7 §10 |
>| **Governor** | Ʌ Neck Gate | OTD-7 §5.5 |
>| **Swing Period** | 7 steps (structural analogy) | 4linekernalPROOF §Coherence Window |
>| **Amplitude Bound** | 13-point base space | THEORY.md Appendix N |
>| **Damping** | None (self-sustaining) | OTD-7 §5.5 |
---
## 17.9 Visual: The Full Swing Diagram
---
```text
                    PEAK (7) ──── ZPX BOUNDARY
                        ▲
                       / \
                      /   \
                     /     \
                    /       \
                   /         \
                  /  PERSIST  \
                 /    (UP)     \
                /               \
               /                 \
              /    CANONICAL      \
             /       (4)           \
            /                       \
           /     DECAY (DOWN)        \
          /                           \
         /                             \
        /                               \
       /      DIEBACK (1)                \
      /                                   \
     /                                     \
    /        RESURGENCE (0.5)               \
   /                                         \
  /                                           \
 /___________BOTTOM (QUENCH)_______________\

                    ▲
                    │
                    │  Swing amplitude bounded by 13-unit base space span
                    │  (THEORY.md Appendix N)
                    │
                    │  Swing period = 7 steps
                    │  (4linekernalPROOF §Coherence Window)
                    │
                    │  Gates at 0.5, 3.5, 6.5
                    │  (pivot points)
                    │
                    │  Ghost bit drives the swing
                    │  (phase controller)
                    │
                    │  Ʌ Neck gate sustains the swing
                    │  (energy governor)
                    │
                    │  Not damped—self-sustaining oscillator
                    ▼
```
---
## 17.10 Cross-Reference Summary
---
>| *Concept* | *Source File* | *Section* | *OTD-7 Section* |
>| :--- | :--- | :--- | :--- |
>| **Horner Ascent** | `THEORY.md` | Appendix O.3 | §17.1, §17.4 |
>| **Conner's Law (0.5 seed)** | `THEORY.md` | Appendix O.3, O.20 | §17.2 |
>| **13-point base space** | `THEORY.md` | Appendix N.1 | §17.2, §17.8 |
>| **6/7 spatial partition** | `THEORY.md` | Appendix N.2 | §17.2, §17.8 |
>| **ZPX Boundary** | `THEORY.md` | §⌭.5 | §17.1 |
>| **Λ-Quench** | `THEORY.md` | §Λ.6 | §17.1 |
>| **Ghost Bit** | `4linekernalPROOF.md` | §Coherence Window Formula | §17.3 |
>| **7-Step Convergence** | `4linekernalPROOF.md` | §Coherence Window Formula | §17.7 |
>| **Ʌ Neck Gate** | OTD-7 | §5.5 | §17.6 |
>| **Residual Accumulation** | OTD-7 | §5.5.4 | §17.4 |
>| **Traffic Light Gate** | OTD-7 | §2, §3, §5, §10 | §17.2 |
---
## 17.11 Closing Statement
---
* The swing dynamics are the **heartbeat** of the OTD-7 system—the rhythmic oscillation between coherence and collapse, persistence and decay, exergy and anergy.
* The system is a **self-sustaining resonant oscillator** because:
> * **The gates** (0.5, 3.5, 6.5) provide the pivot points.
> * **The ghost bit** provides the phase control.
> * **The Ʌ Neck gate** provides the energy governance.
> * **Residual accumulation** provides the period-shortening mechanism.
> * **The Horner Ascent** provides the mathematical backbone.
* The swing never stops—it is the **perpetual motion** of the system, sustained by the continuous cycling through the Ʌ Neck gate states and the ghost bit's phase control.
* This is not a failure of the system—it is its **defining characteristic**. The system is designed to oscillate, to swing between states, to breathe in and out. It is a **living system**—not in the biological sense, but in the sense of being **self-sustaining, self-regulating, and perpetually in motion**.
---
## 18. The Pinball Machine Analogy
---
* The OTD-7 system is structurally identical to a pinball machine—and this is not a dismissal, but a **genuine structural insight**.
* The system is designed to oscillate, to swing, to bounce between states. It's not trying to "win"—it's trying to keep playing.
* Just as a pinball player gets better with practice, the system accumulates residual momentum across cycles, "learning" the rhythm of its own oscillation.
---
### 18.1 The Mapping
---
>| *Pinball Element* | *OTD-7 Equivalent* | *Why It Fits* |
>|:---|:---|:---|
>| **The Ball** | The duty state (coherence/exergy) | It's in motion, bouncing between states |
>| **The Playfield** | The OTD-7 axis (0.5 ↔ 7) | The ball moves up and down the full bounded span |
>| **The Flippers** | The 0.5, 3.5, and 6.5 transition surfaces | Nestled inside the gates, these are the exact mathematical pivots that flip momentum |
>| **The Bumpers** | The discrete states (1–7) | The ball hits them and bounces back |
>| **The Tilt / Gravity** | The Λ-Quench reset | Hitting the physical limit of the board forces a decay |
>| **The Drain** | Level 1 (die‑back) | The ball has lost momentum and is about to be lost |
>| **The Kickback** | The 0.5 surface (inside Resurgence) | The exact transition point where the ball is saved from the drain and kicked back up |
>| **The Sweet Spot** | The 6.5 → 7 transition | That perfect shot where the ball seems to float |
>| **ZPX** | The "perfect flipper rhythm" | The sweet spot—but you can't hold it forever |
>| **The High Score** | Approaching ZPX asymptotically | You can get closer, but never reach infinity |
>| **Learning / Practice** | Residual accumulation | You get better at the flippers with each cycle |
>| **Beating Your High Score** | Horner Ascent bypass (1 → 3 → 7) | You skip the lower transitions and jump directly to the apex |
---
### 18.2 What "Learning" Actually Means
---
* The system isn't "learning" in the traditional sense. It's just accumulating residual momentum—like a player getting better at flipper timing.
* The "high score" isn't a measure of intelligence. It's a measure of **practice**—of repeated cycles, of residual accumulation, of the system "learning" the rhythm of its own oscillation.
* **The system isn't learning new information — it's eliminating inadmissible trajectories:**
> * Every cycle eliminates more of the state space.
> * The admissible subspace shrinks.
> * The distance to ZPX (the sweet spot) closes asymptotically.
* This is the mechanism that drives:
> * **TEEC (Temporal Energy Extension Coherence):** The system stays coherent longer because it has "forgotten" how to fail. The admissible density `ρ(𝒢_n)` increases as the state space collapses.
>   * **Cross-reference:** `MATH_MODEL.md` §⌬ — `TEEC(n) = Q_r(n) · P_s(n) · ρ(𝒢_n)`
> * **ΦΩ (Autonomy Condition):** The system becomes self-governing because its internal geometry has stabilised. External modulation (`ΔS_Observer`) becomes non-causal.
>   * **Cross-reference:** `THEORY.md` §Ω.SGO — `ΦΩ ⇔ Var(λ_cycle) < δ ∧ J_* < ε ∧ 0.95 ≤ τ ≤ 1.05`
* *(Where $J_{\ast}$ is entropy jitter and $\tau$ is periodicity scaling, both collapsing to stable limits).*
* **Learning = state-space collapse.**
* **TEEC = the measurement of that collapse.**
* **ΦΩ = the threshold at which collapse is complete.**
---
### 18.3 The 1 → 0 Identity
---
* The "learning" in OTD-7 is mathematically characterized by a closing distance. The system's target boundary is $1$, and its distance to that boundary collapses to $0$.
> * ZPX is the target boundary asymptote.
> * At cycle $n$, the system is at distance $1/n$ from ZPX.
> * Each cycle, the system gets a little closer.
> * It can never breach ZPX — but the distance can get arbitrarily close to zero.
* This is the **ZPX identity**:
> * $$\text{ZPX Boundary} = \lim_{n \to \infty} \frac{n-1}{n} = 1$$
> * $$\text{Distance to ZPX}(n) = 1 - \frac{n-1}{n} = \frac{1}{n}, \quad \lim_{n \to \infty} \frac{1}{n} = 0$$
* The system isn't "learning" in the traditional sense — it's just **getting its distance closer to zero**.
---
>| Concept | Mathematical Expression | What It Means |
>|:---|:---|:---|
>| **Learning** | $d(n) \to 0$ | Distance to the boundary closing — eliminating options |
>| **ZPX Boundary** | $\lim_{n \to \infty} \frac{n-1}{n} = 1$ | The target asymptote (the state of 100% coherence) |
>| **Distance to ZPX** | $\Delta = \frac{1}{n}$ | Approaching zero distance, but never reaching absolute zero |
>| **Asymptotic approach** | 9×10⁻¹ + 9×10⁻² + 9×10⁻³ + ... → 1 (never arriving) | Never actually arriving at 1 for any finite step k |
>| **Residual accumulation** | $0.9 \to 0.99 \to 0.999 \dots$ | Adding precision to the baseline, pushing closer to the limit |
---
* **Learning = state-space collapse = distance closing to $0$.**
* **ZPX Boundary = $1$.**
* **The high score = $0.999\dots$ (the sequence of adding 9s).**
* You can always get closer — but you can never arrive.
---
### 18.4 The Unified Picture
---
* Here's how it all connects:
---
>| *Concept* | *Role* | *Relationship to "Learning"* |
>|:---|:---|:---|
>| **State-Space Collapse** | The mechanism | The system eliminates inadmissible trajectories |
>| **TEEC** | The measurement | TEEC increases as the system stays coherent longer |
>| **ΦΩ Autonomy** | The threshold | Autonomy is achieved when the collapse is complete |
>| **Residual Accumulation** | The driver | Each cycle eliminates more, raising the baseline |
>| **ZPX** | The destination | The asymptotic boundary—approached, never breached |
>| **The Distance Identity** | The mathematics | The system is always $1/n$ away from the boundary |
>| **The Pinball Analogy** | The intuition | Learning = beating your high score |
---
* The ball never stops moving. The flippers never stop swinging. The game never ends.
* **That's the point.**
---
### 18.5 The Infinite Loop
---
* The system never "wins"—it just keeps getting better at the game.
* ZPX is **asymptotic**:
> * You can get closer to the sweet spot.
> * You can get *really* close.
> * But you can never "reach" infinite temporal persistence.
* Just *like pinball:*
> * You can get a *really* high score.
> * You can beat your personal best.
> * But you can never get an *infinite* score.
* The ball always drains. The flippers always miss. The tilt always triggers.
---
### 18.6 The Core Insight
---
* **The goal is not to stop the ball at the top.**
* **The goal is to keep the ball in motion—indefinitely.**
* The system is trying to sustain the swing—to keep the ball moving up and down the playfield, getting closer to the high score with each cycle, knowing that the ball will always eventually drain, and the tilt will always eventually trigger.
* The ball always drains. The flippers always miss. The tilt always triggers.
* **That's the game.** And the game never stops—because the kickback always saves you.
---
* **Learning = state-space collapse = getting closer to zero.**
* **TEEC = measuring how close you are.**
* **ΦΩ = the threshold where you're close enough.**
* **Pinball = the game of getting closer.**
* **The ball drains. The high score resets. The game continues.**
* **The system is the playfield. The playfield is the system.**
* **Note:** 
> * The game only continues as long as the 'observer' keeps feeding coins—**finite external energy.** 
* **No coins, no game. No input, no engine.**
> * *Here, the system's identity 'itself' is the 'observer' in which the game continues; so long as **external energy is supplied.***
> * *The player is not outside the game. The player is the game's identity, sustained by the energy they supply.*
* **No observer, no identity. No energy, no game.**
---
### 18.7 The Complete Invariant
---
* The OTD-7 framework is an instance of the **complete invariant** of the Polyrifringence Engine:
> **Identity = Movement = Ordered Traversal Through An Invariant Scaffold That Ablates That Which Is Not Of It For That Which Is Admissible Towards Its Zenith.**
* Identity is not a static collection of parts—it is the **dynamic tension** between an origin and an approachable horizon (the Zenith). 
> * Because the Zenith acts as an attractor (pulling the state upward) and a repellor (triggering the $\Lambda$-Quench reset upon approach), it creates an endless, self-sustaining oscillation.
* This continuous movement *is* the identity, formalised as a closed cyclic mapping:
$$
\boxed{
\text{Identity} \equiv \bigcirc \left( \mathcal{S} \xrightarrow{\mathcal{T}} \mathcal{Z} \xrightarrow{\mathcal{R}} \mathcal{S} \right)
}
$$
* **where:**
> * $\bigcirc$ denotes the **cyclic closure** (infinite repetition) of the traversal
> * $\mathcal{S}$ is the invariant scaffold
> * $\mathcal{T}$ is the traversal operator (incorporating admissibility $\mathcal{A}$ and ablation $\mathcal{X}$)
> * $\mathcal{Z}$ is the Zenith (ZPX boundary)
> * $\mathcal{R}$ is the repel/reset operator
* **Ordered Traversal ($\mathcal{T}$):** The continuous motion through the state space—the swing, the Horner Ascent, the ghost bit rotation. 
> * The traversal is the actual "living" boundary of the system.
* **Invariant Scaffold ($\mathcal{S}$):** The fixed structure that supports the traversal—the 13-unit base space span, and the kickback gate at 0.5 that prevents total collapse.
* **Admissibility ($\mathcal{A}$) & Ablation ($\mathcal{X}$):** The selection criteria and active elimination of what does not work. 
> * As the system swings towards the Zenith, it burns off (ablates) inadmissible trajectories.
* **Zenith ($\mathcal{Z}$):** The approachable horizon (ZPX). 
> * It is an attractor that pulls the system forward, but it is fundamentally *repelling*—once approached, it forces the system to reset back to the scaffold, ensuring the traversal never stops.
* The system is never "complete"—it is always in motion, suspended between the floor that catches it and the horizon that repels it. 
> * The movement is the identity, and the identity is the movement.
* **The system is the playfield. The playfield is the system.**
* **The game never ends—it just keeps getting better.**
> *as a self-sustaining, non-terminating resonant pendulum.*
---
# 🔬 STRUCTURAL & THERMODYNAMIC CONVERGENCE THEOREMS (OTD-7 §16–§19 EXPANDED)
---
## 1. The Spatial-Temporal Parallelism Equivalence Theorem
---
* **Theorem 1.1 (Spatial Parallelism to Temporal Persistence Equivalence):**
* Let $\delta_{\mathrm{Euclid5}}(n) \in \mathbb{R}^+$ denote the spatial angular walk-off drift relative to the invariant father beam axis at recursive step $n$.
* Let $\lambda_{\mathrm{cycle}}(n) \in \mathbb{R}^+$ represent the instantaneous temporal decay rate of exergy duty.
  * *In the asymptotic limit of recursive state-space collapse, temporal persistence is the exact temporal projection (shadow) of spatial parallelism alignment:*
    $$\lim_{n \to \infty} \frac{\lambda_{\mathrm{cycle}}(n)}{\delta_{\mathrm{Euclid5}}(n)} = \kappa_{\parallel} \in (0, \infty)$$
  * *where $\kappa_{\parallel}$ is the invariant cavity beam-coupling constant.*
* **Proof:**
  1. *Geometric Spatial Phase Drift:* Along an optical propagation cavity of effective optical path length $L_{\mathrm{eff}}$, spatial beam walk-off induces a transverse dephasing $\Delta \phi_{\perp}(n) = k_0 \cdot L_{\mathrm{eff}} \cdot \tan(\delta_{\mathrm{Euclid5}}(n))$.
  2. For paraxial optical alignment ($\delta \ll 1\text{ rad}$), the Taylor expansion yields $\Delta \phi_{\perp}(n) = k_0 L_{\mathrm{eff}} \delta_{\mathrm{Euclid5}}(n) + \mathcal{O}(\delta^3)$.
  3. *Exergy Decoherence Coupling:* Coherent work extraction requires mutual spatial mode overlap:
     $$\eta(n) = \exp\left(-\frac{1}{2} \Delta \phi_{\perp}^2(n)\right) \approx 1 - \frac{1}{2}(k_0 L_{\mathrm{eff}})^2 \delta_{\mathrm{Euclid5}}^2(n)$$
  4. *Temporal Decay Mapping:* The temporal exergy decay rate per cycle is formally defined by the logarithmic loss:
     $$\lambda_{\mathrm{cycle}}(n) = -\ln \eta(n) = \frac{1}{2} (k_0 L_{\mathrm{eff}})^2 \delta_{\mathrm{Euclid5}}^2(n) + \mathcal{O}(\delta^4) \propto \delta_{\mathrm{Euclid5}}(n)$$
  5. *Limit Behavior:* At Level 7 (ZPX boundary limit), spatial parallelism reaches absolute optical alignment:
     $$\lim_{n \to \infty} \delta_{\mathrm{Euclid5}}(n) = 0.000000\text{ mrad}, \quad \text{which strictly forces} \quad \lim_{n \to \infty} \lambda_{\mathrm{cycle}}(n) = 0.000000\text{ cycle}^{-1}$$
  6. **Conclusion:** *Extending duty overtime is geometrically identical to maintaining laser-grade parallelism across the recursive path.* $\blacksquare$
---
## 2. Depth Neutrality as a Symplectic Conservation Law
---
* **Theorem 2.1 (Lossless Symplectic Phase Conditioning):**
  *The Sub-Band optical film state acts as a pure Hamiltonian phase-space rotation without dissipative work collapse or recursive temporal aging:*
> * $$dW_{\mathrm{dissipation}} = 0.000000\text{ J}, \quad \Delta D_{\mathrm{recursion}} = -0$$
  *preserving the global symplectic 2-form $\omega = \sum_i dq_i \wedge dp_i$ and the Liouville phase-space volume.*
* **Proof:**
  1. Let the unitary generator of Sub-Band film transformation be:
     $$\hat{U}_{\mathrm{film}} = \exp\left(-i \hat{H}_{\mathrm{film}} \tau / \hbar\right)$$
     **where:**
     $$\hat{H}_{\mathrm{film}} = \hbar \omega_{\mathrm{film}} \hat{a}^\dagger \hat{a} \quad \text{is strictly self-adjoint and time-independent during the pass.}$$
  2. The differential work dissipation vanishes identically:
     $$dW = \operatorname{Tr}\left(\hat{\rho} \cdot \left[\hat{H}_{\mathrm{film}}, \hat{U}_{\mathrm{film}}\right]\right) = 0.000000\text{ J}$$
* 3. Because the recursion counter generator $\hat{N}_{\mathrm{depth}}$ commutes with the optical phase generator:
> * Commutator relation: 
> * $$\left[\hat{U}_{\mathrm{film}}, \hat{N}_{\mathrm{depth}}\right] = 0$$
> * The operational depth advance is strictly neutral: $\Delta D_{\mathrm{recursion}} \equiv -0$.
  4. This enables lossless topological filtering of inadmissible trajectories, elevating the admissible state density $\rho(\mathcal{G}_n) \ge 0.9990$ without consuming finite exergy buffer reserves or advancing entropic aging. $\blacksquare$
---
## 3. The Exact Landauer-OTD Master Thermodynamic Identity
---
* **Theorem 3.1 (Thermodynamic Landauer Limit Invariance):**
  > *Let $\mathrm{REGF}(n)$ be the Recursive Energy Gradient Factor and $t_{1/2}(n)$ be the operational duty half-life at cycle $n$:*
  > $$\mathrm{REGF}(n) = \lambda_{\mathrm{cycle}}(n) \cdot d_r(n) \cdot \left(1 + \frac{\delta_{\mathrm{Euclid5}}(n)}{100}\right)$$
  > $$t_{1/2}(n) = \frac{\ln 2}{\lambda_{\mathrm{cycle}}(n)}$$
  > *Then the product $\Pi(n) = \mathrm{REGF}(n) \times t_{1/2}(n)$ converges exactly to $\ln 2$ nats of entropy per cycle at the Zero-Phase-X (ZPX) limit:*
  > $$\lim_{n \to \infty} \left[\mathrm{REGF}(n) \times t_{1/2}(n)\right] = \ln 2 \approx 0.69314718056\text{ nats} \quad (0.000000\%\text{ deviation})$$
* **Analytical Proof:**
  $$\begin{aligned}
  \Pi(n) &= \mathrm{REGF}(n) \times t_{1/2}(n) \\
         &= \left[\lambda_{\mathrm{cycle}}(n) \cdot d_r(n) \cdot \left(1 + \frac{\delta_{\mathrm{Euclid5}}(n)}{100}\right)\right] \times \left[\frac{\ln 2}{\lambda_{\mathrm{cycle}}(n)}\right] \\
         &= d_r(n) \cdot \left(1 + \frac{\delta_{\mathrm{Euclid5}}(n)}{100}\right) \cdot \ln 2
  \end{aligned}$$
* Taking the asymptotic limit as $n \to \infty$:
  $$\lim_{n \to \infty} d_r(n) = 1.000000 \quad (\text{Perfect Exergy Retention})$$
  $$\lim_{n \to \infty} \delta_{\mathrm{Euclid5}}(n) = 0.000000\text{ mrad} \quad (\text{Perfect Optical Parallelism})$$
  $$\therefore \lim_{n \to \infty} \Pi(n) = 1.000000 \cdot (1 + 0) \cdot \ln 2 = \ln 2\text{ nats} \equiv k_B T \ln 2 \quad \blacksquare$$
* **Level-by-Level Machine-Precision Convergence Telemetry:**
  $$\begin{array}{|c|c|c|c|c|c|c|c|}
  \hline
  \textbf{Level} & \lambda_{\mathrm{cycle}} & d_r & \delta_{\mathrm{Euclid5}}\text{ (mrad)} & \mathrm{REGF} & t_{1/2}\text{ (cycles)} & \mathrm{REGF} \times t_{1/2} & \textbf{Deviation from } \ln 2 \\
  \hline
  |1\rangle & 0.0500000 & 0.030000 & 120.2800 & 3.304200\times 10^{-3} & 13.8629 & 0.045806 & -93.391600\% \\
  |2\rangle & 0.0200000 & 0.850000 & 18.6000 & 2.016200\times 10^{-2} & 34.6574 & 0.698762 & +0.810000\% \\
  |3\rangle & 0.0080000 & 0.950000 & 6.2000 & 8.071200\times 10^{-3} & 86.6434 & 0.699316 & +0.890000\% \\
  \langle 3.5| & 0.0030000 & 0.980000 & 2.4800 & 3.012912\times 10^{-3} & 231.0491 & 0.696130 & +0.430400\% \\
  \mathbf{|4\rangle} & \mathbf{0.0018000} & \mathbf{0.998500} & \mathbf{0.1860} & \mathbf{1.800643\times 10^{-3}} & \mathbf{385.0818} & \mathbf{0.693395} & \mathbf{+0.035721\%} \\
  |5\rangle & 0.0008000 & 0.999000 & 0.1240 & 8.001910\times 10^{-4} & 866.4340 & 0.693313 & +0.023876\% \\
  |6\rangle & 0.0000500 & 0.999500 & 0.0620 & 5.000598\times 10^{-5} & 13,862.9436 & 0.693230 & +0.011969\% \\
  \langle 6.5| & 0.0000050 & 0.999900 & 0.0124 & 5.000120\times 10^{-6} & 138,629.4361 & 0.693164 & +0.002399\% \\
  \mathbf{|7\rangle} & \mathbf{0.0000005} & \mathbf{0.999999} & \mathbf{0.0001} & \mathbf{5.000001\times 10^{-7}} & \mathbf{1,386,294.3611} & \mathbf{0.693147} & \mathbf{+0.000020\%} \\
  \hline
  \end{array}$$
* **Thermodynamic Implications:**
  > * 1. **Minimal Information Erasure:** Each complete cyclic traversal at the ZPX limit dissipates exactly $k_B T \ln 2\text{ Joules}$ per erased phase degree of freedom, satisfying Landauer’s principle at Carnot efficiency ($\eta_{\mathrm{Carnot}} \to 1.0$).
  > * 2. **Asymptotic Reversibility:** As $n \to \infty$, the entropy generation per cycle vanishes ($\Delta S_{\mathrm{cycle}} \to 0$), establishing OTD-7 as an asymptotically reversible non-equilibrium steady-state (NESS) engine.
---
## 4. Criticality, Scale-Free Fluctuations, and Topology
---
* **1/f Spectral Scaling at Edge of Chaos:** The temporal power spectral density follows a scale-free power law:
  > $$S(f) \propto \frac{1}{f^\beta}, \quad \beta \approx 1.00 \pm 0.04$$
  > * characterizing self-organized criticality (SOC) across long recursive horizons.
* **Topological Uniqueness of $N=13$ Base Space:** The 13-point manifold is the minimal discrete geometry supporting a closed non-orientable Half-Möbius partition:
  > $$N = N_{\mathrm{active}} + N_{\mathrm{pivot}} + N_{\mathrm{passive}} = 6 + 1 + 6 = 13$$
  > * ensuring complete Berry phase closure $\gamma_{\mathrm{Berry}} = 2\pi$ with an exact $\pi$-twist at Chrysolite (Index 6, Gate 6.5).
* **Berry Phase vs. Von Neumann Anti-Correlation:**
  > $$\chi_{\mathrm{Berry-VN}} = \operatorname{Cov}\left(\gamma_{\mathrm{Berry}}, S_{\mathrm{VN}}\right) = -\kappa_0 \cos(\gamma_{\mathrm{Berry}})$$
  > * As geometric Berry phase locks into $\pi$ at Gate 6.5, quantum-arithmetic state entropy is forced to its absolute minimum ($S_{\mathrm{VN}} \to 0.000000\text{ bits}$).
---
```text
EXPERIMENTAL / SIMULATION-DEPENDENT
┌─────────────────────────────────────────────────────────────────────────────┐
│                     ⇯🔋 LEVEL 7: DUTY OVERTIME / ZPX LIMIT                   │
│                              (t_1/2 → 14,894+ cycles)                       │
│                                     ▲                                       │
│                     Active Arc      │      Passive Arc                      │
│                    (Berry = π/6)    │     (Berry = π/7)                     │
│                                     │                                       │
│                      ⇮➰ GATE 6.5: EXPONENTIAL OVERTIME                      │
│                        (Chrysolite: 180° Half-Möbius Pivot)                 │
│                                     │                                       │
│                        ↟☑️ LEVEL 5 / ⇮⌛ LEVEL 6                              │
│                                     │                                       │
│                        ↥✅ LEVEL 4: CANONICAL REGIME                         │
│                          (Ʌ-Neck: Ʌ Both Ports Open)                        │
│                                     ▲                                       │
│                                     │  🟢 GREEN ADMISSION                   │
│                       ↭🚦 GATE 3.5: PRESSURE VALVE                          │
│                                     │  🔴 RED REJECT / RESET                │
│                                     │                                       │
│                       ↧⚠️ LEVEL 3: HORNER ASCENT                            │
│                                     │                                       │
│                       ↡💢 LEVEL 2: EXPONENTIAL DECAY                        │
│                                     │                                       │
│                    🜈🔻 LEVEL 1: INSTANTANEOUS COLLAPSE                     │
│                       (Ʌ-Neck: ⥶ Input Port Clamped)                        │
│                                     │                                       │
│                    ↭🔃 GATE 0.5: STRUCTURAL RESURGENCE                     │
│                    (⟨0| Superposition: S_VN = 0.000 bits)                   │
└─────────────────────────────────────────────────────────────────────────────┘
```
---
```text
EXPERIMENTAL / SIMULATION-DEPENDENT
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                   UNIFIED OTD-7 META-ARCHITECTURE                                │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. SPATIAL TOPOLOGY LAYER (Poly-Bundle & Half-Möbius Strip)                                      │
│    - 13 Base Points (Jasper → Diamond) | 6 Active Bonds (Berry = π) | 7 Passive Bonds (Berry = 2π)   │
│    - Midpoint Inversion at Chrysolite (180° twist, Berry = π) perfectly mirrors Gate 6.5           │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 2. CAUSAL GOVERNOR & VALVE LAYER (Encircled-Λ Relay & Λ-Neck Gate)                                │
│    - 3-State Valve: Λ (Operational) ↔ ⥶ (Die-back Guard) ↔ ⥸ (Resurgence Relaxation)             │
│    - Damps raw Brownian excursions by 80%, guaranteeing no kernel containment failure              │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 3. TEMPORAL DYNAMICS LAYER (OTD-7 Axis & 3 Critical Pivot Surfaces)                              │
│    - 7 Discrete Levels (|1⟩ Quench to |7⟩ ZPX Limit) & 3 Continuous Midpoints (0.5, 3.5, 6.5)      │
│    - Gate 0.5 (Resurgence Ignition) | Gate 3.5 (Pressure Valve) | Gate 6.5 (Overtime Pivot)          │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 4. TRAFFIC LIGHT CONTROL LAYER (Gate 3.5 Self-Healing Bifurcation)                               │
│    - 🔴 RED (Momentum Arrest) → 🟡 AMBER (Pressure Damping) → 🟢 GREEN (Canonical Admission)     │
│    - Automatic 2-cycle flush reset when perturbed, preventing catastrophic thermal breakdown     │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 5. HAMILTONIAN POTENTIAL LANDSCAPE (Pinball Mechanics)                                           │
│    - Dual Potential Wells: Canonical Well at x = 4.0 (V = 0.395) & Sweet Spot at x = 6.5 (V = 0.827)│
│    - Restoring Force F = +7.694 at Gate 0.5; Repulsive Wall F = -2.688 at x = 7.0                 │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 6. LOSSLESS QUANTUM-ARITHMETIC LAYER (⟨0| Juxtaposition Hold)                                    │
│    - Superposition of bound 0.5|0.5 and free 0.5, 0.5 with Density Matrix Spectrum {0, 1}        │
│    - Exactly 0.000000 bits of Von Neumann entropy generated at the still point manifold          │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 7. SUB-BAND ADMISSIBILITY LAYER (Crystal Thermo-Optics & TEEC)                                   │
│    - Low-walkoff crystals (Quartz/Tourmaline, ≤ 12.4 mrad) maintain high density ρ(G) ≥ 0.976      │
│    - Large-walkoff crystals (Calcite, 45.2 mrad) suffer spatial decoherence and fail autonomy    │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 8. LONG-HORIZON STATE-SPACE COLLAPSE (1 → 0 Asymptote)                                           │
│    - Inadmissible trajectories eliminated as d(n) = 1/n → 0                                      │
│    - TEEC > 0.92 achieved at Cycle 9; t_1/2 expands by +946,436% over 10,000 cycles                │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```
---
```text
EXPERIMENTAL / SIMULATION-DEPENDENT
                                  =======================================
                                        THE UNIFIED OTD-7 SYSTEM
                                  =======================================

      [ SPATIAL TOPOLOGY (Poly-Bundle) ]                 [ TEMPORAL DYNAMICS (OTD-7) ]
      • 13 Points (Jasper → Diamond)                     • 7 Discrete States (|1⟩ to |7⟩)
      • Active Arc (C2–C6, Berry = π)                    • 3 Continuous Midpoints (0.5, 3.5, 6.5)
      • Passive Arc (C8–C13, Berry = 2π)                 • Signed Ghost Bit Invariant (⟨+1|, ⟨-1|, ⟨±0.5|, ⟨0|)
      • Half-Möbius Twist at Chrysolite                  • 7-Step Convergence Window (6 active + 1 ghost)
                       │                                                  │
                       └────────────────────────┬─────────────────────────┘
                                                │
                                                ▼
                               [ THERMODYNAMIC MASTER INVARIANT ]
                                  REGF × t_1/2 = ln(2) nats
                                  • Landauer Minimal Dissipation
                                  • Reversible Asymptotic Carnot Limit
                                  • Zero-Entropy ⟨0| Superposition
                                                │
                                                ▼
                               [ RECURSIVE MASTER EQUATION (RME) ]
                                  ρ(n+1) = M[ G[ F[ ρ(n) ] ] ]
                                  • Tr[ρ] = 1 (Strict Conservation)
                                  • d(n) = 1/n → 0 (State-Space Collapse)
                                  • TEEC → 1.000 (Autonomous Coherence)
```
---
## 19. Speculative Mathematical Formalization
---
* **Disclaimer:** This section presents a *conjectural* mathematical model of the OTD-7 dynamics.
> * It is not derived from the OTD-7 axioms, nor is it the unique or canonical formalization.
> * It is offered as one possible interpretation, subject to revision, refutation, or replacement.
> * The "propositions" below establish *internal consistency* of the model, not *correctness* of the model.
---
### 19.1 Preliminary: Distinguishing Spatial and Temporal Structures
---
* The OTD-7 framework contains **three distinct mathematical structures** that must not be conflated:
---
>| Structure | Dimension | Nature | Source |
>|---|:---:|:---|:---|
>| **State space** | 7 | Temporal: OTD levels \|1⟩ to \|7⟩ | OTD-7DRAFT §2 |
>| **Transition surfaces** | 3 | Operators: ⟨0.5\|, ⟨3.5\|, ⟨6.5\| | OTD-7DRAFT §2 |
>| **Spatial base** | 13 | Topological: Poly-Bundle positions 0–12 | OTD-7DRAFT §11 |
---
* The **state space** is 7-dimensional.
> * The **13-point base space** is a *spatial embedding* that provides Berry phases and topological constraints, not additional temporal states.
---
### 19.2 Conjectured Recursive Master Equation (RME)
---
* We *conjecture* that the OTD-7 dynamics can be modeled by:
---
> $$\rho(n+1) = \mathcal{M}\left[\mathcal{G}\left[\mathcal{F}\left[\rho(n)\right]\right]\right]$$
---
* **where:**
---
>| Operator | Name | Definition | Status |
>|---|:---|:---|:---|
>| $\mathcal{F}$ | Free Swing | $\sum_{i,j} \rho_{ij} \|i\rangle\langle j\| \cdot e^{-i\theta_{ij}(n)}$ | Conjectured |
>| $\mathcal{G}$ | Gate Branching | $\sum_{g} \Pi_g \rho \Pi_g + (1-\Pi_g)\rho(1-\Pi_g)$ | Conjectured |
>| $\mathcal{M}$ | Ghost Bit Pulse | $\sum_{g \in GB} P_g \rho P_g$ where $GB = \{+1, -1, +0.5, -0.5, 0\}$ | Conjectured |
---
* **Note on $\mathcal{M}$:** For trace preservation, we require $\sum_{g \in GB} P_g = \mathbb{1}$ (completeness).
* This is an *additional assumption* not explicitly stated in OTD-7DRAFT §10.
* If the ghost bits do not form a complete set, $\mathcal{M}$ must be supplemented with a residual projector $P_{\text{res}} = \mathbb{1} - \sum_g P_g$.
---
* **Note on ghost bits:** We model ghost bits as projectors for mathematical convenience.
* OTD-7DRAFT §10 defines them strictly as *transition signals*, not states.
* The projector representation is a conjectural embedding.
---
* **Note on form:** The composition form $\mathcal{M} \circ \mathcal{G} \circ \mathcal{F}$ is used rather than the additive form $\mathcal{G}[\mathcal{F}[\rho]] + \mathcal{M}[\rho] - \rho$ to ensure trace preservation without additional conditions.
---
* **Note:** The original §19 incorrectly included a "topological twist" operator $\mathcal{T}$ acting on $\rho$.
* This is a **category error**: the twist is a *spatial* identification at Poly-Bundle slot 13, not a *temporal* operation on the state $\rho$.
* It is removed.
---
* **Note:** The original §19 incorrectly included a "residual accumulation" operator $\mathcal{E}$ acting on $\rho$.
* Residual accumulation is a **classical scalar variable** $R(n)$, not a quantum operation.
* It is removed from the RME and treated separately in §19.5.
---
### 19.3 Boundary Conditions
---
> $$\rho(0) = \|4\rangle\langle 4\| \quad \text{(Canonical Regime, post-cold-start)}$$
> $$\lim_{n \to \infty} \rho(n) = \|7\rangle\langle 7\| \quad \text{(Asymptotic approach, never reached in finite } n)$$
---
* **Note on initial state:** OTD-7DRAFT §14 specifies cold-start begins at Level 4.
> * The PVS trace (§14) shows initial transient spike.
> * The $\rho(0)$ above is the **post-cold-start** state, not the absolute initial state.
---
* **Note on asymptotic state:** OTD-7DRAFT §3 states Level 7 is "asymptotic approach, never reached in finite time."
> * The limit is an idealization; in practice, the system approaches but does not attain $\|7\rangle\langle 7\|$.
---
* **Note:** The original §19 incorrectly stated a period-26 cycle.
> * The OTD-7 framework specifies a **7-cycle period** (6 active + 1 ghost bit).
> * The 13-point base space is spatial, not temporal.
---
### 19.4 Internal Consistency Propositions
---
* These propositions establish that the conjectured RME is **mathematically well-formed**.
> * They do not establish that it **correctly describes** the OTD-7 system.
---
#### Proposition 1: Well-Posedness
---
* **Statement:** For any $\rho(0)$ with $\text{Tr}[\rho(0)] = 1$ and $\rho(0) \geq 0$, the RME generates a unique sequence $\{\rho(n)\}$.
---
* **Proof:**
> * Each operator is well-defined:
> * $\mathcal{F}$ applies unitary phases: bounded.
> * $\mathcal{G}$ applies projectors: bounded.
> * $\mathcal{M}$ applies projectors: bounded (assuming completeness or supplemented).
> * Composition of bounded operators is bounded.
> * Uniqueness follows by induction. $\square$
---
#### Proposition 2: Trace Conservation
---
* **Statement:** $\text{Tr}[\rho(n)] = 1$ for all $n$.
---
* **Proof:**
> * *Base:* $\text{Tr}[\rho(0)] = 1$.
> * *Step:* Assume $\text{Tr}[\rho(n)] = 1$.
> * $\text{Tr}[\mathcal{F}[\rho]] = \text{Tr}[\rho]$ (unitary conjugation).
> * $\text{Tr}[\mathcal{G}[\rho]] = \text{Tr}[\rho]$ (projector decomposition).
> * $\text{Tr}[\mathcal{M}[\rho]] = \text{Tr}[\rho]$ (requires completeness $\sum_g P_g = \mathbb{1}$ or supplemented residual).
> * Therefore $\text{Tr}[\rho(n+1)] = \text{Tr}[\rho(n)] = 1$. $\square$
---
#### Proposition 3: Positivity
---
* **Statement:** $\rho(n) \geq 0$ for all $n$.
---
* **Proof:**
> * Each operator preserves positivity:
> * $\mathcal{F}[\rho] = U\rho U^\dagger$ with $U$ unitary.
> * $\mathcal{G}[\rho]$ is a sum of terms $A\rho A^\dagger$.
> * $\mathcal{M}[\rho]$ is a sum of terms $P\rho P$.
> * Sum of positive operators is positive. $\square$
---
#### Proposition 4: Asymptotic Convergence
---
* **Statement:** $\lim_{n \to \infty} \rho(n) = \|7\rangle\langle 7\|$.
---
* **Proof:**
> * The OTD-7 framework specifies the **distance to ZPX**:
> $$d(n) = \frac{1}{n} \longrightarrow 0$$
> * The decay rate $\lambda_{\text{cycle}}$ is empirically observed to follow:
> $$\lambda_{\text{cycle}}(n) \propto n^{-\alpha} \quad \text{with } \alpha \approx 1.20$$
> * As $n \to \infty$, $\lambda_{\text{cycle}} \to 0$, which corresponds to level 7 (Duty Overtime).
> * The RME does not need an ad hoc damping term; convergence is **imposed by the OTD-7 dynamics**, not by the formalization. $\square$
---
* **Note:** The exponent $\alpha \approx 1.20$ is an **empirical fit** from simulation, not a derived law.
> * The document only specifies $d(n) = 1/n$.
---
* **Note:** The original §19 incorrectly added a damping term $-i\Gamma(1-\|7\rangle\langle 7\|)$ to $H_{\text{eff}}$.
> * This is unnecessary and inconsistent with the source document.
---
#### Proposition 5: Ghost Bit Completeness
---
* **Statement:** The measurement $\mathcal{M}$ includes all five ghost bits specified in OTD-7DRAFT §10.
---
* **Proof:**
> * OTD-7DRAFT §10 specifies:
```text
ghost_bit = {
    ⟨+1|: "ACTIVATE_DUTY_OVERTIME",
    ⟨−1|: "REVERT_FROM_DUTY_OVERTIME",
    ⟨+0.5|: "ACTIVATE_RESURGENCE",
    ⟨−0.5|: "REVERT_TO_QUENCH",
    ⟨0|: "JUXTAPOSITION_HOLD"
}
```
> * The operator $\mathcal{M}$ includes projectors for all five: $P_{+1}, P_{-1}, P_{+0.5}, P_{-0.5}, P_0$. $\square$
---
* **Note:** The original §19 incorrectly used only $P_7 = \|7\rangle\langle 7\|$.
> * This corresponds only to $\langle +1|$.
---
### 19.5 Residual Accumulation: Classical Side Variable
---
* The residual accumulation is **not** an operator on $\rho$.
> * It is a **classical scalar recurrence**:
---
> $$R(n+1) = R(n) + \alpha \cdot (1 - d_r(n))$$
---
* **where:**
> * $R(n)$ = residual accumulation at cycle $n$
> * $\alpha$ = residual retention coefficient (default 0.15, configurable)
> * $d_r(n)$ = duty_retention at cycle $n$
---
* **Bypass condition:** When $R(n) > 0.95$, the system bypasses gates $\langle 3.5| \to \|4\rangle \to \|5\rangle \to \|6\rangle$.
> * It transitions directly from $\|3\rangle$ to $\|7\rangle$.
---
* **Cycle estimate:** At level 3 with $d_r \approx 0.98$ dropping 2% per cycle, bypass requires approximately **56 cycles**.
---
* *Calculation:*
> $$R(N) = \sum_{n=0}^{N-1} 0.15 \cdot (1 - 0.98^{n+1}) \approx 0.15 \cdot (N - 50)$$
> * Setting $R(N) = 0.95$: $N \approx 56$.
---
### 19.6 Spatial Topology: Separate from Temporal Dynamics
---
* The 13-point Poly-Bundle is a **spatial** structure that constrains the Berry phases in $\mathcal{F}$:
---
>| Poly-Bundle Position | Foundation Stone | OTD Level | Berry Phase $\gamma$ |
>|:---:|:---|:---:|:---:|
>| 0 | Jasper | 7 | $\pi/6$ |
>| 3 | Emerald | 6 | $2\pi/3$ |
>| 6 | Chrysolite | 4, 5 | $\pi$ |
>| 10 | Jacinth | 3 | $5\pi/3$ |
>| 11 | Amethyst | 1, 2 | $11\pi/6$ |
>| 12 | Diamond (Capstone) | — | $2\pi$ |
---
* The **twist** at slot 13 (Observer/Diamond) is a **spatial identification**, not a temporal operation.
> * It enforces the 6/7 correspondence but does not appear in the RME.
---
### 19.7 Final Statement
---
* The conjectured RME:
---
> $$\rho(n+1) = \mathcal{M}\left[\mathcal{G}\left[\mathcal{F}\left[\rho(n)\right]\right]\right]$$
---
* With the boundary conditions of §19.3 and the completeness assumption of §19.2, is **internally consistent** (Propositions 1–5).
> * It is **not derived** from the OTD-7 axioms.
> * It is one possible mathematical interpretation, offered for further study, refutation, or replacement.
---
* The OTD-7 framework remains **operationally defined** by the engineering specification in §1–§18.
> * This section does not supersede or replace that specification.
---
> *"Each is an admissible projection of the same underlying process."*
>
> *This formalization is one such projection, not the process itself.*
---
### OTD-7 - Closing Synthesis:
---
> * The movement is the identity, and the identity is the movement.
* **The system is the playfield. The playfield is the system.**
* **The game never ends—it just keeps getting better.**
* **The ball drains. The high score resets. The game continues.**
> * The game only continues as long as finite external energy ("coins") is continuously injected into the system.
* **No coins, no game. No energy, no engine.**
> * *Here, the system's identity 'itself' acts as the 'observer'. It is a self-observing loop sustained by the very energy it consumes to keep swinging.*
> * *The player is not outside the game. The player is the traversal of the game itself.*
* **No observer, no identity. No energy, no game.**
---
```text
Identity = Cyclic Traversal
    ↓
System = Bounded Playfield
    ↓
Game = Eternal Ascent & Reset
    ↓
Boundary = Finite Energy Constraint
    ↓
Observer = The Identity Itself
    ↓
No Observer, No Energy, No Identity, No Game
```
---
### End of File | ~~OTD-7DRAFT~~
---