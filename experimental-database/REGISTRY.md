# PSF Experimental Candidate Registry

**Established:** 2026-10-05  
**Purpose:** Master index for candidate experiments that could support a future standalone experimental PSF paper.

| ID | Candidate | Platform | Primary fork | Readiness | Status | Main blocker | Core sources |
|---|---|---|---|---:|---|---|---|
| EXP-2026-001 | Native conditional-record echo with calibrated no-record Ramsey control | Superconducting transmons / CR or related native conditional gate | Standard QM: complete ideal recoherence under global inverse; optional selector: residual `nu_echo=V_pre^eta` | L3 | active | Need complete scheduled-pulse ordinary-null certificate; axis rotation, common drift, spectators, leakage, controls and memory remain live | `experiments/ECHO_DISCRIMINATOR.md`; `NO_RECORD_RAMSEY_CONTROL_2026-08-31.md`; `COMPILED_PATH_RECORD_AUDIT_2026-09-07.md`; `NATIVE_SPECTATOR_HIDDEN_RECORD_BUDGET_2026-09-21.md`; `COMMON_DRIFT_COMMUTATOR_NULL_2026-09-28.md`; `CROSS_RESONANCE_PAULI_NULL_DIAGNOSTIC_2026-10-05.md` |
| EXP-2026-002 | Tunable-coupler conditional echo with spectator-suppressed trajectory | Superconducting tunable-coupler CZ/ZZ-style architecture | Same selector-vs-global-reversal fork, but using trajectory-engineered conditional coupling | L2 | active | Need an explicit native Hamiltonian path demonstrating bounded trajectory-wide hidden record action, not just low gate infidelity/leakage | L-2026-020 and P1 |
| EXP-2026-003 | Engineered-reservoir active recoherence test | Circuit QED / photonic cat + finite reservoir | Distinguish natural loss of spontaneous recoherence from deliberately implemented microscopic reversal; optional selector would require residual after calibrated inverse | L1 | active | Existing work shows unitary emergent irreversibility, not a controlled global inverse; must establish whether reservoir+bus can be reversed well enough for a discriminating test | L-2026-027; RT-2026-004 |
| EXP-2026-004 | Reversible measurement / distributed-record scaling test | Trapped ions or other high-control few-body platform | Scale from known reversible measurement toward multiple controlled record fragments and test restoration after explicit inverse | L1 | active | Need a concrete redundant-record architecture and physically meaningful selector-sensitive scaling beyond ordinary reversible measurement | L-2026-008; RT-2026-004 |
| EXP-2026-005 | Redundant-record Darwinism circuit followed by controlled inverse | Multi-qubit superconducting processor | Create tunable redundant records, then deliberately uncompute them and compare held-out echo against calibrated ordinary family | L2 | active | Published Darwinism demonstrations establish record formation but not yet the full PSF-grade inverse/null/calibration protocol | L-2026-007; P1 |
| EXP-2026-006 | Reversible nanoparticle pointer / collapse-echo platform | Mesoscopic nanoparticle pointer | Standard unitary restoration after controlled reversal versus persistent-loss laws from additional dynamics; PSF requires its own separately specified selector prediction | L1 | active | PSF-specific record action, selector dynamics, ordinary-noise certificate and implementation remain unresolved | L-2026-030; `experimental-database/entries/EXP-2026-006_REVERSIBLE_NANOPARTICLE_POINTER.md` |

## Notes on current ranking

### EXP-2026-001 — lead candidate
This is currently the most developed candidate because the repository already contains explicit selector and ordinary-null formulas, calibration-power analysis, a mechanism-null control concept, and multiple red-team attacks. Its weakness is precisely why it remains L3 rather than L4: the device-level scheduled trajectory has not yet been certified. The 2026-10-12 rotating-axis audit further requires a shared eigenstate of the **interaction-picture time-dependent conditional generator** throughout the nominal no-record interval, or a quantitative bound on the resulting record action. The October 19 action bound and **October 26 phase-reference certificate** together allow conditional within-model bounds on both visibility loss and phase bias of an *approximately* blind Ramsey arm. They do **not** replace an all-compatible ordinary-process target certificate. October 2026 measured long-lived environmental TLSs are an additional reason to characterize pulse history and hidden memory.

### EXP-2026-002 — hardware alternative
This is deliberately kept separate from EXP-2026-001. A tunable-coupler trajectory may avoid some CR-specific axis and control-line issues, but low leakage or high fidelity is not equivalent to low hidden record action.

### EXP-2026-003 — conceptually valuable cross-platform candidate
Recent engineered-reservoir work is especially useful because it naturally realizes many environmental degrees of freedom and emergent loss of recoherence under unitary dynamics. It is not yet a PSF discriminator because spontaneous non-revival is not the same as failure of a controlled global inverse.

