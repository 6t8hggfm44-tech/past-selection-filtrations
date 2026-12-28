# Support-aware three-record holonomy: one possibly singular state

Date: 2026-12-28. P3 / C6 extension candidate, not an amendment to accepted manuscript 9.0.2. Public source: https://doi.org/10.5281/zenodo.22647510 , Section 7, def:joint-gap, thm:holonomy-gap, rem:holonomy-prior-art and cor:robust-holonomy. The accepted source was retrieved at its approved fixed revision and SHA-256 matched a9d390c25adc3c3d4a1d380ba6136e31386879844a243ae426bc1e2fec88b15d. Published PDF was not independently retrieved this run. P0 reconciliation already exists. P1 remains higher priority but no device-specific scheduled calibration data were obtained. This is ordinary finite-dimensional QM and a candidate mathematical extension for further proof/prior-art review, not a selector claim.

## Statement and scope

Extend the definition of Delta_joint (sum of pairwise root fidelities minus maximum sum of absolute traces over PSD block completions with prescribed diagonals) to arbitrary PSD density matrices. Let rho0 have rank r>=1 and rho1,rho2 be faithful on C^d. Write A_ij=sqrt(rho_i)sqrt(rho_j)=U_ij P_ij with the canonical right polar partial isometry (zero on ker P_ij). Let m01,m02 be the *smallest strictly positive* singular values, and m12 be the smallest singular value. Let E:C^r -> C^d be an isometry onto supp rho0. Because rho1 and rho2 are invertible, both A01 and A02 have range supp rho0. The maps Q_i=U_0i^dagger E, i=1,2, are isometries from C^r into C^d. Define

    D^2 = min_|w|=1 ||Q1-w U12 Q2||_F^2
        = 2r-2|Tr(Q1^dagger U12 Q2)|.

Then

    Delta_joint >= D^2 / (2(1/m01+1/m02+1/m12)),
    Delta_joint = 0 iff D=0.

The quantities are independent of the choice of basis E (common unitary conjugation in the trace). No arbitrary off-support unitary extensions appear. With r=d the numerator equals the manuscript phase-quotiented full holonomy defect squared, since U02^dagger=U20, and the result reduces to the weighted theorem.

## Analytical derivation

Factor every feasible completion X_ij=W_i^dagger W_j with W_i=V_i sqrt(rho_i), where each V_i can be chosen a full isometry after extending on the null space (enlarge the common auxiliary space if necessary). The completion is unchanged by such extensions. Choose phase zeta_ij with Re(conj(zeta_ij) Tr X_ij)=|Tr X_ij|. The same weighted edge identity as Section 7 is valid for the canonical polar partial isometry:

    ell_ij = Tr P_ij - |Tr X_ij|
           = (1/2)|| (V_j-zeta_ij V_i U_ij) P_ij^(1/2) ||_F^2.

Expansion uses U_ij^dagger U_ij=projection onto supp P_ij, and P_ij vanishes on its complement. Hence for edges 01 and 02, ell_0i >= m_0i ||R_0i||_F^2/2, where R_0i=V_i Q_i-zeta_0i V0 E. (Q_i maps onto supp P_0i.) For the faithful edge 12, ell12 >= m12 ||R12||_F^2/2 with R12=V2-zeta12 V1 U12. Now

    V1 Q1 - (zeta01 zeta12/zeta02) V1 U12 Q2
       = R01 - (zeta01/zeta02) R02 + (zeta01/zeta02) R12 Q2.

Since V1 is isometric and ||R12 Q2||_F<=||R12||_F, D<=||R01||_F+||R02||_F+||R12||_F. Weighted Cauchy-Schwarz gives the claimed lower bound on sum ell, and then on the minimum over completions. Necessity follows from positive denominator. Conversely if Q1=w U12 Q2, take V1=I, V2=U12, and choose V0 on supp rho0 by V0 E=Q1 (extend to a unitary on C^d). Edges 01,02,12 saturate up to phases 1,conj(w),1. This gives an explicit PSD joint witness. Thus no optimization over unobservable extensions is needed in this restricted singular domain.

The full-rank pair is indispensable to this proof: it forces a common full isometry relation. Do not replace all minimum singular values by positive-support minima and multiply arbitrary full polar extensions when two or three states are singular. RT-2026-023's identical pure-record example remains a counterexample to that naive extension. All pure record families in fact admit a common rank-one block completion saturating every absolute pair contrast (W_i=|a><psi_i| for a fixed unit auxiliary vector). General mixed families with multiple different singular supports remain open. Compactness still gives existence of the maximum; we do not claim sharpness.

## Exact nontrivial singular example

Take rho0=|0><0|, rho1=diag(9/10,1/10), rho2=(I+(4/5)X)/2. Then Q1=(1,0)^T, Q2=(2,1)^T/sqrt(5), U12=[[4,1],[-1,4]]/sqrt(17), m01=sqrt(9/10), m02=1/sqrt(2), m12=(sqrt(17)-2sqrt(2))/10. Thus D^2=2-18/sqrt(85)>0 and the lower bound is 0.00233638139634417... . The original common positive spectral floor is zero here, so the faithful bound cannot be applied. This is a lower bound on the same sum-of-absolute-contrasts objective, not one generic fringe or observed hardware contrast. Replacing rho2 by a diagonal state gives D=0 and the commuting completion saturates all pairs.

