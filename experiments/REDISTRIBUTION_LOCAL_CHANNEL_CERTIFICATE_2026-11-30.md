# Accessible-record redistribution: complete local-slot echo set and exact visibility mimic

**Date:** 2026-11-30. **Status:** exact ordinary-QM finite-dimensional derivation under a declared shared E2-local CPTP slot; conditional experimental design, not hardware data or selector evidence.

## Motivation and scope

P1 / RT-2026-019 introduced a three-qubit accessibility sweep at fixed global decoherence. This run attacks the assumption that a sweep in accessible record strength is itself an adequate discriminator. The approved 9.0.2 Section 8 (Complete local-channel reduction, `prop:echo-effect-certificate`) inspires the effect-based method below but treats a different circuit. The constructive extensions' optional selector law (`post:selector-law`, `eq:selector-echo`) requires a physically specified two-path filtration, independent eta and stored pre-inverse action; merely changing epistemic access is insufficient. Its proposed real dephasing bridge is an additional protocol-conditioned choice, not uniquely implied by the overlap magnitude. No change to those claims.

## Declared ordinary family

Order qubits S,E1,E2. Prepare S=|+>, E1E2=|00>. Let U1=S-controlled Ry(theta) on E1 and U2=E1-controlled Ry(chi) on E2, with Ry(t)=exp(-itY/2). Apply U2 U1, then an arbitrary CPTP channel L on E2 alone, then U1† U2† (U2† first in execution). All gates and preparations/readouts outside the slot are ideal. For a joint sweep, the *same* L must apply in every calibration and target context, including all angles; this is a strong testable modeling premise, not assumed hardware fact. At the ideal pre-slot stage V_all=cos(theta/2) and V_E2=sqrt(1-p) for q=sin²(theta/2), p=q sin²(chi/2), theta,chi in [0,pi]. The proposed local selector magnitude would conditionally be (1-p)^(eta/2).

Let A=Ry(chi)=dI-ieY, d=cos(chi/2), e=sin(chi/2), and P=|0><0|. The 10 block of the density matrix before L, apart from the initial factor 1/2, is c|0><0|⊗P+s|1><0|⊗AP, with c=cos(theta/2), s=sin(theta/2). After L, applying U2† on the ket and U2 on the bra gives c|0><0|⊗L(P)+s|1><0|⊗A†L(AP). Applying the branch-controlled U1† and tracing E1E2 thus gives the complex coherence C=<X_S>+i<Y_S>=2(rho_S)_10:

    C = c²+s² Tr[A† L(AP)].

With B=L†(Y)=b0 I+bx X+by Y+bz Z, trace preservation and AP=dP+e|1><0| give

    C = 1-p+p by + i[p bx + sqrt(p(q-p)) k],   k=b0+bz.

This formula follows from Tr(A† L(AP))=d²+i de(b0+bz)+e²(by+i bx). It does not rely on a unital, Pauli, low-rank or Markov-semigroup ansatz for L.

## Complete attainable compatible set

Unital positivity of L† implies -I<=B<=I, equivalently |b0|+sqrt(bx²+by²+bz²)<=1. Conversely every such effect B is attained by the measure-and-prepare CPTP channel

    L_B(rho)=Tr[(I+B)rho/2] |+Y><+Y| + Tr[(I-B)rho/2] |-Y><-Y|.

The projected parameters (by,bx,k) are **exactly** the closed unit ball. Necessity follows from the Euclidean triangle inequality, since (by,bx,k)=(by,bx,bz)+(0,0,b0); sufficiency sets b0=0, bz=k and uses the witness above. For one fixed 0<p<=q, the ordinary complex set is the filled ellipse centered at 1-p with real semiaxis p and imaginary semiaxis sqrt(pq). For p=0 it is the singleton 1. In a sweep the same ball point must generate *all* complex predictions; taking separate ellipses loses joint constraints. Under an independently specified calibration interval for each probe, intersect the original effect cone with all probe inequalities and map it through the entire target vector. Keep all feasible effects; an empty feasible set rejects the declared model/calibration conjunction.

Four sufficient independent calibration preparations into the same physical slot: +Y, -Y, +X, +Z on E2, measure Y at its output, with trusted compensation for other gates. Denote results m+Y,m-Y,m+X,m+Z. Then b0=(m+Y+m-Y)/2, by=(m+Y-m-Y)/2, bx=m+X-b0, k=m+Z. This fixes the whole complex target sweep without full channel tomography. To implement, use independently compensated system/E1-diagonal calibration trials and justify identical slot context, including gate schedules/spectators. No claim that arbitrary native hardware provides this access or shares L.

## Red-team: exact ordinary mimics, not merely weak-angle fits

1. **eta=2:** choose complete Z dephasing on E2 (B=0). C=1-p=V_E2², real positive, for every theta,chi. The full *complex* echo exactly matches the ideal eta=2 local selector comparator even over both axes. Independent calibration of this ordinary noise is necessary. At eta other than 2, a Z dephasing channel with Y attenuation 1-eta/2 (valid 0<=eta<=4) gives the same leading linear coefficient in p as (1-p)^(eta/2); no generic exact fractional-power equality is claimed.

