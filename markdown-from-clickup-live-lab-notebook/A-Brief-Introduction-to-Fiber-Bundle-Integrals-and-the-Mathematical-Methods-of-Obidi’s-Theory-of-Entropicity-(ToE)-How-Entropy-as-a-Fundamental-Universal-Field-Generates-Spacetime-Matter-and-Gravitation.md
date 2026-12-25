# A Brief Introduction to Fiber Bundle Integrals and the Mathematical Methods of Obidi’s Theory of Entropicity (ToE): How Entropy as a Fundamental Universal Field Generates Spacetime, Matter, and Gravitation

A-Brief-Introduction-to-Fiber-Bundle-Integrals-and-the-Mathematical-Methods-of-Obidi’s-Theory-of-Entropicity-(ToE)-How-Entropy-as-a-Fundamental-Universal-Field-Generates-Spacetime-Matter-and-Gravitation.md

By John Onimisi Obidi · Theory of Entropicity (ToE)

## The central inversion

General relativity begins with a spacetime metric. Kinetic theory then places matter on that spacetime, and entropy is computed from the matter. The Theory of Entropicity (ToE), formulated by John Onimisi Obidi, proposes to run this chain in reverse. A continuous entropy field S(x) is taken as fundamental, and information geometry, spacetime, matter and gravitation are to be recovered from it.

```
Conventional order:  spacetime → matter → entropy
ToE order:           entropy → information geometry → spacetime + matter + gravity
```

Three of Obidi’s conjectures set out this programme:

1. Entropy is the fundamental universal field of nature.
2. All physical laws and interactions are derivable from that field, and must reproduce established physics in the appropriate limits (the Obidi Correspondence Principle).
3. Physical spacetime emerges from a deeper entropic informational manifold.

This article introduces the mathematical tools used to pursue them, with particular attention to fiber bundles and fiber integrals.

**How to read the equations.** An underscore marks a lower index (p\_μ) and a caret marks an upper index (p^μ). Repeated upper and lower indices are summed. The signature of spacetime is (−,+,+,+), and units with c = 1 are used unless c is shown.

## 1. Information geometry: the geometry of distinguishability

Information geometry treats a family of probability distributions p(y|x), labelled by parameters x, as a curved manifold. Distance measures how well two nearby states can be told apart.

The **Fisher–Rao metric** does this for classical probability distributions:

```
γ_ij(x) = ∫ p(y|x) · ∂_i ln p(y|x) · ∂_j ln p(y|x) dy
```

The **Fubini–Study metric** does it for pure quantum states |ψ⟩ of unit norm:

```
ds² = ⟨dψ|dψ⟩ − |⟨ψ|dψ⟩|²
```

The **Amari–Čencov α-connections** form a one-parameter family of rules for parallel transport. With ℓ = ln p and E\[·\] the expectation value:

```
Γ^(α)_ij,k = E[ ( ∂_i∂_j ℓ + ((1−α)/2) · ∂_i ℓ · ∂_j ℓ ) · ∂_k ℓ ]
```

The case α = 0 is the Levi-Civita connection of the Fisher–Rao metric. For α ≠ 0 the connection is not metric-compatible, and ToE uses this asymmetry to describe directed, irreversible state flow. In the ToE assignment of roles, Fisher–Rao geometry underlies the spacetime sector, Fubini–Study geometry the matter and quantum sector, and the α-connections the gauge-like transport.

### Generalized entropies

ToE draws on the Clausius, Boltzmann, Gibbs, Shannon and von Neumann entropies, the last being

```
S = −k_B · Tr(ρ ln ρ)
```

It also uses the Rényi and Tsallis deformations:

```
Rényi:    S_α = (k_B / (1−α)) · ln Σ_i (p_i)^α
Tsallis:  S_q = (k_B / (q−1)) · (1 − Σ_i (p_i)^q)
```

Both return to the Shannon–Gibbs form as the index tends to 1. ToE treats this index as an entropic deformation parameter linking generalized statistics to geometry. Jaynes’ principle of maximum entropy is likewise extended from a rule of inference to a dynamical constraint on how systems evolve.