Wolfram exact check (2026-12-28): a={{6,3},{1,2}}/10; u={{4,1},{-1,4}}/Sqrt[17]; p=FullSimplify[Transpose[u].a]; q1={1,0}; q2={2,1}/Sqrt[5]; delta=FullSimplify[2-2 Abs[q1.u.q2]]; m=FullSimplify[Min[Eigenvalues[p]]]; {p,FullSimplify[Transpose[u].u],Eigenvalues[p],delta,m,N[delta/(2(1/Sqrt[9/10]+Sqrt[2]+1/m)),16]}. Returned p positive, u^T u=I, correct exact eigenvalues and the value above.

## Conservative uncertainty extension without assuming exact rank of the true state

For arbitrary finite-dimensional estimated and true states on the same space, set e_i^B=sqrt(2-2 F_root(rho_i,rhohat_i)). For any feasible triple of normalized Hilbert-Schmidt factors W_i of the true states choose factors What_i of the estimates in the same enlarged auxiliary space with ||W_i-What_i||_F=e_i^B (Uhlmann/polar maximization, independently for each i). Their Gram block is feasible. By Cauchy-Schwarz each absolute overlap changes by at most e_i^B+e_j^B. Taking maxima in both directions yields |M_abs(rho)-M_abs(rhohat)|<=2 sum e_i^B. The same pairwise argument gives |sum F_root(rho_i,rho_j)-sum F_root(rhohat_i,rhohat_j)|<=2 sum e_i^B. Consequently

    Delta_joint(rho) >= max(0,Bhat - 4 sum e_i^B)

for ANY rigorous nominal lower bound Bhat, including the support-aware expression for rank-deficient estimates even if the actual ranks differ. If simultaneous trace distances T_i are bounded, e_i^B<=sqrt(2 T_i) by Fuchs-van de Graaf. This conservative bound can be vacuous at realistic errors and does not assert exact rank or support of experimental states; confidence and numerical certificates must come from independent calibration. It supplements rather than replaces cor:robust-holonomy. For the above nominal example and hypothetical T_i<=1e-8 each, it gives a positive lower bound about 0.0006393. No tomography data assessed.

## Adversarial computational checks

NumPy float64/complex128 seed 20261228, d=2,3,5, 300 triples each. Sample r uniformly from 1,...,d-1. Generate rho0=GG^dagger/Tr(GG^dagger) with complex Gaussian d x r, and rho1,rho2=.98 HH^dagger/Tr(HH^dagger)+.02 I/d with independent square Gaussian H. Use the known synthetic rank to compute rho0 square root and retain only r singular values for A0i. Never infer such exact rank from noisy calibration. For every triple test three explicit feasible Gram completions: random 3d x d isometries from complex Gaussian QR; faithful-pair-aligned V1=I,V2=U12,V0 E=Q1; and faithful-pair-aligned with V0 E equal to the thin polar isometry of Q1+exp(-i arg Tr(Q1^dagger U12 Q2)) U12 Q2. Compute loss using direct traces of W_i^dagger W_j and sum of retained singular values; compare to support-aware lower bound. All 2700 completions across 900 triples obeyed inequality; minimum margins 0.5912366235, 1.1373149247e-5, 2.9147412824e-6 respectively. 900 commuting rank-deficient controls (random positive diagonal probabilities, first r entries for rho0) yielded zero bound and loss to maximum absolute roundoff 8.88e-16. These are feasible-completion stress checks, not exhaustive optimization, certified arithmetic, independent human review, or data. The analytic proof supplies the all-completion conclusion. General uncertain-state continuity proof was checked analytically, not independently numerically stress-tested in this run.

## Prior art, significance, and next action

The original paper already credits Uhlmann transport, Afham & Ferrie (arXiv:2410.04937v2, Nov 8 2024, https://arxiv.org/html/2410.04937v2; their positive-definite base generalized fidelity / block characterization) and Nuradha et al. (2025, https://doi.org/10.1088/1751-8121/adc645, Definition 5.8/Remark 5.9 and pure-state Corollary 5.23; real-trace objective on PSD blocks). Same feasible set, distinct absolute-value objective; the pure-state real-trace problem does not establish an absolute contrast obstruction. Our derivation is an application of polar rigidity and weighted triangle inequalities, not a claim of historical priority. Literature review targeted, not exhaustive. The one-singular-state extension directly addresses a boundary exposed by the December 21 audit without silently generalizing the full-rank holonomy diagnostic. Candidate for external review and possible future revision only. Need general multiple-singular-support compatibility test, sharper constants and uncertainty bounds if useful. No change to manuscript, N1-N5, validation scorecard, P1 readiness or selector evidence.