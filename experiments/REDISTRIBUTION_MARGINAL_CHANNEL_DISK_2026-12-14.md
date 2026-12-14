# Exact joint-channel ambiguity despite complete marginal calibration

Date: 2026-12-14. P1 / EXP-2026-005, potential EXP-2026-001 extension. Source: approved manuscript 9.0.2, DOI https://doi.org/10.5281/zenodo.22647510, §8 (complete local-channel reduction and its explicit broader-model boundary), §10 (ordinary registration/memory), §11 (conditional selector bridge). Prior RT-2026-019–021. Original model specialization of standard Choi/Gram positivity; **not a native-device certificate or selector evidence**.

## Question and exact assumptions

Use the same ideal S-controlled Ry(theta) on E1, then E1-controlled Ry(chi) on E2, with initial |+00>, shared intermediate slot, and complete ideal circuit inverse as in the December 7 dossier. Now allow **every joint S,E1,E2 CPTP channel L** whose two reduced output maps for *every joint input* rho obey exactly

    Tr_E L(rho) = D_alpha(Tr_E rho)
    Tr_S L(rho) = D_beta(Tr_S rho)

where D_alpha is the mixture of I and Z_S conjugations with probabilities (1+alpha)/2 and (1-alpha)/2, and D_beta is the mixture of I and D=CZ_E1,E2 conjugations with probabilities (1+beta)/2 and (1-beta)/2. Real alpha,beta in [-1,1]. This is stronger than independent single-qubit process fits, and neither the channel nor its marginals are asserted to describe actual hardware. No assumption of independent stochastic errors or a product channel. No leakage, cross-slot memory, context change, imperfect controls or calibration error is included in this exact model.

The question is whether even complete marginal response information fixes the echo. Answer: **no**, and the exact remaining complex target set can be computed.

## Complete compatible-channel reduction and proof

The normalized Choi matrix of L, with joint input reference and output grouped by subsystem, is positive. Its two reduced Choi matrices equal the Choi matrices of D_alpha and D_beta (take the other input maximally mixed). Their supports lie in the vectorizations of span{I,Z_S} and span{I,D}, respectively. A positive operator with a reduced operator supported in a subspace is supported there tensored with the other space (zero expectation on the orthogonal projector implies its positive square root annihilates that projector). Applying both constraints, all Kraus operators of L lie in span{I,Z_S} tensor span{I,D}. This holds including rank-deficient marginal cases.

Thus L is a block Schur multiplier on the four joint sign sectors a=(S=0,D=+1), b=(1,+1), c=(0,-1), d=(1,-1). The D=+1 subspace is three dimensional and D=-1 is spanned by |11>. Each Kraus operator is scalar on each sector; write L(rho)_ij=G_ij rho_ij for the sector blocks. Complete positivity and trace preservation are equivalent to a positive semidefinite 4x4 G with unit diagonal: necessity follows from the Kraus scalar Gram, sufficiency from factoring G and constructing diagonal Kraus operators. The stated marginal identities are equivalent to

    G_ba=G_dc=alpha; G_ca=G_db=beta.

No constraint fixes the other two entries directly. Write x=G_da. The 3x3 a,b,d principal minor has determinant

    (1-alpha^2)(1-beta^2) - |x-alpha beta|^2.

Hence |x-alpha beta| <= R=sqrt((1-alpha^2)(1-beta^2)). This condition also guarantees |x|<=1 by Cauchy-Schwarz. **Sufficiency:** the two triples a,b,d and a,c,d have identical PSD tests (alpha and beta swapped). Choose common unit Gram vectors for a,d with the given overlap x; realize b and c separately using their allowed projections on the common span and independent perpendicular residual vectors. Each triple PSD guarantees those vectors exist, including singular endpoint spans. Their unspecified mutual inner product completes G. Equivalently for |x|<1 order endpoints (a,d) then intermediates (b,c), set A=[[1,conj(x)],[x,1]], B=[[alpha,beta],[beta,alpha]], T=B† A^(-1) B and the lower block T+diag(1-diag(T)). The Schur complement is nonnegative; singular cases follow from the Gram construction. This is a complete CP/TP witness, not an assumption that actual errors are Schur-diagonal: the exact marginal constraints imply that property.

Let p=sin²(theta/2) sin²(chi/2). The ordinary pre-inverse branch-0 environment is |00>, and branch-1 is cos(theta/2)|00>+sin(theta/2)cos(chi/2)|10>+sin(theta/2)sin(chi/2)|11>. Under L, the 10 coherence of the system acquires alpha on the first two terms and x on the last, hence with C=<X_S>+i<Y_S> after inverse,

    C(theta,chi)=(1-p)alpha+p x.
    |C - [(1-p)alpha+p alpha beta]| <= p R.

The disk is **exact over all joint CPTP channels satisfying the specified full marginal identities**, not just a stochastic subclass. One common x must generate the entire sweep; different settings cannot select different x. The corresponding visibility range is [max(0,|center|-p R), |center|+p R]. No selector postulate is needed. For alpha=beta=0.98, p=0.5, the real echo can be anywhere from 0.9504 to 0.99 (radius 0.0198), even with exact marginal calibrations. For alpha=beta=1/2 and p=1/2, x=-1/2 and x=1 yield C=0 and 0.75, respectively, with identical full marginal maps. Both have PSD Gram witnesses: in a,b,c,d order all edges equal 1/2, G_bc=1, and G_da=x. Eigenvalues are {5/2,3/2,0,0} and {3,1,0,0}. This does not contradict §8's environment-local theorem.