2. **eta=1, magnitude-only, full chi sweep at one fixed theta:** set a=1/(1+sqrt(1-q)), bx=0, by=1-a, k=a. For 0<=q<=1, 1/2<=a<=1 and (1-a)²+a²<=1, so one fixed ordinary CPTP channel attains this point. Then

    C=1-a p+i a sqrt(p(q-p)),
    |C|²=(1-a p)²+a² p(q-p)=1+(-2a+a² q)p=1-p.

Hence |C|=V_E2 **exactly at every chi**, not just at a finite set of observations or in a weak limit. The fixed channel depends on the prechosen theta, not chi. Its nonzero intermediate phase is a discriminator against the *real* dephasing bridge; the bare optional overlap law only gives a magnitude, so phase alone cannot refute it without extra assumptions. Example theta=chi=pi/2: q=1/2, p=1/4, C=0.853553390593+0.146446609407 i, |C|=0.866025403784, identical to the local eta=1 selector comparator. At chi=0 and pi, the imaginary component vanishes: measuring only those endpoints misses this phase test.

The ideal three-qubit full inverse restores all ordinary degrees if L is implemented with its dilation and that too is reversed; here the slot dilation is not reversed. Neither mimic is a failure of exact global unitary reversal. These channels are possible ordinary rivals, not estimates of actual noise or claims that eta=1/2 or any other particular exponent is realized.

## Computational checks

Wolfram Language reconstructed the effect expression using Pauli matrices, A=d IdentityMatrix[2]-I e PauliMatrix[2], P={{1,0},{0,0}}, B=b0 I+bx X+by Y+bz Z (I denotes identity in prose, imaginary unit in code). The symbolic difference between the result and the expression above was 0 with c²+s²=d²+e²=1. First attempt to simplify the magnitude identity with an implicit assumption on a left an algebraic expression (and emitted symbol warnings); explicit substitution a=1/(1+t), q=1-t² gave exact 0, and the witness norm inequality returned True for 0<=t<=1. Example numbers above reproduced at 16 digits.

Independent implementation using NumPy, seed 20261130: draw 500 complex Gaussian 8x2 matrices, QR to obtain an isometry, reshape to four 2x2 Kraus operators. For independent uniform theta,chi in [0,pi], directly propagate 8-dimensional state through U2 U1, all four E2 Kraus branches and U1† U2†. Compute C by summing twice the dot product of S=1 amplitudes with conjugated S=0 amplitudes. Compare against the effect formula computed from sum K† Y K; max absolute complex error 7.80e-16. This tests arbitrary sampled nonunital channels, not an exhaustive device/noise validation. Analytical proof above establishes the finite-dimensional statement; computation checks implementation/algebra.

## Broader null and literature

As a disconfirmation of general identifiability, an S-local Z dephasing slot commutes with the controlled circuit, leaves all system-diagonal calibration statistics unchanged, and scales the target by its attenuation. If context dependence permits that attenuation to vary with chi, an ordinary process can reproduce the entire real selector curve for any eta>0. This is the same structural blind spot already recognized by 9.0.2's selector bridge, now applied to this circuit. Joint gates, leaked levels, control line modes and non-Markovian memory remain unbounded. Do not treat the local ellipse as a device certificate, nor claim rejection of QM on its violation.

Ye, Liu & Ma, *Spectral tomography and echo benchmarking for arbitrary two-qubit gates*, arXiv:2611.36847v1 (2026-11-27), https://arxiv.org/html/2611.36847v1 : Sections I, III–IV describe KAK-sector spectral reconstruction and sector echo benchmarking with ideal local auxiliaries; hybrid estimation recovers coherent contributions missed by echo decay under stated small-error assumptions; numerical rather than device demonstration. This is a useful adjacent calibration tool but not full trajectory or context-matched process certification. Historical comparison: Gazit, Ng & Suzuki, *Quantum process tomography via optimal design of experiments*, Phys. Rev. A 100, 012350 (2019), https://doi.org/10.1103/PhysRevA.100.012350 (publisher abstract examined), treats nuisance-aware optimal design for tomography. The present result targets just one effect and all compatible predictions, not full-channel parameter estimation. Effect contraction and measure-and-prepare attainability are standard quantum information, and the approach is directly inherited from PSF Section 8; no new priority claim.

## Disposition / next gate

P1 gains a complete *restricted* target-set calculation for the proposed redistribution control and two exact ordinary mimics. This is a concrete advance beyond the ideal echo comparison of November 23, not a complete device-specific prediction certificate. P7's physical filtration/stage/phase rules remain open. EXP-2026-005 stays L2, EXP-2026-001 stays L3, all novelty ratings and the approved manuscript stay unchanged. For the next increment: specify physically attainable fixed-slot timing and calibrated native U1/U2 and inverse; measure both quadratures and the four E2 preparations with uncertainty, and independently bound S-local/joint and multi-time alternatives. No shot-count optimization before the full justified ordinary set separates from a predeclared selector family.