# Joint-environment slot certificate for the record-redistribution echo

Date: 2026-12-07. P1 / EXP-2026-005 (possible extension of EXP-2026-001). Exact finite-dimensional ordinary-QM result, **not a native-device certificate or selector evidence**. Approved manuscript 9.0.2, Sections 8 and 11, remains unchanged. P0 reconciliation verified present and complete.

## Scope and derivation

Use the November 30 S,E1,E2 circuit with ideal U1=S-controlled Ry(theta) on E1 and U2=E1-controlled Ry(chi) on E2, initial |+>_S|00>_E. Enlarge the intermediate E2-local slot to **every joint E1E2 CPTP map L**, identical across all angle settings and calibration trials. This includes arbitrarily correlated E1/E2 errors and internal slot memory with a fixed initially independent bath, but not S-coupled noise, context dependence, cross-slot memory, leakage or untrusted controls. No independence/Pauli/unital assumption on L.

Write c=cos(theta/2), s=sin(theta/2), d=cos(chi/2), e=sin(chi/2); P=|00><00|; F=Y1 tensor I2, G=X1 tensor Y2. F,G are anticommuting Hermitian unitaries. The environment's branch-0 gate U2 fixes P, and its branch-1 gate is U2 (Ry(theta) tensor I). Their relative gate is W=U2 (Ry(theta) tensor I) U2†=c I-i s H, H=d F+e G. The branch-10 block before the slot is WP/2. After inverse and trace the complex system coherence C=<X_S>+i<Y_S> is Tr[W† L(WP)]. Trace preservation and Tr(HP)=0 give

    C = c² + s² Tr[H L(HP)] + i c s Tr[H L(P)].

Define real u=Tr[F L(P)], v=Tr[G L(P)] and complex a=Tr[F L(FP)], b=Tr[G L(GP)], h=Tr[F L(GP)+G L(FP)]. Thus

    C(theta,chi)=c²+s²(d² a+e² b+de h)+i c s(d u+e v).

Eight real response coefficients suffice for the entire two-angle complex sweep; this is not a claim of minimal probe count or full two-qubit process tomography. Generic CPTP maps on dimension 4 have 240 real affine parameters. The eight coefficients are NOT freely independent arbitrary numbers; retain the common Choi positivity constraint.

## Operational calibration and complete compatible prediction set

With S fixed in a single branch, compensate the ideal controls to prepare specified states directly at the slot and measure the stated output observables. Measure F,G on L(P) for u,v. For each H=F,G,(F+G)/sqrt(2), let |w>=H|00> (orthogonal to |00>), and prepare |psi_t>=(|00>+t|w>)/sqrt(2), t=+1,-1,+i,-i. Denote expectation of H on its channel output by m_t. Then

    Tr[H L(HP)] = (m_1-m_-1)/2 - i(m_i-m_-i)/2.

The three complex values are a,b,(a+b+h)/2. This explicit 14-expectation sufficient library (2+3*4) measures phase-sensitive inter-E1-sector coherence without preparing S in the target superposition. H=(F+G)/sqrt(2) has eigenvalues ±1 and could be measured by trusted basis rotation; no physical implementation or mechanism-null certification is assumed. The probes themselves may create records during the physical sequence and require the existing path/timing audit. The fixed shared slot and trusted compensation must be established on a device, not inferred from logical equivalence.

Using the unnormalized Choi convention J=sum_ij |i><j| tensor L(|i><j|), every calibration m(M,rho)=Tr[(rho^T tensor M)J]. Form the feasible set J>=0, Tr_out J=I4, with every simultaneous calibration interval imposed on its corresponding linear functional (including independent SPAM bounds when valid). The image of this set under the above complex target function is **exactly** all compatible ordinary joint-environment predictions in the declared model. Each feasible J defines a CPTP witness; no selecting a convenient best fit. Same J must govern all target settings. This is a semidefinite-representable set; optimize real linear supports for its convex joint image, not separate independently chosen points. No actual hardware intervals supplied, no SDP numerical device result or shot count claimed.

## Exact red-team: all branch-diagonal E1 calibration can be blind