### EXP-2026-004 — small-system control benchmark
The purpose is not to claim few-body measurement reversal tests PSF directly. The value would be a high-control platform in which the number and strength of deliberately written records can be scaled while preserving reversible access to the relevant environment.

### EXP-2026-005 — record-first architecture
This starts from demonstrated Quantum-Darwinism-style redundant-record generation and asks whether a full calibrated inverse can be added. It may merge with EXP-2026-001 if the optimal implementation turns out to be the same hardware/protocol; keep separate until that is established.

## Promotion rule

Do not promote any entry above L3 unless the calibration data define a held-out target-prediction band for the complete justified ordinary process family. Do not promote any entry to L5 merely because the hardware can generate decoherence, redundancy, or apparent irreversibility.

## New physical prior-art pointers (2026-10-26)

- **L-2026-033:** Petitjean and Jacquod (2006) establish the Boltzmann echo as an ordinary partial-reversal baseline when environmental degrees cannot all be inverted.
- **L-2026-034:** Féchant et al. (October 2026) provide direct superconducting experimental evidence for TLS environments retaining information for more than one second; this is not a PSF observation but informs memory stress tests.
- **L-2026-035:** Colombo and Pedrozo-Peñafiel's revised cavity-QED time-reversal review points to independently realizable reversal/readout platforms. Additional PSF candidates require a credible record-writing and reversal sequence, not just a review citation.

## Additional heralded-instrument constraint (2026-11-02)

EXP-2026-001 has a new **ordinary postselection mimic** (RT-2026-016; L-2026-036): success-conditioned partial echoes can locally imitate the optional selector exponent and, at one fixed parameter point, match through fourth order. A declared complete global inverse remains theoretically discriminating, but it may **not** be inferred from postselected runs that exclude herald failures or nonreversed apparatus degrees of freedom. Every candidate using heralds, leakage cuts, no-jump trajectories, or conditional readout must register acceptance counts and calibrate the full complex instrument, not merely selected visibility. See `experiments/HERALDED_FILTER_ECHO_MIMIC_2026-11-02.md`. Readiness unchanged (L3 for the lead), no selector evidence.

## Future expansion targets

The research agent should actively look for mature experimental precedents in trapped ions, neutral atoms, cavity/circuit QED, photonics, spin ensembles, and other platforms where both **record creation and sufficiently complete reversal** are controllable. Add a new candidate only when the literature supports a concrete architecture, not just a conceptual analogy.


## Redistribution-control calculation (2026-11-30)

EXP-2026-005 (L2) and potential extension of EXP-2026-001 (L3): the three-qubit record-redistribution circuit now has an exact all-CPTP prediction set under a **declared shared E2-local slot and ideal controls**, including two exact conventional mimics of the local selector comparator (eta=2 complex, eta=1 magnitude-only for fixed theta). Four local preparations with Y readout suffice to calibrate that restricted target; both S quadratures and nonlocal/multi-time nuisance calibration remain necessary. See RT-2026-020 and `experiments/REDISTRIBUTION_LOCAL_CHANNEL_CERTIFICATE_2026-11-30.md`. No device data or readiness change.


## Joint-environment calibration increment (2026-12-07)
EXP-2026-005 remains L2; possible EXP-2026-001 extension remains L3. RT-2026-021 gives a complete target-image construction for an arbitrary joint E1E2 CPTP slot shared across ideal redistribution sweeps, eight real coefficients and 14 sufficient phase-sensitive calibration expectations. Two exact ordinary maps indistinguishable on all E1-block-diagonal inputs produce different echoes; one mimics eta=2. Require E1-coherent probes and common Choi constraints; no data or certified native probe schedule yet. S-coupled, hidden-mode and multi-time ordinary alternatives remain live. See experiments/REDISTRIBUTION_JOINT_ENVIRONMENT_CERTIFICATE_2026-12-07.md.


## Complete marginal ambiguity and joint-coherence probe (2026-12-14)
EXP-2026-005 L2 and potential EXP-2026-001 L3 extension: RT-2026-022 proves even complete disjoint output-marginal maps can leave an exact disk of ordinary complex echoes in a shared S/E slot. A product slot input and two joint coherence quadratures supply a sufficient calibration target inside the exact marginal model. Device data, trajectory/selector-nullness, uncertain marginal support, SPAM, memory and leakage remain unverified. Preserve all compatible general joint processes; no readiness change. See experiments/REDISTRIBUTION_MARGINAL_CHANNEL_DISK_2026-12-14.md.