## 2. The Obidi Action: giving entropy its own dynamics

The Obidi Action has two complementary forms: a local action built from fields and their gradients, and a spectral action built from operators. The local, or emergent, action is

```
I[S] = ∫ d⁴x √(−g) · [ −χ² · e^(S/k_B) · g^μν ∂_μS ∂_νS − V(S) + λ·R_IG[S] ]
```

Here χ is a coupling constant, V(S) an entropic potential, λ a second coupling and R\_IG an information-geometric curvature scalar. The minus sign on the gradient term is the one that gives the field positive kinetic energy in the signature (−,+,+,+).

### The entropy field equation

Varying S, with the metric g held as an independent background, gives

```
2χ² · e^(S/k_B) · [ □S + (∇S)² / (2k_B) ] − V′(S) + λ · δR_IG/δS = 0
```

where □S = ∇\_μ∇^μS and (∇S)² = g^μν ∂\_μS ∂\_νS. When the metric itself depends on S, further terms appear from the variation of √(−g) and of g^μν. ToE calls its fundamental field equations the **Master Entropic Equation (MEE)**, or **Obidi Field Equations (OFE)**.

A change of variable shows the structure of the local sector clearly:

```
φ = 2k_B · χ · e^(S / 2k_B)     ⇒     (∇φ)² = χ² · e^(S/k_B) · (∇S)²
```

The weighted gradient term is therefore the ordinary kinetic term of φ. With λ = 0 and a fixed metric, the equation reads □φ − (1/2)·dV/dφ = 0. The physics particular to ToE accordingly rests in the potential, the information-geometric curvature, the dependence of the metric on S, the couplings to matter and the spectral sector.

### The stress–energy of the field

Varying the gradient and potential terms with respect to the metric gives

```
T^field_μν = 2χ² e^(S/k_B) ∂_μS ∂_νS − g_μν · [ χ² e^(S/k_B) (∇S)² + V(S) ]
```

The λ·R\_IG term contributes in addition, in a form fixed once its dependence on the metric is specified.

## 3. Fiber bundles: the arena for hidden degrees of freedom

A **fiber bundle** is a space built by attaching a copy of another space, the fiber, to every point of a base manifold M. It is written π: E → M, where the projection π sends each point of the total space E back to the base point beneath it. A **section** chooses one element of the fiber at every base point: a field.

### Tangent spaces and the tangent bundle

At each point x of M, the tangent space T\_xM holds the possible directions and rates of change, v^μ = dx^μ/dτ. Collecting all of them gives the tangent bundle:

```
TM = ⋃ T_xM     (union over all x in M),     points (x, v)
```

In ToE this is where entropic velocities, flows and geodesics live.

### Cotangent spaces and the cotangent bundle

The cotangent space T∗\_xM is the dual of T\_xM. Its elements, covectors or 1-forms, take a direction and return a number. The gradient of the entropy field is the natural example:

```
dS = ∂_μS dx^μ,     dS(v) = v^μ ∂_μS = dS/dτ
```

Collecting all the cotangent spaces gives the cotangent bundle T∗M, with points (x, p). In Hamiltonian mechanics this is the phase space of particles. ToE reads it as **information phase space**, where p\_μ is a generalized informational momentum conjugate to separation on the base.

### Entropic fiber bundles

More generally, each base point may carry an internal fiber Ω of microscopic informational states and gauge-like symmetries, with the α-connections describing transport between neighbouring fibers. In comparisons with holographic pseudo-entropy, ToE also continues length functionals to a complexified tangent bundle, treating geometry and wave behaviour as real and imaginary parts of one structure.

## 4. Fiber integrals: from microscopic states to macroscopic fields

A **fiber integral** integrates over the fiber while holding the base point fixed. What remains depends only on x. This is coarse-graining in geometric form:

```
F(x) = ∫_fiber F(x, p) dΠ_p
```

ToE introduces a non-negative entropic distribution on the cotangent bundle,

```
f = f_ent(x, p) ≥ 0,     (x, p) ∈ T∗M
```