Let D=diag(1,1,1,-1)=CZ and D'=diag(1,1,-1,1)=(Z1 tensor I)D. Define L_A(rho)=(rho+D rho D)/2, L_B(rho)=(rho+D' rho D')/2. Both are ordinary CPTP random-unitary maps. For **every E1-block-diagonal input**, D and D' conjugate identically (relative signs between E1 sectors are invisible), so the two maps have identical full joint output states, not merely identical E2 Y statistics. They act as identity on the E1=0 block and dephase E2 on the E1=1 block. In particular the old E2-local library cannot distinguish them even with full branch-diagonal tomography.

On FP=i|10><00| and GP=i|11><00|, L_A retains FP and kills GP, while L_B kills FP and retains GP. Both fix P; cross terms vanish. Therefore with q=s² and p=q e²,

    C_A = 1-p = V_E2²,  C_B = 1-q+p.

C_A is an exact ordinary mimic of the ideal eta=2 local selector magnitude AND real complex comparator over both axes, with no changed E1=0 calibration statistics. C_B differs except at chi=pi/2 or q=0; at theta=pi/2, chi=0,pi/2,pi, the two echoes are respectively (1,.75,.5) and (.5,.75,1). Neither violates global unitary reversal: the random-unitary dilation has not been reversed. The example does not say these errors actually occur or that the prior E2-only model was wrong within its assumptions. Measuring E1-coherent probes, such as those above, distinguishes the maps, unlike any number of E1-diagonal probes.

## Checks

Wolfram exact Pauli/diagonal matrix calculation: H²-(d²+e²)I4=0 and Tr[W† L_A(WP)]-(1-s²e²)=0, Tr[W† L_B(WP)]-(1-s²d²)=0 with real c,s,d,e and c²+s²=d²+e²=1. Independent NumPy/SciPy implementation (seed 20261207): QR of 500 complex Gaussian 32x4 matrices, reshape isometries into eight 4x4 Kraus operators. Uniform independent angles in [0,pi]; direct 8-dimensional propagation of |+00> through U2 U1, all Kraus branches, and U1† U2†. Maximum complex echo discrepancy vs formula 8.88423e-16; maximum discrepancy in reconstructed probe complex coefficient 2.37144e-16. Explicit random-CZ and random-D' maps give endpoint/sample values above. Code recipe: for each H construct v=H@basis0, psi=(basis0+t*v)/sqrt(2), m=real(trace(H@sum(K@outer(psi,psi.conj())@K†))); compare (m1-m-1-i*(mi-m-i))/2 with trace(H@sum(K@H@P@K†)). These checks corroborate the algebra, not independent human replication or actual device tests.

## Literature comparison and remaining limitations

Tang et al., arXiv:2611.31114v1 (2026-11-23), https://arxiv.org/html/2611.31114v1 , introduction and model: gate-dependent filter-function description of arbitrary spatial correlations and temporal spectra to leading order in weak stationary noise, with rectangular interaction switching in the spin-qubit model. Useful physical rationale for independently measuring correlated noise and scheduled exposure, not a complete complex target prediction or evidence that our toy maps occur. Average fidelity is not target identifiability. Historical restricted process tomography by Milz, Pollock & Modi (2018), DOI 10.1103/PhysRevA.98.012108, and White et al. (2022), DOI 10.1103/PRXQuantum.3.020344, already underlie manuscript Section 8. Choi compatible-set inference is established mathematics. Crupi, Cirac & Baccari, arXiv:2507.02030 (first posted July 2, 2025, revised Jan 8, 2026), https://arxiv.org/abs/2507.02030 , reconstruct coherent/correlated noise within a low-degree channel ansatz; unlike this target-specific arbitrary joint environment slot, their scaling relies on a restricted noise representation. No generic tomography novelty claim.

## Disposition

P1 advances from an E2-only slot to arbitrary joint E1E2 noise with a finite sufficient calibration library and an explicit obstruction to relying on diagonal preparations. A native fixed-duration slot and context-matched probe preparation/readout still need to be established, and S-local, S-environment joint, cross-time, leakage, hidden modes and physical selector timing remain unbounded. Section 11's bare magnitude law does not prescribe phase; the optional real bridge is a further protocol-specific choice. No calibration data, device-specific all-compatible certificate, readiness increase, novel physical evidence or canonical claim change. Next: map these probes to native controls with fixed scheduling and bound S-coupled and multi-time errors, without narrowing the ordinary family by convenience.