## Ordinary stochastic subset and missing correlation

For intuition, apply Z_S with marginal probability z=(1-alpha)/2 and D with marginal probability e=(1-beta)/2; allow an arbitrary joint probability t of both events. The Fréchet bounds max(0,z+e-1)<=t<=min(z,e) give

    x=1-2z-2e+4t; C=1-2z-2ep+4tp.

For z=e=epsilon<=1/2, perfectly correlated vs mutually exclusive errors agree on all marginal outputs for all inputs, but their echo difference is 4 epsilon p. The general disk can exceed this stochastic interval because coherently correlated Kraus operators are allowed. For alpha=beta=0.98 the stochastic lower x=0.96 whereas the full disk lower x=0.9208. Do not replace the disk by the stochastic interval without additional physical evidence.

## Constructive additional calibration

A product input |+>_S|+>_E1|1>_E2 at the shared slot spans the four sectors with amplitudes 1/2. For the two-qubit S,E1 output on E2=1, the (11,00) density element is x/4. With trusted joint Pauli readouts,

    Re x = <X_S X_1> - <Y_S Y_1>
    Im x = <X_S Y_1> + <Y_S X_1>.

Four scalar correlator expectations (two complex quadratures), not complete joint channel tomography, determine the entire sweep within the declared model. No target echo itself is needed as calibration. This product slot input does not certify that the physical preparation and readout trajectory is selector-null, or that the actual shared noise has the exact marginal forms assumed here. Both facts need separate native-device justification. With finite data and imperfect SPAM, impose all calibrated joint and marginal constraints on the original joint Choi PSD/TP set with simultaneous intervals; do not assume exact rank-deficient support from approximate local fits. This is a critical scope restriction: the analytic disk is exact for exact marginal identities, not a complete uncertainty certificate for a real device. Do not optimize shots.

## Checks and failed attempt

Wolfram symbolic determinant subtraction returned zero. The initial trial at alpha=beta=1/2, x=-1/2 with the *other* diagonal overlap also set to -1/2 had eigenvalues {3/2,3/2,3/2,-1/2}; imposing both diagonals equal is invalid. The free completion G_bc=1 gives the PSD witnesses above, verified by exact eigenvalues. Wolfram also verified the high-coherence real x endpoints 1151/1250 and 1 at alpha=beta=49/50. This is a useful joint-realizability check, not a separate independent human proof.

Independent numerical implementation, NumPy seed 20261214: 1,000 alpha,beta uniform in (-.99,.99), sample x uniformly in its disk; use the Schur complement completion above. Embed G on the eight basis states with sector vector [a,a,a,c,b,b,b,d]; directly propagate the ideal 8x8 controlled Ry gates, apply Schur multiplier, inverse, and complex Pauli readout. Max echo discrepancy 4.443e-16; min Gram eigenvalue 0.0002039 across sampled interiors. Independently generated random full joint mixed input (complex Gaussian 8x8 matrix times its adjoint, normalized) for each sample; max discrepancy for either full marginal identity 2.646e-16. The proposed product-probe correlators recover x with max discrepancy 4.743e-16. For each sample a point 1.01 times the disk radius in a random direction was tested: all 1,000 3x3 principal minors had a negative eigenvalue (largest negative value -0.00019795). Tests are floating-point corroboration; the analytic Gram construction supplies sufficiency, including boundaries.

## Literature and interpretation

- Liu & Wild, *Efficiently Learning Global Quantum Channels with Local Tomography*, arXiv:2603.07037 first posted 2026-03-07, PRX Quantum 7, 043015 (2026-10-22), DOI https://doi.org/10.1103/51mt-ghpn. Their local-to-global theorem assumes exponential conditional-mutual-information decay in a 1D Choi-state description and uses overlapping local tomography and recovery maps, not disjoint marginal output maps alone. The theorem is a possible route to scalable certification if its structural assumptions can be justified; our counterexample is not an attack on that theorem. Abstract and publisher/search excerpts inspected; complete paper comparison not performed.
- Girling et al., *Estimation of correlations and nonseparability in quantum channels via unitarity benchmarking*, Phys. Rev. Research 4, 023041 (2022-04-15), https://doi.org/10.1103/PhysRevResearch.4.023041. Publisher abstract describes correlated-channel diagnostics beyond simultaneous randomized benchmarking. Prior art for generic need for joint channel diagnostics; their correlation/nonseparability witnesses are not the specific complex echo functional here.
- Chang et al., *Efficient direct quantum state tomography using fan-out couplings*, npj Quantum Information, 2026-12-10, https://doi.org/10.1038/s41534-026-01419-4. Publisher abstract describes selectively estimating complex matrix elements using a meter and superconducting demonstrations. Potential alternative readout technique for the required joint coherence, not shared-channel or trajectory certification. Full text unavailable in this run; no claim of device suitability.

## Disposition

P1 now has a rigorous marginal-ambiguity disk and a sufficient joint-coherence calibration for a tightly specified enlargement to S-E noise. Exact local characterization—even the full output marginals for arbitrary joint input—is insufficient by itself. This is established Gram/Choi mathematics specialized to the evolving PSF control design; no novelty or selector-evidence change. Next high-value gate is an actual native slot/control schedule with justified uncertainty bounds on the joint response, leakage, SPAM, spectators, memory and calibration transfer, and an independently fixed selector interface/timing rule. If hardware data remain unavailable, avoid equating further idealized enlargements with device progress. EXP-2026-001 stays L3 and EXP-2026-005 L2; approved manuscript remains untouched.