which gives the density of accessible informational states at x carrying covector p. For a four-dimensional base, T∗M has eight dimensions. The invariant volume element on a Lorentzian cotangent fiber is

```
dΠ_p = d⁴p / √(−det g)
```

Before the Lorentzian metric has been constructed, the corresponding element is dⁿp / √(det γ). The local entropy density is then the fiber integral

```
S(x) = −k_B ∫ f · ln(f / f₀) dΠ_p
```

with f₀ a reference density that keeps the logarithm dimensionless.

## 5. The Lorentzian Lift: obtaining causal time

A Fisher–Rao metric is Riemannian: all its directions have positive signature, so it has no light cones and no preferred time. The **Lorentzian Lift**, part of the Obidi Transformation, uses the entropy gradient to single out one direction.

**Step 1.** Start from a positive-definite information metric γ\_μν and the covector dS.

**Step 2.** Normalize the gradient, wherever it does not vanish:

```
u_μ = ∂_μS / √( γ^αβ ∂_αS ∂_βS )
```

**Step 3.** Reverse the sign of the metric along that direction:

```
g_μν = γ_μν − 2 · u_μ u_ν
```

Vectors orthogonal to the gradient direction keep positive length. The vector u^μ = γ^μν u\_ν acquires length −1. The signature becomes (−,+,+,+).

This belongs to the family of disformal transformations. The underlying construction, a Lorentzian metric made from a Riemannian metric and a line field, is known in differential geometry. The ToE step is the physical identification of that line field with the gradient of a fundamental entropy field.

ToE then orders events by increasing S, with constant-S hypersurfaces serving as instants. The **No-Rush Theorem** states that no entropic reconfiguration occurs infinitely fast, and the finite maximum rate is identified with the speed of light c. Together with dS/dτ ≥ 0, this supplies the ToE account of causal cones and the arrow of time.

## 6. The moment hierarchy: matter from the fibers

Once g\_μν exists, momenta can be raised, p^μ = g^μν p\_ν, and the distribution integrated with successive powers of momentum. This is the moment method of relativistic kinetic theory. Here f is taken to be supported on future-directed momenta that are timelike or null.

**Zeroth moment: the state density.**

```
n_S(x) = ∫ f dΠ_p
```

**First moment: entropic current, or number flux.**

```
N^μ(x) = ∫ p^μ f dΠ_p
```

**Second moment: the fiber stress–energy tensor.**

```
T_μν(x) = ∫ p_μ p_ν f dΠ_p
```

Relative to the entropic flow u^μ, with h\_μν = g\_μν + u\_μu\_ν projecting onto the local rest space, any such tensor decomposes as

```
T_μν = ρ u_μu_ν + P h_μν + (q_μ u_ν + u_μ q_ν) + π_μν
```

- **Energy density** is ρ = T\_μν u^μ u^ν.
- **Isotropic pressure** is P = (1/3) · h^μν T\_μν.
- **Energy flux**, or momentum density, is q\_μ = −h\_μ^α T\_αβ u^β.
- **Anisotropic stress** π\_μν is the spatial, trace-free remainder.

Density, pressure, momentum flow and shear thus all arise from one distribution on the fibers.

## 7. Mass from fiber dispersion

In ordinary kinetic theory a particle is given a mass in advance, through g^μν p\_μp\_ν = −m²c². ToE aims instead to obtain mass from the shape of f. Taking the trace of the second moment,

```
T = g^μν T_μν = ∫ (g^μν p_μp_ν) f dΠ_p
```

and defining

```
m_eff²(x) · c² = −T / n_S
```

yields a mean-square mass of the fiber modes at x.

- If f is supported only on null covectors, T = 0 and the modes are massless, like radiation.
- If f has support on timelike covectors, T < 0 and m\_eff is non-zero.

The ToE interpretation is that mass is entropic inertia: informational dispersion held within a fiber and resisting reconfiguration. Note that m\_eff measures the constituent modes. The invariant mass of a whole bound system also depends on their total momentum and binding.

## 8. Transport, conservation and gravitation

The distribution evolves by a Liouville–Vlasov or Boltzmann-type equation on the cotangent bundle:

```
p^μ ∂f/∂x^μ + Γ^λ_μν p_λ p^μ ∂f/∂p_ν = C[f]
```

The left side carries information along geodesics. The right side describes reorganization between states and vanishes at local entropic equilibrium. If Γ is the Levi-Civita connection of g, and collisions conserve total momentum, the first momentum moment of this equation gives

```
∇^μ T_μν = 0
```

The gravitational sector takes the Einstein form:

```
G_μν + Λ_ent g_μν = (8πG / c⁴) · T_μν
```

Its source is the fiber integral of Section 6, with normalization constants chosen to give energy-density units. Its left side is the curvature of the emergent metric. ToE’s claim is that both sides descend from one entropic substrate, with general relativity recovered as a limiting case.

## 9. The Obidi Metric and Curvature Transfer

The **Obidi Metric** is the physical metric produced from the informational geometry. The **Curvature Transfer Theorem (CTT)** is the ToE bridge for curvature: mapping operators and pushforward projections relate the informational Riemann tensor R\_I to the spacetime curvature R\_S.

```
(M_I, γ, R_I)   ── transformation and projection ──▶   (M_S, g, R_S)
```

Through this **Obidi–Einstein Correspondence**, the information-geometric sector of the Obidi Action is matched to the Einstein–Hilbert action,

```
I_EH = (c⁴ / 16πG) ∫ (R − 2Λ) √(−g) d⁴x
```

and entropic geodesics become the paths of matter. These are expressions of the **Principle of Least Entropic Resistance**: systems follow paths that minimize entropic resistance.

ToE also identifies ln 2, the **Obidi Curvature Invariant**, as the smallest curvature step by which two states become physically distinguishable.

## 10. The spectral action and the Vuli–Ndlela Integral

The **Spectral Obidi Action** describes global, nonlocal structure through the spectrum of an entropic operator. One representation is

```
I_SOA = Tr f(D_S / Λ)
```

where D\_S is an entropic spectral operator and Λ a cutoff scale. The method parallels the Connes–Chamseddine spectral action, while ToE treats the operator as arising from the entropy field. Araki relative entropy motivates this sector.

For quantum dynamics, the **Vuli–Ndlela Integral** modifies Feynman’s sum over histories by adding an entropic weight:

```
Z = ∫ D[φ] exp{ (i/ħ) · A_cl[φ] − (1/k_B) · (S_grav[φ] + S_irr[φ]) }
```

The first term gives the familiar oscillating phase. The second is real: it suppresses histories according to gravitational and irreversible entropy, building an arrow of time into the sum. Because the weight is not a pure phase, the evolution is in general no longer unitary, which opens possible routes to experimental test. When the entropy terms are negligible or the same for all histories, the usual path integral returns.

## 11. The pipeline at a glance

```
Entropy field S(x)
        ↓
Information geometry: Fisher–Rao, Fubini–Study, α-connections
        ↓
Lorentzian Lift along dS  →  emergent metric g_μν
        ↓
Distribution f(x, p) on the cotangent bundle T∗M
        ↓
Fiber integrals  →  n_S,  N^μ,  T_μν,  m_eff
        ↓
Transport and conservation  →  ∇^μ T_μν = 0
        ↓
Gravitation: G_μν + Λ g_μν = (8πG / c⁴) T_μν
```

## 12. ToE among related research programmes

Several of these ingredients have important precedents.

- **Ted Jacobson (1995)** derived Einstein’s equations as an equation of state from horizon thermodynamics.
- **Erik Verlinde (2011, 2017)** developed gravity as an entropic effect tied to holographic screens and entanglement.
- **Hiroaki Matsueda (2013)** derived an Einstein tensor from the Fisher information metric and regarded Einstein’s equation as a coarse-grained description of a microscopic system.
- **Ginestra Bianconi (2025)** obtained modified gravity from the quantum relative entropy between the spacetime metric and the metric induced by matter. ToE presents this as a limiting case of the Obidi Action.
- **Ariel Caticha’s Entropic Dynamics** uses information geometry and cotangent-bundle methods to reconstruct quantum theory, treating entropy as a tool of inference.
- **Einstein–Vlasov kinetic theory** already obtains T\_μν from fiber integrals over momenta, on a Lorentzian spacetime that is assumed.

What distinguishes ToE is the combination it proposes: entropy as an ontological field, a Lorentzian metric raised from information geometry by the entropy gradient, and matter obtained from fiber moments over the same structure.

## 13. The work ahead

A foundational theory earns its standing through the problems it solves. These are the main mathematical tasks for this part of ToE.

1. **Self-consistency.** S is built from f, the measure depends on g, and g depends on dS. Existence and uniqueness of solutions to this loop need to be shown.
2. **Critical points.** The lift is undefined where dS = 0, and global causal structure needs conditions on S.
3. **Two stress–energy tensors.** The relation between T^field from the action and T\_μν from the fiber integral must be derived, without counting energy twice.
4. **The distribution itself.** A principle is needed that determines f\_ent from the Obidi Action.
5. **Curvature transfer.** The curvature of g differs from that of γ by terms in the derivatives of u\_μ. These must be controlled to recover Einstein’s equations.
6. **Irreversibility and conservation.** Non-metric α-connections and non-unitary weights must be reconciled with ∇^μ T\_μν = 0.
7. **Quantitative tests.** Fiber integrals must converge, known particle masses must be addressed, and at least one measurable departure from established theory should be calculated.

## Conclusion

The mathematical architecture of ToE joins information geometry, variational field theory, fiber bundles, kinetic theory and spectral methods around one postulate: entropy is fundamental. The tangent and cotangent bundles supply the arena, fiber integrals turn microscopic states into density, momentum, mass and stress, and the Lorentzian Lift turns an information metric into a causal spacetime. It is an ambitious and developing research programme, and the tasks above mark where its next advances lie.

## Sources and further reading

**Theory of Entropicity**

- [Canonical Archive of ToE](https://entropicity.github.io/Theory-of-Entropicity-ToE/)
- [Author’s Preface and Methodological Statement](https://entropicity.github.io/Theory-of-Entropicity-ToE/preface.html)
- [Living Review Letters, Letter IC: The Alemoh–Obidi Correspondence](https://entropicity.github.io/Theory-of-Entropicity-ToE/docs/The-Theory-of-Entropicity-%28ToE%29-Living-Review-Letters-Series-Letter-IC-The-Alemoh-Obidi-Correspondence-%28AOC%29-U1_April-26-2026.pdf)
- [From Information Geometry to Information Gravity](https://www.cambridge.org/engage/coe/article-details/6a1c8517810b9dcc82af489e)
- [Mass as an Emergent Second-Moment Fiber Invariant (draft monograph)](https://osf.io/nqx29/overview)
- [Fiber Bundles, Fiber Integrals, Tangent and Cotangent Bundles in ToE](https://medium.com/@jonimisiobidi/fiber-bundles-fiber-integrals-tangent-spaces-cotangent-spaces-tangent-bundles-and-cotangent-e57b6915aa1c)
- [New Law of Probability and CPT in ToE (Vuli–Ndlela Integral)](https://encyclopedia.pub/entry/59165)

**Related work**

- T. Jacobson, Thermodynamics of Spacetime: The Einstein Equation of State, Physical Review Letters 75, 1260 (1995)
- E. Verlinde, On the Origin of Gravity and the Laws of Newton, Journal of High Energy Physics (2011)
- [H. Matsueda, Emergent General Relativity from Fisher Information Metric](https://arxiv.org/abs/1310.1831)
- [G. Bianconi, Gravity from Entropy, Physical Review D 111, 066001 (2025)](https://journals.aps.org/prd/pdf/10.1103/PhysRevD.111.066001)
- [A. Caticha, work on Entropic Dynamics](https://arxiv.org/abs/2511.19238)
- S. Amari and H. Nagaoka, Methods of Information Geometry (2000)
